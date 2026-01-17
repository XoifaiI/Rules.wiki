# CollectionRules

Validation rules for `Collection` and `Map` types. These work with `List`, `Set`, `Queue`, and any other `Collection` implementation.

## Collection Size

```java
// Not empty
Rule<Collection<String>> rule = CollectionRules.notEmpty();

// Exact size
Rule<Collection<String>> rule = CollectionRules.size(5);

// Size range
Rule<Collection<String>> rule = CollectionRules.sizeBetween(1, 100);

// Min/max
Rule<Collection<String>> rule = CollectionRules.minSize(1);
Rule<Collection<String>> rule = CollectionRules.maxSize(1000);
```

## Element Validation

Apply a rule to elements in the collection:

```java
Rule<String> notBlank = StringRules.notBlank();

// All elements must pass
Rule<Collection<String>> rule = CollectionRules.allMatch(notBlank);

// At least one element must pass
Rule<Collection<String>> rule = CollectionRules.anyMatch(notBlank);

// No element should pass
Rule<Collection<String>> rule = CollectionRules.noneMatch(notBlank);
```

These integrate with `ValidationState` so they respect depth limits, collection size limits, cycle detection, and timeouts.

## Contains

```java
Rule<Collection<String>> rule = CollectionRules.contains("admin");
```

This uses the collection's `contains()` method which relies on `equals()`.

## Map Rules

Maps have their own set of rules:

```java
// Not empty
Rule<Map<String, Integer>> rule = CollectionRules.mapNotEmpty();

// Exact size
Rule<Map<String, Integer>> rule = CollectionRules.mapSize(3);

// Required key
Rule<Map<String, Integer>> rule = CollectionRules.containsKey("id");
```

## Validating Keys and Values

You can apply rules to all keys or all values in a map:

```java
// All keys must be non-blank strings
Rule<Map<String, Object>> rule = CollectionRules.allKeys(StringRules.notBlank());

// All values must be positive numbers
Rule<Map<String, Integer>> rule = CollectionRules.allValues(NumberRules.positive());
```

Combine them to validate both:

```java
Rule<Map<String, Integer>> rule = CollectionRules.allKeys(StringRules.notBlank())
    .and(CollectionRules.allValues(NumberRules.nonNegative()));
```

## Working with Specific Collection Types

The rules use `Collection<T>` which means they work with any collection type:

```java
Rule<Collection<String>> rule = CollectionRules.notEmpty();

// Works with List
List<String> list = List.of("a", "b");
rule.validate(list);

// Works with Set
Set<String> set = Set.of("a", "b");
rule.validate(set);

// Works with Queue
Queue<String> queue = new LinkedList<>();
queue.add("a");
rule.validate(queue);
```

If you need a rule specifically typed for `List` or `Set`, you can use `compose`:

```java
Rule<Collection<String>> collectionRule = CollectionRules.notEmpty();
Rule<List<String>> listRule = collectionRule.compose(list -> list);
```

## Composition

Collection rules compose like any other rules:

```java
Rule<Collection<String>> tagsRule = CollectionRules.notEmpty()
    .and(CollectionRules.maxSize(10))
    .and(CollectionRules.allMatch(StringRules.notBlank()));

Rule<Map<String, Object>> configRule = CollectionRules.mapNotEmpty()
    .and(CollectionRules.containsKey("version"))
    .and(CollectionRules.allKeys(StringRules.matches("^[a-z_]+$")));
```

## Nested Collections

For nested collections you can combine rules:

```java
// List of lists where each inner list has at least one element
Rule<Collection<String>> innerRule = CollectionRules.notEmpty();
Rule<Collection<Collection<String>>> outerRule = CollectionRules.allMatch(innerRule);
```

When validating nested structures, use `ValidationContext` to control depth limits and prevent stack overflow from deeply nested or cyclic data:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(10)
    .maxCollectionSize(1000)
    .cycleDetection(true)
    .build();

ctx.validateTyped(nestedCollection, outerRule);
```