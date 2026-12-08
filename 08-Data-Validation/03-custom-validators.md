# Custom Validators

---

## Your own rule

"A course needs at least one tag." No built-in validator says that, so write one:

```javascript
tags: {
  type: [String],
  validate: {
    validator: (v) => Array.isArray(v) && v.length > 0,
    message: 'A course should have at least one tag.'
  }
}
```

The `validator` function gets the value, and returns `true` (valid) or `false` (invalid). The `message` ends up in `err.errors.tags.message`.

---

## An asynchronous rule

Sometimes checking takes time: a lookup in another collection, or a call to another service. Make the validator `async` and return the result:

```javascript
tags: {
  type: [String],
  validate: {
    validator: async (v) => {
      const allowed = await Tag.find({ name: { $in: v } });   // a database lookup
      return allowed.length === v.length;
    },
    message: 'Unknown tag.'
  }
}
```

Mongoose waits for the promise. Older tutorials use `isAsync: true` with a callback: that was removed from Mongoose.

---

## Conditional `required`

"A published course must have a price":

```javascript
isPublished: Boolean,
price: {
  type: Number,
  min: 10,
  max: 200,
  required: function () { return this.isPublished; }
}
```

| Document | Valid? |
|---|---|
| `{ isPublished: false }` | Yes: no price needed |
| `{ isPublished: true }` | No: `price` is required |
| `{ isPublished: true, price: 15 }` | Yes |

Use a normal `function`, not an arrow function: `this` must be the document, and arrow functions don't have their own `this`.

---

## Cleaning up values

Some schema options **change** the value instead of rejecting it:

```javascript
category: { type: String, lowercase: true, trim: true, enum: ['web', 'mobile', 'network'] },
email:    { type: String, lowercase: true, trim: true },
price:    { type: Number, get: (v) => Math.round(v), set: (v) => Math.round(v) }
```

| Option | Input | Stored |
|---|---|---|
| `lowercase: true` | `'Web'` | `'web'` |
| `trim: true` | `'  web '` | `'web'` |
| `set: Math.round` | `15.8` | `16` |

`'  Web '` now passes the `enum`, because the value is cleaned **before** it's validated. Especially useful for email addresses: `Ann@Example.com` and `ann@example.com` should be the same user (chapter 10).

---

## Check yourself

1. Why does `required: function () { return this.isPublished; }` break when you write it as an arrow function?
2. A user registers with `' Ann@Example.com'`, and later logs in with `ann@example.com`. Which schema options make that work?
3. Write a validator that refuses a `name` containing the word `test`.

---

[← Validation in Mongoose](./02-validation-mongoose.md) · [Chapter 8](./01-introduction.md) · [Next: Adding persistence →](./04-adding-persistence.md)
