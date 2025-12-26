# CollectionRules

collection and map validation.

---

### collection size

```java
CollectionRules.notEmpty()
CollectionRules.size(5)
CollectionRules.sizeBetween(1, 10)
CollectionRules.minSize(1)
CollectionRules.maxSize(100)
```

---

### element validation

```java
CollectionRules.allMatch(rule)   // every element
CollectionRules.anyMatch(rule)   // at least one
CollectionRules.noneMatch(rule)  // no element
CollectionRules.contains(item)
```

---

### map size

```java
CollectionRules.mapNotEmpty()
CollectionRules.mapSize(5)
```

---

### map validation

```java
CollectionRules.allKeys(rule)
CollectionRules.allValues(rule)
CollectionRules.containsKey(key)
```

---

### notes

- null collection returns invalid
- element rules run with state (depth tracking, cycle detection)
- size checked against context limits before iteration