# Chapter 7: MongoDB & Mongoose

From an array in memory to a real database: MongoDB stores your data, Mongoose gives it a structure in your code.

---

## What you'll be able to do

- Explain how a document database differs from a relational one
- Connect to MongoDB (local or Atlas) with Mongoose and a connection string from the environment
- Define a schema and a model, and create documents
- Query with filters, operators, sorting, selection and paging
- Update and delete documents, and choose between the two ways to update

---

## Before the session

Pick **one** way to run MongoDB, and check it works:

| Option | How | Good for |
|---|---|---|
| **MongoDB Atlas** (recommended) | Free cluster on [mongodb.com/atlas](https://www.mongodb.com/atlas) | Works everywhere; the same database is used for deployment (chapter 13) |
| Local | [MongoDB Community Server](https://www.mongodb.com/try/download/community) | Working offline |
| Docker | `docker run -d -p 27017:27017 --name mongodb mongo` | If you already use Docker |

Install **MongoDB Compass** to look at your data. The lab tests start their own in-memory database, so `npm test` works without any of these.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 6, lab 06, and checkpoint 1 |
| 0:10–0:30 | Page 1: documents vs tables, connecting, Compass |
| 0:30–0:50 | Pages 2–3, live: schema, model, creating courses |
| 0:50–1:20 | Page 4: querying, operators, paging |
| 1:20–1:40 | Pages 5–6: updating and deleting |
| 1:40–1:50 | In-class exercise (page 4) |
| 1:50–2:00 | Start lab 07 |

At home: lab 07. Step 6 of your final project: MongoDB Atlas, your first models (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | [MongoDB setup](./01-mongodb-setup.md) | Documents and collections, Atlas, connecting with Mongoose |
| 2 | [Schemas & models](./02-schemas-models.md) | Types, defaults, arrays, `_id`, collection names |
| 3 | [Creating documents](./03-creating-documents.md) | `save`, `create`, `insertMany` |
| 4 | [Reading documents](./04-reading-documents.md) | `find`, operators, regular expressions, sorting, paging |
| 5 | [Updating documents](./05-updating-documents.md) | Query first vs update first, update operators |
| 6 | [Deleting documents](./06-deleting-documents.md) | `deleteOne`, `findByIdAndDelete`, soft delete · **Lab 07** |

---

[Course home](../README.md) · [← Chapter 6](../06-Async-JS/README.md) · [Start: MongoDB setup →](./01-mongodb-setup.md)
