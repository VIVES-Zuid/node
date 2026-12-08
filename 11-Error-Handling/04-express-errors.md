# Errors in Express

---

## Error middleware: four parameters

```javascript
app.use((err, req, res, next) => { ... });
```

Express recognises error middleware by its **four** parameters. It's skipped for normal requests, and called when:

- a handler or middleware calls `next(err)`,
- a handler **throws** (synchronous),
- an `async` handler **rejects** (Express 5, or with `asyncHandler`).

```mermaid
flowchart LR
    R[Request] --> M1[json, logger] --> RT[Routes]
    RT -- "throw / next(err)" --> E[Error middleware]
    RT -- no route matched --> NF["notFound<br/>next(new NotFoundError)"] --> E
    E --> J["res.status(...).json({ error })"]
```

---

## The error middleware

```javascript
// src/middleware/error.js
const { AppError } = require('../errors');

function errorMiddleware(err, req, res, next) {
  console.error(err);

  const status = err instanceof AppError ? err.statusCode : 500;
  const isDev = process.env.NODE_ENV === 'development';

  const error = {
    message: status === 500 && !isDev ? 'Something went wrong.' : err.message
  };
  if (isDev) error.stack = err.stack;

  res.status(status).json({ error });
}

module.exports = errorMiddleware;
```

| Situation | Response |
|---|---|
| `throw new NotFoundError('...')` | 404 `{ error: { message: '...' } }` |
| A bug or database error, in production | 500 `{ error: { message: 'Something went wrong.' } }` |
| The same, in development | 500 with the real message and the stack |

All four parameters must be there, even when you don't use `next`: with three, Express treats it as a normal middleware.

---

## Unknown routes: 404 in JSON

Without a route, Express answers with its own HTML page: `Cannot GET /api/genrse`. Add a middleware **after all routes**:

```javascript
// src/middleware/notFound.js
const { NotFoundError } = require('../errors');

function notFound(req, res, next) {
  next(new NotFoundError(`Route ${req.originalUrl} not found`));
}

module.exports = notFound;
```

```javascript
// src/app.js, at the very end
app.use('/api/genres', genres);
app.use('/api/customers', customers);
app.use('/api/users', users);
app.use('/api/auth', auth);

app.use(notFound);           // nothing matched
app.use(errorMiddleware);    // always last

module.exports = app;
```

Order matters: middleware runs top to bottom. `notFound` before a route would block it; the error middleware before the routes would never see their errors.

---

## The genres router, refactored

```javascript
const asyncHandler = require('../middleware/asyncHandler');
const { NotFoundError, ValidationError } = require('../errors');

router.get('/:id', asyncHandler(async (req, res) => {
  const genre = await Genre.findById(req.params.id);
  if (!genre) throw new NotFoundError('The genre with the given ID was not found.');
  res.send(genre);
}));

router.post('/', auth, asyncHandler(async (req, res) => {
  const { error } = validate(req.body);
  if (error) throw new ValidationError(error.details[0].message);

  const genre = await Genre.create({ name: req.body.name });
  res.status(201).send(genre);
}));
```

No `res.status(...).send(...)` for errors anywhere in the router: a route **throws**, one place **answers**. This is lab 11, R3–R5.

---

## Errors you didn't throw

Some errors come from libraries. Teach the error middleware to recognise them, so they don't all end up as 500:

| Error | From | Should be |
|---|---|---|
| `err.name === 'CastError'` | Mongoose: invalid ObjectId | 400 or 404 |
| `err.code === 11000` | MongoDB: duplicate key | 409 |
| `err instanceof mongoose.Error.ValidationError` | Mongoose: schema validation | 400 |
| `err.type === 'entity.parse.failed'` | `express.json()`: invalid JSON body | 400 |

```javascript
if (err instanceof mongoose.Error.ValidationError) {
  return res.status(400).json({ error: { message: err.message } });
}
```

Not required in lab 11, but a strong addition to your final project: with these, no client mistake ever shows up as a 500.

---

## Check yourself

1. Why does the error middleware need four parameters, even if `next` is never used?
2. What happens when you put `app.use(notFound)` **before** `app.use('/api/genres', genres)`?
3. A client sends `{ "name": "Comedy"` (no closing brace). What does the lab 11 middleware answer, and what would be better?

---

[← Async errors](./03-async-errors.md) · [Chapter 11](./01-introduction.md) · [Next: Best practices & lab →](./05-best-practices.md)
