# ArrayRules

array validation. hardened against memory and timing attacks.

---

### null checks

```java
ArrayRules.notNull()
ArrayRules.bytesNotNull()
ArrayRules.intsNotNull()
ArrayRules.longsNotNull()
ArrayRules.doublesNotNull()
```

---

### empty checks

```java
ArrayRules.notEmpty()
ArrayRules.bytesNotEmpty()
ArrayRules.intsNotEmpty()
```

---

### length

```java
ArrayRules.length(10)              // exact
ArrayRules.lengthBetween(5, 20)
ArrayRules.minLength(5)
ArrayRules.maxLength(100)

ArrayRules.bytesLength(32)
ArrayRules.bytesLengthBetween(1, 1024)
ArrayRules.bytesMinLength(1)
ArrayRules.bytesMaxLength(1024)

ArrayRules.intsMaxLength(10000)
```

absolute max: 100,000,000. prevents OOM.

---

### element validation

```java
ArrayRules.allElements(rule)   // every element
ArrayRules.anyElement(rule)    // at least one
ArrayRules.noElements(rule)    // no element matches
ArrayRules.noNullElements()
ArrayRules.contains(element)
```

empty array:
- allElements → valid (vacuous truth)
- anyElement → invalid (no match possible)
- noElements → valid (vacuous truth)

---

### contains

```java
ArrayRules.contains("target")
ArrayRules.bytesContains((byte) 0x42)
ArrayRules.intsContains(42)
```

---

### range validation

protects against integer overflow in offset+length.

```java
ArrayRules.validRange(offset, length)
ArrayRules.bytesValidRange(offset, length)
```

uses Math.addExact. detects overflow.

---

### dynamic range

for validating untrusted offset/length from requests.

```java
record Request(byte[] data, int offset, int length) {}

Rule<Request> rule = ArrayRules.validDynamicRange(
    Request::data, 
    Request::offset, 
    Request::length
);
```

rejects negative offset, negative length, overflow.

---

### secure comparison

timing-attack resistant. uses MessageDigest.isEqual.

```java
ArrayRules.secureEquals(expectedBytes)
ArrayRules.secureEqualsInts(expectedInts)
ArrayRules.secureEqualsLongs(expectedLongs)
```

max length: 1024.  
defensively copies expected array at construction.  
rejects oversized input.

---

### numeric ranges

```java
ArrayRules.bytesInRange((byte) -10, (byte) 10)     // signed
ArrayRules.bytesInUnsignedRange(0, 255)            // unsigned 0-255
ArrayRules.isPrintableAscii()                      // 0x20-0x7E

ArrayRules.intsInRange(-100, 100)
ArrayRules.intsNonNegative()

ArrayRules.doublesNotNaN()
ArrayRules.doublesFinite()
ArrayRules.doublesInRange(0.0, 1.0)
```

doublesInRange rejects NaN. bounds cannot be NaN or infinite.

---

### multidimensional

```java
ArrayRules.noNullInnerArrays()
ArrayRules.isRectangular()
```

---

### type checking

```java
ArrayRules.isArrayOf(String.class)
ArrayRules.isArray(value)
ArrayRules.safeLength(array)
```

isArrayOf validates component type at runtime.  
safeLength uses reflection, rejects non-arrays.

---

### defensive copy

validate then copy atomically. prevents TOCTOU.

```java
var validator = ArrayRules.validateAndCopy(rule, maxLength);
String[] safeCopy = validator.apply(untrustedArray);

var bytesValidator = ArrayRules.validateAndCopyBytes(rule, maxLength);
byte[] safeCopy = bytesValidator.apply(untrustedBytes);
```

throws ValidationException if invalid.

---

### deep copy

for mutable element types.

```java
StringBuilder[] deep = ArrayRules.deepCopyOf(
    original,
    sb -> new StringBuilder(sb.toString()),
    StringBuilder[]::new
);
```

handles null elements.

---

### stateful validation

element rules run with ValidationState.

```java
ValidationContext ctx = ValidationContext.builder()
    .maxCollectionSize(1000)
    .maxDepth(10)
    .cycleDetection(true)
    .timeout(Duration.ofSeconds(5))
    .build();

Rule<String[]> rule = ArrayRules.allElements(elementRule);
ValidationResult result = ctx.validateTyped(array, rule);
```

respects depth limits, collection size limits, timeouts.

---

### notes

- null array returns invalid (not exception)
- negative length arguments throw IllegalArgumentException
- uses Arrays.copyOf not clone() (avoids malicious clone override)
- element iteration uses index loop (no iterator allocation)
- all rules are immutable and thread-safe