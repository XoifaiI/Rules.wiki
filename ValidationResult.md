# ValidationResult

Every rule returns a ValidationResult. It's an immutable value type that tells you whether validation passed or failed and why. There's three kinds: valid, invalid (data didn't match), and system error (validation itself broke).

## Creating Results

### valid

The happy path. Validation passed. This is a singleton so it's cheap to return.

```java
public ValidationResult validate(String value) {
    if (value != null && value.length() >= 3) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("too short");
}
```

### invalid

Data didn't pass validation. Takes a message explaining why. Message can't be null.

```java
ValidationResult.invalid("Value is required")
ValidationResult.invalid("Must be at least 8 characters")
ValidationResult.invalid("Invalid email format")
```

### systemError

Something went wrong with validation itself, not with the data. Used by ValidationContext when limits are hit (depth exceeded, cycle detected, timeout, etc). Also takes a required message.

```java
ValidationResult.systemError("Maximum validation depth exceeded")
ValidationResult.systemError("Cyclic reference detected")
```

### unavailable

Special singleton for when validation couldn't run at all. Used by failSafe mode in ValidationContext. Message is "Validation unavailable".

```java
ValidationResult.unavailable()
```

### of

Convenience factory when you have a boolean and want to turn it into a result:

```java
boolean isOk = checkSomething(value);
return ValidationResult.of(isOk, "check failed");
```

Same as writing `isOk ? ValidationResult.valid() : ValidationResult.invalid("check failed")`.

## Checking Results

### isValid / isInvalid

The basic checks. isInvalid is just `!isValid()`.

```java
ValidationResult result = rule.validate(data);

if (result.isValid()) {
    proceed(data);
}

if (result.isInvalid()) {
    reject(data);
}
```

### isSystemError

Tells you if this is a system error versus normal validation failure. System errors mean the validation infrastructure hit a problem, not that the data was bad.

```java
if (result.isSystemError()) {
    // something broke, maybe log this differently
    log.error("Validation system error: " + result.message());
} else if (result.isInvalid()) {
    // normal failure, data was just wrong
    log.info("Validation failed: " + result.message());
}
```

Note that system errors are still invalid (isInvalid returns true) so you can check isSystemError to distinguish them.

## Getting the Message

### message

Returns an Optional containing the error message, or empty for valid results:

```java
result.message().ifPresent(msg -> log.warn(msg));

String msg = result.message().orElse("no details");
```

### messageOrDefault

When you need a message and want a fallback for when there isn't one:

```java
String msg = result.messageOrDefault("Validation failed");
```

Valid results have no message so this gives you the default. Invalid results return their message.

## Throwing on Failure

### throwIfInvalid

If you want exceptions instead of checking results:

```java
ValidationResult result = rule.validate(input);
result.throwIfInvalid();  // throws ValidationException if invalid

// only reaches here if valid
process(input);
```

The thrown ValidationException has the result's message, or "Validation failed" if there was no message.

## Combining Results

### and

Short circuit AND. If this result is invalid, return it. Otherwise return the other result. Useful for chaining validations.

```java
ValidationResult result = firstRule.validate(data)
    .and(secondRule.validate(data))
    .and(thirdRule.validate(data));
```

If firstRule fails you get that result immediately. If it passes, you get secondRule's result, and so on.

If the other result is null you get unavailable() instead.

### or

Short circuit OR. If this result is valid, return it. Otherwise return the other result. Useful for "try this, failing that try this other thing".

```java
ValidationResult result = strictRule.validate(data)
    .or(lenientRule.validate(data));
```

If strictRule passes you're done. If it fails you get lenientRule's result.

If the other result is null you get the original (invalid) result back.

## Equality

Results are equal if they have the same valid flag, same systemError flag, and same message:

```java
ValidationResult.valid().equals(ValidationResult.valid())  // true

ValidationResult.invalid("x").equals(ValidationResult.invalid("x"))  // true
ValidationResult.invalid("x").equals(ValidationResult.invalid("y"))  // false

ValidationResult.invalid("x").equals(ValidationResult.systemError("x"))  // false
```

## toString

Gives you a readable string for logging:

```java
ValidationResult.valid().toString()                    // "Valid"
ValidationResult.invalid("bad input").toString()       // "Invalid: bad input"
ValidationResult.systemError("depth exceeded").toString()  // "SystemError: depth exceeded"
```

## Common Patterns

### Early Return on Invalid

```java
public ValidationResult validateUser(User user) {
    ValidationResult nameResult = nameRule.validate(user.getName());
    if (nameResult.isInvalid()) {
        return nameResult;
    }
    
    ValidationResult emailResult = emailRule.validate(user.getEmail());
    if (emailResult.isInvalid()) {
        return emailResult;
    }
    
    return ValidationResult.valid();
}
```

### Collect All Errors

If you want all errors instead of stopping at the first:

```java
public List<String> validateAll(User user) {
    List<String> errors = new ArrayList<>();
    
    ValidationResult nameResult = nameRule.validate(user.getName());
    nameResult.message().ifPresent(errors::add);
    
    ValidationResult emailResult = emailRule.validate(user.getEmail());
    emailResult.message().ifPresent(errors::add);
    
    return errors;
}
```

### Convert to Exception

```java
public void process(Data data) {
    ValidationResult result = rule.validate(data);
    result.throwIfInvalid();
    
    // safe to proceed
    doStuff(data);
}
```

### Map to HTTP Response

```java
public Response handleRequest(Request req) {
    ValidationResult result = requestRule.validate(req.getBody());
    
    if (result.isSystemError()) {
        return Response.status(500)
            .entity("Internal validation error")
            .build();
    }
    
    if (result.isInvalid()) {
        return Response.status(400)
            .entity(result.messageOrDefault("Invalid request"))
            .build();
    }
    
    return Response.ok(processRequest(req)).build();
}
```