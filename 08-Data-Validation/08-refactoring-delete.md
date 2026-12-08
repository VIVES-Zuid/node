# Refactoring DELETE

---

## Deleting a genre

Before:

```javascript
router.delete('/:id', (req, res) => {
  const genre = genres.find(g => g.id === parseInt(req.params.id));
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');

  genres.splice(genres.indexOf(genre), 1);
  res.send(genre);
});
```

After:

```javascript
router.delete('/:id', validateObjectId, async (req, res) => {
  const genre = await Genre.findByIdAndDelete(req.params.id);
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');

  res.send(genre);
});
```

Find, check and remove in one call. `findByIdAndRemove` from older tutorials no longer exists.

---

## The complete router

```javascript
const express = require('express');
const { Genre, validate } = require('../models/genre');
const validateObjectId = require('../middleware/validateObjectId');

const router = express.Router();
const NOT_FOUND = 'The genre with the given ID was not found.';

router.get('/', async (req, res) => {
  res.send(await Genre.find().sort('name'));
});

router.get('/:id', validateObjectId, async (req, res) => {
  const genre = await Genre.findById(req.params.id);
  if (!genre) return res.status(404).send(NOT_FOUND);
  res.send(genre);
});

router.post('/', async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = await Genre.create({ name: req.body.name });
  res.status(201).send(genre);
});

router.put('/:id', validateObjectId, async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = await Genre.findByIdAndUpdate(req.params.id, { name: req.body.name },
    { returnDocument: 'after', runValidators: true });
  if (!genre) return res.status(404).send(NOT_FOUND);
  res.send(genre);
});

router.delete('/:id', validateObjectId, async (req, res) => {
  const genre = await Genre.findByIdAndDelete(req.params.id);
  if (!genre) return res.status(404).send(NOT_FOUND);
  res.send(genre);
});

module.exports = router;
```

Five endpoints, about 35 lines. The customers router of lab 08 (R5) has exactly the same shape.

---

## What's still missing

Look at the routes above and ask: what if MongoDB goes down **during** a request?

```javascript
const genre = await Genre.findById(req.params.id);   // throws: connection lost
```

Express 5 catches the rejected promise and answers with a 500 and an HTML stack trace. That's better than a crash, but not an answer you want to give a client. Chapter 11 adds one central place that turns every error into a clean JSON response.

---

## Check yourself

1. Why doesn't `DELETE` need Joi validation?
2. The genres and customers routers are almost identical. Name one thing in them that you could move into a shared function or middleware.

---

[← Refactoring PUT](./07-refactoring-put.md) · [Chapter 8](./01-introduction.md) · [Next: Testing →](./09-testing.md)
