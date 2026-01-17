# StringRules

String validation rules with built in protection against ReDoS attacks. All regex matching uses a custom RE2J implementation which guarantees linear time matching.

## Basic Checks

### notNull

Rejects null values.

```java
Rule<String> rule = StringRules.notNull();

rule.test("hello");  // true
rule.test("");       // true (empty is not null)
rule.test(null);     // false
```

### notEmpty

Rejects null and empty strings.

```java
Rule<String> rule = StringRules.notEmpty();

rule.test("hello");  // true
rule.test("");       // false
rule.test(null);     // false
```

### notBlank

Rejects null, empty, and whitespace-only strings.

```java
Rule<String> rule = StringRules.notBlank();

rule.test("hello");  // true
rule.test("  x  ");  // true
rule.test("");       // false
rule.test("   ");    // false
rule.test("\t\n");   // false
rule.test(null);     // false
```

## Length Validation

### length

Requires an exact length.

```java
Rule<String> rule = StringRules.length(5);

rule.test("hello");  // true
rule.test("hi");     // false
rule.test("toolong"); // false
```

### lengthBetween

Requires length within an inclusive range.

```java
Rule<String> rule = StringRules.lengthBetween(3, 10);

rule.test("hey");        // true
rule.test("hello");      // true
rule.test("hi");         // false (too short)
rule.test("way too long"); // false
```

### minLength

Requires at least a minimum length.

```java
Rule<String> rule = StringRules.minLength(3);

rule.test("hello");  // true
rule.test("hey");    // true
rule.test("hi");     // false
```

### maxLength

Requires at most a maximum length.

```java
Rule<String> rule = StringRules.maxLength(10);

rule.test("hello");      // true
rule.test("short");      // true
rule.test("this is way too long"); // false
```

## Pattern Matching

All pattern matching uses RE2J which is immune to ReDoS. Input is also capped at 10,000 characters to prevent resource exhaustion.

### matches

Checks if the pattern appears anywhere in the string (like `find()`).

```java
Rule<String> rule = StringRules.matches("[0-9]+");

rule.test("abc123def");  // true (contains digits)
rule.test("123");        // true
rule.test("abc");        // false
```

### matchesExactly

Requires the entire string to match the pattern (like `matches()`).

```java
Rule<String> rule = StringRules.matchesExactly("[0-9]+");

rule.test("123");        // true
rule.test("abc123def");  // false (has non digits)
rule.test("abc");        // false
```

### matchesPattern

Uses a precompiled `re2j.Pattern` for matching. Useful when you need pattern flags or want to compile once and reuse.

```java
Pattern pattern = Pattern.compile("[a-z]+", Pattern.CASE_INSENSITIVE);
Rule<String> rule = StringRules.matchesPattern(pattern);

rule.test("Hello");  // true
rule.test("WORLD");  // true
rule.test("123");    // false
```

## Content Checks

### startsWith

Checks for a prefix.

```java
Rule<String> rule = StringRules.startsWith("https://");

rule.test("https://example.com");  // true
rule.test("http://example.com");   // false
```

### endsWith

Checks for a suffix.

```java
Rule<String> rule = StringRules.endsWith(".json");

rule.test("config.json");  // true
rule.test("config.yaml");  // false
```

### contains

Checks if a substring is present.

```java
Rule<String> rule = StringRules.contains("@");

rule.test("user@example.com");  // true
rule.test("no at sign");        // false
```

## Format Validation

### uuidV4

Validates UUID version 4 format. Accepts both standard format and braces format.

```java
Rule<String> rule = StringRules.uuidV4();

rule.test("550e8400-e29b-41d4-a716-446655440000");    // true
rule.test("{550e8400-e29b-41d4-a716-446655440000}");  // true
rule.test("not-a-uuid");                              // false
rule.test("550e8400-e29b-11d4-a716-446655440000");    // false (v1, not v4)
```

The rule checks that the version nibble is `4` and the variant nibble is `8`, `9`, `a`, or `b`.

## Pattern Cache

StringRules caches compiled patterns in an LRU cache (max 256 entries) so repeated calls with the same regex don't recompile. You can manage the cache if needed:

```java
// Check cache size
int size = StringRules.patternCacheSize();

// Clear the cache (rarely needed)
StringRules.clearPatternCache();
```

## About RE2J

This library includes a custom fork of RE2J with security hardening. RE2J uses a finite automaton approach that guarantees O(n) matching time where n is the input length. This makes it immune to ReDoS attacks where crafted patterns like `(a+)+$` can cause exponential backtracking in traditional regex engines.

The custom RE2J in this library adds several safety limits:

- **Max nesting depth (1000)**: Prevents stack overflow from deeply nested groups like `(((((...)))))`
- **Max alternations (10,000)**: Limits patterns like `a|b|c|d|...` to prevent memory exhaustion  
- **Max capture name length (64)**: Prevents memory issues from extremely long named capture groups
- **Max compiled instructions (100,000)**: Caps the size of the compiled regex program
- **Max repeat count (1000)**: Limits quantifiers like `a{1,999999999}`

Combined with the 10,000 character input limit in StringRules, these protections make regex validation safe for untrusted input.

## Combining Rules

```java
Rule<String> username = StringRules.notBlank()
    .and(StringRules.lengthBetween(3, 20))
    .and(StringRules.matchesExactly("[a-zA-Z][a-zA-Z0-9_]*"));

Rule<String> email = StringRules.notBlank()
    .and(StringRules.maxLength(254))
    .and(StringRules.contains("@"))
    .and(StringRules.matches("^[^@]+@[^@]+\\.[^@]+$"));
```

## Null Handling

All StringRules reject null by default. Use `ObjectRules.optional()` to allow null:

```java
Rule<String> optionalName = ObjectRules.optional(
    StringRules.lengthBetween(1, 50)
);

optionalName.test(null);     // true
optionalName.test("Alice");  // true
optionalName.test("");       // false (empty fails lengthBetween)
```