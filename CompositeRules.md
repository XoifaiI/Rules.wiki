# CompositeRules

combining multiple rules.

---

### all

all rules must pass. short-circuits on first failure.

```java
CompositeRules.all(rule1, rule2, rule3)
```

---

### any

at least one rule must pass. short-circuits on first success.

```java
CompositeRules.any(rule1, rule2, rule3)
```

---

### none

no rule must pass.

```java
CompositeRules.none(rule1, rule2, rule3)
```

---

### conditional

```java
CompositeRules.when(condition, thenRule)
CompositeRules.whenElse(condition, thenRule, elseRule)
```

if condition passes, applies thenRule.  
otherwise valid (or applies elseRule).

---

### example

```java
Rule<String> password = CompositeRules.all(
    StringRules.minLength(8),
    StringRules.maxLength(128),
    StringRules.matches("[A-Z]"),
    StringRules.matches("[0-9]")
);
```