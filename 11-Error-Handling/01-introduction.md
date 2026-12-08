# Chapter 11: Error Handling

So far every route decides for itself how to answer an error: `res.status(404).send(...)` here, a crash with an HTML stack trace there. This chapter gives the Vivesbib API **one** place that turns every error into the same clean JSON response.

---

## What you'll be able to do

- Tell an operational error from a programmer error, and handle each correctly
- Throw your own error classes with a status code
- Explain how errors in `async` handlers reach Express, in Express 4 and 5
- Write an error middleware and a 404 middleware for unknown routes
- Answer errors in one consistent JSON shape, without leaking internal details

---

## Two kinds of errors

| | Operational error | Programmer error |
|---|---|---|
| What | Something that **can** go wrong in a correct program | A **bug** |
| Examples | Invalid input, unknown id, database down, wrong password | `undefined.name`, a typo in a variable, a wrong query |
| What to do | Expect it, answer with a clear 4xx or 5xx | Fix the code. In production: log it, answer a general 500 |
| The client should see | What went wrong and how to fix it | `Something went wrong.`, nothing more |

Most of this chapter is about operational errors. Programmer errors you can't handle away: you can only make sure they're logged and don't leak details.

---

## Before and after

Before, a missing genre:

```javascript
if (!genre) return res.status(404).send('The genre with the given ID was not found.');
```

After:

```javascript
if (!genre) throw new NotFoundError('The genre with the given ID was not found.');
```

And **every** error in the API, from any route, answers in the same shape:

```json
{ "error": { "message": "The genre with the given ID was not found." } }
```

A client (a front end, a mobile app, a test) now handles all errors with one piece of code.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 10 and lab 10 |
| 0:10–0:30 | Page 2: `throw`, `try`/`catch`, custom error classes |
| 0:30–0:55 | Page 3: errors in async code, how Express 5 catches them, `asyncHandler` |
| 0:55–1:30 | Page 4, live: error middleware, 404 for unknown routes, refactoring the genres router |
| 1:30–1:45 | Page 5: leaking details, logging, crashing on purpose |
| 1:45–2:00 | In-class exercise: trigger every error (page 5) · start lab 11 |

At home: lab 11. Step 10 of your final project: one error shape for the whole API (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | Introduction | This page |
| 2 | [Synchronous errors](./02-synchronous-errors.md) | `Error`, `throw`, `try`/`catch`, custom error classes |
| 3 | [Async errors](./03-async-errors.md) | Promises, `await`, Express 4 vs 5, `asyncHandler` |
| 4 | [Errors in Express](./04-express-errors.md) | Error middleware, `notFound`, the refactored router |
| 5 | [Best practices & lab](./05-best-practices.md) | Security, logging, process handlers, exercise, **Lab 11** |

---

[Course home](../README.md) · [← Chapter 10](../10-Auth-And-Auth/01-intro.md) · [Next: Synchronous errors →](./02-synchronous-errors.md)
