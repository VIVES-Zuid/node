# Creating Documents

---

## `new` + `save()`

```javascript
async function createCourse() {
  const course = new Course({
    name: 'Node.js Course',
    author: 'Mosh',
    tags: ['node', 'backend'],
    isPublished: true,
    price: 15
  });

  const result = await course.save();
  console.log(result);
}

createCourse();
```

```
{
  name: 'Node.js Course',
  author: 'Mosh',
  tags: [ 'node', 'backend' ],
  isPublished: true,
  price: 15,
  _id: new ObjectId('6650a1c2e4b0f1a2b3c4d5e6'),
  date: 2027-03-16T10:15:00.000Z,
  __v: 0
}
```

`save()` talks to the database, so it returns a promise: `await` it. `_id` and `date` were filled in for you.

---

## Shorter: `create` and `insertMany`

```javascript
const course = await Course.create({ name: 'Express Course', author: 'Ann', price: 10 });

const courses = await Course.insertMany([
  { name: 'MongoDB Course', author: 'Bob', price: 20 },
  { name: 'React Course', author: 'Ann', price: 12 }
]);
```

| Method | Use |
|---|---|
| `new Course({...})` + `save()` | You want to change the document before saving, or reuse it after |
| `Course.create({...})` | One document, in one line |
| `Course.insertMany([...])` | Many documents at once: one round trip to the database |

---

## In an Express route

The `POST` from chapter 4, now with MongoDB:

```javascript
router.post('/', async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = await Genre.create({ name: req.body.name });
  res.status(201).send(genre);
});
```

Notice `{ name: req.body.name }` instead of `req.body`: you decide which fields go into the database, not the client. That matters in chapter 10, when a client sends `"isAdmin": true`.

---

## Look in Compass

After running `createCourse()`, open Compass:

- the database `playground` now exists,
- with a collection `courses`,
- containing your document, `_id` and `__v` included.

Run the script three times, and you have three documents: there's no unique check on `name` (yet). Chapter 8 adds validation and `unique`.

---

## Check yourself

1. You forget `await` before `course.save()` and log the result. What do you see?
2. Why `Genre.create({ name: req.body.name })` rather than `Genre.create(req.body)`?

---

[← Schemas & models](./02-schemas-models.md) · [Chapter 7](./README.md) · [Next: Reading documents →](./04-reading-documents.md)
