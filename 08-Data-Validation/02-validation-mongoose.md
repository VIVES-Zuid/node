# Validation in Mongoose

---

## `required`

```javascript
const courseSchema = new mongoose.Schema({
  name: { type: String, required: true },
  author: String
});
```

```javascript
try {
  await new Course({ author: 'Mosh' }).save();
} catch (err) {
  console.log(err.message);
}
```

```
Course validation failed: name: Path `name` is required.
```

Mongoose checks the document **before** sending it to MongoDB. MongoDB itself never sees it.

Remember: `{ name: String }` is short for `{ name: { type: String } }`. As soon as you add a rule, you need the long form.

---

## Built-in validators

| Type | Validator | Example |
|---|---|---|
| All | `required` | `required: true`, or a custom message: `required: [true, 'A name is required']` |
| String | `minlength`, `maxlength` | `minlength: 5, maxlength: 50` |
| String | `match` | `match: /^[A-Z]{3}\d{3}$/` |
| String | `enum` | `enum: ['web', 'mobile', 'network']` |
| Number, Date | `min`, `max` | `min: 0, max: 200` |
| All | `unique` | `unique: true`: not a validator, a database **index** (page 6) |

```javascript
const courseSchema = new mongoose.Schema({
  name:     { type: String, required: true, minlength: 5, maxlength: 255 },
  category: { type: String, required: true, enum: ['web', 'mobile', 'network'] },
  price:    { type: Number, min: 10, max: 200 },
  isPublished: Boolean
});
```

Your final project needs constraints like these on every schema (P3).

---

## `ValidationError`

When several fields are wrong, you get all of them at once:

```javascript
try {
  await new Course({ category: 'cooking', price: 5 }).save();
} catch (err) {
  for (const field in err.errors) {
    console.log(field, '→', err.errors[field].message);
  }
}
```

```
name → Path `name` is required.
category → `cooking` is not a valid enum value for path `category`.
price → Path `price` (5) is less than minimum allowed value (10).
```

| Property | Contains |
|---|---|
| `err.name` | `'ValidationError'` |
| `err.errors` | One entry per invalid field |
| `err.errors.price.message` | The message for that field |

In chapter 11, the central error handler turns a `ValidationError` into a 400 instead of a 500.

---

## Validation on updates

```javascript
await Course.findByIdAndUpdate(id, { price: 5 });                          // saved: no validation
await Course.findByIdAndUpdate(id, { price: 5 }, { runValidators: true }); // ValidationError
```

Update-first methods skip schema validation unless you ask for it. Two safe options:

- validate the body with Joi first (the routes on the next pages do this), and/or
- pass `runValidators: true`.

---

## Check yourself

1. A schema says `price: { type: Number, min: 10 }`. Which of these are saved: `{}`, `{ price: 5 }`, `{ price: '15' }`?
2. Why is `unique: true` not a validator, and what does that change when you try to save a duplicate?
3. Your route validates with Joi. Why add `minlength` to the schema as well?

---

[← Introduction](./01-introduction.md) · [Chapter 8](./01-introduction.md) · [Next: Custom validators →](./03-custom-validators.md)
