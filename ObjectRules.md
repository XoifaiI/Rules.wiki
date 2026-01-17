# ObjectRules

General purpose validation rules that work with any object type. These are your basic building blocks for null checks, type checks, equality, and making rules optional.

## Null Checks

```java
ObjectRules.notNull()  // value must not be null
ObjectRules.isNull()   // value must be null
```

```java
Rule<Object> rule = ObjectRules.notNull();

rule.test("hello");  // true
rule.test(null);     // false
```

## optional

Wraps any rule to allow null values. If the value is null, validation passes. If it's not null, the wrapped rule is applied.

```java
Rule<String> rule = ObjectRules.optional(StringRules.notBlank());

rule.test(null);      // true (null is allowed)
rule.test("hello");   // true (not blank)
rule.test("");        // false (blank)
rule.test("   ");     // false (blank)
```

This is how you make any rule nullable:

```java
Rule<Number> optionalPositive = ObjectRules.optional(NumberRules.positive());
Rule<String> optionalEmail = ObjectRules.optional(StringRules.matches(".*@.*"));
```

## Type Checks

### instanceOf

Checks if a value is an instance of a specific class.

```java
Rule<Object> rule = ObjectRules.instanceOf(String.class);

rule.test("hello");  // true
rule.test(123);      // false
rule.test(null);     // false
```

Works with interfaces and superclasses:

```java
ObjectRules.instanceOf(List.class).test(new ArrayList<>());  // true
ObjectRules.instanceOf(Number.class).test(42);               // true
ObjectRules.instanceOf(Number.class).test(3.14);             // true
```

### validEnum

Validates that an enum value belongs to the expected enum class.

```java
enum Status { ACTIVE, INACTIVE }
enum Priority { HIGH, LOW }

Rule<Status> rule = ObjectRules.validEnum(Status.class);

rule.test(Status.ACTIVE);  // true
rule.test(null);           // false
```

## Equality

### equalTo

Checks equality using `Objects.equals()`, so it handles null safely.

```java
Rule<String> rule = ObjectRules.equalTo("expected");

rule.test("expected");  // true
rule.test("other");     // false
rule.test(null);        // false
```

You can also check for equality to null:

```java
ObjectRules.equalTo(null).test(null);     // true
ObjectRules.equalTo(null).test("value");  // false
```

### notEqualTo

The opposite of equalTo:

```java
Rule<String> rule = ObjectRules.notEqualTo("forbidden");

rule.test("allowed");   // true
rule.test("forbidden"); // false
```

## oneOf

Checks if a value is one of a set of allowed values.

```java
Rule<String> rule = ObjectRules.oneOf("red", "green", "blue");

rule.test("red");     // true
rule.test("green");   // true
rule.test("yellow");  // false
rule.test(null);      // false
```

The allowed values cannot include null (throws IllegalArgumentException). If you need to allow null, wrap with optional:

```java
Rule<String> rule = ObjectRules.optional(ObjectRules.oneOf("a", "b", "c"));

rule.test(null);  // true
rule.test("a");   // true
rule.test("x");   // false
```

## Secure Comparison

For security sensitive comparisons like tokens, passwords, or API keys, use constant time comparison to prevent timing attacks.

### secureEquals (String)

```java
Rule<String> rule = ObjectRules.secureEquals("secret-token");

rule.test("secret-token");  // true
rule.test("wrong-token");   // false
```

### secureEqualsBytes (byte[])

```java
byte[] expected = "secret".getBytes(StandardCharsets.UTF_8);
Rule<byte[]> rule = ObjectRules.secureEqualsBytes(expected);
```

Both have a maximum length of 1024 characters/bytes to prevent abuse. The expected value is cloned internally so modifications to the original don't affect the rule.

## Combining with Other Rules

ObjectRules work with all the standard composition methods:

```java
// Not null and one of the allowed values
Rule<String> rule = ObjectRules.notNull()
    .and(ObjectRules.oneOf("a", "b", "c"));

// Optional string that if present must not be blank
Rule<String> rule = ObjectRules.optional(
    StringRules.notBlank().and(StringRules.maxLength(100))
);
```

## Using with Typed Rules

Since `notNull()` and `instanceOf()` return `Rule<Object>`, you may need to cast when combining with typed rules:

```java
// This works because of contravariance
Rule<String> rule = StringRules.notBlank();
ObjectRules.notNull().test("hello");  // works on any object

// For combining, use the typed rule first
Rule<String> combined = StringRules.notBlank()
    .and(StringRules.maxLength(100));
```

Or use the convenience methods in `Rules` which handle typing:

```java
Rule<String> rule = Rules.notEmpty();  // already typed as Rule<String>
```