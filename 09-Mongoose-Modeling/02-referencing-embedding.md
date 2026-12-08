# Referencing & Embedding

---

## Referencing

The author lives in its own collection; the course stores only the author's `_id`.

```javascript
// authors
{ _id: ObjectId('64a1...'), name: 'Mosh', bio: '...', website: '...' }

// courses
{ _id: ObjectId('64b2...'), name: 'Node.js Course', author: ObjectId('64a1...') }
```

```javascript
const Author = mongoose.model('Author', new mongoose.Schema({
  name: String,
  bio: String
}));

const Course = mongoose.model('Course', new mongoose.Schema({
  name: String,
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'Author' }
}));
```

`ref: 'Author'` tells Mongoose which model the id belongs to, so `populate()` knows where to look (page 4).

---

## Embedding

The author lives **inside** the course:

```javascript
// courses
{
  _id: ObjectId('64b2...'),
  name: 'Node.js Course',
  author: { name: 'Mosh', bio: '...' }
}
```

```javascript
const authorSchema = new mongoose.Schema({ name: String, bio: String });

const Course = mongoose.model('Course', new mongoose.Schema({
  name: String,
  author: authorSchema            // a schema, not a model
}));
```

One query returns everything. But if Mosh changes his bio, every course with Mosh embedded must be updated.

---

## Deciding: three questions

| Question | If yes |
|---|---|
| Is it read **together with** the parent almost every time? | Embed |
| Is it **shared** by many parents, and does it change? | Reference |
| Can it **grow without limit**? | Reference |

Examples:

| Data | Choice | Why |
|---|---|---|
| The address of an order | Embed | It belongs to that order, and must **not** change when the customer moves |
| The reviews of a movie (lab 09) | Embed | Read with the movie, limited in number |
| The author of 50 courses | Reference | Shared, changes on its own |
| The orders of a customer | Reference | Grows forever |
| Students and courses (many-to-many) | Reference | Both exist on their own |

Notice the order address: embedding is sometimes **more correct**, not just faster. It's a snapshot of the moment the order was placed.

---

## Check yourself

1. A blog post and its comments: embed or reference? Does your answer change for a post with 50,000 comments?
2. Why should the delivery address of an order be embedded, even though the customer also has an address?

---

[← Introduction](./01-intro.md) · [Chapter 9](./01-intro.md) · [Next: Hybrid approach →](./03-hybrid-approach.md)
