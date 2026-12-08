# Tools & Configuration

---

## Restart on every save: `node --watch`

Without it, every change means: `Ctrl+C`, then `node index.js` again.

```bash
node --watch index.js
```

Node restarts the server every time you save a file. It's built into Node.js 22, so there's nothing to install. Put it in `package.json` so everyone uses the same command:

```json
"scripts": {
  "start": "node index.js",
  "dev": "node --watch index.js"
}
```

```bash
npm run dev
```

> You'll see **nodemon** in many tutorials and older projects. It does the same thing, but it's an extra package. The lab templates use `node --watch`.

---

## The port comes from the environment

```javascript
const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`Listening on port ${port}...`));
```

A hosting platform decides which port your app gets and passes it in the `PORT` environment variable (chapter 13). Locally there's no `PORT`, so you fall back to 3000.

Try it with a different port:

| Shell | Command |
|---|---|
| macOS / Linux | `PORT=5000 npm run dev` |
| PowerShell | `$Env:PORT = 5000; npm run dev` |
| Windows CMD | `set PORT=5000`, then `npm run dev` |

An environment variable lives in **one terminal session**: open a new terminal and it's gone. In chapter 5 you store configuration in files, and secrets in a `.env` file that is never committed.

---

## Split the app from the server

The lab templates and the final project split your code in two files:

```javascript
// src/app.js: builds the app, doesn't start it
const express = require('express');
const app = express();
app.use(express.json());

// ... your routes

module.exports = app;
```

```javascript
// src/server.js: starts it
const app = require('./app');

const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`Listening on port ${port}...`));
```

Why? The tests `require('./app')` and send requests to it **without** opening a port. That's how the autograder tests your lab, and how you'll test your own API in chapter 12.

---

## When a request doesn't do what you expect

Read the answer before you change any code. REST Client shows the whole response:

```http
HTTP/1.1 500 Internal Server Error
Content-Type: text/html; charset=utf-8

TypeError: Cannot read properties of undefined (reading 'name')
    at /express-demo/index.js:14:28
```

| You see | Look at |
|---|---|
| `404 Cannot POST /api/course` | The URL or the method: no route matches |
| `404` with **your** message | The route matched, but the id doesn't exist |
| `400` with a Joi message | The body: compare it with your schema |
| `500` with a stack trace | The terminal where the server runs: the first line of your own code in the stack is where it broke |
| No answer at all | Is the server running? Did the handler forget to call `res.send()`? |

Add `console.log(req.params, req.query, req.body)` at the top of a handler to see what actually arrives. Remove it when you're done.

---

## In-class exercise: authors

15 minutes, no slides, no AI. Start from the complete courses API.

Add a second resource, **authors**: `{ id, name, email }`.

1. `GET /api/authors` and `GET /api/authors/:id` (404 when unknown)
2. `POST /api/authors`: `name` at least 3 characters, `email` a valid email, both required; answer `201`
3. `DELETE /api/authors/:id`
4. A `requests/authors.http` file with a request for every endpoint **and** for every error case

Done early? Add `GET /api/authors?sortBy=name` and `PATCH /api/authors/:id`.

This is the same work as step 3 of your final project, on a resource you didn't see in the slides.

---

## Checklist for every endpoint

- [ ] The right method and a resource URL (`/api/courses/:id`, not `/api/getCourse`)
- [ ] `parseInt()` on numeric route parameters
- [ ] `404` when the resource doesn't exist
- [ ] Joi validation on every body and query string, `400` with Joi's message when it's invalid
- [ ] `201` for a `POST` that creates something
- [ ] `return` before every early `res.status(...).send(...)`
- [ ] A request in your `.http` file for the success case **and** for every error case

---

<!-- lab:lab04-express-api -->
## Lab 04: Express API

Build the first version of the Vivesbib API: CRUD endpoints for book genres with input validation.

- **Starter template:** [MilanVives/node-lab-04-express-api](https://github.com/MilanVives/node-lab-04-express-api)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: GET /api/genres returns all genres | 2 |
| R2: GET /api/genres/:id returns one genre | 2 |
| R3: POST /api/genres creates a genre | 2 |
| R4: POST /api/genres validates the input | 2 |
| R5: PUT /api/genres/:id updates a genre | 1 |
| R6: DELETE /api/genres/:id deletes a genre | 1 |

The README in your repository explains every requirement in detail.

**Work locally**

```bash
npm install
npm test                                                      # all requirements
node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # one requirement
```

**Submit:** commit your work, then run `npm run submit`. You can submit as often as you like; the latest submission counts.

**Feedback:** after a few minutes the **Releases** page of your repository shows your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can add comments in the **Feedback** pull request.
<!-- /lab -->

---

## Check yourself

1. Why does `src/server.js` exist at all? What would go wrong if the tests required a file that calls `app.listen()`?
2. Your app runs on port 3000 locally. On the hosting platform it must run on port 10000. What do you change in your code?
3. Explain the difference between `npm start` and `npm run dev` in the lab template.

---

[← PUT & DELETE](./04-put-delete-requests.md) · [Chapter 4](./README.md) · [Next chapter: Middleware →](../05-Middleware/README.md)
