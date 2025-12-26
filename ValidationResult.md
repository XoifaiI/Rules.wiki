# ValidationResult

immutable result of validation.

---

### creating

```java
ValidationResult.valid()
ValidationResult.invalid("message")
ValidationResult.systemError("message")
ValidationResult.unavailable()
ValidationResult.of(boolean, "message")
```

---

### checking

```java
result.isValid()
result.isInvalid()
result.isSystemError()
```

---

### message

```java
result.message()              // Optional<String>
result.messageOrDefault(msg)  // String
```

---

### actions

```java
result.throwIfInvalid()  // throws ValidationException
```

---

### combining

```java
result.and(other)  // short-circuits on invalid
result.or(other)   // short-circuits on valid
```

---

### system errors

cycle detection, depth limits, tracked object limits return system errors. these propagate without wrapping.

```java
if (result.isSystemError()) {
    // handle limit violation
}
```