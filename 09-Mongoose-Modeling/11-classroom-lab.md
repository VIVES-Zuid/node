# Extra Practice: Referencing and Embedding

Not graded. For students who want more practice before applying this to their final project.

---

## The code

The repository [MilanVives/NodeVivesFiles](https://github.com/MilanVives/NodeVivesFiles) contains the examples of this chapter:

| File | About |
|---|---|
| `referencing.js` | Authors and courses with `ref` and `populate()` |
| `embedding.js` | An embedded author, updating and removing it |
| `objectids.js` | Creating ObjectIds and reading their timestamp |

---

## The exercise

Complete `referencing_opl.js` and `embedding_opl.js` from the same repository, following the comments in the code.

Then, for each file, answer:

1. Which queries run when you list all courses with their authors? Count them.
2. What would you change if the author's name had to appear in a list of 1,000 courses?
3. What happens to the courses when you delete an author?

---

## Going further

- Add a `tags` array to the course, and write a query for all courses with the tag `node`.
- Turn the referencing example into a **hybrid**: store the author's id and name in the course.
- Write a transaction that creates a course and increases a `courseCount` on its author at the same time. (Needs Atlas or a replica set: see [Transactions](./08-transactions.md).)

---

## Resources

- [Mongoose: populate](https://mongoosejs.com/docs/populate.html)
- [Mongoose: subdocuments](https://mongoosejs.com/docs/subdocs.html)
- [Mongoose: transactions](https://mongoosejs.com/docs/transactions.html)
- [MongoDB: data modeling](https://www.mongodb.com/docs/manual/data-modeling/)

---

[← Lab](./10-lab.md) · [Chapter 9](./01-intro.md) · [Next chapter: Authentication →](../10-Auth-And-Auth/01-intro.md)
