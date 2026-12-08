# Promises

---

## A promise is an object for a future result

```mermaid
stateDiagram-v2
    [*] --> Pending: new Promise(...)
    Pending --> Fulfilled: resolve(value)
    Pending --> Rejected: reject(error)
```

| State | Means |
|---|---|
| **pending** | The operation is still running |
| **fulfilled** | It succeeded: there is a value |
| **rejected** | It failed: there is an error |

A promise changes state **once**. Instead of passing a callback **into** a function, the function gives you a promise **back**, and you decide what to do with it.

---

## Creating a promise

```javascript
const p = new Promise((resolve, reject) => {
  setTimeout(() => {
    const ok = true;
    if (ok) resolve({ id: 1, name: 'Ann' });
    else reject(new Error('User not found'));
  }, 2000);
});
```

You get two functions: call `resolve(value)` on success, `reject(error)` on failure. Always reject with an `Error` object: it carries a message **and** a stack trace.

---

## Consuming a promise

```javascript
p
  .then((user) => console.log('User', user))
  .catch((err) => console.log('Error', err.message));
```

| Method | Runs when |
|---|---|
| `.then(fn)` | The promise is fulfilled: `fn` gets the value |
| `.catch(fn)` | The promise is rejected: `fn` gets the error |
| `.finally(fn)` | Either way: for cleanup |

---

## From a callback to a promise

Before:

```javascript
function getUser(id, callback) {
  setTimeout(() => {
    callback({ id, gitHubUsername: 'ann' });
  }, 2000);
}
```

After:

```javascript
function getUser(id) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({ id, gitHubUsername: 'ann' });
    }, 2000);
  });
}
```

1. Remove the `callback` parameter.
2. `return new Promise(...)` around the body.
3. Replace `callback(result)` with `resolve(result)`.

That's exactly R1–R3 of lab 06.

---

## Chaining: from pyramid to list

Every `.then` returns a **new** promise. Return a promise from it, and the next `.then` waits for it:

```javascript
getUser(1)
  .then((user) => getRepositories(user.gitHubUsername))
  .then((repos) => getCommits(repos[0]))
  .then((commits) => console.log('Commits', commits))
  .catch((err) => console.log('Error', err.message));
```

No nesting, and **one** `.catch` handles an error in any step. Compare it with the pyramid on the previous page.

---

## Parallel: `Promise.all`

Independent operations don't need to wait for each other:

```javascript
const p1 = getRepositories('ann');     // starts now
const p2 = getRepositories('bob');     // starts now too

Promise.all([p1, p2])
  .then(([reposAnn, reposBob]) => console.log(reposAnn, reposBob))
  .catch((err) => console.log('Error', err.message));
```

| | Waits for | Fails when |
|---|---|---|
| `Promise.all([...])` | **All** promises | **One** of them fails |
| `Promise.allSettled([...])` | All promises | Never: you get the status of each |
| `Promise.race([...])` | The **first** one to finish | The first one to finish failed |

Two calls of 2 seconds each: one after the other takes 4 s; with `Promise.all` it takes 2 s.

---

## Already-built promises

```javascript
Promise.resolve({ id: 1 });               // a fulfilled promise
Promise.reject(new Error('reason'));      // a rejected promise
```

Useful in tests, to fake a database call without a database (chapter 12).

Most modern libraries already return promises: Mongoose, `fs/promises`, `fetch`. You'll **use** promises far more often than you **create** them.

```javascript
const fs = require('node:fs/promises');
fs.readFile('data.json', 'utf8').then((text) => console.log(text));
```

---

## Check yourself

1. What's printed, and in which order?
   ```javascript
   console.log('1');
   Promise.resolve().then(() => console.log('2'));
   console.log('3');
   ```
2. A `.then` in the middle of a chain throws an error. Which `.then`s still run, and where does the error end up?
3. When would you choose `Promise.allSettled` over `Promise.all`?

---

[← Callbacks](./02-callbacks.md) · [Chapter 6](./README.md) · [Next: Async/await →](./04-async-await.md)
