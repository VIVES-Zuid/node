# Hybrid Approach

---

## A reference plus a copy

The full author lives in its own collection. The course stores the reference **and** a copy of the few fields you show everywhere:

```javascript
// authors: the full document
{ _id: ObjectId('64a1...'), name: 'Mosh', bio: '... 50 lines ...', website: '...', socials: [...] }

// courses: the id plus the name
{
  _id: ObjectId('64b2...'),
  name: 'Node.js Course',
  author: { _id: ObjectId('64a1...'), name: 'Mosh' }
}
```

```javascript
const Course = mongoose.model('Course', new mongoose.Schema({
  name: String,
  author: new mongoose.Schema({
    _id: { type: mongoose.Schema.Types.ObjectId, ref: 'Author' },
    name: String
  })
}));
```

---

## Why

| Need | Served by |
|---|---|
| A list of 100 courses with their author's name | The course documents alone: **one** query |
| The author's full profile page | The `authors` collection, via the `_id` |

You get the fast read of embedding for the common case, and one source of truth for the rest.

The price: when the author's **name** changes, the copies must be updated too:

```javascript
await Course.updateMany({ 'author._id': authorId }, { $set: { 'author.name': newName } });
```

---

## Snapshots

Sometimes the copy **should not** follow changes:

```javascript
// a rental stores the price at the moment of renting
{
  customer: { _id: ObjectId('...'), name: 'Ann', phone: '0470...' },
  movie: { _id: ObjectId('...'), title: 'Alien', dailyRentalRate: 2 }
}
```

If the daily rate goes up next month, this rental still costs what was agreed. Invoices, orders and rentals usually work this way.

---

## Check yourself

1. Which fields of a `user` would you copy into a `comment`, and which not?
2. The movie's daily rate is copied into a rental. Is that a bug when the rate changes later? Why not?

---

[← Referencing & embedding](./02-referencing-embedding.md) · [Chapter 9](./01-intro.md) · [Next: Referencing documents →](./04-referencing-documents.md)
