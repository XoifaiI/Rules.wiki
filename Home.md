# Rules-Java

Composable validation for Java. Build rules, combine them, validate stuff.

---

## What It Does

You create `Rule<T>` objects, chain them together with `and`/`or`, and validate data. The library handles the boring security stuff in the background. It's ReDoS safe regex via a custom RE2 implementation, HashDoS protection via SipHash, and constant time comparisons for secrets.

```java
Rule<String> username = all(
    notBlank(),
    lengthBetween(3, 20),
    matches("^[a-zA-Z0-9_]+$")
);

ValidationResult result = username.validate("jack_dev");
if (result.isValid()) {
    // good to go
}
```

## The Basics

Rules are just functions that return valid or invalid. Compose them however you want:

```java
// both must pass
Rule<String> rule = notEmpty().and(maxLength(100));

// either can pass  
Rule<String> hexOrDigits = matches("^\\d+$").or(matches("^[a-f]+$"));

// flip it
Rule<String> notAdmin = equalTo("admin").negate("cannot be admin");
```

Validate and check the result, or just throw if invalid:

```java
ValidationResult result = rule.validate(input);
result.isValid();       // true/false
result.message();       // Optional<String> with error

rule.enforce(input);    // throws ValidationException if invalid
```

## What's Included

| Class | What it validates |
|-------|------------------|
| [StringRules](./StringRules) | length, regex, prefix/suffix, uuid |
| [NumberRules](./NumberRules) | ranges, positive/negative, finite, integers |
| [ObjectRules](./ObjectRules) | null checks, type checks, equality |
| [ArrayRules](./ArrayRules) | length, elements, bounds checking |
| [CollectionRules](./CollectionRules) | size, element matching, contains |
| [CompositeRules](./CompositeRules) | all/any/none, conditionals |
| [StructRule](./StructRule) | map fields with per-field rules |

There's also a `Rules` facade class that re exports the common stuff if you don't want to remember which class has what.

## Validating Maps/Structs

When you need to validate something shaped like an object:

```java
Rule<Map<String, Object>> user = StructRule.<String, Object>builder()
    .field("email", v -> StringRules.matches(".+@.+").validate((String) v))
    .field("age", v -> NumberRules.between(0, 150).validate((Number) v))
    .optionalField("bio", v -> StringRules.maxLength(500).validate((String) v))
    .strict()  // reject unknown fields
    .toRule();
```

## Validation Context

For validating deeply nested or user controlled data, use `ValidationContext` to set limits:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(16)
    .maxCollectionSize(1000)
    .timeout(Duration.ofMillis(100))
    .cycleDetection(true)
    .build();

ValidationResult result = ctx.validateTyped(sketchy, rule);
```

Stops runaway validation on malicious payloads, catches cycles in self referencing structures, times out if something takes too long.

## Security Bits

Few things happening under the hood:

* **Regex** runs through a custom RE2 implementation (in the `re2j` package), not `java.util.regex`, so it's linear time with no catastrophic backtracking
* **String map keys** get hashed with SipHash via `SecureHashMap` when doing struct validation which prevents hash collision attacks
* **Secret comparisons** like `secureEquals()` and `secureEqualsBytes()` use constant time comparison so no timing side channels

You don't have to think about this stuff, it just works.

## Pages

- [Rule](./Rule) - the core interface
- [StringRules](./StringRules)
- [NumberRules](./NumberRules)
- [ObjectRules](./ObjectRules)
- [ArrayRules](./ArrayRules)
- [CollectionRules](./CollectionRules)
- [CompositeRules](./CompositeRules)
- [EaseofUse](./Ease-Of-Use)
- [StructRule](./StructRule)
- [ValidationResult](./ValidationResult)
- [ValidationContext](./ValidationContext)
- [Examples](./Examples)
- [Security](./Security)