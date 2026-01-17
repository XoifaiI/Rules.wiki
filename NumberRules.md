# NumberRules

Validation rules for numeric values. All rules work with any `Number` type (Integer, Long, Double, BigDecimal, etc.) by converting to `doubleValue()` internally.

## Sign Checks

```java
NumberRules.positive()      // > 0
NumberRules.negative()      // < 0
NumberRules.nonNegative()   // >= 0
NumberRules.nonPositive()   // <= 0
```

```java
Rule<Number> rule = NumberRules.positive();

rule.test(5);     // true
rule.test(0);     // false
rule.test(-3);    // false
```

## Special Values

### finite

Rejects NaN and infinity. Use this when you need a real, usable number.

```java
Rule<Number> rule = NumberRules.finite();

rule.test(42.0);                      // true
rule.test(Double.NaN);                // false
rule.test(Double.POSITIVE_INFINITY);  // false
rule.test(Double.NEGATIVE_INFINITY);  // false
```

### notNaN

Allows infinity but rejects NaN.

```java
Rule<Number> rule = NumberRules.notNaN();

rule.test(Double.POSITIVE_INFINITY);  // true
rule.test(Double.NaN);                // false
```

### isNaN and isInfinite

For when you specifically want to check for these values:

```java
NumberRules.isNaN().test(Double.NaN);                 // true
NumberRules.isInfinite().test(Double.POSITIVE_INFINITY);  // true
```

### integer

Checks if a number has no fractional part. The value must be finite.

```java
Rule<Number> rule = NumberRules.integer();

rule.test(5.0);    // true
rule.test(5);      // true
rule.test(5.5);    // false
rule.test(Double.POSITIVE_INFINITY);  // false
```

## Range Checks

### between

Inclusive range check. Rejects NaN.

```java
Rule<Number> rule = NumberRules.between(0, 100);

rule.test(0);     // true
rule.test(50);    // true
rule.test(100);   // true
rule.test(101);   // false
rule.test(-1);    // false
```

Bounds cannot be NaN but can be infinite:

```java
NumberRules.between(0, Double.POSITIVE_INFINITY)  // any non-negative
NumberRules.between(Double.NEGATIVE_INFINITY, 0)  // any non-positive
```

### betweenExclusive

Exclusive range check (does not include the bounds).

```java
Rule<Number> rule = NumberRules.betweenExclusive(0, 100);

rule.test(0);     // false
rule.test(1);     // true
rule.test(99);    // true
rule.test(100);   // false
```

### min and max

One sided bounds:

```java
NumberRules.min(0)    // >= 0
NumberRules.max(100)  // <= 100
```

These can be combined:

```java
Rule<Number> rule = NumberRules.min(0).and(NumberRules.max(100));
```

## closeTo

Checks if a value is within epsilon of a target. Useful for floating point comparisons where exact equality is problematic.

```java
Rule<Number> rule = NumberRules.closeTo(1.0, 0.001);

rule.test(1.0);      // true
rule.test(1.0005);   // true
rule.test(1.002);    // false
```

The target must be finite (not NaN, not infinite). Epsilon must be non-negative.

## Null Handling

All rules reject null:

```java
NumberRules.positive().test(null);  // false
NumberRules.finite().test(null);    // false
```

If you want to allow null, wrap with `ObjectRules.optional()`:

```java
Rule<Number> rule = ObjectRules.optional(NumberRules.positive());

rule.test(null);  // true
rule.test(5);     // true
rule.test(-1);    // false
```

## Working with Specific Types

These rules return `Rule<Number>` so they work with any numeric type. If you have a more specific type, you can use them directly:

```java
Rule<Number> rule = NumberRules.positive();

// Works with any Number
rule.test(5);           // Integer
rule.test(5L);          // Long
rule.test(5.0);         // Double
rule.test(new BigDecimal("5"));  // BigDecimal
```

To get a rule for a specific type, use `compose`:

```java
Rule<Integer> intRule = NumberRules.positive().compose(i -> i);
Rule<Double> doubleRule = NumberRules.between(0, 1).compose(d -> d);
```

## Combining Rules

```java
// Positive integer less than 1000
Rule<Number> rule = NumberRules.positive()
    .and(NumberRules.integer())
    .and(NumberRules.max(999));

// Percentage (0-100 inclusive)
Rule<Number> percentage = NumberRules.between(0, 100);

// Valid probability (0-1, must be finite)
Rule<Number> probability = NumberRules.finite()
    .and(NumberRules.between(0, 1));
```