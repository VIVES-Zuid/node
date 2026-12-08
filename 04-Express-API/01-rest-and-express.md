# REST & Express

---

## REST in one slide

A **REST API** exposes *resources* (courses, genres, users) at URLs, and uses the HTTP method to say what to do with them.

| Method | Operation | Example | Answer |
|---|---|---|---|
| `GET` | Read all | `GET /api/courses` | The list |
| `GET` | Read one | `GET /api/courses/1` | One course, or 404 |
| `POST` | Create | `POST /api/courses` | The new course |
| `PUT` | Replace | `PUT /api/courses/1` | The updated course |
| `PATCH` | Change some fields | `PATCH /api/courses/1` | The updated course |
| `DELETE` | Delete | `DELETE /api/courses/1` | The deleted course |

The URL names **what**, the method says **what to do**. You don't write `/api/getCourses` or `/api/deleteCourse?id=1`.

> **Stateless:** every request carries everything the server needs. The server doesn't remember the previous request. (That's why, in chapter 10, the client sends its token with every request.)

---

## Why Express?

With the `http` module from chapter 2, every route is another `if`:

```javascript
const server = http.createServer((req, res) => {
  if (req.url === '/') {
    res.end('Hello World');
  }
  if (req.url === '/api/courses') {
    res.end(JSON.stringify([1, 2, 3]));
  }
});
```

With Express, every route is one call:

```javascript
app.get('/', (req, res) => {
  res.send('Hello World');
});

app.get('/api/courses', (req, res) => {
  res.send([1, 2, 3]);
});
```

Express is built on top of the `http` module. It adds routing, parsing of the request, and helpers to answer.

---

## A first Express app

```bash
mkdir express-demo && cd express-demo
npm init -y
npm i express
```

`index.js`:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World');
});

app.listen(3000, () => console.log('Listening on port 3000...'));
```

```bash
node index.js
```

Open `http://localhost:3000/` in the browser.

> `npm i express` installs **Express 5** (`"express": "^5.x"` in `package.json`). Many tutorials online still use Express 4. The basics in this chapter are the same; where it matters, we say so.

---

## How a request finds its route

```mermaid
flowchart LR
    C[Client] -- "GET /api/courses" --> A[app]
    A --> R1{"GET /?"}
    R1 -- no --> R2{"GET /api/courses?"}
    R2 -- yes --> H["handler(req, res)"]
    H -- "res.send(courses)" --> C
```

Express compares the method **and** the path of the request with your routes, top to bottom. The first match runs its handler. No match: Express answers `404 Cannot GET /...` itself.

---

## `req` and `res`

Every handler receives the same two objects.

| `req`: what the client sent | Example |
|---|---|
| `req.params` | `/api/courses/:id` → `req.params.id` |
| `req.query` | `/api/courses?sortBy=name` → `req.query.sortBy` |
| `req.body` | The JSON body of a `POST` or `PUT` (page 3) |
| `req.headers` | `req.headers['content-type']` |

| `res`: how you answer | Example |
|---|---|
| `res.send()` | `res.send('Hello')`, `res.send({ id: 1 })`, `res.send([1, 2])` |
| `res.json()` | `res.json({ id: 1 })`: always JSON |
| `res.status()` | `res.status(404).send('Not found')` |

`res.send()` sets the `Content-Type` for you: text for a string, JSON for an object or array.

---

## The first endpoint

```javascript
const express = require('express');
const app = express();

const courses = [
  { id: 1, name: 'course1' },
  { id: 2, name: 'course2' },
  { id: 3, name: 'course3' }
];

app.get('/api/courses', (req, res) => {
  res.send(courses);
});

app.listen(3000, () => console.log('Listening on port 3000...'));
```

`http://localhost:3000/api/courses` returns:

```json
[{"id":1,"name":"course1"},{"id":2,"name":"course2"},{"id":3,"name":"course3"}]
```

---

## Check yourself

1. Which method and URL would you use to delete the genre with id 7?
2. You open `http://localhost:3000/api/course` (without the *s*). What do you get, and who sends that answer?
3. Your handler calls `res.send(courses)` and then `res.send('done')`. What happens?

---

[Chapter 4](./README.md) · [Next: GET requests →](./02-get-requests.md)
