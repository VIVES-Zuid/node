# Built-in Middleware

---

## Three middleware that come with Express

| Middleware | Reads | Puts it in |
|---|---|---|
| `express.json()` | A JSON body: `{"name":"Comedy"}` | `req.body` |
| `express.urlencoded({ extended: true })` | A form body: `name=Comedy` | `req.body` |
| `express.static('public')` | — | Serves files from a folder |

```javascript
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static(path.join(__dirname, '..', 'public')));
```

---

## `express.urlencoded()`: form data

An HTML form sends its data as `key=value&key=value`, not as JSON:

```http
### Create a genre from form data
POST http://localhost:3000/api/genres
Content-Type: application/x-www-form-urlencoded

name=Comedy
```

Without `express.urlencoded()`, `req.body` stays `undefined` for this request. With it, `req.body` is `{ name: 'Comedy' }`, exactly as with JSON. Your route doesn't need to know which format the client used.

`extended: true` allows nested objects (`user[name]=Ann` → `{ user: { name: 'Ann' } }`). Lab 05 asks for it (R2).

---

## The `Content-Type` decides

Each body parser only reads requests with **its** content type:

| Request has `Content-Type` | `express.json()` | `express.urlencoded()` |
|---|---|---|
| `application/json` | reads it | skips it |
| `application/x-www-form-urlencoded` | skips it | reads it |
| missing | skips it | skips it |

That's why a `.http` request without `Content-Type: application/json` gives you `undefined` in `req.body`, even though the JSON is right there.

---

## `express.static()`: files from a folder

```
project/
├── public/
│   ├── public.txt
│   ├── css/style.css
│   └── images/logo.png
└── src/
    └── app.js
```

```javascript
const path = require('node:path');
app.use(express.static(path.join(__dirname, '..', 'public')));
```

| URL | File |
|---|---|
| `/public.txt` | `public/public.txt` |
| `/css/style.css` | `public/css/style.css` |

The folder name is **not** in the URL. Want a prefix? `app.use('/static', express.static(...))` → `/static/public.txt`.

---

## Why `path.join(__dirname, ...)`?

```javascript
app.use(express.static('public'));                                 // relative to process.cwd()
app.use(express.static(path.join(__dirname, '..', 'public')));     // relative to this file
```

The first version works when you start the app from the project folder, and breaks when the tests, a hosting platform or a colleague start it from somewhere else. Remember `__dirname` vs `process.cwd()` from chapter 2.

---

## Check yourself

1. A form posts `name=Comedy` and your route gets `req.body === undefined`. Name two possible causes.
2. `public/index.html` exists. What does `GET /` return when `express.static` is registered **before** your `/` route? And after it?

---

[← Middleware basics](./01-middleware-basics.md) · [Chapter 5](./README.md) · [Next: Third-party middleware →](./03-third-party-middleware.md)
