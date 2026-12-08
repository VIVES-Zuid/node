# Synchronous Errors

---

## The `Error` object

```javascript
const err = new Error('Price must be positive');

err.message;   // 'Price must be positive'
err.name;      // 'Error'
err.stack;     // 'Error: Price must be positive\n    at Object.<anonymous> (/app/price.js:1:13)\n ...'
```

| Built-in type | Thrown when |
|---|---|
| `TypeError` | You use a value the wrong way: `undefined.name`, `null()` |
| `ReferenceError` | A variable doesn't exist |
| `SyntaxError` | Code, or `JSON.parse` input, can't be parsed |
| `RangeError` | A number is out of range: `new Array(-1)` |

`stack` shows **where** the error was created: the first thing to read when debugging.

---

## `throw` and `try`/`catch`

```javascript
function parsePrice(text) {
  const price = Number(text);
  if (Number.isNaN(price) || price < 0) throw new Error(`Invalid price: ${text}`);
  return price;
}

try {
  parsePrice('abc');
} catch (err) {
  console.error(err.message);   // Invalid price: abc
}
```

`throw` stops the function **immediately** and jumps to the nearest `catch`, up through every calling function. No `catch` anywhere? The process crashes.

| Catch when | Don't catch when |
|---|---|
| You can **do** something: a default value, a retry, a clear message | You only `console.log` and continue as if nothing happened |
| You're at a boundary: a route, a CLI command | Deep in a helper that can't decide what to do |

```javascript
// bad: the error disappears, and the code continues with undefined
try { user = await User.findById(id); } catch (err) { console.log(err); }
```

---

## Your own error classes

A plain `Error` says **what** went wrong, not **which status code** fits. Extend it:

```javascript
// src/errors.js
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.name = this.constructor.name;
  }
}

class NotFoundError extends AppError {
  constructor(message = 'Resource not found') {
    super(message, 404);
  }
}

class ValidationError extends AppError {
  constructor(message) {
    super(message, 400);
  }
}

module.exports = { AppError, NotFoundError, ValidationError };
```

| Line | Does |
|---|---|
| `super(message)` | Lets `Error` set `message` and `stack` |
| `this.statusCode` | The HTTP status for the error middleware (page 4) |
| `this.name = this.constructor.name` | `'NotFoundError'` instead of `'Error'` in logs |

This is lab 11, R1.

---

## Checking the type

```javascript
const err = new NotFoundError('No such genre');

err instanceof NotFoundError;   // true
err instanceof AppError;        // true: every subclass is also an AppError
err instanceof Error;           // true
err.statusCode;                 // 404
```

The error middleware only has to ask one question: `err instanceof AppError`? Then it knows the status code. Otherwise, it's unexpected: 500.

Careful with names: Mongoose also throws an error named `ValidationError` (chapter 8). `err.name === 'ValidationError'` matches both; `instanceof` checks the actual class.

---

## Check yourself

1. Why is `try { ... } catch (err) { console.log(err); }` often worse than no `try` at all?
2. Add a `ForbiddenError` (403) and an `UnauthorizedError` (401) to `errors.js`. How many lines each?
3. Why `instanceof AppError` rather than checking for `NotFoundError` and `ValidationError` separately?

---

[← Introduction](./01-introduction.md) · [Chapter 11](./01-introduction.md) · [Next: Async errors →](./03-async-errors.md)
