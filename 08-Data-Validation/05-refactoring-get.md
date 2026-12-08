# Refactoring GET

---

## All genres

Before:

```javascript
router.get('/', (req, res) => {
  res.send(genres);
});
```

After:

```javascript
router.get('/', async (req, res) => {
  const genres = await Genre.find().sort('name');
  res.send(genres);
});
```

The handler becomes `async`, and the array becomes a query. `sort('name')`: the database returns them in a fixed order (lab 08 R2).

---

## One genre

Before:

```javascript
router.get('/:id', (req, res) => {
  const genre = genres.find(g => g.id === parseInt(req.params.id));
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');
  res.send(genre);
});
```

After:

```javascript
router.get('/:id', async (req, res) => {
  const genre = await Genre.findById(req.params.id);
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');
  res.send(genre);
});
```

No more `parseInt`: the id is now an ObjectId, like `6650a1c2e4b0f1a2b3c4d5e6`.

---

## What if the id is `abc`?

```http
GET http://localhost:3000/api/genres/abc
```

```
CastError: Cast to ObjectId failed for value "abc" (type string) at path "_id" for model "Genre"
```

`abc` isn't a valid ObjectId, so Mongoose can't even build the query. The error ends up as a **500**: the server looks broken, while the client simply sent a bad id.

| Id | What happens | Should be |
|---|---|---|
| `6650a1c2e4b0f1a2b3c4d5e6` (exists) | 200 | 200 |
| `6650a1c2e4b0f1a2b3c4d5e7` (valid, doesn't exist) | `null` → 404 | 404 |
| `abc` | `CastError` → 500 | **400 or 404** |

---

## Validate the ObjectId first

A middleware, `src/middleware/validateObjectId.js`:

```javascript
const mongoose = require('mongoose');

function validateObjectId(req, res, next) {
  if (!mongoose.Types.ObjectId.isValid(req.params.id)) {
    return res.status(404).send('Invalid ID.');
  }
  next();
}

module.exports = validateObjectId;
```

```javascript
router.get('/:id', validateObjectId, async (req, res) => { ... });
router.put('/:id', validateObjectId, async (req, res) => { ... });
router.delete('/:id', validateObjectId, async (req, res) => { ... });
```

Now `abc` never reaches the database. Your final project must validate **every** ObjectId in a URL this way (P5). Whether you answer 400 ("your request is malformed") or 404 ("that doesn't exist") is a choice: be consistent.

---

## Check yourself

1. Why does `GET /api/genres/abc` give a 500 without the middleware, but `GET /api/genres/6650a1c2e4b0f1a2b3c4d5e7` a 404?
2. Why is `validateObjectId` a middleware and not three lines in every route?

---

[← Adding persistence](./04-adding-persistence.md) · [Chapter 8](./01-introduction.md) · [Next: Refactoring POST →](./06-refactoring-post.md)
