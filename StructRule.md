# StructRule

validates map structure. like a schema.

---

### building

```java
Rule<Map<String, Object>> schema = StructRule.<String, Object>builder()
    .field("name", v -> v != null 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("required"))
    .field("age", v -> v instanceof Number 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("must be number"))
    .optionalField("email", v -> v instanceof String 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("must be string"))
    .strict()  // reject unknown fields
    .toRule();
```

---

### methods

**field(key, rule)**  
required field. null fails.

**optionalField(key, rule)**  
field may be missing or null.

**strict()**  
reject keys not in schema.

**build()**  
returns StructRule

**toRule()**  
returns Rule<Map<K, V>>

---

### notes

- takes defensive snapshot of map
- uses LinkedHashMap for deterministic field order
- tracks depth and cycles