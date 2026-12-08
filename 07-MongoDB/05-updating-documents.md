# Updating Documents

---

## Two ways to update

| | Query first | Update first |
|---|---|---|
| How | Fetch the document, change it in JavaScript, `save()` | Send the change to the database in one command |
| Round trips | 2 | 1 |
| Your own checks before the change | Easy: you have the document | Not possible |
| Mongoose validation | Always | Only with `runValidators: true` |
| Use when | You need to check something first ("not if it's published") | A simple, unconditional change |

---

## Query first

```javascript
async function updateCourse(id) {
  const course = await Course.findById(id);
  if (!course) return;

  if (course.isPublished) return;     // a business rule: published courses can't change author

  course.author = 'Another Author';   // or: course.set({ author: 'Another Author' })
  course.isPublished = true;

  const result = await course.save();
  console.log(result);
}
```

The document is a normal object: change its fields and `save()` it. Lab 09 updates embedded reviews exactly like this.

---

## Update first

```javascript
const result = await Course.updateOne(
  { _id: id },
  { $set: { author: 'Mosh', isPublished: false } }
);
console.log(result);   // { acknowledged: true, matchedCount: 1, modifiedCount: 1, ... }
```

You get a **report**, not the document. To get the document:

```javascript
const course = await Course.findByIdAndUpdate(
  id,
  { $set: { author: 'Jack' } },
  { returnDocument: 'after', runValidators: true }
);
```

| Option | Without it |
|---|---|
| `returnDocument: 'after'` | You get the document **as it was before** the update |
| `runValidators: true` | The schema's validators (chapter 8) are **not** checked |

> Older code (and the lab 08 README) writes `{ new: true }`. It still works, but Mongoose 9 prints a deprecation warning: prefer `returnDocument: 'after'`.

`findByIdAndUpdate` returns `null` when the id doesn't exist: answer 404.

---

## Update operators

| Operator | Does | Example |
|---|---|---|
| `$set` | Set fields | `{ $set: { price: 20 } }` |
| `$unset` | Remove a field | `{ $unset: { price: '' } }` |
| `$inc` | Add to a number | `{ $inc: { numberInStock: -1 } }` |
| `$push` | Add to an array | `{ $push: { tags: 'mongodb' } }` |
| `$pull` | Remove from an array | `{ $pull: { tags: 'old' } }` |

`{ price: 20 }` without an operator is treated as `{ $set: { price: 20 } }` by Mongoose.

`$inc` is **atomic**: two requests that each sell one item at the same time both count. With query-first, both read 5, both save 4, and one sale is lost.

---

## In an Express route

```javascript
router.put('/:id', async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const genre = await Genre.findByIdAndUpdate(
    req.params.id,
    { name: req.body.name },
    { returnDocument: 'after' }
  );
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');

  res.send(genre);
});
```

Compare with chapter 4: validate, change, 404 if missing, send it back. The steps are the same, the array became a database.

---

## Check yourself

1. You use `findByIdAndUpdate` without `returnDocument: 'after'` and send the result to the client. What does the client see?
2. Two clients borrow the last copy of a book at the same moment. Which update style prevents both from succeeding?
3. Why does the `PUT` above validate **before** the database call?

---

[← Reading documents](./04-reading-documents.md) · [Chapter 7](./README.md) · [Next: Deleting documents →](./06-deleting-documents.md)
