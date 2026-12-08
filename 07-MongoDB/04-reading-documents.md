# Reading Documents

---

## `find`, `findOne`, `findById`

```javascript
const all = await Course.find();                                // array, possibly empty
const ann = await Course.find({ author: 'Ann', isPublished: true });
const one = await Course.findOne({ name: 'Node.js Course' });   // one document or null
const byId = await Course.findById('6650a1c2e4b0f1a2b3c4d5e6'); // one document or null
```

| Method | Returns | When nothing matches |
|---|---|---|
| `find(filter)` | An array | `[]` |
| `findOne(filter)` | A document | `null` |
| `findById(id)` | A document | `null`: answer **404** |

A filter is an object: every field must match (AND).

---

## Building a query

`find` returns a **query** that you can refine before it runs:

```javascript
const courses = await Course
  .find({ author: 'Ann', isPublished: true })
  .sort({ name: 1 })           // 1 = ascending, -1 = descending; or .sort('name') / .sort('-price')
  .limit(10)
  .select({ name: 1, tags: 1 }); // only these fields (+ _id); or .select('name tags')
```

The query runs when you `await` it. Order of the methods doesn't matter: Mongoose builds one request for the database.

To count instead of fetching:

```javascript
const count = await Course.countDocuments({ isPublished: true });
```

---

## Comparison operators

| Operator | Means | Example |
|---|---|---|
| `$eq`, `$ne` | equal, not equal | `{ author: { $ne: 'Ann' } }` |
| `$gt`, `$gte` | greater than (or equal) | `{ price: { $gte: 10 } }` |
| `$lt`, `$lte` | less than (or equal) | `{ price: { $lt: 20 } }` |
| `$in`, `$nin` | in a list, not in a list | `{ tags: { $in: ['frontend', 'backend'] } }` |

```javascript
// courses between 10 and 20 euro
await Course.find({ price: { $gte: 10, $lte: 20 } });
```

`$in` on an array field (`tags`) matches when **one** of the elements is in the list. Lab 07 R3 needs exactly this.

---

## Logical operators

```javascript
// author Ann OR published
await Course.find().or([{ author: 'Ann' }, { isPublished: true }]);

// the same, written as a filter
await Course.find({ $or: [{ author: 'Ann' }, { isPublished: true }] });
```

| Operator | Matches when |
|---|---|
| `$or` / `.or([...])` | **One** of the conditions is true |
| `$and` / `.and([...])` | **All** conditions are true (usually just put them in one filter) |

---

## Regular expressions

```javascript
await Course.find({ author: /^Mo/ });       // starts with "Mo"
await Course.find({ author: /sh$/i });      // ends with "sh", case insensitive
await Course.find({ name: /.*by.*/i });     // contains "by" anywhere
```

| Part | Means |
|---|---|
| `^` | start of the text |
| `$` | end of the text |
| `.*` | any characters (or none) |
| `i` after the `/` | ignore upper/lower case |

Useful for a search box. On a big collection, a regex that doesn't start with `^` can't use an index and gets slow.

---

## Paging

The paging from chapter 4, now done by the database:

```javascript
const pageNumber = 2;
const pageSize = 10;

const courses = await Course
  .find({ isPublished: true })
  .sort('name')
  .skip((pageNumber - 1) * pageSize)
  .limit(pageSize);
```

The client sends `?page=2&pageSize=10`; you validate it with Joi (chapter 4) and pass it on. Always `sort` when you page: without a fixed order, page 2 may contain items you already saw on page 1.

---

## In-class exercise

10 minutes. Import the lab data first:

```bash
mongoimport --db mongo-exercises --collection courses --drop --file data/exercise-data.json --jsonArray
```

Write a query for:

1. All published **backend** courses, sorted by name, with only name and author.
2. The number of courses by **Mosh**.
3. The three most expensive published courses.
4. Page 2 of all courses, with 2 courses per page, sorted by price.

Lab 07 continues with three more of these.

---

## Check yourself

1. `Course.findById(id)` returns `null`. Which status code does your API send?
2. What's the difference between `{ tags: 'backend' }` and `{ tags: { $in: ['backend', 'frontend'] } }`?
3. Why should you `sort` before you `skip` and `limit`?

---

[← Creating documents](./03-creating-documents.md) · [Chapter 7](./README.md) · [Next: Updating documents →](./05-updating-documents.md)
