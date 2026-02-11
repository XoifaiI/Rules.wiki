# Easy to Update, Easy to Extend

One of the most useful advantages of the Rules library is how trivially easy it is to modify your validation logic. Adding a new field, changing constraints, or building an entirely new struct validator is a one line change, not some surgical operation across multiple if/else chains.

## The Problem: Traditional Validation Is Fragile

Consider a typical API request validator written by hand:

```java
public List<String> validateRegistration(Map<String, Object> request) {
  List<String> errors = new ArrayList<>();

  String username = (String) request.get("username");
  if (username == null || username.isBlank()) {
    errors.add("username is required");
  } else if (username.length() < 3 || username.length() > 20) {
    errors.add("username must be 3-20 characters");
  }

  String email = (String) request.get("email");
  if (email == null || email.isBlank()) {
    errors.add("email is required");
  } else if (!email.matches("^[^@]+@[^@]+\\.[^@]+$")) {
    errors.add("email must be valid");
  }

  String password = (String) request.get("password");
  if (password == null) {
    errors.add("password is required");
  } else if (password.length() < 8) {
    errors.add("password must be at least 8 characters");
  }

  return errors;
}
```

Now suppose you need to **add a `phone` field**. You have to add another block of nullcheck and format check logic, make sure the new block doesn't accidentally shadow a variable, and hope the next developer puts it in the right place and follows the same pattern.

What about adding an **optional `nickname` field**? Now you also need to think about whether your null check should produce an error or silently pass. The conditional branching gets deeper. Every change is a chance to introduce a bug.

## The Rules Approach: Declare Once, Modify Freely

Here's the same registration validator with Rules:

```java
Rule<Map<String, Object>> registrationRule =
    StructRule.<String, Object>builder()
        .field("username", Rules.all(Rules.notNull(), Rules.lengthBetween(3, 20)))
        .field("email",    Rules.all(Rules.notNull(), Rules.matches("^[^@]+@[^@]+\\.[^@]+$")))
        .field("password", Rules.all(Rules.notNull(), Rules.minLength(8)))
        .strict()
        .toRule();
```

Every field, its constraints, and the overall structure policy in one readable declaration.

## Adding a New Field

Need to add a required `phone` field? One line:

```java
Rule<Map<String, Object>> registrationRule =
    StructRule.<String, Object>builder()
        .field("username", Rules.all(Rules.notNull(), Rules.lengthBetween(3, 20)))
        .field("email",    Rules.all(Rules.notNull(), Rules.matches("^[^@]+@[^@]+\\.[^@]+$")))
        .field("password", Rules.all(Rules.notNull(), Rules.minLength(8)))
        .field("phone",    Rules.all(Rules.notNull(), Rules.matches("^\\+?[0-9]{7,15}$"))) // <- added
        .strict()
        .toRule();
```

No new if/else block. No risk of variable shadowing. No pattern drift.

## Adding an Optional Field

Need an optional `nickname` that, _if present_, must be 2–30 characters?

```java
        .optionalField("nickname", Rules.lengthBetween(2, 30))
```

`optionalField` wraps the rule so that `null` values pass automatically. If the value is present, it must satisfy the constraint. The traditional approach would require an additional `if (nickname != null)` branch wrapping the length check, easy to forget, easy to get wrong.

## Changing a Constraint

Password policy changed from 8 to 12 characters? Change one argument:

```java
        .field("password", Rules.all(Rules.notNull(), Rules.minLength(12)))
```

In the traditional approach, you'd be scanning through procedural code looking for the right `else if` branch inside the right variable block.

## Building New Structs

The real advantage shows when you need to validate **multiple different request shapes** across your API. Each endpoint gets its own struct, and they're all built the same way.

```java
// POST /users
Rule<Map<String, Object>> createUserRule =
    StructRule.<String, Object>builder()
        .field("username", Rules.all(Rules.notNull(), Rules.lengthBetween(3, 20)))
        .field("email",    Rules.all(Rules.notNull(), Rules.matches("^[^@]+@[^@]+\\.[^@]+$")))
        .field("password", Rules.all(Rules.notNull(), Rules.minLength(12)))
        .optionalField("displayName", Rules.lengthBetween(1, 50))
        .strict()
        .toRule();

// PATCH /users/:id
Rule<Map<String, Object>> updateUserRule =
    StructRule.<String, Object>builder()
        .optionalField("email",       Rules.matches("^[^@]+@[^@]+\\.[^@]+$"))
        .optionalField("displayName", Rules.lengthBetween(1, 50))
        .optionalField("password",    Rules.minLength(12))
        .strict()
        .toRule();

// POST /orders
Rule<Map<String, Object>> createOrderRule =
    StructRule.<String, Object>builder()
        .field("productId", Rules.all(Rules.notNull(), Rules.uuidV4()))
        .field("quantity",  Rules.all(Rules.notNull(), Rules.between(1, 1000)))
        .optionalField("couponCode", Rules.lengthBetween(4, 20))
        .strict()
        .toRule();

// POST /reviews
Rule<Map<String, Object>> createReviewRule =
    StructRule.<String, Object>builder()
        .field("orderId", Rules.all(Rules.notNull(), Rules.uuidV4()))
        .field("rating",  Rules.all(Rules.notNull(), Rules.between(1, 5)))
        .field("comment", Rules.all(Rules.notNull(), Rules.lengthBetween(10, 2000)))
        .strict()
        .toRule();
```

Each validator is self contained, self documenting, and follows the exact same pattern. Adding a new endpoint means copying a block and adjusting fields, not writing another 40 lines of procedural validation.

### Adding a New Endpoint

Need a `POST /feedback` endpoint? Write it in 30 seconds:

```java
Rule<Map<String, Object>> feedbackRule =
    StructRule.<String, Object>builder()
        .field("category", Rules.all(Rules.notNull(), Rules.oneOf("bug", "feature", "other")))
        .field("message",  Rules.all(Rules.notNull(), Rules.lengthBetween(10, 5000)))
        .optionalField("email", Rules.matches("^[^@]+@[^@]+\\.[^@]+$"))
        .optionalField("priority", Rules.between(1, 5))
        .strict()
        .toRule();
```

## Composing and Reusing Rules

Because rules are just values, you can extract common patterns and reuse them:

```java
// Define once
Rule<Object> emailRule = Rules.all(Rules.notNull(), Rules.matches("^[^@]+@[^@]+\\.[^@]+$"));
Rule<Object> uuidRule  = Rules.all(Rules.notNull(), Rules.uuidV4());
Rule<Object> shortText = Rules.all(Rules.notNull(), Rules.lengthBetween(1, 100));
Rule<Object> longText  = Rules.all(Rules.notNull(), Rules.lengthBetween(1, 5000));

// Reuse everywhere
Rule<Map<String, Object>> contactRule =
    StructRule.<String, Object>builder()
        .field("name",    shortText)
        .field("email",   emailRule)
        .field("message", longText)
        .strict()
        .toRule();

Rule<Map<String, Object>> ticketRule =
    StructRule.<String, Object>builder()
        .field("id",            uuidRule)
        .field("title",         shortText)
        .field("description",   longText)
        .field("reporterEmail", emailRule)
        .strict()
        .toRule();
```

When the email regex needs updating, you change it in **one place**. Every struct that uses `emailRule` gets the fix automatically.

## Strict Mode: Free Protection Against Unexpected Fields

Every struct example above uses `.strict()`. This single call means any unexpected key in the input map causes validation to fail. In the traditional approach, you'd need explicit code to detect and reject unknown keys, something most hand written validators simply don't do, leaving the door open to typos and injection of unhandled fields.

## Comparsion

| Task | Traditional | Rules |
|:-----|:------------|:------|
| Add a required field | New if/else block (5–8 lines) | `.field("name", rule)` |
| Add an optional field | Null-guarded if/else block | `.optionalField("name", rule)` |
| Change a constraint | Find and edit the right branch | Change one argument |
| New endpoint struct | Copy/paste and adapt 30–50 lines | Declare a new builder (5–10 lines) |
| Reuse validation logic | Extract a method, manage call sites | Assign to a variable, reference it |
| Reject unknown fields | Write explicit key-checking code | `.strict()` |

The Rules library turns validation into **data** instead of **control flow**. Data is easy to read, easy to change, and easy to get right.