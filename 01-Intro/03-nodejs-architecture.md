# Node.js Architecture

---

## Before 2009: JavaScript only in the browser

Every browser has its own JavaScript **engine**:

| Browser | Engine |
|---|---|
| Chrome, Edge | V8 |
| Firefox | SpiderMonkey |
| Safari | JavaScriptCore |

The browser also gives JavaScript extra objects: `window`, `document`, `localStorage`. These belong to the **browser**, not to the language.

---

## 2009: Node.js

Ryan Dahl took Chrome's **V8 engine** out of the browser and put it in a C++ program, together with modules the browser doesn't have:

```
Node.js = V8 (runs JavaScript) + libuv (async I/O) + built-in modules
```

| In the browser | In Node.js |
|---|---|
| `document.getElementById('x')` | `fs.readFile('data.json')` |
| `window.location` | `http.createServer()` |
| `localStorage` | `process.env.PORT` |

Same language, different environment. In chapter 2 you'll use these built-in modules.

---

## The problem: waiting

Most of a server's time goes to **waiting**: for the database, for a file, for another API. The CPU does almost nothing meanwhile.

The classic approach gives every request its own **thread**:

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant T1 as Thread 1
    participant DB as Database
    participant C2 as Client 2
    participant T2 as Thread 2
    C1->>T1: request
    T1->>DB: query
    Note over T1: waits, doing nothing
    C2->>T2: request (needs a new thread)
    DB-->>T1: result
    T1-->>C1: response
```

1,000 clients waiting at the same time = 1,000 threads, each with its own memory. Scaling means more servers.

---

## Node.js: one thread that doesn't wait

Node.js runs your JavaScript on **one thread**. When it has to wait, it hands the work off and goes on with the next request. When the result is ready, it ends up in the **event queue**, and the thread picks it up as soon as it's free.

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant C2 as Client 2
    participant N as Node.js thread
    participant DB as Database
    C1->>N: request 1
    N->>DB: query 1 (hand it off)
    C2->>N: request 2
    N-->>C2: response 2
    DB-->>N: result 1 (via the event queue)
    N-->>C1: response 1
```

This mechanism is the **event loop**. It's why Node.js is called *non-blocking* and *asynchronous*. Chapter 6 shows how you write code for it.

---

## The restaurant

| | Synchronous | Node.js |
|---|---|---|
| Waiter | Takes the order of table 1, waits in the kitchen until the food is ready, serves it, and only then goes to table 2 | Takes the order of table 1, passes it to the kitchen, goes on to table 2 and 3, and serves each dish when the kitchen says it's ready |
| More tables | More waiters | The same waiter |
| Waiter = | A thread | The one Node.js thread |
| Kitchen = | — | The database, the file system, the network |

---

## When the waiter has to cook

The model only works if the waiter **never cooks**. Heavy computing on the one thread blocks everyone:

```javascript
app.get('/report', (req, res) => {
  let sum = 0;
  for (let i = 0; i < 5_000_000_000; i++) sum += i;   // seconds of CPU work
  res.send({ sum });
});
```

While this loop runs, **no other request** gets an answer, not even a simple `GET /api/courses`.

| Good fit: I/O-intensive | Bad fit: CPU-intensive |
|---|---|
| REST APIs, chat, streaming, microservices | Video encoding, image processing, machine learning, 3D rendering |

(Node.js can move CPU work to *worker threads*, but that's outside this course.)

---

## Check yourself

1. Explain to a classmate, without the restaurant, why one Node.js thread can serve 1,000 clients that each wait 200 ms for the database.
2. Someone adds a route that compresses a 2 GB video. What do the other users of the API notice, and why?
3. Why does `console.log(window)` fail in Node.js, while `console.log(Math.PI)` works?

---

[← What is Node.js](./02-what-is-nodejs.md) · [Chapter 1](./README.md) · [Next: Installation & setup →](./04-installation-setup.md)
