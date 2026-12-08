# Refactoring PUT

---

## Updating a genre

Before:

```javascript
router.put('/:id', (req, res) => {
  const genre = genres.find(g => g.id === parseInt(req.params.id));
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');

  const { error } = validateGenre(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  genre.name = req.body.name;
  res.send(genre);
});
```

After (update first):

```javascript
router.put('/:id', validateObjectId, async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = await Genre.findByIdAndUpdate(
    req.params.id,
    { name: req.body.name },
    { returnDocument: 'after', runValidators: true }
  );
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');

  res.send(genre);
});
```

---

## What changed

| Step | Before | After |
|---|---|---|
| Order | Look up, then validate | **Validate first**: no database call for an invalid body |
| Update | Change the object in the array | One `findByIdAndUpdate` in the database |
| 404 | `find` returned `undefined` | `findByIdAndUpdate` returned `null` |
| Result | The changed object | The **updated** document, thanks to `returnDocument: 'after'` |

> Lab 08's README writes `{ new: true }`: it does the same, but Mongoose 9 prints a deprecation warning.

---

## Or query first

When a business rule needs the current document, fetch it first:

```javascript
router.put('/:id', validateObjectId, async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = await Genre.findById(req.params.id);
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');
  if (genre.isLocked) return res.status(409).send('This genre can no longer be changed.');

  genre.name = req.body.name;
  await genre.save();      // full schema validation, always
  res.send(genre);
});
```

Two database calls instead of one, but room for rules, and `save()` always validates.

---

## Check yourself

1. Why validate the body before calling the database?
2. When would you choose query first over update first in your own project?

---

[← Refactoring POST](./06-refactoring-post.md) · [Chapter 8](./01-introduction.md) · [Next: Refactoring DELETE →](./08-refactoring-delete.md)
