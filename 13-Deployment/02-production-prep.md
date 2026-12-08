# Production Prep

---

## Configuration from the environment

Everything that differs between your laptop and the server comes from **environment variables**. The Vivesbib API already does this:

| Variable | Read in | Local | Production |
|---|---|---|---|
| `PORT` | `server.js` | Not set: `3000` | Set by the host |
| `MONGODB_URI` | `server.js` | Not set: `mongodb://localhost/vivesbib` | Your Atlas connection string |
| `vivesbib_jwtPrivateKey` | `config` (chapter 10) | `export` or `.env` | A long random secret |
| `NODE_ENV` | Express, `config`, your error middleware | `development` | `production` |

```javascript
const uri = process.env.MONGODB_URI || 'mongodb://localhost/vivesbib';
const port = process.env.PORT || 3000;
```

A hard-coded `app.listen(3000)` works on your laptop and fails on Render: the platform decides the port.

Generate a real secret instead of `mySecureKey`:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

---

## Never in Git

```gitignore
node_modules/
.env
```

| Mistake | Consequence |
|---|---|
| `.env` committed | Your database password and JWT key are public: **change both**, deleting the file afterwards isn't enough, Git keeps history |
| Connection string in `server.js` | The same, and it's harder to spot |
| Secrets in `config/default.json` | The same: `config` files are in Git |

Bots scan public GitHub repositories for secrets within minutes of a push.

---

## `NODE_ENV=production`

| Changes | Where |
|---|---|
| `config` loads `config/production.json` | Chapter 5 |
| `app.get('env') === 'development'` is false: morgan off | Chapter 5 |
| 500 errors say `Something went wrong.`, no stack | Chapter 11 |
| Express caches view templates | Pug |

And install only what's needed to run:

```bash
npm ci --omit=dev       # exact versions from package-lock.json, no devDependencies
```

`package.json` needs a `start` script, and can state which Node.js version it needs:

```json
"scripts": { "start": "node src/server.js" },
"engines": { "node": ">=22" }
```

---

## A health check: `/health`

Platforms and monitoring tools call a URL regularly to see whether your app is alive. Lab 13, R1:

```javascript
// src/routes/health.js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
  res.send({ status: 'ok' });
});

module.exports = router;
```

```javascript
// src/app.js: before notFound
app.use('/health', require('./routes/health'));
```

No database query, no authentication: it must answer fast, also when nothing else works. (A more complete version also reports whether `mongoose.connection.readyState` is `1`, connected.)

---

## Graceful shutdown

When you deploy a new version, the platform sends the old process the signal `SIGTERM`. Finish what's running, then stop:

```javascript
// src/server.js
const server = app.listen(port, () => console.log(`Listening on port ${port}...`));

process.on('SIGTERM', async () => {
  console.log('SIGTERM received, shutting down...');
  server.close();               // no new requests
  await mongoose.disconnect();  // close the database connection
  process.exit(0);
});
```

Without it, requests in progress during a deploy are cut off. Nice to have, not required in lab 13.

---

## Checklist before deploying

| | |
|---|---|
| `npm start` works locally, with `NODE_ENV=production` | |
| `npm test` passes | |
| The port comes from `process.env.PORT` | |
| No secrets in the code or in Git; `.env` in `.gitignore` | |
| `server.js` stops with a clear message when a variable is missing | |
| `/health` answers `{ "status": "ok" }` | |
| `helmet` is on (chapter 5) | |

---

## Check yourself

1. Your app works locally but Render says "no open ports detected". What's the most likely cause?
2. Why should `/health` not query the database or require a token?
3. You committed `.env` yesterday and removed it today. Are your secrets safe?

---

[← Introduction](./01-introduction.md) · [Chapter 13](./01-introduction.md) · [Next: Linux VM →](./03-linux-vm.md)
