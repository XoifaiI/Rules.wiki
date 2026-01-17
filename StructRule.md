# StructRule

Validates `Map<K, V>` structures with per field rules. Think of it as schema validation for maps. Useful for validating JSON like data, configuration objects, or any key value structures.

## Basic Usage

Build a struct rule using the fluent builder API:

```java
Rule<Map<String, Object>> userRule = StructRule.<String, Object>builder()
    .field("name", v -> v != null 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("name required"))
    .field("age", v -> v instanceof Integer 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("age must be integer"))
    .toRule();

Map<String, Object> user = Map.of("name", "Alice", "age", 30);
userRule.test(user);  // true
```

## Builder Methods

### field

Adds a required field with its validation rule. If the field is missing from the map, the rule is called with `null` which will typically fail validation.

```java
StructRule.<String, Object>builder()
    .field("username", v -> v instanceof String s && !s.isBlank()
        ? ValidationResult.valid()
        : ValidationResult.invalid("username required"))
```

### optionalField

Adds an optional field. If the field is missing, validation passes. If present, the rule is applied. This wraps your rule with `ObjectRules.optional()` internally.

```java
StructRule.<String, Object>builder()
    .field("name", nameRule)           // required
    .optionalField("nickname", nameRule)  // optional
```

So if `nickname` is absent, that's fine. If it's present, it must pass `nameRule`.

### strict

By default, extra fields in the map are ignored. Call `strict()` to reject maps that contain any fields not defined in the schema.

```java
Rule<Map<String, Object>> strictRule = StructRule.<String, Object>builder()
    .field("name", nameRule)
    .field("age", ageRule)
    .strict()
    .toRule();

Map<String, Object> data = Map.of("name", "Alice", "age", 30, "extra", "ignored");
strictRule.test(data);  // false "extra" field not allowed
```

### build and toRule

`build()` returns the `StructRule` object. `toRule()` returns a `Rule<Map<K, V>>` directly. Usually you just want `toRule()`:

```java
// These are equivalent:
Rule<Map<String, Object>> rule1 = StructRule.<String, Object>builder()
    .field("x", xRule)
    .build()
    .toRule();

Rule<Map<String, Object>> rule2 = StructRule.<String, Object>builder()
    .field("x", xRule)
    .toRule();
```

## With Typed Rules

You can use the built in rule classes by casting or composing:

```java
@SuppressWarnings("unchecked")
Rule<Object> stringNotBlank = (Rule<Object>) (Rule<?>) StringRules.notBlank();

Rule<Map<String, Object>> configRule = StructRule.<String, Object>builder()
    .field("apiKey", stringNotBlank)
    .field("timeout", v -> v instanceof Number n && n.intValue() > 0
        ? ValidationResult.valid()
        : ValidationResult.invalid("timeout must be positive"))
    .optionalField("debug", v -> v instanceof Boolean
        ? ValidationResult.valid()
        : ValidationResult.invalid("debug must be boolean"))
    .toRule();
```

## HashDoS Protection

When validating maps with String keys, StructRule automatically creates a secure snapshot using `SecureHashMap` which uses SipHash with random keys. This prevents hash collision attacks where an attacker crafts keys that all hash to the same bucket.

```java
// String keyed maps get automatic protection
Rule<Map<String, Object>> rule = StructRule.<String, Object>builder()
    .field("data", dataRule)
    .toRule();

// The map is copied into a SecureHashMap before validation
rule.validate(untrustedInput);
```

For non String keys, a `LinkedHashMap` copy is used instead.

## Null Key Handling

Null keys are rejected in strict mode:

```java
Rule<Map<String, Object>> strictRule = StructRule.<String, Object>builder()
    .field("name", nameRule)
    .strict()
    .toRule();

Map<String, Object> data = new HashMap<>();
data.put(null, "oops");
data.put("name", "Alice");

strictRule.test(data);  // false null key not allowed
```

## Missing vs Null Values

There's a difference between a missing key and a key with a null value:

```java
Rule<Map<String, Object>> rule = StructRule.<String, Object>builder()
    .field("name", v -> v != null 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("name is null"))
    .toRule();

// Missing key rule called with null
rule.test(Map.of());  // false

// Present key with null value rule called with null  
Map<String, Object> data = new HashMap<>();
data.put("name", null);
rule.test(data);  // false

// Present key with value rule called with value
rule.test(Map.of("name", "Alice"));  // true
```

Use `optionalField` when you want missing keys to be acceptable:

```java
Rule<Map<String, Object>> rule = StructRule.<String, Object>builder()
    .optionalField("name", v -> v instanceof String
        ? ValidationResult.valid()
        : ValidationResult.invalid("name must be string"))
    .toRule();

rule.test(Map.of());              // true (missing is OK)
rule.test(Map.of("name", "Alice")); // true
rule.test(Map.of("name", 123));   // false (wrong type)
```

## With ValidationContext

StructRule works with `ValidationContext` for nested validation with depth limits and cycle detection:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(10)
    .cycleDetection(true)
    .detailedErrors(true)
    .build();

Rule<Map<String, Object>> rule = StructRule.<String, Object>builder()
    .field("nested", nestedRule)
    .toRule();

ctx.validateTyped(data, rule);
```

When using `ValidationContext` with `detailedErrors(true)`, error messages include the field name:

```
Field 'username': Value is too short
Missing field: email
Unexpected field: hackAttempt
```

## Nested Structs

You can nest StructRules for complex schemas:

```java
Rule<Map<String, Object>> addressRule = StructRule.<String, Object>builder()
    .field("street", stringNotBlank)
    .field("city", stringNotBlank)
    .field("zip", v -> v instanceof String s && s.matches("\\d{5}")
        ? ValidationResult.valid()
        : ValidationResult.invalid("invalid zip"))
    .toRule();

@SuppressWarnings("unchecked")
Rule<Object> addressAsObject = (Rule<Object>) (Rule<?>) addressRule;

Rule<Map<String, Object>> personRule = StructRule.<String, Object>builder()
    .field("name", stringNotBlank)
    .field("address", addressAsObject)
    .toRule();
```

## Example: API Request Validation

```java
@SuppressWarnings("unchecked")
Rule<Object> nonBlankString = (Rule<Object>) (Rule<?>) StringRules.notBlank();

Rule<Object> positiveInt = v -> v instanceof Integer i && i > 0
    ? ValidationResult.valid()
    : ValidationResult.invalid("must be positive integer");

Rule<Object> validEmail = v -> v instanceof String s 
    && s.contains("@") && s.length() <= 254
    ? ValidationResult.valid()
    : ValidationResult.invalid("invalid email");

Rule<Map<String, Object>> createUserRequest = StructRule.<String, Object>builder()
    .field("email", validEmail)
    .field("password", v -> v instanceof String s && s.length() >= 8
        ? ValidationResult.valid()
        : ValidationResult.invalid("password too short"))
    .optionalField("displayName", nonBlankString)
    .optionalField("age", positiveInt)
    .strict()  // reject unknown fields
    .toRule();
```