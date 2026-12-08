# Schemas & Models

---

## Schema → model → document

```mermaid
flowchart LR
    S["Schema<br/>the shape"] -- "mongoose.model()" --> M["Model<br/>a class: Course"]
    M -- "new Course({...})" --> D["Document<br/>one course"]
    D -- "save()" --> DB[(courses collection)]
```

| | Comparable to | Example |
|---|---|---|
| Schema | A class definition | Which fields a course has, and their types |
| Model | The class | `Course`, with methods such as `Course.find()` |
| Document | An instance | One course: `new Course({ name: 'Node' })` |

---

## A schema

```javascript
const mongoose = require('mongoose');

const courseSchema = new mongoose.Schema({
  name: String,
  author: String,
  tags: [String],
  date: { type: Date, default: Date.now },
  isPublished: Boolean,
  price: Number
});
```

| Type | Example value |
|---|---|
| `String` | `'Node.js Course'` |
| `Number` | `15` |
| `Boolean` | `true` |
| `Date` | `new Date()` |
| `[String]` | `['node', 'backend']` |
| `mongoose.Schema.Types.ObjectId` | a reference to another document (chapter 9) |
| `Buffer`, `Map`, `Mixed` | Rarely needed |

`date: { type: Date, default: Date.now }`: the long form lets you add options. `Date.now` without `()`: Mongoose calls it for **every** new document. With `()`, every course would get the time the server started.

This is exactly R1 of lab 07.

---

## A model

```javascript
const Course = mongoose.model('Course', courseSchema);
```

- First argument: the **singular** name of the model.
- Mongoose stores the documents in the collection **`courses`**: lowercase and plural.
- `Course` starts with a capital: it's a class. `course` (lowercase) is one document.

| Model name | Collection |
|---|---|
| `Course` | `courses` |
| `Genre` | `genres` |
| `Person` | `people` (Mongoose knows English plurals) |

---

## `_id` and `__v`

Every document gets two fields you didn't define:

```javascript
{
  _id: new ObjectId('6650a1c2e4b0f1a2b3c4d5e6'),
  name: 'Node.js Course',
  __v: 0
}
```

| Field | What |
|---|---|
| `_id` | A unique **ObjectId**: 12 bytes, shown as 24 hex characters, created by the driver (not the database). It contains the creation time: `course._id.getTimestamp()` |
| `__v` | Version key: Mongoose uses it to detect conflicting updates of arrays. Leave it alone. |

No more `Math.max(...ids) + 1` like in chapter 4: MongoDB guarantees unique ids, even with thousands of inserts per second.

---

## Where the code goes

In a lab or your project, each model gets its own file:

```javascript
// src/models/course.js
const mongoose = require('mongoose');

const courseSchema = new mongoose.Schema({ /* ... */ });
const Course = mongoose.model('Course', courseSchema);

module.exports = { Course };
```

```javascript
// src/routes/courses.js
const { Course } = require('../models/course');
```

`{ Course }` with braces: from chapter 8 on, the model file also exports a `validate` function.

---

## Check yourself

1. Why `default: Date.now` and not `default: Date.now()`?
2. In which collection does `mongoose.model('Category', ...)` store its documents?
3. Can two documents have the same `_id`? Who makes sure they don't?

---

[← MongoDB setup](./01-mongodb-setup.md) · [Chapter 7](./README.md) · [Next: Creating documents →](./03-creating-documents.md)
