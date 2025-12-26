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
ValidationResult result = rule.validate(name);

if (result.isInvalid()) {
    System.out.println(result.messageOrDefault("bad"));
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
    Rules.matches("[A-Z]"),       // uppercase
    Rules.matches("[a-z]"),       // lowercase
    Rules.matches("[0-9]"),       // digit
    Rules.matches("[^a-zA-Z0-9]") // special
);
```

---

## arrays

### basic array validation

```java
Rule<String[]> tags = Rules.all(
    ArrayRules.notEmpty(),
    ArrayRules.maxLength(100)
);
```

### element validation

```java
Rule<String[]> usernames = ArrayRules.allElements(
    Rules.all(
        Rules.notBlank(),
        Rules.lengthBetween(3, 20)
    )
);
```

### byte array with range

```java
Rule<byte[]> payload = Rules.all(
    ArrayRules.bytesNotEmpty(),
    ArrayRules.bytesLengthBetween(1, 1024),
    ArrayRules.isPrintableAscii()
);
```

### numeric array bounds

```java
Rule<int[]> scores = Rules.all(
    ArrayRules.intsNotNull(),
    ArrayRules.intsMaxLength(1000),
    ArrayRules.intsInRange(0, 100)
);

Rule<double[]> weights = Rules.all(
    ArrayRules.doublesNotNaN(),
    ArrayRules.doublesFinite(),
    ArrayRules.doublesInRange(0.0, 1.0)
);
```

### secure token comparison

```java
byte[] expectedToken = loadSecretToken();
Rule<byte[]> tokenCheck = ArrayRules.secureEquals(expectedToken);
// constant-time, no timing leak
```

### validate and copy (TOCTOU protection)

```java
var validator = ArrayRules.validateAndCopy(
    ArrayRules.allElements(Rules.notBlank()),
    1000
);

String[] safeCopy = validator.apply(untrustedInput);
// validated and copied atomically
```

### range validation (overflow protection)

```java
record BufferRequest(byte[] data, int offset, int length) {}

Rule<BufferRequest> bufferRule = ArrayRules.validDynamicRange(
    BufferRequest::data,
    BufferRequest::offset,
    BufferRequest::length
);
// rejects negative values and integer overflow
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
Rule<Map<String, Object>> userRule = StructRule.<String, Object>builder()
    .field("id", ObjectRulesExamples::validateId)
    .field("email", ObjectRulesExamples::validateEmail)
    .optionalField("age", ObjectRulesExamples::validateAge)
    .strict()
    .toRule();

// field validators as methods
static ValidationResult validateId(Object value) {
    if (value instanceof String s && !s.isBlank()) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("id required");
}

static ValidationResult validateEmail(Object value) {
    if (value instanceof String s && s.contains("@")) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("email invalid");
}

static ValidationResult validateAge(Object value) {
    if (value instanceof Number n && n.intValue() >= 0) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("age invalid");
}
```

### nested struct

```java
// address validator
Rule<Map<String, Object>> addressRule = StructRule.<String, Object>builder()
    .field("street", StructExamples::requireString)
    .field("city", StructExamples::requireString)
    .field("zip", StructExamples::validateZip)
    .toRule();

// order validator using address
Rule<Map<String, Object>> orderRule = StructRule.<String, Object>builder()
    .field("orderId", StructExamples::requireString)
    .field("shipping", value -> validateNested(value, addressRule))
    .toRule();

// helpers
static ValidationResult requireString(Object value) {
    return value instanceof String
        ? ValidationResult.valid()
        : ValidationResult.invalid("required");
}

static ValidationResult validateZip(Object value) {
    if (value instanceof String s && s.matches("\\d{5}")) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("invalid zip");
}

static ValidationResult validateNested(Object value, Rule<Map<String, Object>> rule) {
    if (!(value instanceof Map)) {
        return ValidationResult.invalid("required");
    }
    @SuppressWarnings("unchecked")
    Map<String, Object> map = (Map<String, Object>) value;
    return rule.validate(map);
}
```

---

## conditional

### validate if present

```java
Rule<String> phone = CompositeRules.when(
    value -> ValidationResult.of(value != null && !value.isBlank(), ""),
    Rules.matches("^\\+?[0-9]{10,15}$")
);
// blank or null passes, non-blank must match
```

### different rules by type

```java
Rule<Object> flexible = CompositeRules.any(
    FlexibleRules::validateAsString,
    FlexibleRules::validateAsNumber
);
// accepts non-blank string OR positive number

static ValidationResult validateAsString(Object value) {
    if (value instanceof String s && !s.isBlank()) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("not string");
}

static ValidationResult validateAsNumber(Object value) {
    if (value instanceof Number n && n.doubleValue() > 0) {
        return ValidationResult.valid();
    }
    return ValidationResult.invalid("not positive number");
}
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

### int array comparison

```java
int[] expectedHash = computeIntHash(data);
Rule<int[]> hashCheck = ArrayRules.secureEqualsInts(expectedHash);
// uses MessageDigest.isEqual internally
```

---

## composition

### reusable rules

```java
public final class MyRules {

    public static final Rule<String> USERNAME = Rules.all(
        Rules.notBlank(),
        Rules.lengthBetween(3, 20),
        Rules.matches("^[a-zA-Z][a-zA-Z0-9_]*$")
    );

    public static final Rule<String> EMAIL = Rules.all(
        Rules.notBlank(),
        Rules.maxLength(254),
        Rules.matches("@")
    );

    public static final Rule<Number> MONEY = Rules.all(
        Rules.notNull(),
        Rules.nonNegative(),
        NumberRules.finite()
    );

    private MyRules() {}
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

ValidationResult result = ctx.validateTyped(data, rule);
```

### fail-safe mode

```java
ValidationContext ctx = ValidationContext.builder()
    .failSafe(true)
    .failSafeReturnsValid(false)
    .build();

// never throws, returns invalid on error
ValidationResult result = ctx.validateTyped(data, rule);

if (result.isInvalid()) {
    // either validation failed or error occurred
}
```

---

## really complex

### api request validation

```java
public final class RequestValidator {

    private static final int MAX_AUTH_LENGTH = 2048;
    private static final int MAX_PAGE_LIMIT = 100;
    private static final Set<String> VALID_STATUSES = Set.of(
        "active", "inactive", "pending"
    );

    private static final Rule<String> AUTH_HEADER = Rules.all(
        Rules.notBlank(),
        Rules.startsWith("Bearer "),
        Rules.maxLength(MAX_AUTH_LENGTH)
    );

    private static final Rule<Map<String, Object>> PAGINATION =
        StructRule.<String, Object>builder()
            .optionalField("page", RequestValidator::validatePage)
            .optionalField("limit", RequestValidator::validateLimit)
            .toRule();

    private static final Rule<Map<String, Object>> FILTER =
        StructRule.<String, Object>builder()
            .optionalField("status", RequestValidator::validateStatus)
            .optionalField("createdAfter", RequestValidator::validateDate)
            .toRule();

    private static final Rule<Map<String, Object>> LIST_REQUEST =
        StructRule.<String, Object>builder()
            .field("auth", RequestValidator::validateAuth)
            .optionalField("pagination", RequestValidator::validatePagination)
            .optionalField("filter", RequestValidator::validateFilter)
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

    // --- field validators ---

    private static ValidationResult validatePage(Object value) {
        if (value instanceof Number n && n.intValue() >= 1) {
            return ValidationResult.valid();
        }
        return ValidationResult.invalid("page must be >= 1");
    }

    private static ValidationResult validateLimit(Object value) {
        if (value instanceof Number n) {
            int limit = n.intValue();
            if (limit >= 1 && limit <= MAX_PAGE_LIMIT) {
                return ValidationResult.valid();
            }
        }
        return ValidationResult.invalid("limit must be 1-" + MAX_PAGE_LIMIT);
    }

    private static ValidationResult validateStatus(Object value) {
        if (value instanceof String s && VALID_STATUSES.contains(s)) {
            return ValidationResult.valid();
        }
        return ValidationResult.invalid("invalid status");
    }

    private static ValidationResult validateDate(Object value) {
        if (value instanceof String s && s.matches("\\d{4}-\\d{2}-\\d{2}")) {
            return ValidationResult.valid();
        }
        return ValidationResult.invalid("invalid date format");
    }

    private static ValidationResult validateAuth(Object value) {
        if (value instanceof String s) {
            return AUTH_HEADER.validate(s);
        }
        return ValidationResult.invalid("auth required");
    }

    private static ValidationResult validatePagination(Object value) {
        return validateNestedMap(value, PAGINATION);
    }

    private static ValidationResult validateFilter(Object value) {
        return validateNestedMap(value, FILTER);
    }

    private static ValidationResult validateNestedMap(
            Object value,
            Rule<Map<String, Object>> rule) {
        if (value == null) {
            return ValidationResult.valid();
        }
        if (!(value instanceof Map)) {
            return ValidationResult.invalid("invalid");
        }
        @SuppressWarnings("unchecked")
        Map<String, Object> map = (Map<String, Object>) value;
        return rule.validate(map);
    }
}
```

### recursive tree validation

```java
public final class TreeValidator {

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

    public ValidationResult validate(Map<String, Object> tree) {
        return ctx.validateTyped(tree, nodeRule);
    }

    private Rule<Map<String, Object>> createNodeRule() {
        return new Rule<>() {
            @Override
            public ValidationResult validate(Map<String, Object> node) {
                return validateWithState(node, new ValidationState(ctx));
            }

            @Override
            public ValidationResult validateWithState(
                    Map<String, Object> node,
                    ValidationState state) {
                return TreeValidator.this.validateNode(node, state);
            }
        };
    }

    private ValidationResult validateNode(
            Map<String, Object> node,
            ValidationState state) {

        if (node == null) {
            return ValidationResult.invalid("node is null");
        }

        ValidationResult idResult = validateId(node.get("id"));
        if (idResult.isInvalid()) {
            return idResult;
        }

        ValidationResult valueResult = validateValue(node.get("value"));
        if (valueResult.isInvalid()) {
            return valueResult;
        }

        return validateChildren(node, state);
    }

    private ValidationResult validateId(Object id) {
        if (id instanceof String s && !s.isBlank()) {
            return ValidationResult.valid();
        }
        return ValidationResult.invalid("id required");
    }

    private ValidationResult validateValue(Object value) {
        if (value == null || value instanceof Number) {
            return ValidationResult.valid();
        }
        return ValidationResult.invalid("value must be number");
    }

    private ValidationResult validateChildren(
            Map<String, Object> node,
            ValidationState state) {

        Object children = node.get("children");
        if (children == null) {
            return ValidationResult.valid();
        }

        if (!(children instanceof Collection<?> childList)) {
            return ValidationResult.invalid("children must be list");
        }

        ValidationResult sizeCheck = state.checkCollectionSize(childList.size());
        if (sizeCheck.isInvalid()) {
            return sizeCheck;
        }

        ValidationResult scopeCheck = state.enterScope(node);
        if (scopeCheck.isInvalid()) {
            return scopeCheck;
        }

        try {
            return validateChildList(childList, state);
        } finally {
            state.exitScope(node);
        }
    }

    private ValidationResult validateChildList(
            Collection<?> children,
            ValidationState state) {

        for (Object child : children) {
            state.checkTimeout();

            ValidationResult result = validateChild(child, state);
            if (result.isInvalid()) {
                return result;
            }
        }
        return ValidationResult.valid();
    }

    private ValidationResult validateChild(Object child, ValidationState state) {
        if (!(child instanceof Map<?, ?> map)) {
            return ValidationResult.invalid("child must be object");
        }

        @SuppressWarnings("unchecked")
        Map<String, Object> childNode = (Map<String, Object>) map;
        return validateNode(childNode, state);
    }
}
```

### batch validation with early exit

```java
public final class BatchValidator<T> {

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

    public BatchResult<T> validate(Collection<T> items) {
        List<T> valid = new ArrayList<>();
        List<ErrorItem<T>> invalid = new ArrayList<>();

        for (T item : items) {
            ValidationResult result = ctx.validateTyped(item, rule);

            if (result.isValid()) {
                valid.add(item);
            } else {
                invalid.add(createErrorItem(item, result));

                if (invalid.size() >= maxErrors) {
                    return new BatchResult<>(valid, invalid, false);
                }
            }
        }

        return new BatchResult<>(valid, invalid, true);
    }

    private ErrorItem<T> createErrorItem(T item, ValidationResult result) {
        return new ErrorItem<>(item, result.messageOrDefault("invalid"));
    }

    public record BatchResult<T>(
        List<T> valid,
        List<ErrorItem<T>> invalid,
        boolean complete
    ) {}

    public record ErrorItem<T>(T item, String message) {}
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
public final class DynamicRuleBuilder {

    public Rule<Map<String, Object>> fromSchema(Map<String, Object> schema) {
        StructRule.Builder<String, Object> builder = StructRule.builder();

        for (Map.Entry<String, Object> entry : schema.entrySet()) {
            String field = entry.getKey();
            if (field.startsWith("$")) {
                continue; // skip meta fields
            }

            @SuppressWarnings("unchecked")
            Map<String, Object> spec = (Map<String, Object>) entry.getValue();
            addFieldToBuilder(builder, field, spec);
        }

        if (Boolean.TRUE.equals(schema.get("$strict"))) {
            builder.strict();
        }

        return builder.toRule();
    }

    private void addFieldToBuilder(
            StructRule.Builder<String, Object> builder,
            String field,
            Map<String, Object> spec) {

        Rule<Object> fieldRule = buildFieldRule(spec);
        boolean required = Boolean.TRUE.equals(spec.get("required"));

        if (required) {
            builder.field(field, fieldRule);
        } else {
            builder.optionalField(field, fieldRule);
        }
    }

    private Rule<Object> buildFieldRule(Map<String, Object> spec) {
        String type = (String) spec.get("type");

        return switch (type) {
            case "string" -> buildStringRule(spec);
            case "number" -> buildNumberRule(spec);
            case "boolean" -> this::validateBoolean;
            case "array" -> buildArrayRule(spec);
            default -> value -> ValidationResult.invalid("unknown type");
        };
    }

    // --- type validators ---

    private ValidationResult validateBoolean(Object value) {
        return value instanceof Boolean
            ? ValidationResult.valid()
            : ValidationResult.invalid("must be boolean");
    }

    private Rule<Object> buildStringRule(Map<String, Object> spec) {
        List<Rule<Object>> rules = new ArrayList<>();

        rules.add(this::validateString);
        addMinLengthRule(rules, spec);
        addMaxLengthRule(rules, spec);
        addPatternRule(rules, spec);

        return combineRules(rules);
    }

    private ValidationResult validateString(Object value) {
        return value instanceof String
            ? ValidationResult.valid()
            : ValidationResult.invalid("must be string");
    }

    private void addMinLengthRule(List<Rule<Object>> rules, Map<String, Object> spec) {
        if (!spec.containsKey("minLength")) {
            return;
        }
        int min = ((Number) spec.get("minLength")).intValue();
        rules.add(value -> {
            String s = (String) value;
            return s.length() >= min
                ? ValidationResult.valid()
                : ValidationResult.invalid("too short");
        });
    }

    private void addMaxLengthRule(List<Rule<Object>> rules, Map<String, Object> spec) {
        if (!spec.containsKey("maxLength")) {
            return;
        }
        int max = ((Number) spec.get("maxLength")).intValue();
        rules.add(value -> {
            String s = (String) value;
            return s.length() <= max
                ? ValidationResult.valid()
                : ValidationResult.invalid("too long");
        });
    }

    private void addPatternRule(List<Rule<Object>> rules, Map<String, Object> spec) {
        if (!spec.containsKey("pattern")) {
            return;
        }
        String pattern = (String) spec.get("pattern");
        Rule<String> regex = StringRules.matches(pattern);
        rules.add(value -> regex.validate((String) value));
    }

    private Rule<Object> buildNumberRule(Map<String, Object> spec) {
        List<Rule<Object>> rules = new ArrayList<>();

        rules.add(this::validateNumber);
        addMinRule(rules, spec);
        addMaxRule(rules, spec);

        return combineRules(rules);
    }

    private ValidationResult validateNumber(Object value) {
        return value instanceof Number
            ? ValidationResult.valid()
            : ValidationResult.invalid("must be number");
    }

    private void addMinRule(List<Rule<Object>> rules, Map<String, Object> spec) {
        if (!spec.containsKey("min")) {
            return;
        }
        double min = ((Number) spec.get("min")).doubleValue();
        rules.add(value -> {
            double v = ((Number) value).doubleValue();
            return v >= min
                ? ValidationResult.valid()
                : ValidationResult.invalid("below minimum");
        });
    }

    private void addMaxRule(List<Rule<Object>> rules, Map<String, Object> spec) {
        if (!spec.containsKey("max")) {
            return;
        }
        double max = ((Number) spec.get("max")).doubleValue();
        rules.add(value -> {
            double v = ((Number) value).doubleValue();
            return v <= max
                ? ValidationResult.valid()
                : ValidationResult.invalid("above maximum");
        });
    }

    private Rule<Object> buildArrayRule(Map<String, Object> spec) {
        return value -> validateArray(value, spec);
    }

    private ValidationResult validateArray(Object value, Map<String, Object> spec) {
        if (!(value instanceof Collection<?> collection)) {
            return ValidationResult.invalid("must be array");
        }

        ValidationResult minResult = checkMinItems(collection, spec);
        if (minResult.isInvalid()) {
            return minResult;
        }

        return checkMaxItems(collection, spec);
    }

    private ValidationResult checkMinItems(Collection<?> collection, Map<String, Object> spec) {
        if (!spec.containsKey("minItems")) {
            return ValidationResult.valid();
        }
        int min = ((Number) spec.get("minItems")).intValue();
        return collection.size() >= min
            ? ValidationResult.valid()
            : ValidationResult.invalid("too few items");
    }

    private ValidationResult checkMaxItems(Collection<?> collection, Map<String, Object> spec) {
        if (!spec.containsKey("maxItems")) {
            return ValidationResult.valid();
        }
        int max = ((Number) spec.get("maxItems")).intValue();
        return collection.size() <= max
            ? ValidationResult.valid()
            : ValidationResult.invalid("too many items");
    }

    @SuppressWarnings("unchecked")
    private Rule<Object> combineRules(List<Rule<Object>> rules) {
        return CompositeRules.all(rules.toArray(new Rule[0]));
    }
}

// usage
Map<String, Object> schema = Map.of(
    "name", Map.of(
        "type", "string",
        "required", true,
        "minLength", 1
    ),
    "age", Map.of(
        "type", "number",
        "min", 0,
        "max", 150
    ),
    "tags", Map.of(
        "type", "array",
        "maxItems", 10
    )
);

Rule<Map<String, Object>> rule = new DynamicRuleBuilder().fromSchema(schema);
```