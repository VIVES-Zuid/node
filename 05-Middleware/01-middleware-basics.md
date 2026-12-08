# Middleware Basics

---

## You've already used middleware

```javascript
app.use(express.json());
```

`express.json()` returns a **middleware function**: a function that runs for every request, **before** your route handler. It reads the body and puts it in `req.body`.

A middleware function gets three parameters:

```javascript
function middleware(req, res, next) {
  // do something with req or res
  next();   // pass the request on to the next function
}
```

Your route handlers are middleware too: they just don't call `next()`, because they answer.

---

## The pipeline

```mermaid
flowchart LR
    R[Request] --> J["express.json()"]
    J --> L[logger]
    L --> A[auth]
    A --> H[route handler]
    H --> S[Response]
    A -. "401: no token" .-> S
```

Every middleware does one of two things:

| | Then |
|---|---|
| Calls `next()` | The next function in line runs |
| Sends a response (`res.send`, `res.status(...).send`) | The pipeline stops here |

That's how an `auth` middleware works (chapter 10): no valid token, so it answers 401 itself, and the route handler never runs.

---

## Your own middleware

`src/middleware/logger.js`:

```javascript
function logger(req, res, next) {
  console.log(`${req.method} ${req.url}`);
  next();
}

module.exports = logger;
```

`src/app.js`:

```javascript
const logger = require('./middleware/logger');

app.use(express.json());
app.use(logger);

app.get('/api/genres', (req, res) => res.send(genres));
```

```
GET /api/genres
```

`app.use(fn)` without a path: `fn` runs for **every** request. Lab 05 asks exactly this (R1).

---

## Order matters

```javascript
app.use((req, res, next) => { console.log('first'); next(); });
app.use((req, res, next) => { console.log('second'); next(); });
app.get('/', (req, res) => { console.log('handler'); res.send('Hello'); });
```

```
first
second
handler
```

Express runs everything in the order of your code. Some consequences:

| Mistake | Result |
|---|---|
| `app.use(express.json())` **after** the routes | `req.body` is `undefined` in every route |
| A logger after the routes | It never runs for requests that a route answered |
| An error handler before the routes (chapter 11) | It never catches anything |

---

## Two classic mistakes

**Forgetting `next()`**

```javascript
app.use((req, res, next) => {
  console.log('logging');
  // no next(), no response
});
```

Nothing answers: the client waits until it times out.

**Answering and calling `next()`**

```javascript
app.use((req, res, next) => {
  res.send('Done');
  next();      // the route answers too
});
```

```
Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent to the client
```

Rule: do **either** `next()` **or** answer, never both, never neither. Use `return res.status(...).send(...)` to be sure.

---

## Middleware for some routes only

Pass middleware as extra arguments to a route:

```javascript
function auth(req, res, next) {
  if (!req.headers['x-auth-token']) return res.status(401).send('Access denied.');
  next();
}

app.get('/api/genres', (req, res) => { ... });          // public
app.post('/api/genres', auth, (req, res) => { ... });   // only with a token
app.delete('/api/genres/:id', [auth, admin], (req, res) => { ... });   // both, in order
```

This is exactly how chapter 10 protects routes. Middleware is how you say *"this check applies here"* without repeating it in every handler.

---

## A middleware that removes repetition

In chapter 4, every `POST` and `PUT` started with the same three lines. A **function that returns a middleware** removes them:

```javascript
// src/middleware/validate.js
function validate(schema) {
  return (req, res, next) => {
    const { error } = schema.validate(req.body ?? {});
    if (error) return res.status(400).send(error.details[0].message);
    next();
  };
}
module.exports = validate;
```

Why `req.body ?? {}`? Without a body parser match, `req.body` is `undefined`, and Joi accepts `undefined` as "no value": the request would get through. With `{}`, Joi answers `"name" is required`.

```javascript
const genreSchema = Joi.object({ name: Joi.string().min(3).required() });

app.post('/api/genres', validate(genreSchema), (req, res) => {
  // here the body is guaranteed to be valid
});
```

`validate(genreSchema)` runs **once**, when the route is defined, and returns the real middleware. `express.json()` and `morgan('tiny')` work the same way.

Middleware like this is what P9 of the final project means: "your own middleware, where it has a purpose".

---

## Check yourself

1. Your logger has no `next()`. What does `GET /api/genres` return?
2. Why is `app.use(express.json())` usually the first line after `const app = express()`?
3. Rewrite the `validate` middleware so it can check `req.query` too. What parameter would you add?

---

[Chapter 5](./README.md) · [Next: Built-in middleware →](./02-builtin-middleware.md)
