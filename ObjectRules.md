# ObjectRules

general object validation.

---

### null

```java
ObjectRules.notNull()
ObjectRules.isNull()
```

---

### type

```java
ObjectRules.instanceOf(MyClass.class)
ObjectRules.validEnum(Status.class)
```

---

### optional

```java
ObjectRules.optional(rule)  // null passes, otherwise applies rule
```

---

### equality

```java
ObjectRules.equalTo(expected)
ObjectRules.notEqualTo(unexpected)
ObjectRules.oneOf("a", "b", "c")
```

---

### secure comparison

timing-attack resistant. uses MessageDigest.isEqual.

```java
ObjectRules.secureEquals("secret")
ObjectRules.secureEqualsBytes(byteArray)
```

max length: 1024.