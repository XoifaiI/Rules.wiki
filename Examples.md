# Examples

Real world examples going from basic stuff to more complex scenarios. Each builds on concepts from earlier so read top to bottom if you're new.

## Simple Field Validation

Just checking individual values. The bread and butter.

```java
// String must exist and not be blank
Rule<String> username = StringRules.notBlank();
username.test("alice");  // true
username.test("");       // false
username.test("   ");    // false

// Number in range
Rule<Number> percentage = NumberRules.between(0, 100);
percentage.test(50);   // true
percentage.test(101);  // false

// Positive integer
Rule<Number> count = CompositeRules.all(
    NumberRules.integer(),
    NumberRules.positive()
);
count.test(5);    // true
count.test(-1);   // false
count.test(3.5);  // false
```

## Combining Rules

Chain rules together with and/or. These short circuit so they stop as soon as they know the answer.

```java
// Password: 8+ chars, has a number, has uppercase
Rule<String> hasNumber = StringRules.matches("[0-9]");
Rule<String> hasUpper = StringRules.matches("[A-Z]");
Rule<String> longEnough = StringRules.minLength(8);

Rule<String> password = longEnough
    .and(hasNumber)
    .and(hasUpper);

password.test("secret");      // false (too short, no number, no upper)
password.test("Secret123");   // true

// Accept either email or phone format
Rule<String> email = StringRules.matches("^[^@]+@[^@]+\\.[^@]+$");
Rule<String> phone = StringRules.matches("^\\+?[0-9]{10,15}$");

Rule<String> contact = email.or(phone);
contact.test("alice@example.com");  // true
contact.test("+1234567890");        // true
contact.test("not valid");          // false
```

## Working with Results

Sometimes you need more than just true/false.

```java
Rule<String> rule = StringRules.lengthBetween(3, 20);

ValidationResult result = rule.validate("ab");

if (result.isInvalid()) {
    String reason = result.messageOrDefault("unknown error");
    System.out.println("Failed: " + reason);
}

// Or throw if you prefer exceptions
rule.validate("ab").throwIfInvalid();  // throws ValidationException

// Or use the enforce shorthand
rule.enforce("ab");  // same thing, throws ValidationException
```

## Optional Fields

When null is acceptable but non-null values must pass validation:

```java
Rule<String> notBlank = StringRules.notBlank();
Rule<String> optionalName = ObjectRules.optional(notBlank);

optionalName.test(null);     // true (null is ok)
optionalName.test("alice");  // true
optionalName.test("");       // false (present but blank)
```

## Validating Collections

Apply rules to collection contents:

```java
Rule<String> validTag = CompositeRules.all(
    StringRules.notBlank(),
    StringRules.maxLength(50)
);

// Every tag must be valid
Rule<Collection<String>> tags = CollectionRules.allMatch(validTag);
tags.test(List.of("java", "validation"));  // true
tags.test(List.of("java", ""));            // false

// At least one admin in the list
Rule<String> isAdmin = v -> v != null && v.startsWith("admin_")
    ? ValidationResult.valid()
    : ValidationResult.invalid("not admin");

Rule<Collection<String>> hasAdmin = CollectionRules.anyMatch(isAdmin);
hasAdmin.test(List.of("user_1", "admin_bob", "user_2"));  // true
hasAdmin.test(List.of("user_1", "user_2"));               // false

// No blocked words
Rule<String> isBlocked = StringRules.matches("(?i)(spam|banned)");
Rule<Collection<String>> noBlocked = CollectionRules.noneMatch(isBlocked);
noBlocked.test(List.of("hello", "world"));  // true
noBlocked.test(List.of("hello", "SPAM"));   // false
```

## Validating Arrays

Similar to collections but with array specific stuff:

```java
// Byte array for a hash (exactly 32 bytes for SHA-256)
Rule<byte[]> sha256 = ArrayRules.bytesLength(32);

// Int array with bounds
Rule<int[]> scores = CompositeRules.all(
    ArrayRules.intsNotEmpty(),
    ArrayRules.intsMaxLength(100),
    ArrayRules.intsInRange(0, 100)
);

int[] valid = {85, 92, 78};
int[] tooHigh = {85, 150, 78};

scores.test(valid);    // true
scores.test(tooHigh);  // false (150 > 100)
```

## Secure Comparisons

For tokens, hashes, API keys where timing attacks matter:

```java
byte[] storedHash = computeHash(storedPassword);
Rule<byte[]> matchesHash = ArrayRules.secureEquals(storedHash);

byte[] inputHash = computeHash(inputPassword);
if (matchesHash.test(inputHash)) {
    // password correct
}

// For string tokens
String expectedToken = "secret-api-key-12345";
Rule<String> validToken = ObjectRules.secureEquals(expectedToken);
```

These run in constant time so an attacker can't figure out how many bytes matched based on how long it took.

## Struct Validation

Validate map structures like JSON objects:

```java
@SuppressWarnings("unchecked")
Rule<Object> nonBlank = (Rule<Object>) (Rule<?>) StringRules.notBlank();

Rule<Object> positiveInt = v -> v instanceof Integer i && i > 0
    ? ValidationResult.valid()
    : ValidationResult.invalid("must be positive integer");

Rule<Map<String, Object>> userRule = StructRule.<String, Object>builder()
    .field("username", nonBlank)
    .field("age", positiveInt)
    .optionalField("nickname", nonBlank)
    .toRule();

Map<String, Object> valid = Map.of("username", "alice", "age", 25);
Map<String, Object> withNick = Map.of("username", "bob", "age", 30, "nickname", "bobby");
Map<String, Object> badAge = Map.of("username", "charlie", "age", -5);

userRule.test(valid);     // true
userRule.test(withNick);  // true
userRule.test(badAge);    // false
```

## Strict Structs

Reject unknown fields:

```java
Rule<Map<String, Object>> strictUser = StructRule.<String, Object>builder()
    .field("username", nonBlank)
    .field("email", nonBlank)
    .strict()
    .toRule();

Map<String, Object> clean = Map.of("username", "alice", "email", "alice@example.com");
Map<String, Object> extra = Map.of("username", "alice", "email", "alice@example.com", "hackAttempt", "data");

strictUser.test(clean);  // true
strictUser.test(extra);  // false (unknown field "hackAttempt")
```

## Nested Structs

Structs inside structs:

```java
Rule<Map<String, Object>> addressRule = StructRule.<String, Object>builder()
    .field("street", nonBlank)
    .field("city", nonBlank)
    .field("zip", v -> v instanceof String s && s.matches("\\d{5}")
        ? ValidationResult.valid()
        : ValidationResult.invalid("invalid zip"))
    .toRule();

@SuppressWarnings("unchecked")
Rule<Object> addressAsObject = (Rule<Object>) (Rule<?>) addressRule;

Rule<Map<String, Object>> personRule = StructRule.<String, Object>builder()
    .field("name", nonBlank)
    .field("address", addressAsObject)
    .toRule();

Map<String, Object> address = Map.of("street", "123 Main", "city", "Boston", "zip", "02101");
Map<String, Object> person = Map.of("name", "Alice", "address", address);

personRule.test(person);  // true
```

## Conditional Validation

Different rules based on other fields:

```java
Rule<Map<String, Object>> accountRule = StructRule.<String, Object>builder()
    .field("type", v -> v instanceof String s && (s.equals("personal") || s.equals("business"))
        ? ValidationResult.valid()
        : ValidationResult.invalid("type must be personal or business"))
    .field("name", nonBlank)
    .toRule();

// Then layer on conditional checks
Rule<Map<String, Object>> businessMustHaveTaxId = CompositeRules.when(
    // condition: type is business
    m -> "business".equals(m.get("type"))
        ? ValidationResult.valid()
        : ValidationResult.invalid("not business"),
    // then: must have taxId
    m -> m.containsKey("taxId") && m.get("taxId") instanceof String s && !s.isBlank()
        ? ValidationResult.valid()
        : ValidationResult.invalid("business accounts need taxId")
);

Rule<Map<String, Object>> fullAccountRule = accountRule.and(businessMustHaveTaxId);

Map<String, Object> personal = Map.of("type", "personal", "name", "Alice");
Map<String, Object> businessOk = Map.of("type", "business", "name", "Acme Inc", "taxId", "12-3456789");
Map<String, Object> businessBad = Map.of("type", "business", "name", "Acme Inc");

fullAccountRule.test(personal);     // true (personal doesn't need taxId)
fullAccountRule.test(businessOk);   // true
fullAccountRule.test(businessBad);  // false (business needs taxId)
```

## Using ValidationContext

For nested data you want limits on depth, size, and cycles:

```java
ValidationContext ctx = ValidationContext.builder()
    .maxDepth(10)
    .maxCollectionSize(1000)
    .cycleDetection(true)
    .timeout(Duration.ofSeconds(5))
    .build();

Rule<Map<String, Object>> rule = buildComplexRule();

ValidationResult result = ctx.validateTyped(untrustedData, rule);

if (result.isSystemError()) {
    // hit a limit (too deep, too big, cycle, timeout)
    log.warn("Validation couldn't complete: " + result.message());
} else if (result.isInvalid()) {
    // normal validation failure
    log.info("Invalid data: " + result.message());
} else {
    // good to go
    process(untrustedData);
}
```

## Detailed Errors for Development

Turn on detailed errors to see exactly what failed:

```java
ValidationContext devCtx = ValidationContext.builder()
    .detailedErrors(true)
    .build();

Map<String, Object> badData = Map.of("username", "", "age", "not a number");
ValidationResult result = devCtx.validateTyped(badData, userRule);

// result.message() might be "Field 'username': Value is blank"
// instead of just "Field validation failed"
```

Keep detailed errors off in production so you don't leak internal structure to attackers.

## Input Transformation with compose

When your rule expects one type but you have another:

```java
// Rule that validates strings
Rule<String> notBlank = StringRules.notBlank();

// Transform to work on User objects
Rule<User> userNameValid = notBlank.compose(User::getName);

User alice = new User("alice");
User empty = new User("");

userNameValid.test(alice);  // true
userNameValid.test(empty);  // false
```

## Negating Rules

When you want the opposite:

```java
Rule<String> containsBadWord = StringRules.matches("(?i)(spam|scam|hack)");
Rule<String> noBadWords = containsBadWord.negate("contains prohibited content");

noBadWords.test("hello world");  // true
noBadWords.test("free spam");    // false
```

## Allowlist with oneOf

Only accept specific values:

```java
Rule<String> validStatus = ObjectRules.oneOf("pending", "approved", "rejected");

validStatus.test("approved");  // true
validStatus.test("deleted");   // false

// Works with enums too
enum Color { RED, GREEN, BLUE }
Rule<Color> primaryColor = ObjectRules.validEnum(Color.class);
```

## Full API Request Example

Putting it all together for a REST endpoint:

```java
public class CreateOrderRequest {
    
    private static final ValidationContext ctx = ValidationContext.builder()
        .maxDepth(5)
        .maxCollectionSize(100)
        .timeout(Duration.ofMillis(100))
        .build();
    
    @SuppressWarnings("unchecked")
    private static final Rule<Object> nonBlank = 
        (Rule<Object>) (Rule<?>) StringRules.notBlank();
    
    private static final Rule<Object> positiveNumber = v -> 
        v instanceof Number n && n.doubleValue() > 0
            ? ValidationResult.valid()
            : ValidationResult.invalid("must be positive");
    
    private static final Rule<Object> validQuantity = v ->
        v instanceof Integer i && i >= 1 && i <= 1000
            ? ValidationResult.valid()
            : ValidationResult.invalid("quantity must be 1-1000");
    
    private static final Rule<Map<String, Object>> lineItemRule = 
        StructRule.<String, Object>builder()
            .field("productId", nonBlank)
            .field("quantity", validQuantity)
            .field("price", positiveNumber)
            .strict()
            .toRule();
    
    @SuppressWarnings("unchecked")
    private static final Rule<Object> lineItemAsObject = 
        (Rule<Object>) (Rule<?>) lineItemRule;
    
    @SuppressWarnings("unchecked")
    private static final Rule<Object> lineItemsRule = v -> {
        if (!(v instanceof List)) {
            return ValidationResult.invalid("items must be a list");
        }
        List<Object> items = (List<Object>) v;
        if (items.isEmpty()) {
            return ValidationResult.invalid("at least one item required");
        }
        for (int i = 0; i < items.size(); i++) {
            Object item = items.get(i);
            if (!(item instanceof Map)) {
                return ValidationResult.invalid("item " + i + " is not an object");
            }
            @SuppressWarnings("unchecked")
            Map<String, Object> itemMap = (Map<String, Object>) item;
            ValidationResult result = lineItemRule.validate(itemMap);
            if (result.isInvalid()) {
                return result;
            }
        }
        return ValidationResult.valid();
    };
    
    private static final Rule<Map<String, Object>> orderRule = 
        StructRule.<String, Object>builder()
            .field("customerId", nonBlank)
            .field("items", lineItemsRule)
            .optionalField("notes", nonBlank)
            .strict()
            .toRule();
    
    public static ValidationResult validate(Map<String, Object> request) {
        return ctx.validateTyped(request, orderRule);
    }
}

// Usage
Map<String, Object> item1 = Map.of("productId", "SKU-123", "quantity", 2, "price", 29.99);
Map<String, Object> item2 = Map.of("productId", "SKU-456", "quantity", 1, "price", 49.99);
Map<String, Object> order = Map.of(
    "customerId", "CUST-789",
    "items", List.of(item1, item2),
    "notes", "Gift wrap please"
);

ValidationResult result = CreateOrderRequest.validate(order);
if (result.isValid()) {
    // process order
}
```

## Background Job with Fail Safe

For async processing where you want to log errors but not crash:

```java
ValidationContext backgroundCtx = ValidationContext.builder()
    .timeout(Duration.ofMinutes(5))
    .failSafe(true)
    .detailedErrors(true)
    .build();

public void processJob(Map<String, Object> jobData) {
    ValidationResult result = backgroundCtx.validateTyped(jobData, jobRule);
    
    if (result.isValid()) {
        executeJob(jobData);
        return;
    }
    
    // Log what went wrong
    String msg = result.messageOrDefault("unknown error");
    
    if (result.isSystemError()) {
        log.error("Job validation hit system limit: " + msg);
        metrics.increment("job.validation.system_error");
    } else if (msg.equals("Validation unavailable")) {
        log.error("Job validation failed catastrophically");
        metrics.increment("job.validation.unavailable");
    } else {
        log.warn("Job data invalid: " + msg);
        metrics.increment("job.validation.invalid");
    }
    
    moveToDeadLetter(jobData);
}
```

## Custom Rule from Scratch

When built in rules don't cut it:

```java
// Simple lambda style
Rule<String> noWhitespace = v -> {
    if (v == null) {
        return ValidationResult.invalid("value is null");
    }
    if (v.chars().anyMatch(Character::isWhitespace)) {
        return ValidationResult.invalid("contains whitespace");
    }
    return ValidationResult.valid();
};

// Full implementation with state support
Rule<List<Order>> ordersRule = new Rule<List<Order>>() {
    @Override
    public ValidationResult validate(List<Order> orders) {
        if (orders == null) {
            return ValidationResult.invalid("orders is null");
        }
        double total = 0;
        for (Order order : orders) {
            if (order.getAmount() <= 0) {
                return ValidationResult.invalid("order has non-positive amount");
            }
            total += order.getAmount();
        }
        if (total > 10000) {
            return ValidationResult.invalid("total exceeds limit");
        }
        return ValidationResult.valid();
    }
    
    @Override
    public ValidationResult validateWithState(List<Order> orders, ValidationState state) {
        if (orders == null) {
            return ValidationResult.invalid("orders is null");
        }
        
        ValidationResult sizeCheck = state.checkCollectionSize(orders.size());
        if (sizeCheck.isInvalid()) {
            return sizeCheck;
        }
        
        double total = 0;
        for (Order order : orders) {
            state.checkTimeout();  // respect timeout between iterations
            
            if (order.getAmount() <= 0) {
                return ValidationResult.invalid(
                    state.context().errorMessage(
                        "Order " + order.getId() + " has non-positive amount",
                        "order has non-positive amount"));
            }
            total += order.getAmount();
        }
        
        if (total > 10000) {
            return ValidationResult.invalid("total exceeds limit");
        }
        return ValidationResult.valid();
    }
};
```