# Embedding Documents

---

## A subdocument

```javascript
const authorSchema = new mongoose.Schema({
  name: { type: String, required: true },
  bio: String,
  website: String
});

const Course = mongoose.model('Course', new mongoose.Schema({
  name: String,
  author: { type: authorSchema, required: true }
}));

await Course.create({ name: 'Node.js Course', author: { name: 'Mosh', bio: 'Teacher' } });
```

```
{
  _id: new ObjectId('...'),
  name: 'Node.js Course',
  author: { name: 'Mosh', bio: 'Teacher', _id: new ObjectId('...') },
  __v: 0
}
```

The embedded author is a **subdocument**: it has its own schema, its own validation, and even its own `_id`. But it only exists inside its course: there's no `authors` collection.

---

## Updating: query first

```javascript
const course = await Course.findById(courseId);
course.author.name = 'Mosh Hamedani';
await course.save();
```

A subdocument can't be saved on its own: `course.author.save()` doesn't store anything. You always save the **parent**.

---

## Updating: update first

Use **dot notation** to reach inside the subdocument:

```javascript
await Course.updateOne(
  { _id: courseId },
  { $set: { 'author.name': 'John Smith' } }
);
```

And to remove a property, or the whole subdocument:

```javascript
await Course.updateOne({ _id: courseId }, { $unset: { 'author.bio': '' } });
await Course.updateOne({ _id: courseId }, { $unset: { author: '' } });
```

The quotes around `'author.name'` are required: it's one key with a dot in it.

---

## Validation inside

The rules of `authorSchema` apply to every embedded author:

```javascript
await Course.create({ name: 'Node.js Course', author: { bio: 'No name' } });
```

```
Course validation failed: author.name: Path `name` is required.
```

`required: true` on the `author` field itself means "a course must have an author"; `required: true` inside `authorSchema` means "an author must have a name".

---

## Check yourself

1. Why doesn't `course.author.save()` store anything?
2. What's the difference between `{ $set: { author: { name: 'X' } } }` and `{ $set: { 'author.name': 'X' } }`? (Hint: what happens to `bio`?)

---

[← Referencing documents](./04-referencing-documents.md) · [Chapter 9](./01-intro.md) · [Next: Arrays of subdocuments →](./06-arrays-subdocuments.md)
