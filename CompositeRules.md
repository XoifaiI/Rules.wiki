# CompositeRules

Utilities for combining multiple rules together. While you can use `.and()` and `.or()` on individual rules, `CompositeRules` gives you more options for combining rules in bulk or with conditional logic.

## all

All rules must pass. Short circuits on the first failure.

```java
Rule<String> rule = CompositeRules.all(
    StringRules.notNull(),
    StringRules.notBlank(),
    StringRules.maxLength(100)
);
```

This is equivalent to chaining with `.and()`:

```java
Rule<String> rule = StringRules.notNull()
    .and(StringRules.notBlank())
    .and(StringRules.maxLength(100));
```

The difference is `all()` takes an array so you can build up rules dynamically:

```java
List<Rule<String>> rules = new ArrayList<>();
rules.add(StringRules.notNull());
if (strictMode) {
    rules.add(StringRules.notBlank());
}
rules.add(StringRules.maxLength(limit));

Rule<String> rule = CompositeRules.all(rules.toArray(new Rule[0]));
```

If you pass an empty array, `all()` returns a rule that always passes.

## any

At least one rule must pass. Short circuits on the first success.

```java
Rule<String> rule = CompositeRules.any(
    StringRules.matches("^[0-9]+$"),      // digits only
    StringRules.matches("^[a-zA-Z]+$")    // letters only
);
```

If all rules fail, `any()` returns the first failure message. If you pass an empty array, it returns a rule that always fails.

## none

All rules must fail. If any rule passes, validation fails.

```java
Rule<String> rule = CompositeRules.none(
    StringRules.contains("password"),
    StringRules.contains("secret"),
    StringRules.contains("key")
);
```

This is useful for blocklists. The above rule passes only if the string contains none of the forbidden words.

If you pass an empty array, `none()` returns a rule that always passes.

## when

Conditional validation. If the condition passes, apply the rule. If the condition fails, skip the rule and return valid.

```java
Rule<String> isEmail = StringRules.contains("@");
Rule<String> validEmail = StringRules.matches("^[^@]+@[^@]+\\.[^@]+$");

Rule<String> rule = CompositeRules.when(isEmail, validEmail);
```

This says: if it looks like an email (contains @), then validate it as an email. Otherwise let it pass.

Another example with numbers:

```java
Rule<Number> isPositive = NumberRules.positive();
Rule<Number> lessThan1000 = NumberRules.max(1000);

// Only check the max if the number is positive
Rule<Number> rule = CompositeRules.when(isPositive, lessThan1000);
```

## whenElse

Like `when` but with an else branch. If the condition passes, apply the first rule. If it fails, apply the second rule.

```java
Rule<String> isNumeric = StringRules.matches("^[0-9]+$");
Rule<String> numericRule = StringRules.maxLength(10);
Rule<String> textRule = StringRules.maxLength(100);

Rule<String> rule = CompositeRules.whenElse(isNumeric, numericRule, textRule);
```

This applies different length limits depending on whether the input is numeric.

## Combining with Rule Methods

These work alongside the methods on `Rule` itself:

```java
// Using CompositeRules
Rule<String> rule1 = CompositeRules.all(ruleA, ruleB, ruleC);

// Using Rule.and()
Rule<String> rule2 = ruleA.and(ruleB).and(ruleC);

// Mix them
Rule<String> rule3 = CompositeRules.any(ruleA, ruleB)
    .and(ruleC)
    .or(ruleD);
```

## ValidationState Support

All composite rules properly integrate with `ValidationState`. They check for timeouts between each rule evaluation:

```java
ValidationContext ctx = ValidationContext.builder()
    .timeout(Duration.ofMillis(100))
    .build();

Rule<String> rule = CompositeRules.all(rule1, rule2, rule3);
ctx.validateTyped(value, rule);  // Times out if rules take too long
```