# StringRules

string validation. uses RE2j for regex (no ReDoS).

---

### null/empty

```java
StringRules.notNull()
StringRules.notEmpty()
StringRules.notBlank()
```

---

### length

```java
StringRules.length(10)           // exact
StringRules.lengthBetween(5, 20)
StringRules.minLength(5)
StringRules.maxLength(100)
```

---

### pattern

```java
StringRules.matches("regex")        // find
StringRules.matchesExactly("regex") // full match
StringRules.matchesPattern(pattern) // pre-compiled
```

regex input capped at 10,000 chars.  
pattern cache capped at 256 entries.

---

### content

```java
StringRules.startsWith("prefix")
StringRules.endsWith("suffix")
StringRules.contains("substring")
```

---

### format

```java
StringRules.uuidV4()  // with or without braces
```

---

### cache management

```java
StringRules.clearPatternCache()
StringRules.patternCacheSize()
```