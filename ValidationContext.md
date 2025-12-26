# ValidationContext

configuration for validation.

---

### defaults

```
maxDepth:          32
maxCollectionSize: 10,000
maxTrackedObjects: 1,000
cycleDetection:    true
detailedErrors:    false
failSafe:          false
failSafeReturnsValid: false
timeout:           none
```

---

### building

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(16)
    .maxCollectionSize(1000)
    .maxTrackedObjects(500)
    .cycleDetection(true)
    .detailedErrors(false)
    .failSafe(true)
    .failSafeReturnsValid(false)
    .timeout(Duration.ofSeconds(5))
    .build();
```

---

### using

```java
ValidationResult result = ctx.validateTyped(value, rule);
```

---

### options

**maxDepth**  
nested object/collection limit. prevents stack overflow.

**maxCollectionSize**  
per-collection element limit. prevents cpu exhaustion.

**maxTrackedObjects**  
cycle detection memory limit. prevents heap exhaustion.

**cycleDetection**  
detect and reject cyclic references.

**detailedErrors**  
include field names in error messages. off for production.

**failSafe**  
catch errors, return result instead of throwing.

**failSafeReturnsValid**  
on error: true = valid, false = unavailable.

**timeout**  
max validation duration. throws ValidationTimeoutException.