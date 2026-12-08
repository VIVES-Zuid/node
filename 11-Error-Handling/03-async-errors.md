# Async Errors

---

## A `throw` inside a promise

In an `async` function, `throw` doesn't jump out directly: it **rejects the promise** the function returns.

```javascript
async function getGenre(id) {
  const genre = await Genre.findById(id);   // a database error rejects here too
  if (!genre) throw new NotFoundError();
  return genre;
}
```

| Caller writes | The error |
|---|---|
| `await getGenre(id)` inside `try`/`catch` | Is caught by `catch` |
| `getGenre(id).catch(err => ...)` | Is caught by `.catch` |
| `getGenre(id)` without `await` | Is an **unhandled rejection**: the process stops (chapter 6) |

---

## `try`/`catch` with `await`

```javascript
try {
  const genre = await getGenre(id);
  console.log(genre.name);
} catch (err) {
  console.error(err.message);
}
```

Only works with `await`: without it, the function returns a promise and `try` is already over when the promise rejects.

For several operations in parallel (chapter 6):

| Use | When one fails |
|---|---|
| `Promise.all` | The whole thing rejects with the first error |
| `Promise.allSettled` | You get every result, `fulfilled` or `rejected`, and decide yourself |

---

## And in an Express route?

```javascript
router.get('/:id', async (req, res) => {
  const genre = await Genre.findById(req.params.id);   // database down: rejects
  res.send(genre);
});
```

| Express version | A rejected promise in a handler |
|---|---|
| **Express 4** | Is ignored by Express: unhandled rejection, the **process stops**, and the request hangs until then |
| **Express 5** | Is caught and passed to `next(err)`: on to the error middleware |

Express 5 (this course) does it for you. But lots of code still runs on Express 4, and the trick behind it is worth understanding.

---

## `asyncHandler`: how it works

```javascript
// src/middleware/asyncHandler.js
function asyncHandler(fn) {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
}

module.exports = asyncHandler;
```

```javascript
router.get('/:id', asyncHandler(async (req, res) => {
  const genre = await Genre.findById(req.params.id);
  if (!genre) throw new NotFoundError('The genre with the given ID was not found.');
  res.send(genre);
}));
```

| Part | Does |
|---|---|
| `asyncHandler(fn)` | Takes your handler, returns a **new** middleware |
| `fn(req, res, next)` | Runs your handler: returns a promise |
| `Promise.resolve(...)` | Also works when `fn` isn't `async` |
| `.catch(next)` | A rejection becomes `next(err)`: exactly what Express 5 does internally |

A function that takes a function and returns a function: a *higher-order function*. This is lab 11, R2.

---

## Check yourself

1. Why does `try { getGenre(id) } catch {}`, without `await`, never catch anything?
2. Your final project runs on Express 5. Why does lab 11 still ask you to write `asyncHandler`?
3. Rewrite `asyncHandler` with `async`/`await` and `try`/`catch` instead of `.catch(next)`.

---

[← Synchronous errors](./02-synchronous-errors.md) · [Chapter 11](./01-introduction.md) · [Next: Errors in Express →](./04-express-errors.md)
