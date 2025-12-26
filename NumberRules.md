# NumberRules

number validation. works with any Number subtype.

---

### type checks

```java
NumberRules.finite()      // not NaN, not infinite
NumberRules.integer()     // whole number
NumberRules.notNaN()
NumberRules.isNaN()
NumberRules.isInfinite()
```

---

### sign

```java
NumberRules.positive()     // > 0
NumberRules.negative()     // < 0
NumberRules.nonNegative()  // >= 0
NumberRules.nonPositive()  // <= 0
```

---

### range

```java
NumberRules.between(0, 100)           // inclusive
NumberRules.betweenExclusive(0, 100)  // exclusive
NumberRules.min(0)
NumberRules.max(100)
```

---

### proximity

```java
NumberRules.closeTo(target, epsilon)
```

---

### notes

- null returns invalid
- NaN handling is explicit
- bounds cannot be NaN