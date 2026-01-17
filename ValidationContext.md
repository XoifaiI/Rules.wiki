# ValidationContext

When you're validating nested data structures you need some way to prevent things from blowing up. Deeply nested JSON, cyclic references, massive arrays, that sort of thing. ValidationContext is what handles all of that so your validation doesn't eat infinite memory or run forever.

## Basic Usage

Simple case is just use the defaults which are pretty reasonable:

```java
ValidationContext ctx = ValidationContext.DEFAULT;

Rule<Map<String, Object>> rule = StructRule.<String, Object>builder()
    .field("data", dataRule)
    .toRule();

ValidationResult result = ctx.validateTyped(data, rule);
```

Or build your own with whatever limits make sense:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(20)
    .maxCollectionSize(5000)
    .timeout(Duration.ofSeconds(5))
    .build();
```

## Builder Options

### maxDepth

How deep the validation can recurse before it stops. Default is 32 which is plenty for most things.

```java
ValidationContext.builder()
    .maxDepth(10)  // stricter limit
    .build();
```

When exceeded you get a system error result with "Maximum validation depth exceeded".

### maxCollectionSize

Biggest collection (list, set, map, array) that validation will process. Default is 10,000 elements. This stops someone from sending you a million element array and grinding your server to a halt.

```java
ValidationContext.builder()
    .maxCollectionSize(1000)  // smaller limit for untrusted input
    .build();
```

### maxTrackedObjects

Cycle detection works by keeping track of objects it's seen. This limits how many it will track. Default is 1,000 which should be enough unless you've got some really weird data structures.

```java
ValidationContext.builder()
    .maxTrackedObjects(500)
    .build();
```

### cycleDetection

On by default. Catches circular references so you don't recurse forever. Uses identity comparison (the `==` operator) not equals, so it catches the actual same object appearing twice in the graph.

```java
// Disable if you know your data can't have cycles and want the tiny perf boost
ValidationContext.builder()
    .cycleDetection(false)
    .build();
```

When a cycle is found you get "Cyclic reference detected" as a system error.

### timeout

How long validation can run before it gives up. Default is no timeout. Takes a Duration so you can use whatever unit makes sense.

```java
ValidationContext.builder()
    .timeout(Duration.ofMillis(100))  // 100ms max
    .build();

ValidationContext.builder()
    .timeout(Duration.ofSeconds(30))  // 30 seconds for big jobs
    .build();
```

When timeout hits it throws `ValidationTimeoutException` unless you've got failSafe on.

### detailedErrors

Off by default for security reasons. When enabled, error messages include more info like which field failed. You probably want this on in development and off in production where detailed errors could leak info to attackers.

```java
// Development
ValidationContext dev = ValidationContext.builder()
    .detailedErrors(true)
    .build();

// Production  
ValidationContext prod = ValidationContext.builder()
    .detailedErrors(false)
    .build();
```

With detailed errors you get stuff like `"Field 'username': Value is too short"` instead of just `"Field validation failed"`.

### failSafe

When things go wrong (exceptions, timeouts, whatever) normally it bubbles up. With failSafe on, exceptions get caught and turned into results instead.

```java
ValidationContext.builder()
    .failSafe(true)
    .build();
```

By default failSafe returns `ValidationResult.unavailable()` which is an invalid result. If you want failures to be treated as valid (dangerous but sometimes useful) you can combine it with failSafeReturnsValid.

### failSafeReturnsValid

Only matters if failSafe is on. Makes it so errors return valid instead of unavailable. Be really careful with this one since it means "when in doubt, let it through".

```java
// This is dangerous, errors become valid
ValidationContext.builder()
    .failSafe(true)
    .failSafeReturnsValid(true)
    .build();
```

## Defaults

The default context (`ValidationContext.DEFAULT`) has:

| Setting | Default |
|---------|---------|
| maxDepth | 32 |
| maxCollectionSize | 10,000 |
| maxTrackedObjects | 1,000 |
| cycleDetection | true |
| detailedErrors | false |
| failSafe | false |
| failSafeReturnsValid | false |
| timeout | none |

## Running Validation

Two methods to run validation through the context:

```java
// For Rule<Object>
ValidationResult result = ctx.validate(data, rule);

// For typed rules which is usually what you want
Rule<Map<String, Object>> typedRule = ...;
ValidationResult result = ctx.validateTyped(data, typedRule);
```

The context creates a ValidationState internally, runs your rule, then cleans up. All the depth tracking and cycle detection happens automatically as long as your rules use `validateWithState` properly (which all the built in rules do).

## How Rules Use It

If you're writing custom rules that recurse into nested structures you'll want to use the state:

```java
Rule<Container> containerRule = new Rule<Container>() {
    @Override
    public ValidationResult validate(Container value) {
        // Simple path, no state tracking
        return innerRule.validate(value.getInner());
    }
    
    @Override
    public ValidationResult validateWithState(Container value, ValidationState state) {
        // Enter scope for depth tracking and cycle detection
        ValidationResult scopeCheck = state.enterScope(value);
        if (scopeCheck.isInvalid()) {
            return scopeCheck;
        }
        
        try {
            // Check timeout periodically in long operations
            state.checkTimeout();
            
            // Recurse with state
            return innerRule.validateWithState(value.getInner(), state);
        } finally {
            // Always exit scope
            state.exitScope(value);
        }
    }
};
```

The built in collection and struct rules all do this already so you usually don't need to worry about it.

## System Errors vs Validation Errors

When limits are hit (depth, collection size, cycles, tracked objects) you get a system error result which is different from normal validation failure:

```java
ValidationResult result = ctx.validateTyped(deeplyNestedData, rule);

if (result.isSystemError()) {
    // Hit a limit, something is probably wrong with the input
    log.warn("Validation system error: " + result.message());
}

if (result.isInvalid() && !result.isSystemError()) {
    // Normal validation failure, data didn't match rules
}
```

System errors mean the validation itself couldn't complete properly, not that the data failed validation. Important distinction if you're logging or reporting errors.

## Example: Untrusted Input

When validating data from untrusted sources you want tight limits:

```java
ValidationContext untrusted = ValidationContext.builder()
    .maxDepth(10)
    .maxCollectionSize(100)
    .maxTrackedObjects(200)
    .timeout(Duration.ofMillis(50))
    .detailedErrors(false)  // don't leak info
    .build();

public ValidationResult validateUserInput(Map<String, Object> input) {
    return untrusted.validateTyped(input, inputRule);
}
```

## Example: Internal Processing

For internal data you trust you can be more relaxed:

```java
ValidationContext internal = ValidationContext.builder()
    .maxDepth(100)
    .maxCollectionSize(100_000)
    .detailedErrors(true)
    .build();
```

## Example: Background Jobs

For async jobs where you want to log problems but not crash:

```java
ValidationContext background = ValidationContext.builder()
    .timeout(Duration.ofMinutes(5))
    .failSafe(true)
    .detailedErrors(true)
    .build();

public void processJob(Data data) {
    ValidationResult result = background.validateTyped(data, jobRule);
    
    if (result.isInvalid()) {
        if (result.message().orElse("").equals("Validation unavailable")) {
            log.error("Validation failed catastrophically");
        } else {
            log.warn("Invalid job data: " + result.message());
        }
        return;
    }
    
    // proceed with valid data
}
```