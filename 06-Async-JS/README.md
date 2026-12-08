# Chapter 6: Asynchronous JavaScript

Code that waits without blocking: callbacks, promises and `async`/`await`. From chapter 7 on, every database call is asynchronous, so this chapter is the foundation for the rest of the course.

---

## What you'll be able to do

- Predict the output of code with `setTimeout`, promises and `await`
- Explain the event loop: the call stack, the queues, and why your callback runs *later*
- Turn a callback function into one that returns a promise
- Write `async` functions with `await`, and handle errors with `try`/`catch`
- Run independent operations in parallel with `Promise.all`

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 5 and lab 05 |
| 0:10–0:35 | Page 1: guess the output, the event loop |
| 0:35–0:55 | Page 2: callbacks and callback hell, live |
| 0:55–1:25 | Pages 3–4: promises, then `async`/`await`, the same code three times |
| 1:25–1:40 | In-class exercise: predict the output (page 4) |
| 1:40–2:00 | Start lab 06 |

At home: lab 06. Step 5 of your final project: your data model on paper, for **checkpoint 1** (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | [Sync vs async](./01-sync-vs-async.md) | Blocking and non-blocking, the event loop |
| 2 | [Callbacks](./02-callbacks.md) | Passing a function to call later, callback hell |
| 3 | [Promises](./03-promises.md) | Creating and consuming promises, chaining, `Promise.all` |
| 4 | [Async/await](./04-async-await.md) | `async` functions, `try`/`catch`, parallel vs sequential · **Lab 06** |

---

[Course home](../README.md) · [← Chapter 5](../05-Middleware/README.md) · [Start: Sync vs async →](./01-sync-vs-async.md)
