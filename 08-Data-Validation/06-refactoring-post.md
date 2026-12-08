# Refactoring POST

---

## Creating a genre

Before:

```javascript
router.post('/', (req, res) => {
  const { error } = validateGenre(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = { id: Math.max(0, ...genres.map(g => g.id)) + 1, name: req.body.name };
  genres.push(genre);
  res.status(201).send(genre);
});
```

After:

```javascript
router.post('/', async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = new Genre({ name: req.body.name });
  await genre.save();
  res.status(201).send(genre);
});
```

No id calculation: MongoDB gives the genre an `_id`. The response now contains it:

```json
{ "name": "Comedy", "_id": "6650a1c2e4b0f1a2b3c4d5e6", "__v": 0 }
```

---

## The flow

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Route
    participant J as Joi
    participant M as Mongoose
    participant DB as MongoDB
    C->>R: POST /api/genres { name }
    R->>J: validate(req.body)
    J-->>R: error?
    R-->>C: 400 (if invalid)
    R->>M: new Genre().save()
    M->>M: schema validation
    M->>DB: insert
    DB-->>M: ok
    R-->>C: 201 + genre with _id
```

---

## Duplicates: `unique` and 409

"Two genres can't have the same name":

```javascript
name: { type: String, required: true, minlength: 5, maxlength: 50, unique: true }
```

`unique` creates a **unique index** in MongoDB. Saving a duplicate fails in the **database**, with a different error:

```
MongoServerError: E11000 duplicate key error collection: vivesbib.genres index: name_1 dup key: { name: "Comedy" }
```

Check it yourself first, and answer with **409 Conflict**:

```javascript
const exists = await Genre.findOne({ name: req.body.name });
if (exists) return res.status(409).send('A genre with this name already exists.');
```

| Status | Means |
|---|---|
| 400 Bad Request | The input itself is wrong (too short, missing) |
| 409 Conflict | The input is fine, but conflicts with what's already stored |

Keep the unique index as well: two requests at the same moment can both pass the `findOne` check. The index is the guarantee; the check gives the nice message. Lab 10 uses this for email addresses (with a 400, as the lab asks).

---

## Check yourself

1. Why does the response of the `POST` contain `_id` even though the client didn't send one?
2. Joi passes, but `save()` throws a `ValidationError`. How is that possible, if both have the same rules?
3. Two users register with the same email at the same millisecond. What stops the second one?

---

[← Refactoring GET](./05-refactoring-get.md) · [Chapter 8](./01-introduction.md) · [Next: Refactoring PUT →](./07-refactoring-put.md)
