# MongoDB Setup

---

## A document database

MongoDB stores **documents**: JSON-like objects, grouped in **collections**.

```json
{
  "_id": "6650a1c2e4b0f1a2b3c4d5e6",
  "name": "Node.js Course",
  "author": "Mosh",
  "tags": ["node", "backend"],
  "isPublished": true,
  "price": 15
}
```

| Relational (SQL) | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Fixed schema, enforced by the database | Flexible: two documents in a collection may differ |
| Relations via foreign keys and `JOIN` | Embedded documents, or references (chapter 9) |

A document is close to the objects you already use in JavaScript: no mapping from rows to objects.

---

## Mongoose

MongoDB itself accepts any document. That's flexible, but it also means a typo (`nmae` instead of `name`) is stored without complaint.

**Mongoose** is an *ODM* (Object Document Mapper) that adds structure in your code:

| Mongoose gives you | Example |
|---|---|
| Schemas | A course has a `name` (String) and a `price` (Number) |
| Validation | `name` is required, `price` between 0 and 200 (chapter 8) |
| Models | `Course.find()`, `new Course({...}).save()` |
| References between collections | `populate()` (chapter 9) |

```bash
npm i mongoose
```

The labs use Mongoose 9. Older tutorials use callbacks and options such as `useNewUrlParser`: those no longer exist.

---

## Connecting

```javascript
const mongoose = require('mongoose');

async function main() {
  await mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost/playground');
  console.log('Connected to MongoDB...');
}

main().catch((err) => {
  console.error('Could not connect to MongoDB...', err.message);
  process.exit(1);
});
```

`mongoose.connect` returns a promise: `await` it, and stop when it fails. An API without its database is no use to anyone.

The database (`playground`) is created automatically the first time you write to it.

---

## The connection string

| Where | Connection string |
|---|---|
| Local / Docker | `mongodb://localhost/playground` |
| Atlas | `mongodb+srv://<user>:<password>@cluster0.abcde.mongodb.net/playground` |

The Atlas string contains a **password**. It goes in an environment variable, never in your code:

```
# .env (in .gitignore)
MONGODB_URI=mongodb+srv://vivesbib:...@cluster0.abcde.mongodb.net/vivesbib
```

```bash
node --env-file=.env src/server.js
```

A connection string with a password in your repository costs 2 points in the final project (H4), and is the most common way students leak a database.

---

## MongoDB Atlas in five steps

1. Create a free account and a free (M0) cluster on [mongodb.com/atlas](https://www.mongodb.com/atlas).
2. *Database Access*: create a database user with a password (not your Atlas login).
3. *Network Access*: allow your IP address. For a hosting platform (chapter 13), allow `0.0.0.0/0`.
4. *Connect → Drivers*: copy the connection string, fill in the password, add the database name after `.net/`.
5. Put it in `.env` as `MONGODB_URI`, and test with the script above.

| Error | Usually |
|---|---|
| `bad auth : authentication failed` | Wrong user or password, or special characters in the password that aren't URL-encoded |
| Timeout after 30 s, `Server selection timed out` | Your IP address isn't allowed in *Network Access* |

---

## MongoDB Compass

[Compass](https://www.mongodb.com/products/tools/compass) is a graphical client: paste the same connection string, and you can browse databases and collections, edit documents, and try queries.

Use it to check what your code really wrote. In lab 10 you'll use it to make a user admin by hand.

The **MongoDB for VS Code** extension does the same, inside your editor.

---

## Check yourself

1. Two documents in the same collection have different fields. Is that an error in MongoDB? Why would you still want a schema?
2. Your app works locally but can't connect from your hosting platform. What's the first thing you check in Atlas?
3. Why is `mongodb://localhost/playground` as a fallback fine, but an Atlas string as a fallback not?

---

[Chapter 7](./README.md) · [Next: Schemas & models →](./02-schemas-models.md)
