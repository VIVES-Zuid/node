# Synchronous vs Asynchronous

---

## Synchronous: one line after the other

```javascript
console.log('Before');
const user = { id: 1, name: 'Ann' };
console.log(user);
console.log('After');
```

```
Before
{ id: 1, name: 'Ann' }
After
```

Each line waits until the previous one is done. That's fine, as long as no line has to **wait** for something slow.

---

## Guess the output

```javascript
console.log('Before');

setTimeout(() => {
  console.log('Reading a user from the database...');
}, 2000);

console.log('After');
```

Before you run it: in which order do the three lines appear?

---

## The answer

```
Before
After
Reading a user from the database...      (2 seconds later)
```

`setTimeout` doesn't wait. It **schedules** the function for later, and returns immediately. `console.log('After')` runs right away.

That's **asynchronous** code: you start something, go on with other work, and get called back when it's done. Database queries, reading files and HTTP requests all work like this in Node.js.

---

## Even with 0 milliseconds

```javascript
console.log('A');
setTimeout(() => console.log('B'), 0);
console.log('C');
```

```
A
C
B
```

`B` comes last, even with a delay of 0. Why? Because of the **event loop**.

---

## The event loop

```mermaid
flowchart LR
    S["Call stack<br/>(your code, one thing at a time)"] -- "setTimeout, fs, db" --> W["Node.js / OS<br/>(waits in the background)"]
    W -- "done: callback" --> Q["Queue"]
    Q -- "only when the stack is empty" --> S
```

1. Your code runs on the **call stack**, one function at a time.
2. A slow operation (timer, file, database) is handed to Node.js, which waits **outside** your code.
3. When it's done, its callback is put in a **queue**.
4. The event loop moves callbacks from the queue to the stack, but **only when the stack is empty**.

So `B` waits until `console.log('C')` and the rest of the file are done, even with a delay of 0. Remember the waiter from chapter 1: he finishes what he's doing before picking up the next dish.

---

## Why it matters for a server

```javascript
app.get('/api/genres', async (req, res) => {
  const genres = await Genre.find();   // 50 ms in the database
  res.send(genres);
});
```

During those 50 ms, the single thread is **free**: it handles other requests. 100 requests that each wait 50 ms don't take 5 seconds; they take a little more than 50 ms.

If the database call were synchronous, every request would block the server for 50 ms, and the 100th client would wait 5 seconds.

| | Sync | Async |
|---|---|---|
| While waiting | The thread does nothing | The thread serves other requests |
| 100 requests × 50 ms of waiting | ~5 s for the last one | ~50 ms for all |

---

## Check yourself

1. Predict the output:
   ```javascript
   setTimeout(() => console.log('1'), 100);
   setTimeout(() => console.log('2'), 0);
   console.log('3');
   ```
2. A `while` loop runs for 3 seconds right after `setTimeout(fn, 0)`. When does `fn` run? Why?
3. Explain in your own words why `setTimeout(fn, 0)` doesn't run `fn` immediately.

---

[Chapter 6](./README.md) · [Next: Callbacks →](./02-callbacks.md)
