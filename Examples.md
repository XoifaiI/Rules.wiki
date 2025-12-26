# Examples

simple to complex.

---

## simple

### check not null

```java
Rule<Object> rule = Rules.notNull();
boolean ok = rule.test(value);
```

### check string not blank

```java
Rule<String> rule = Rules.notBlank();
ValidationResult r = rule.validate(name);
if (r.isInvalid()) {
    System.out.println(r.messageOrDefault("bad"));
}
```

### check positive number

```java
Rule<Number> rule = Rules.positive();
rule.enforce(amount);  // throws if invalid
```

---

## basic combinations

### string with length

```java
Rule<String> username = Rules.all(
    Rules.notBlank(),
    Rules.lengthBetween(3, 20)
);
```

### number in range

```java
Rule<Number> percentage = Rules.all(
    Rules.notNull(),
    Rules.between(0, 100)
);
```

### optional field

```java
Rule<String> nickname = Rules.optional(
    Rules.lengthBetween(1, 50)
);
// null passes, non-null checked
```

---

## string patterns

### email (basic)

```java
Rule<String> email = Rules.all(
    Rules.notBlank(),
    Rules.maxLength(254),
    Rules.matches("^[^@]+@[^@]+\\.[^@]+$")
);
```

### uuid

```java
Rule<String> id = Rules.uuidV4();
```

### password

```java
Rule<String> password = Rules.all(
    Rules.minLength(8),
    Rules.maxLength(128),
    Rules.matches("[A-Z]"),      // uppercase
    Rules.matches("[a-z]"),      // lowercase
    Rules.matches("[0-9]"),      // digit
    Rules.matches("[^a-zA-Z0-9]") // special
);
```

---

## collections

### non-empty list of strings

```java
Rule<Collection<String>> tags = Rules.all(
    Rules.collectionNotEmpty(),
    Rules.allMatch(Rules.notBlank())
);
```

### list with size limit

```java
Rule<Collection<String>> items = Rules.all(
    Rules.collectionSize(5),
    Rules.allMatch(Rules.maxLength(100))
);
```

### at least one match

```java
Rule<Collection<String>> emails = Rules.anyMatch(
    Rules.matches("@company\\.com$")
);
// at least one company email
```

---

## maps

### map with required keys

```java
Rule<Map<String, Object>> config = Rules.all(
    CollectionRules.containsKey("host"),
    CollectionRules.containsKey("port")
);
```

### all keys valid

```java
Rule<Map<String, Integer>> scores = Rules.all(
    Rules.mapNotEmpty(),
    Rules.allKeys(Rules.notBlank()),
    Rules.allValues(Rules.between(0, 100))
);
```

---

## struct validation

### user object

```java
Rule<Map<String, Object>> user = StructRule.<String, Object>builder()
    .field("id", v -> v instanceof String s && !s.isBlank()
        ? ValidationResult.valid()
        : ValidationResult.invalid("id required"))
    .field("email", v -> v instanceof String s && s.contains("@")
        ? ValidationResult.valid()
        : ValidationResult.invalid("email invalid"))
    .optionalField("age", v -> v instanceof Number n && n.intValue() >= 0
        ? ValidationResult.valid()
        : ValidationResult.invalid("age invalid"))
    .strict()
    .toRule();
```

### nested struct

```java
Rule<Map<String, Object>> address = StructRule.<String, Object>builder()
    .field("street", v -> v instanceof String ? ValidationResult.valid() 
        : ValidationResult.invalid("required"))
    .field("city", v -> v instanceof String ? ValidationResult.valid() 
        : ValidationResult.invalid("required"))
    .field("zip", v -> v instanceof String s && s.matches("\\d{5}")
        ? ValidationResult.valid()
        : ValidationResult.invalid("invalid zip"))
    .toRule();

Rule<Map<String, Object>> order = StructRule.<String, Object>builder()
    .field("orderId", v -> v instanceof String ? ValidationResult.valid() 
        : ValidationResult.invalid("required"))
    .field("shipping", v -> {
        if (!(v instanceof Map)) return ValidationResult.invalid("required");
        @SuppressWarnings("unchecked")
        Map<String, Object> m = (Map<String, Object>) v;
        return address.validate(m);
    })
    .toRule();
```

---

## conditional

### validate if present

```java
Rule<String> phone = CompositeRules.when(
    v -> ValidationResult.of(v != null && !v.isBlank(), ""),
    Rules.matches("^\\+?[0-9]{10,15}$")
);
// blank or null passes, non-blank must match
```

### different rules by type

```java
Rule<Object> flexible = CompositeRules.any(
    v -> v instanceof String s && !s.isBlank() 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("not string"),
    v -> v instanceof Number n && n.doubleValue() > 0 
        ? ValidationResult.valid() 
        : ValidationResult.invalid("not positive number")
);
// accepts non-blank string OR positive number
```

---

## secure comparison

### api token

```java
Rule<String> tokenCheck = ObjectRules.secureEquals(expectedToken);
// constant-time, no timing leak
```

### hmac signature

```java
byte[] expected = computeHmac(payload, secret);
Rule<byte[]> sigCheck = ObjectRules.secureEqualsBytes(expected);
```

---

## composition

### reusable rules

```java
class MyRules {
    static final Rule<String> USERNAME = Rules.all(
        Rules.notBlank(),
        Rules.lengthBetween(3, 20),
        Rules.matches("^[a-zA-Z][a-zA-Z0-9_]*$")
    );
    
    static final Rule<String> EMAIL = Rules.all(
        Rules.notBlank(),
        Rules.maxLength(254),
        Rules.matches("@")
    );
    
    static final Rule<Number> MONEY = Rules.all(
        Rules.notNull(),
        Rules.nonNegative(),
        NumberRules.finite()
    );
}
```

### transform then validate

```java
Rule<String> trimmedNotBlank = Rules.notBlank()
    .compose(String::trim);

// validates trimmed version
trimmedNotBlank.test("  hello  ");  // true
trimmedNotBlank.test("     ");      // false
```

---

## with context

### custom limits

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(10)
    .maxCollectionSize(100)
    .timeout(Duration.ofMillis(500))
    .build();

ValidationResult r = ctx.validateTyped(data, rule);
```

### fail-safe mode

```java
ValidationContext ctx = ValidationContext.builder()
    .failSafe(true)
    .failSafeReturnsValid(false)
    .build();

// never throws, returns invalid on error
ValidationResult r = ctx.validateTyped(data, rule);
if (r.isInvalid()) {
    // either validation failed or error occurred
}
```

---

## really complex

### api request validation

```java
public class RequestValidator {

    private static final Rule<String> AUTH_HEADER = Rules.all(
        Rules.notBlank(),
        Rules.startsWith("Bearer "),
        Rules.maxLength(2048)
    );

    private static final Rule<Map<String, Object>> PAGINATION = 
        StructRule.<String, Object>builder()
            .optionalField("page", v -> 
                v instanceof Number n && n.intValue() >= 1
                    ? ValidationResult.valid()
                    : ValidationResult.invalid("page must be >= 1"))
            .optionalField("limit", v -> 
                v instanceof Number n && n.intValue() >= 1 && n.intValue() <= 100
                    ? ValidationResult.valid()
                    : ValidationResult.invalid("limit must be 1-100"))
            .toRule();

    private static final Rule<Map<String, Object>> FILTER = 
        StructRule.<String, Object>builder()
            .optionalField("status", v -> 
                v instanceof String s && Set.of("active", "inactive", "pending").contains(s)
                    ? ValidationResult.valid()
                    : ValidationResult.invalid("invalid status"))
            .optionalField("createdAfter", v -> 
                v instanceof String s && s.matches("\\d{4}-\\d{2}-\\d{2}")
                    ? ValidationResult.valid()
                    : ValidationResult.invalid("invalid date format"))
            .toRule();

    private static final Rule<Map<String, Object>> LIST_REQUEST = 
        StructRule.<String, Object>builder()
            .field("auth", v -> 
                v instanceof String s ? AUTH_HEADER.validate(s) 
                    : ValidationResult.invalid("auth required"))
            .optionalField("pagination", v -> {
                if (v == null) return ValidationResult.valid();
                if (!(v instanceof Map)) return ValidationResult.invalid("invalid");
                @SuppressWarnings("unchecked")
                Map<String, Object> m = (Map<String, Object>) v;
                return PAGINATION.validate(m);
            })
            .optionalField("filter", v -> {
                if (v == null) return ValidationResult.valid();
                if (!(v instanceof Map)) return ValidationResult.invalid("invalid");
                @SuppressWarnings("unchecked")
                Map<String, Object> m = (Map<String, Object>) v;
                return FILTER.validate(m);
            })
            .strict()
            .toRule();

    private static final ValidationContext CTX = ValidationContext.builder()
        .maxDepth(8)
        .maxCollectionSize(100)
        .failSafe(true)
        .detailedErrors(false)
        .timeout(Duration.ofMillis(100))
        .build();

    public ValidationResult validate(Map<String, Object> request) {
        return CTX.validateTyped(request, LIST_REQUEST);
    }
}
```

### recursive tree validation

```java
public class TreeValidator {

    private final ValidationContext ctx;
    private final Rule<Map<String, Object>> nodeRule;

    public TreeValidator(int maxDepth, int maxChildren) {
        this.ctx = ValidationContext.builder()
            .maxDepth(maxDepth)
            .maxCollectionSize(maxChildren)
            .cycleDetection(true)
            .failSafe(true)
            .build();

        this.nodeRule = createNodeRule();
    }

    private Rule<Map<String, Object>> createNodeRule() {
        return new Rule<>() {
            @Override
            public ValidationResult validate(Map<String, Object> node) {
                return validateWithState(node, new ValidationState(ctx));
            }

            @Override
            public ValidationResult validateWithState(
                    Map<String, Object> node, ValidationState state) {
                
                if (node == null) {
                    return ValidationResult.invalid("node is null");
                }

                // check id
                Object id = node.get("id");
                if (!(id instanceof String s) || s.isBlank()) {
                    return ValidationResult.invalid("id required");
                }

                // check value
                Object value = node.get("value");
                if (value != null && !(value instanceof Number)) {
                    return ValidationResult.invalid("value must be number");
                }

                // check children recursively
                Object children = node.get("children");
                if (children == null) {
                    return ValidationResult.valid();
                }

                if (!(children instanceof Collection<?> c)) {
                    return ValidationResult.invalid("children must be list");
                }

                ValidationResult sizeCheck = state.checkCollectionSize(c.size());
                if (sizeCheck.isInvalid()) {
                    return sizeCheck;
                }

                ValidationResult scopeCheck = state.enterScope(node);
                if (scopeCheck.isInvalid()) {
                    return scopeCheck;
                }

                try {
                    for (Object child : c) {
                        state.checkTimeout();
                        
                        if (!(child instanceof Map<?, ?> m)) {
                            return ValidationResult.invalid("child must be object");
                        }
                        
                        @SuppressWarnings("unchecked")
                        Map<String, Object> childNode = (Map<String, Object>) m;
                        
                        ValidationResult r = validateWithState(childNode, state);
                        if (r.isInvalid()) {
                            return r;
                        }
                    }
                    return ValidationResult.valid();
                } finally {
                    state.exitScope(node);
                }
            }
        };
    }

    public ValidationResult validate(Map<String, Object> tree) {
        return ctx.validateTyped(tree, nodeRule);
    }
}
```

### batch validation with early exit

```java
public class BatchValidator<T> {

    private final Rule<T> rule;
    private final ValidationContext ctx;
    private final int maxErrors;

    public BatchValidator(Rule<T> rule, int maxErrors) {
        this.rule = rule;
        this.maxErrors = maxErrors;
        this.ctx = ValidationContext.builder()
            .failSafe(true)
            .timeout(Duration.ofSeconds(30))
            .build();
    }

    public record BatchResult<T>(
        List<T> valid,
        List<ErrorItem<T>> invalid,
        boolean complete
    ) {}

    public record ErrorItem<T>(T item, String message) {}

    public BatchResult<T> validate(Collection<T> items) {
        List<T> valid = new ArrayList<>();
        List<ErrorItem<T>> invalid = new ArrayList<>();

        for (T item : items) {
            ValidationResult r = ctx.validateTyped(item, rule);
            
            if (r.isValid()) {
                valid.add(item);
            } else {
                invalid.add(new ErrorItem<>(item, r.messageOrDefault("invalid")));
                
                if (invalid.size() >= maxErrors) {
                    return new BatchResult<>(valid, invalid, false);
                }
            }
        }

        return new BatchResult<>(valid, invalid, true);
    }
}

// usage
BatchValidator<String> validator = new BatchValidator<>(
    Rules.all(Rules.notBlank(), Rules.maxLength(100)),
    10  // stop after 10 errors
);

BatchResult<String> result = validator.validate(inputs);
if (!result.complete()) {
    // too many errors, stopped early
}
```

### dynamic rule builder

```java
public class DynamicRuleBuilder {

    public Rule<Map<String, Object>> fromSchema(Map<String, Object> schema) {
        StructRule.Builder<String, Object> builder = StructRule.builder();

        for (Map.Entry<String, Object> entry : schema.entrySet()) {
            String field = entry.getKey();
            @SuppressWarnings("unchecked")
            Map<String, Object> spec = (Map<String, Object>) entry.getValue();
            
            Rule<Object> fieldRule = buildFieldRule(spec);
            
            boolean required = Boolean.TRUE.equals(spec.get("required"));
            if (required) {
                builder.field(field, fieldRule);
            } else {
                builder.optionalField(field, fieldRule);
            }
        }

        if (Boolean.TRUE.equals(schema.get("$strict"))) {
            builder.strict();
        }

        return builder.toRule();
    }

    private Rule<Object> buildFieldRule(Map<String, Object> spec) {
        String type = (String) spec.get("type");
        
        return switch (type) {
            case "string" -> buildStringRule(spec);
            case "number" -> buildNumberRule(spec);
            case "boolean" -> v -> v instanceof Boolean 
                ? ValidationResult.valid() 
                : ValidationResult.invalid("must be boolean");
            case "array" -> buildArrayRule(spec);
            default -> v -> ValidationResult.invalid("unknown type");
        };
    }

    private Rule<Object> buildStringRule(Map<String, Object> spec) {
        List<Rule<Object>> rules = new ArrayList<>();
        
        rules.add(v -> v instanceof String 
            ? ValidationResult.valid() 
            : ValidationResult.invalid("must be string"));

        if (spec.containsKey("minLength")) {
            int min = ((Number) spec.get("minLength")).intValue();
            rules.add(v -> ((String) v).length() >= min 
                ? ValidationResult.valid() 
                : ValidationResult.invalid("too short"));
        }

        if (spec.containsKey("maxLength")) {
            int max = ((Number) spec.get("maxLength")).intValue();
            rules.add(v -> ((String) v).length() <= max 
                ? ValidationResult.valid() 
                : ValidationResult.invalid("too long"));
        }

        if (spec.containsKey("pattern")) {
            String pattern = (String) spec.get("pattern");
            Rule<String> regex = StringRules.matches(pattern);
            rules.add(v -> regex.validate((String) v));
        }

        @SuppressWarnings("unchecked")
        Rule<Object>[] arr = rules.toArray(new Rule[0]);
        return CompositeRules.all(arr);
    }

    private Rule<Object> buildNumberRule(Map<String, Object> spec) {
        List<Rule<Object>> rules = new ArrayList<>();
        
        rules.add(v -> v instanceof Number 
            ? ValidationResult.valid() 
            : ValidationResult.invalid("must be number"));

        if (spec.containsKey("min")) {
            double min = ((Number) spec.get("min")).doubleValue();
            rules.add(v -> ((Number) v).doubleValue() >= min 
                ? ValidationResult.valid() 
                : ValidationResult.invalid("below minimum"));
        }

        if (spec.containsKey("max")) {
            double max = ((Number) spec.get("max")).doubleValue();
            rules.add(v -> ((Number) v).doubleValue() <= max 
                ? ValidationResult.valid() 
                : ValidationResult.invalid("above maximum"));
        }

        @SuppressWarnings("unchecked")
        Rule<Object>[] arr = rules.toArray(new Rule[0]);
        return CompositeRules.all(arr);
    }

    private Rule<Object> buildArrayRule(Map<String, Object> spec) {
        return v -> {
            if (!(v instanceof Collection<?> c)) {
                return ValidationResult.invalid("must be array");
            }
            
            if (spec.containsKey("minItems")) {
                int min = ((Number) spec.get("minItems")).intValue();
                if (c.size() < min) {
                    return ValidationResult.invalid("too few items");
                }
            }
            
            if (spec.containsKey("maxItems")) {
                int max = ((Number) spec.get("maxItems")).intValue();
                if (c.size() > max) {
                    return ValidationResult.invalid("too many items");
                }
            }
            
            return ValidationResult.valid();
        };
    }
}

// usage
Map<String, Object> schema = Map.of(
    "name", Map.of("type", "string", "required", true, "minLength", 1),
    "age", Map.of("type", "number", "min", 0, "max", 150),
    "tags", Map.of("type", "array", "maxItems", 10)
);

Rule<Map<String, Object>> rule = new DynamicRuleBuilder().fromSchema(schema);
```