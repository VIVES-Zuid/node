# Referencing Documents

---

## Without `ref`, nothing is stored

```javascript
const Course = mongoose.model('Course', new mongoose.Schema({ name: String }));

await Course.create({ name: 'Node.js Course', author: authorId });
```

```
{ _id: ..., name: 'Node.js Course', __v: 0 }      // no author!
```

Mongoose drops fields that aren't in the schema. Add the reference to the schema:

```javascript
const Course = mongoose.model('Course', new mongoose.Schema({
  name: String,
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'Author', required: true }
}));
```

| Part | Means |
|---|---|
| `type: ObjectId` | This field holds the id of another document |
| `ref: 'Author'` | ...of the model named `Author` |
| `required: true` | A course always has an author (but nothing checks that this author **exists**) |

---

## Creating and listing

```javascript
const author = await Author.create({ name: 'Mosh', bio: 'Teacher', website: 'https://...' });
await Course.create({ name: 'Node.js Course', author: author._id });

const courses = await Course.find().select('name author');
```

```
[ { _id: ..., name: 'Node.js Course', author: new ObjectId('64a1...') } ]
```

Only the id. To get the author itself, you need `populate()`.

---

## `populate()`

```javascript
const courses = await Course
  .find()
  .populate('author', 'name -_id')     // only the name, without _id
  .select('name author');
```

```
[ { _id: ..., name: 'Node.js Course', author: { name: 'Mosh' } } ]
```

| Call | Loads |
|---|---|
| `.populate('author')` | The whole author document |
| `.populate('author', 'name')` | Only `name` (and `_id`) |
| `.populate('author', 'name -_id')` | Only `name` |
| `.populate('author').populate('category')` | Two references |

Behind the scenes Mongoose runs a **second query** on `authors` and puts the results in place. That's the cost of referencing: populate 3 fields on 1,000 courses, and you pay for it every time.

---

## A reference to nothing

```javascript
await Author.findByIdAndDelete(authorId);
const course = await Course.findOne().populate('author');
console.log(course.author);   // null
```

MongoDB doesn't stop you from deleting an author that courses still point to. Your API has to decide:

| Option | Example |
|---|---|
| Refuse | `409 Conflict: this author still has courses` |
| Cascade | Delete the courses too |
| Accept it | Show "unknown author" |

And when **creating** a course, check the author exists first: otherwise you store a reference to nothing.

```javascript
const author = await Author.findById(req.body.authorId);
if (!author) return res.status(400).send('Invalid author.');
```

---

## Check yourself

1. Why does a course created without `author` in the schema not get an author, even though you passed one?
2. What does `populate()` cost compared to embedding, and when does that start to matter?
3. In your final project, what happens when someone deletes a document that others reference?

---

[← Hybrid approach](./03-hybrid-approach.md) · [Chapter 9](./01-intro.md) · [Next: Embedding documents →](./05-embedding-documents.md)
