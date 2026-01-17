# Rule

The core interface for all validation. A `Rule<T>` validates values of type `T` and returns a `ValidationResult`.

## The Interface

```java
@FunctionalInterface
public interface Rule<T> {
    ValidationResult validate(T value);
}
```

Since it's a functional interface, you can create rules with lambdas:

```java
Rule<String> notEmpty = value -> value != null && !value.isEmpty()
    ? ValidationResult.valid()
    : ValidationResult.invalid("Value is empty");
```

## Running Validation

### validate

The basic method. Returns a `ValidationResult` you can inspect.

```java
Rule<String> rule = StringRules.notBlank();

ValidationResult result = rule.validate("hello");
result.isValid();    // true

ValidationResult result2 = rule.validate("");
result2.isValid();   // false
result2.message();   // Optional["Value is blank"]
```

### test

Returns a simple boolean. Catches exceptions and returns false if anything goes wrong.

```java
Rule<String> rule = StringRules.notBlank();

rule.test("hello");  // true
rule.test("");       // false
rule.test(null);     // false
```

### enforce

Throws `ValidationException` if validation fails. Use this when invalid data should stop execution.

```java
Rule<String> rule = StringRules.notBlank();

rule.enforce("hello");  // passes silently
rule.enforce("");       // throws ValidationException: "Value is blank"
```

### safeValidate

Like `validate` but catches any exception and converts it to an invalid result. Never throws.

```java
Rule<String> rule = value -> {
    if (value.length() > 10) {  // would throw NPE on null
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("Too short");
};

rule.safeValidate(null);  // returns invalid result instead of throwing NPE
```

### validateWithState

Used internally for nested validation with depth limits, cycle detection, and timeouts. You typically don't call this directly; use `ValidationContext` instead.

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(10)
    .timeout(Duration.ofSeconds(1))
    .build();

ctx.validateTyped(value, rule);
```

## Composition

### and

Both rules must pass. Short circuits on first failure.

```java
Rule<String> rule = StringRules.notBlank()
    .and(StringRules.maxLength(100));

rule.test("");          // false (fails notBlank)
rule.test("hello");     // true
rule.test("x".repeat(200));  // false (fails maxLength)
```

### or

At least one rule must pass. Short circuits on first success.

```java
Rule<String> rule = StringRules.matches("^[0-9]+$")
    .or(StringRules.matches("^[a-z]+$"));

rule.test("123");    // true (matches first)
rule.test("abc");    // true (matches second)
rule.test("123abc"); // false (matches neither)
```

### negate

Inverts the rule. Pass becomes fail, fail becomes pass. You must provide the error message for when the negated rule fails.

```java
Rule<String> containsAdmin = StringRules.contains("admin");
Rule<String> noAdmin = containsAdmin.negate("Must not contain 'admin'");

noAdmin.test("user123");   // true
noAdmin.test("admin123");  // false
```

### compose

Transforms the input before validating. Lets you apply a rule to a different type.

```java
Rule<String> notBlank = StringRules.notBlank();

// Apply string rule to a User by extracting the name
Rule<User> userNameNotBlank = notBlank.compose(User::getName);

userNameNotBlank.test(new User("Alice"));  // true
userNameNotBlank.test(new User(""));       // false
```

Another example, validating a field from a map:

```java
Rule<String> positiveNumber = StringRules.matches("^[1-9][0-9]*$");
Rule<Map<String, String>> hasValidId = positiveNumber.compose(m -> m.get("id"));
```

## Static Factory Methods

### alwaysValid

A rule that passes for any input.

```java
Rule<String> rule = Rule.alwaysValid();

rule.test("anything");  // true
rule.test(null);        // true
rule.test("");          // true
```

### alwaysInvalid

A rule that fails for any input with a fixed message.

```java
Rule<String> rule = Rule.alwaysInvalid("Not implemented yet");

rule.test("anything");  // false
rule.validate("x").message();  // Optional["Not implemented yet"]
```

## Writing Custom Rules

For simple cases, use a lambda:

```java
Rule<String> isPalindrome = value -> {
    if (value == null) {
        return ValidationResult.invalid("Value is null");
    }
    String reversed = new StringBuilder(value).reverse().toString();
    return value.equals(reversed)
        ? ValidationResult.valid()
        : ValidationResult.invalid("Not a palindrome");
};
```

For rules that need to work with `ValidationState` (for nested validation with depth/cycle checks), implement both methods:

```java
Rule<List<String>> allNotBlank = new Rule<List<String>>() {
    @Override
    public ValidationResult validate(List<String> value) {
        // simple implementation
    }
    
    @Override
    public ValidationResult validateWithState(List<String> value, ValidationState state) {
        // implementation that checks timeouts and tracks depth
    }
};
```

Or just use `CollectionRules.allMatch()` which handles all that for you.

## Chaining Example

```java
Rule<String> username = StringRules.notBlank()
    .and(StringRules.minLength(3))
    .and(StringRules.maxLength(20))
    .and(StringRules.matches("^[a-zA-Z0-9_]+$"));

username.test("alice");      // true
username.test("al");         // false (too short)
username.test("alice!!");    // false (invalid chars)
```