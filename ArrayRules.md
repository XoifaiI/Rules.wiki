# ArrayRules

Validation rules for arrays. This covers object arrays, primitive arrays, and multidimensional arrays.

Java generics don't play nicely with primitives so there are separate methods for `byte[]`, `int[]`, `long[]`, and `double[]` where it makes sense.

## Basic Checks

```java
// Object arrays
Rule<String[]> rule = ArrayRules.notNull();
Rule<String[]> rule = ArrayRules.notEmpty();

// Primitive arrays have their own methods
Rule<byte[]> rule = ArrayRules.bytesNotNull();
Rule<byte[]> rule = ArrayRules.bytesNotEmpty();
Rule<int[]> rule = ArrayRules.intsNotNull();
Rule<int[]> rule = ArrayRules.intsNotEmpty();
Rule<long[]> rule = ArrayRules.longsNotNull();
Rule<double[]> rule = ArrayRules.doublesNotNull();
```

## Length Validation

```java
// Exact length
Rule<String[]> rule = ArrayRules.length(5);
Rule<byte[]> rule = ArrayRules.bytesLength(32);  // e.g. SHA-256 hash

// Range
Rule<String[]> rule = ArrayRules.lengthBetween(1, 100);
Rule<byte[]> rule = ArrayRules.bytesLengthBetween(16, 64);

// Min/max
Rule<String[]> rule = ArrayRules.minLength(1);
Rule<String[]> rule = ArrayRules.maxLength(1000);
Rule<byte[]> rule = ArrayRules.bytesMinLength(1);
Rule<byte[]> rule = ArrayRules.bytesMaxLength(1024);
Rule<int[]> rule = ArrayRules.intsMaxLength(10000);
```

The maximum length you can specify is 100,000,000. This is a safety limit to prevent accidentally creating rules that would accept absurdly large arrays.

## Element Validation

You can apply a rule to every element, check if any element matches, or check that no elements match:

```java
Rule<String> notBlank = StringRules.notBlank();

// All elements must pass
Rule<String[]> rule = ArrayRules.allElements(notBlank);

// At least one element must pass
Rule<String[]> rule = ArrayRules.anyElement(notBlank);

// No element should pass (inverse of anyElement)
Rule<String[]> rule = ArrayRules.noElements(notBlank);

// No nulls allowed
Rule<String[]> rule = ArrayRules.noNullElements();
```

These methods integrate with `ValidationState` so they respect depth limits, cycle detection, and timeouts when you use `validateWithState`.

## Contains

```java
// Object arrays use equals()
Rule<String[]> rule = ArrayRules.contains("admin");

// Primitives
Rule<byte[]> rule = ArrayRules.bytesContains((byte) 0x00);
Rule<int[]> rule = ArrayRules.intsContains(42);
```

## Type Checking

When you have an `Object` and need to verify it's an array of a specific type:

```java
Rule<Object> rule = ArrayRules.isArrayOf(String.class);

// Works with inheritance
Rule<Object> rule = ArrayRules.isArrayOf(Number.class);  // accepts Integer[], Double[], etc.
```

## Secure Comparison

For security sensitive data like tokens, hashes, or keys you want constant time comparison to prevent timing attacks:

```java
byte[] expectedHash = ...;
Rule<byte[]> rule = ArrayRules.secureEquals(expectedHash);

int[] expectedCode = ...;
Rule<int[]> rule = ArrayRules.secureEqualsInts(expectedCode);

long[] expectedId = ...;
Rule<long[]> rule = ArrayRules.secureEqualsLongs(expectedId);
```

These use `MessageDigest.isEqual` internally which runs in constant time regardless of where the first difference occurs. The maximum length for secure comparison is 1024 elements.

## Range Validation

Check that an offset/length pair is valid for an array:

```java
// Static offset and length
Rule<byte[]> rule = ArrayRules.bytesValidRange(10, 20);  // offset=10, length=20

// Object arrays
Rule<String[]> rule = ArrayRules.validRange(0, 5);
```

For cases where the offset and length come from the same object as the array, use `validDynamicRange`:

```java
record Packet(byte[] data, int offset, int length) {}

Rule<Packet> rule = ArrayRules.validDynamicRange(
    Packet::data,
    Packet::offset,
    Packet::length
);
```

This checks that `offset + length` doesn't overflow and doesn't exceed the array bounds.

## Primitive Value Ranges

Check that all values in a primitive array fall within bounds:

```java
// Signed byte range
Rule<byte[]> rule = ArrayRules.bytesInRange((byte) 0, (byte) 127);

// Unsigned byte range (treats bytes as 0-255)
Rule<byte[]> rule = ArrayRules.bytesInUnsignedRange(0x20, 0x7E);

// Printable ASCII (shorthand for above)
Rule<byte[]> rule = ArrayRules.isPrintableAscii();

// Int range
Rule<int[]> rule = ArrayRules.intsInRange(0, 100);

// Non-negative ints
Rule<int[]> rule = ArrayRules.intsNonNegative();

// Double range
Rule<double[]> rule = ArrayRules.doublesInRange(0.0, 1.0);

// Finite doubles (no NaN or infinity)
Rule<double[]> rule = ArrayRules.doublesFinite();

// No NaN values
Rule<double[]> rule = ArrayRules.doublesNotNaN();
```

## Multidimensional Arrays

```java
// No null inner arrays
Rule<String[][]> rule = ArrayRules.noNullInnerArrays();

// All inner arrays same length (rectangular)
Rule<int[][]> rule = ArrayRules.isRectangular();
```

## Validate and Copy

When you want to validate an array and get a defensive copy in one step:

```java
Rule<String[]> rule = ArrayRules.notEmpty();
Function<String[], String[]> validateAndCopy = ArrayRules.validateAndCopy(rule, 1000);

String[] input = ...;
String[] safeCopy = validateAndCopy.apply(input);  // throws ValidationException if invalid
```

For byte arrays:

```java
Rule<byte[]> rule = ArrayRules.bytesLengthBetween(16, 64);
Function<byte[], byte[]> validateAndCopy = ArrayRules.validateAndCopyBytes(rule, 64);

byte[] input = ...;
byte[] safeCopy = validateAndCopy.apply(input);
```

## Deep Copy

For arrays of mutable objects where you need to copy each element:

```java
String[][] original = {{"a", "b"}, {"c", "d"}};

String[][] copy = ArrayRules.deepCopyOf(
    original,
    inner -> Arrays.copyOf(inner, inner.length),  // how to copy each element
    String[][]::new                                // array constructor
);
```

## Utility Methods

```java
// Safe length that works with any array type
int len = ArrayRules.safeLength(someArray);

// Check if something is an array
boolean isArr = ArrayRules.isArray(obj);
```

## Composition

Array rules compose like any other rules:

```java
Rule<byte[]> hashRule = ArrayRules.bytesNotNull()
    .and(ArrayRules.bytesLength(32))
    .and(ArrayRules.bytesNotEmpty());

Rule<String[]> tagsRule = ArrayRules.notNull()
    .and(ArrayRules.lengthBetween(1, 10))
    .and(ArrayRules.noNullElements())
    .and(ArrayRules.allElements(StringRules.notBlank()));
```