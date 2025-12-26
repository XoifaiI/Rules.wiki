# Rule

core interface. functional, composable.

```java
@FunctionalInterface
public interface Rule<T> {
    ValidationResult validate(T value);
}
```

---

### methods

**validate(T value)**  
returns ValidationResult

**test(T value)**  
returns boolean, catches exceptions

**enforce(T value)**  
throws ValidationException if invalid

**safeValidate(T value)**  
never throws, returns invalid on error

---

### combining

```java
rule.and(other)   // both must pass
rule.or(other)    // either must pass
rule.negate(msg)  // inverts result
```

---

### transforming

```java
rule.compose(mapper)  // apply mapper first, then rule
```

---

### static helpers

```java
Rule.alwaysValid()
Rule.alwaysInvalid("message")
```

---

### example

```java
Rule<String> rule = Rules.notBlank()
    .and(Rules.maxLength(100));

if (rule.test(input)) {
    // valid
}
```