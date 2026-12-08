# Deleting Documents

---

## Delete methods

| Method | Deletes | Returns |
|---|---|---|
| `deleteOne(filter)` | The first match | `{ acknowledged: true, deletedCount: 1 }` |
| `deleteMany(filter)` | All matches | `{ acknowledged: true, deletedCount: 7 }` |
| `findByIdAndDelete(id)` | The document with that id | **The deleted document**, or `null` |

```javascript
const result = await Course.deleteOne({ _id: id });
const deleted = await Course.findByIdAndDelete(id);
```

Older tutorials use `remove()` and `findByIdAndRemove()`: those were removed from Mongoose.

---

## Careful with `deleteMany`

```javascript
await Course.deleteMany({ isPublished: false });   // all unpublished courses
await Course.deleteMany({});                       // EVERYTHING in the collection
```

An empty filter matches every document. There is no "are you sure?" and no undo. Check the filter with `countDocuments` first if you're not sure:

```javascript
const count = await Course.countDocuments({ isPublished: false });
console.log(`This would delete ${count} courses`);
```

---

## In an Express route

```javascript
router.delete('/:id', async (req, res) => {
  const genre = await Genre.findByIdAndDelete(req.params.id);
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');

  res.send(genre);
});
```

`findByIdAndDelete` gives you the deleted document, so you can send it back (the convention from chapter 4), and `null` tells you to answer 404.

---

## Soft delete

Sometimes data must never really disappear: orders, invoices, accounts. Then you **mark** it instead:

```javascript
const courseSchema = new mongoose.Schema({
  // ...
  deletedAt: { type: Date, default: null }
});

// "delete"
await Course.findByIdAndUpdate(id, { deletedAt: new Date() });

// every normal query skips deleted documents
await Course.find({ deletedAt: null });
```

| | Hard delete | Soft delete |
|---|---|---|
| Undo | Impossible | Set `deletedAt` back to `null` |
| History, audit | Lost | Kept |
| Every query | Simple | Must filter `deletedAt: null` |
| Privacy (GDPR: "delete my data") | Done | Not enough: you still have the data |

---

<!-- lab:lab07-mongodb -->
## Lab 07: MongoDB and Mongoose

Query a MongoDB database with Mongoose: filtering, sorting and selecting fields.

- **Starter template:** [MilanVives/node-lab-07-mongodb](https://github.com/MilanVives/node-lab-07-mongodb)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: The Course model has the right schema | 2 |
| R2: getCourses1 returns the published courses sorted by name | 3 |
| R3: getCourses2 returns frontend and backend courses by price | 3 |
| R4: getCourses3 returns expensive courses or courses by an author | 2 |

The README in your repository explains every requirement in detail.

**Work locally**

```bash
npm install
npm test                                                      # all requirements
node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # one requirement
```

**Submit:** commit your work, then run `npm run submit`. You can submit as often as you like; the latest submission counts.

**Feedback:** after a few minutes the **Releases** page of your repository shows your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can add comments in the **Feedback** pull request.
<!-- /lab -->

---

## Check yourself

1. What's the difference between what `deleteOne` and `findByIdAndDelete` return, and why does the second one suit a `DELETE` route?
2. A colleague writes `await Course.deleteMany({ author: req.query.author })`. What happens when the client forgets `?author=`?
3. When would you choose a soft delete in your own final project?

---

## Code from the lessons and resources

- [MilanVives/NodeLes7](https://github.com/MilanVives/NodeLes7): the code from the lessons
- [MongoDB documentation](https://www.mongodb.com/docs/)
- [Mongoose documentation](https://mongoosejs.com/docs/)
- [MongoDB University (free courses)](https://learn.mongodb.com/)

---

[← Updating documents](./05-updating-documents.md) · [Chapter 7](./README.md) · [Next chapter: Data validation →](../08-Data-Validation/01-introduction.md)
