# Security

This library was built with security in mind. Here's what it protects against and how to use it safely.

## HashDoS Protection

Hash collision attacks (HashDoS) let attackers craft inputs that all hash to the same bucket, turning O(1) lookups into O(n). This can take down a server with a relatively small payload.

When you use `StructRule` to validate maps with String keys, it automatically copies the data into a `SecureHashMap` before validation. This map uses SipHash-2-4 with random keys generated at construction time, so attackers can't predict hash values.

```java
// This is automatically protected
Rule<Map<String, Object>> userRule = StructRule.<String, Object>builder()
    .field("username", nonBlank)
    .field("email", nonBlank)
    .toRule();

// The map gets copied into SecureHashMap internally
userRule.validate(untrustedJsonMap);
```

You can also use `SecureHashMap` directly:

```java
// Create a new secure map
SecureHashMap<String, Object> secure = new SecureHashMap<>();
secure.put("key", value);

// Copy an existing map
SecureHashMap<String, Object> secure = SecureHashMap.copyOf(untrustedMap);
```

Each `SecureHashMap` instance gets its own random keys from `SecureRandom`, so even if an attacker figures out the hash function for one map they can't use that to attack others.

## Timing Attack Prevention

When comparing secrets like tokens, passwords, or API keys, regular string comparison leaks information through timing. If you compare byte by byte and return early on mismatch, an attacker can figure out how many bytes matched by measuring how long it took.

Use the secure comparison methods instead:

```java
// For byte arrays (tokens, hashes, etc)
byte[] storedToken = ...;
Rule<byte[]> validToken = ArrayRules.secureEquals(storedToken);

// For int arrays
int[] expectedCode = ...;
Rule<int[]> validCode = ArrayRules.secureEqualsInts(expectedCode);

// For long arrays
long[] expectedId = ...;
Rule<long[]> validId = ArrayRules.secureEqualsLongs(expectedId);

// For strings
String apiKey = ...;
Rule<String> validKey = ObjectRules.secureEquals(apiKey);
```

These all use `MessageDigest.isEqual` internally which runs in constant time regardless of where differences occur. The maximum length for secure comparison is 1024 elements to prevent abuse.

## ReDoS Protection

Regular expression denial of service happens when crafted input makes a regex engine backtrack exponentially. The classic example is `(a+)+` matching against `aaaaaaaaaaaaaaaaaaaaaaaaaaaaab`.

This library includes a custom RE2 implementation (in the `re2j` package) instead of using `java.util.regex`. RE2 guarantees linear time matching by using a different algorithm that doesn't backtrack. It simulates an NFA (nondeterministic finite automaton) directly rather than converting to a DFA or using backtracking, which means matching time is always proportional to input length times pattern length.

```java
// Safe even with pathological patterns
Rule<String> rule = StringRules.matches("(a+)+");
rule.test("aaaaaaaaaaaaaaaaaaaaaaaaaaaaab");  // returns quickly
```

The RE2 implementation also has built in limits:

- Maximum compiled program size: 100,000 instructions
- Maximum nesting depth during parsing: 1,000
- Maximum alternations: 10,000
- Maximum capture group name length: 64 characters

There's also a hard limit on input length for regex matching (10,000 characters) to prevent memory issues with very long strings.

The regex pattern cache is limited to 256 patterns to prevent memory exhaustion from someone submitting thousands of unique patterns.

## Resource Exhaustion Protection

Malicious input can try to exhaust CPU or memory. ValidationContext provides several defenses:

### Depth Limits

Deeply nested structures can cause stack overflow or excessive recursion:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(10)  // default is 32
    .build();
```

When validation exceeds the depth limit it returns a system error instead of crashing.

### Collection Size Limits

Giant arrays or collections can exhaust memory:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxCollectionSize(1000)  // default is 10,000
    .build();
```

### Cycle Detection

Circular references can cause infinite loops:

```java
ValidationContext ctx = ValidationContext.builder()
    .cycleDetection(true)  // on by default
    .build();
```

This uses identity comparison so it catches actual reference cycles, not just equal objects.

### Timeouts

For untrusted input, set a timeout:

```java
ValidationContext ctx = ValidationContext.builder()
    .timeout(Duration.ofMillis(100))
    .build();
```

If validation takes too long it throws `ValidationTimeoutException`. Rules that integrate with `ValidationState` check the timeout between operations.

### Recommended Settings for Untrusted Input

```java
ValidationContext untrustedCtx = ValidationContext.builder()
    .maxDepth(10)
    .maxCollectionSize(1000)
    .maxTrackedObjects(500)
    .cycleDetection(true)
    .timeout(Duration.ofMillis(100))
    .detailedErrors(false)  // don't leak structure info
    .build();
```

## Information Leakage

Error messages can leak information about your internal structure. By default `detailedErrors` is off, which means error messages are generic:

```java
// With detailedErrors(false) - default
"Field validation failed"
"Element validation failed"

// With detailedErrors(true)
"Field 'password': Value is too short"
"Element[3]: Value does not match pattern"
```

Keep detailed errors off in production. They're useful for development and debugging but shouldn't be shown to users or included in API responses.

```java
// Production
ValidationContext prodCtx = ValidationContext.builder()
    .detailedErrors(false)
    .build();

// Development
ValidationContext devCtx = ValidationContext.builder()
    .detailedErrors(true)
    .build();
```

## Safe Defaults

The library uses safe defaults throughout:

| Setting | Default | Why |
|---------|---------|-----|
| `maxDepth` | 32 | Prevents stack overflow |
| `maxCollectionSize` | 10,000 | Prevents memory exhaustion |
| `maxTrackedObjects` | 1,000 | Limits cycle detection memory |
| `cycleDetection` | true | Prevents infinite loops |
| `detailedErrors` | false | Prevents information leakage |
| `failSafe` | false | Fail closed not open |
| `failSafeReturnsValid` | false | Errors mean invalid not valid |

Array length limits have an absolute maximum of 100,000,000 to prevent accidentally accepting absurdly large arrays.

## Defensive Copying

When validating arrays that will be used after validation, use validate and copy in one step:

```java
Rule<byte[]> rule = ArrayRules.bytesLengthBetween(16, 64);
Function<byte[], byte[]> validateAndCopy = ArrayRules.validateAndCopyBytes(rule, 64);

byte[] input = ...;
byte[] safeCopy = validateAndCopy.apply(input);  // throws if invalid, returns copy if valid
```

This prevents time-of-check to time-of-use (TOCTOU) bugs where the array is modified between validation and use.

## Strict Mode for Structs

Use strict mode to reject unknown fields:

```java
Rule<Map<String, Object>> rule = StructRule.<String, Object>builder()
    .field("username", nonBlank)
    .field("email", nonBlank)
    .strict()  // reject any other fields
    .toRule();
```

This prevents attackers from injecting unexpected fields that might be processed by downstream code.

## Null Safety

All rules handle null safely. Passing null to a rule doesn't throw NullPointerException, it returns an invalid result. This prevents null pointer attacks and makes validation predictable.

```java
Rule<String> rule = StringRules.notBlank();
rule.validate(null);  // returns Invalid, doesn't throw
```

If you want to allow null for optional fields, wrap the rule:

```java
Rule<String> optionalName = ObjectRules.optional(StringRules.notBlank());
optionalName.validate(null);  // returns Valid
```

## Thread Safety

All rule instances are immutable and thread safe. You can share rules across threads without synchronization.

`SecureHashMap` instances are not thread safe for mutation, but that's fine since `StructRule` creates a fresh copy for each validation.

`ValidationContext` is immutable and thread safe. `ValidationState` is per-validation and should not be shared across threads.

## Integer Overflow Protection

Range validation for arrays checks for integer overflow:

```java
Rule<byte[]> rule = ArrayRules.bytesValidRange(offset, length);
```

If `offset + length` would overflow, validation fails with "Offset + length overflows" instead of wrapping around and potentially accepting invalid ranges.

## What This Library Doesn't Do

This is a validation library, not a complete security solution. It doesn't:

- Sanitize or escape output (use context appropriate escaping when rendering)
- Encrypt or hash sensitive data (use proper crypto libraries)
- Handle authentication or authorization (use your sown)
- Validate business logic beyond what you encode in rules

Use this library as one layer of defense along with others.