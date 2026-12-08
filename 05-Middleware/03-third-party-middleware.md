# Third-party Middleware

---

## Middleware from npm

The [Express website](https://expressjs.com/en/resources/middleware.html) lists dozens of middleware packages. Two you'll use:

| Package | Does |
|---|---|
| `helmet` | Sets HTTP headers that protect against common attacks |
| `morgan` | Logs every request in one line |

Every middleware runs on **every** request it applies to. Install what you need, not everything that looks useful.

---

## `helmet`

```bash
npm i helmet
```

```javascript
const helmet = require('helmet');
app.use(helmet());
```

Compare the response headers before and after in REST Client:

| Header | Protects against |
|---|---|
| `X-Powered-By: Express` (removed) | Telling attackers which framework and version you run |
| `Content-Security-Policy` | Injected scripts in HTML pages |
| `Strict-Transport-Security` | Downgrading HTTPS to HTTP |
| `X-Content-Type-Options: nosniff` | The browser guessing a different file type |

One line, no downside for an API. Use it in your final project.

---

## `morgan`

```bash
npm i morgan
```

```javascript
const morgan = require('morgan');
app.use(morgan('tiny'));
```

```
GET /api/genres 200 87 - 2.301 ms
POST /api/genres 400 41 - 0.912 ms
```

method, URL, status, size, time: one line per request.

| Format | Output |
|---|---|
| `tiny` | The minimum, as above |
| `dev` | Like `tiny`, with colours per status code |
| `combined` | Standard Apache format, with IP address and browser: for production log files |

---

## Logging costs something

Every log line is work and disk space. On a busy server, you log differently than on your laptop:

```javascript
if (app.get('env') === 'development') {
  app.use(morgan('tiny'));
  console.log('Morgan enabled...');
}
```

`app.get('env')` returns `process.env.NODE_ENV`, or `'development'` when it isn't set. The next page is about exactly that. Lab 05 asks for morgan in development only (R3).

---

## Check yourself

1. Why does removing `X-Powered-By` make your API a bit safer, even though it doesn't fix any bug?
2. You start the app with `NODE_ENV=production npm start`. Does morgan log? And with plain `npm start`?

---

[← Built-in middleware](./02-builtin-middleware.md) · [Chapter 5](./README.md) · [Next: Environments & config →](./04-environments-config.md)
