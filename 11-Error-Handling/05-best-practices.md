# Best Practices & Lab 11

---

## Don't leak details

A 500 with the real message can tell an attacker a lot:

```json
{ "error": { "message": "connect ECONNREFUSED 10.0.3.17:27017" } }
```

Now they know the database's internal IP address and port. Stack traces reveal file paths, package names and versions.

| Show to the client | Keep in the log |
|---|---|
| What **they** did wrong (400, 404, 409) | The real message of a 500 |
| `Something went wrong.` for everything else | The stack trace |
| | Which request caused it: method, URL, user id |

That's why the lab's error middleware hides 500 messages outside development.

---

## Logging

`console.error(err)` is enough for this course: on Render and on a Linux server with PM2 (chapter 13), everything written to the console ends up in the logs.

Make a log line useful:

```javascript
console.error(`${new Date().toISOString()} ${req.method} ${req.originalUrl}`, err);
```

| Good log line | Bad log line |
|---|---|
| Time, request, the error with its stack | `error!` |
| Once, in the error middleware | In every `catch` on the way up: the same error five times |
| No passwords or tokens | `console.log(req.body)` on the login route |

Larger projects use a logging library (such as `pino` or `winston`) to write structured JSON logs and send them to a monitoring service.

---

## When the process itself fails

An error outside any request (in startup code, a timer, a promise nobody awaits) doesn't reach Express. Node.js then stops the process (chapter 6). You can log it first:

```javascript
// src/server.js
process.on('uncaughtException', (err) => {
  console.error('Uncaught exception:', err);
  process.exit(1);
});

process.on('unhandledRejection', (err) => {
  console.error('Unhandled rejection:', err);
  process.exit(1);
});
```

**Always exit.** After an unexpected error the process is in an unknown state: continuing is worse than restarting. On Render or with PM2, a crashed process is started again automatically.

---

## Checklist

| | |
|---|---|
| Every route **throws**, one error middleware **answers** | |
| One JSON shape for every error: `{ error: { message } }` | |
| Unknown routes: a JSON 404, not Express's HTML page | |
| No internal details in a 500 outside development | |
| Client mistakes from libraries (invalid id, duplicate, bad JSON) are 4xx, not 500 | |
| Errors are logged once, with the request | |
| Startup errors (no database, no private key) stop the server with a clear message | |

---

## In-class exercise: trigger every error

15 minutes, after the error middleware works. Write a `.http` file that triggers each of these, and note the status and body you get:

1. An unknown route: `GET /api/genrse`
2. An unknown genre: a valid ObjectId that doesn't exist
3. An invalid body: a genre name of 2 characters
4. An invalid ObjectId: `GET /api/genres/abc`
5. Broken JSON: a body without the closing brace
6. A bug: add `null.x` to a route for a moment

Which ones give a 500? Which of those should not? Run the server once with `NODE_ENV=development` and once without: what changes?

---

<!-- lab:lab11-error-handling -->
## Lab 11: Error Handling

Replace ad-hoc error responses in the Vivesbib API with custom error classes and central error-handling middleware.

This lab continues where lab10-auth ended; the starter contains a working version of that lab.

- **Starter template:** [MilanVives/node-lab-11-error-handling](https://github.com/MilanVives/node-lab-11-error-handling)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: Custom error classes | 2 |
| R2: asyncHandler forwards errors to Express | 2 |
| R3: The error middleware sends JSON errors | 2 |
| R4: Unknown routes return a JSON 404 | 2 |
| R5: The genres routes use the error classes | 2 |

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

## Tips

- Create `src/errors.js` first (R1) and test it in isolation: `node -e "const { NotFoundError } = require('./src/errors'); console.log(new NotFoundError())"`.
- After R4, try an unknown URL in the browser: JSON instead of HTML means the order in `app.js` is right.
- In R5, every `res.status(...).send(...)` for an error disappears from the genres router. `grep -n "status(4" src/routes/genres.js` should find nothing.

---

## Check yourself

1. Why should a 500 response say less than the log line for the same error?
2. Why does the process exit after an `uncaughtException`, instead of continuing?
3. Explain how an error thrown in the genres router ends up as JSON at the client: which functions does it pass through?

---

[← Errors in Express](./04-express-errors.md) · [Chapter 11](./01-introduction.md) · [Next chapter: Testing →](../12-Testing/01-introduction.md)
