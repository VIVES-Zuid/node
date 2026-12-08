# Routers & Project Structure

---

## One file doesn't scale

After chapter 4, `app.js` contains everything: setup, middleware, validation and all routes. With five resources and twenty endpoints, that's hundreds of lines in which you can't find anything back, and where everyone in a team edits the same file.

The solution: one file per resource, using `express.Router()`.

---

## A router

`src/routes/genres.js`:

```javascript
const express = require('express');
const router = express.Router();

const genres = [ /* ... */ ];

router.get('/', (req, res) => {             // GET /api/genres
  res.send(genres);
});

router.get('/:id', (req, res) => {          // GET /api/genres/:id
  // ...
});

router.post('/', (req, res) => {            // POST /api/genres
  // ...
});

module.exports = router;
```

A router is a mini-app: it has `get`, `post`, `use`... but doesn't listen on a port. The paths are **relative**: `/` here, not `/api/genres`.

---

## Mounting routers

`src/app.js`:

```javascript
const express = require('express');
const genres = require('./routes/genres');
const home = require('./routes/home');

const app = express();
app.use(express.json());

app.use('/api/genres', genres);
app.use('/', home);

module.exports = app;
```

| Request | Router | Path inside the router |
|---|---|---|
| `GET /api/genres` | genres | `/` |
| `GET /api/genres/3` | genres | `/:id` |
| `GET /` | home | `/` |

The prefix is written **once**, in `app.js`. Renaming `/api/genres` to `/api/v2/genres` is a one-line change.

---

## A project layout

```
project/
├── config/                 settings per environment (page 4)
├── public/                 static files
├── src/
│   ├── app.js              builds the app: middleware + routers
│   ├── server.js           starts it: app.listen
│   ├── middleware/
│   │   ├── logger.js
│   │   └── validate.js
│   ├── routes/
│   │   ├── genres.js
│   │   └── home.js
│   └── models/             chapter 7
├── test/
├── views/                  templates
├── requests.http
├── .env.example
└── package.json
```

This is the layout of the labs from now on, and the one your final project is expected to have (P11). Where would you look for "which middleware runs on every request"? `app.js`. For "how does creating a genre work"? `routes/genres.js`.

---

## Templating with Pug

An API answers JSON. Sometimes you want a simple HTML page, for example a homepage that explains the API. A **template engine** fills in an HTML template with data.

```bash
npm i pug
```

```javascript
app.set('view engine', 'pug');                          // Express loads pug itself
app.set('views', path.join(__dirname, '..', 'views'));
```

`views/index.pug`:

```pug
html
  head
    title= title
  body
    h2= message
```

```javascript
router.get('/', (req, res) => {
  res.render('index', { title: config.get('name'), message: 'Welcome to Vivesbib' });
});
```

Pug uses indentation instead of closing tags; `=` inserts a value. Other engines (EJS, Handlebars) do the same with a different syntax. In a pure API you rarely need this, but lab 05 asks for one page (R6).

---

## In-class exercise

15 minutes. Start from your chapter 4 courses API (or the lab 04 starter).

1. Move all course routes to `src/routes/courses.js` with `express.Router()`, mounted on `/api/courses`.
2. Write `src/middleware/requestTimer.js`: it logs `GET /api/courses took 3 ms` for every request.
   Hint: remember `Date.now()` before `next()`, and log in `res.on('finish', () => { ... })`.
3. Replace the Joi lines in `POST` and `PUT` with the `validate(schema)` middleware from page 1.

Check with your `.http` file that every request still gives the same answer as before.

---

<!-- lab:lab05-middleware -->
## Lab 05: Middleware

Add middleware, configuration and templating to the Vivesbib API and split it into route modules.

This lab continues where lab04-express-api ended; the starter contains a working version of that lab.

- **Starter template:** [MilanVives/node-lab-05-middleware](https://github.com/MilanVives/node-lab-05-middleware)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: A custom logger middleware runs on every request | 2 |
| R2: Genres can be created from form data | 1 |
| R3: morgan logs only in development | 2 |
| R4: Static files are served from public/ | 1 |
| R5: Configuration comes from the config package | 2 |
| R6: The homepage is rendered with pug | 1 |
| R7: Routes live in src/routes | 1 |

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

1. In `routes/genres.js`, why is the path `'/:id'` and not `'/api/genres/:id'`?
2. You mount the genres router on `/api/genre` (no *s*). Which file do you change, and what happens to the tests?
3. Why does `server.js` stay a separate file, even now that `app.js` is small?

---

[← Environments & config](./04-environments-config.md) · [Chapter 5](./README.md) · [Next chapter: Asynchronous JavaScript →](../06-Async-JS/README.md)
