# Transactions

---

## Two writes that belong together

Renting a book is two changes:

```javascript
await Rental.create({ customer: customerId, book: bookId });   // 1. create the rental
await Book.updateOne({ _id: bookId }, { $inc: { numberInStock: -1 } });   // 2. lower the stock
```

If step 2 fails (the server crashes, the connection drops), the rental exists but the stock is wrong. Your data is now **inconsistent**, and nothing tells you.

A **transaction** groups several writes: either all of them are stored, or none.

---

## A transaction with Mongoose

```javascript
async function createRental(customerId, bookId) {
  return mongoose.connection.transaction(async (session) => {
    const [rental] = await Rental.create([{ customer: customerId, book: bookId }], { session });

    const result = await Book.updateOne(
      { _id: bookId, numberInStock: { $gt: 0 } },
      { $inc: { numberInStock: -1 } },
      { session }
    );
    if (result.modifiedCount === 0) throw new Error('Book not in stock.');

    return rental;
  });
}
```

| Part | Does |
|---|---|
| `mongoose.connection.transaction(fn)` | Starts a session and a transaction, runs `fn`, **commits** when it finishes, **aborts** when it throws |
| `{ session }` | Puts this operation **inside** the transaction. Forget it on one call, and that call isn't part of it |
| `create([...], { session })` | With a session, `create` takes an array |
| `throw` | Rolls back everything done so far: the rental disappears |

---

## Requirement: a replica set

Transactions only work when MongoDB runs as a **replica set**.

| Setup | Transactions |
|---|---|
| MongoDB Atlas (also the free tier) | Work out of the box |
| Docker | `docker run -d --name mongodb -p 27017:27017 mongo --replSet rs0`, then once: `docker exec -it mongodb mongosh --eval "rs.initiate()"` |
| Local `mongod` | Start with `--replSet rs0`, then `rs.initiate()` once |

On a standalone server you get: `Transaction numbers are only allowed on a replica set member or mongos`.

---

## When do you need one?

| Situation | Transaction? |
|---|---|
| Change one document (including its embedded subdocuments) | **No**: a single document is always updated all-or-nothing |
| Two documents must change together (rental + stock, transfer between accounts) | Yes |
| Create something and log it, where a lost log line is acceptable | No |

That's another argument for embedding: what lives in one document is updated atomically, without a transaction.

---

## Check yourself

1. Why does adding a review to a movie (embedded) not need a transaction, while renting a book does?
2. You forget `{ session }` on the `updateOne`. The code runs without error. What's wrong?

---

[← ObjectIds](./07-objectids.md) · [Chapter 9](./01-intro.md) · [Next: Recap & exercise →](./09-recap.md)
