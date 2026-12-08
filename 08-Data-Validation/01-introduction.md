# Chapter 8: Data Validation & Persistence

The Vivesbib API moves from an array to MongoDB, and the database gets rules of its own: required fields, lengths, allowed values.

---

## What you'll be able to do

- Add validation rules to a Mongoose schema, built-in and custom
- Explain why you validate with **both** Joi and Mongoose
- Turn the in-memory routes of chapter 4 into MongoDB routes
- Validate an ObjectId **before** it reaches the database
- Answer 400, 404 and 409 at the right moments

---

## Two layers of validation

```mermaid
flowchart LR
    C[Client] --> J{"Joi<br/>in the route"}
    J -- invalid --> E400[400 + message]
    J -- valid --> M{"Mongoose<br/>on save"}
    M -- invalid --> E[ValidationError]
    M -- valid --> DB[(MongoDB)]
```

| | Joi | Mongoose |
|---|---|---|
| Checks | What the **client** sent | What goes into the **database** |
| Runs | At the start of the route | On `save()` / `create()` (and updates with `runValidators`) |
| Protects against | Bad requests | Bugs in **your own** code that would store bad data |

They overlap on purpose: the first gives the client a clear 400, the second is the last line of defence for your data.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 7 and lab 07 |
| 0:10–0:40 | Pages 2–3: validation in Mongoose, custom validators |
| 0:40–1:20 | Pages 4–8, live: the genres API from array to MongoDB, route by route |
| 1:20–1:30 | Page 9: testing with `.http` and the in-memory database |
| 1:30–1:45 | In-class exercise (page 10) |
| 1:45–2:00 | Start lab 08 |

At home: lab 08. Step 7 of your final project: schema constraints, Joi everywhere, ObjectId validation (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | Introduction | This page |
| 2 | [Validation in Mongoose](./02-validation-mongoose.md) | Built-in validators, `ValidationError` |
| 3 | [Custom validators](./03-custom-validators.md) | Your own rules, async rules, conditional `required`, `trim` and `lowercase` |
| 4 | [Adding persistence](./04-adding-persistence.md) | Connecting in `server.js`, a model file with `validate` |
| 5 | [Refactoring GET](./05-refactoring-get.md) | `find`, `findById`, validating ObjectIds |
| 6 | [Refactoring POST](./06-refactoring-post.md) | Saving, `201`, duplicates and `409` |
| 7 | [Refactoring PUT](./07-refactoring-put.md) | `findByIdAndUpdate` with validation |
| 8 | [Refactoring DELETE](./08-refactoring-delete.md) | `findByIdAndDelete`, the complete router |
| 9 | [Testing](./09-testing.md) | `.http` files with variables, how the lab tests use an in-memory MongoDB |
| 10 | [Lab](./10-lab.md) | In-class exercise · **Lab 08** |

---

[Course home](../README.md) · [← Chapter 7](../07-MongoDB/README.md) · [Next: Validation in Mongoose →](./02-validation-mongoose.md)
