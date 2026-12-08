# ObjectIds

---

## What's inside

```
6650a1c2  e4b0f1a2b3  c4d5e6
└──┬───┘  └───┬────┘  └─┬──┘
timestamp   random    counter
 4 bytes    5 bytes   3 bytes
```

12 bytes, written as 24 hexadecimal characters.

| Part | Contains | Gives you |
|---|---|---|
| Timestamp | Seconds since 1970 | The creation time is **in** the id |
| Random value | Unique per machine and process | Two servers never create the same id |
| Counter | Starts at a random value, +1 per id | Up to 16 million ids per second per process |

---

## Created by the driver

The ObjectId is made **in your Node.js process**, before anything is sent to MongoDB:

```javascript
const id = new mongoose.Types.ObjectId();
console.log(id);                  // new ObjectId('6650a1c2e4b0f1a2b3c4d5e6')
console.log(id.getTimestamp());   // 2027-04-13T09:15:46.000Z
```

No round trip to the database to get the next number, no central counter that every server has to ask. That's why MongoDB scales across many servers, and why you can know a document's id before saving it.

| | Auto-increment (SQL) | ObjectId |
|---|---|---|
| Made by | The database | The driver (your app) |
| Guessable | Yes: `/users/1`, `/users/2`... | Hardly |
| Sorting by it | Order of insert | Roughly order of creation |

"Hardly guessable" is **not** security: always check who may see a document (chapter 10).

---

## Valid or not

```javascript
mongoose.Types.ObjectId.isValid('6650a1c2e4b0f1a2b3c4d5e6');   // true
mongoose.Types.ObjectId.isValid('abc');                        // false
```

That's the check inside the `validateObjectId` middleware from chapter 8. Use it on every id that comes from a URL or a body.

---

## Check yourself

1. You can see when a document was created without a `createdAt` field. How?
2. Why can MongoDB generate ids without asking the database, while SQL auto-increment can't?

---

[← Arrays of subdocuments](./06-arrays-subdocuments.md) · [Chapter 9](./01-intro.md) · [Next: Transactions →](./08-transactions.md)
