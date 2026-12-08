# Environments & Configuration

---

## One app, several environments

| Environment | Where | Example differences |
|---|---|---|
| **development** | Your laptop | Verbose logging, local database, stack traces in errors |
| **test** | `npm test`, the autograder | A separate test database that gets wiped |
| **production** | The server | Real database, minimal logging, no internal details in errors |

The code is the same everywhere. What changes is **configuration**: database URL, log level, secrets. The environment variable `NODE_ENV` says which one you're in.

---

## Setting `NODE_ENV`

```javascript
console.log(`NODE_ENV: ${process.env.NODE_ENV}`);   // undefined when not set
console.log(`app: ${app.get('env')}`);              // 'development' when not set
```

| Shell | Command |
|---|---|
| macOS / Linux | `NODE_ENV=production npm start` |
| PowerShell | `$env:NODE_ENV="production"; npm start` |
| Windows CMD | `set NODE_ENV=production`, then `npm start` |

On a hosting platform you set it in the dashboard (chapter 13). Lab 13 asks for `NODE_ENV=production`.

---

## The `config` package

Instead of `if (env === 'production') ... else ...` everywhere, put settings in files per environment:

```bash
npm i config
```

```
config/
├── default.json                       settings for every environment
├── development.json                   overrides when NODE_ENV=development
├── production.json                    overrides when NODE_ENV=production
└── custom-environment-variables.json  settings that come from environment variables
```

`config/default.json`:

```json
{ "name": "Vivesbib", "db": { "version": "default" } }
```

`config/development.json`:

```json
{ "name": "Vivesbib (dev)", "db": { "version": "development" } }
```

```javascript
const config = require('config');

config.get('name');         // 'Vivesbib (dev)' in development, 'Vivesbib' otherwise
config.get('db.version');   // 'development'
```

`config` loads `default.json` and **merges** the file of the current environment on top of it.

---

## Secrets never go in a file in Git

A password in `config/production.json` ends up on GitHub, in every clone and in the Git history forever. Even after you delete it, it's still in old commits.

Secrets come from **environment variables**. `config` can map them:

`config/custom-environment-variables.json`:

```json
{ "db": { "password": "vivesbib_db_password" } }
```

```bash
export vivesbib_db_password=s3cret      # PowerShell: $env:vivesbib_db_password="s3cret"
npm start
```

```javascript
config.get('db.password');   // 's3cret': read from the environment variable
```

The file in Git contains only the **name** of the variable, never the value. The prefix `vivesbib_` avoids clashes with other apps on the same machine.

---

## A `.env` file for your own laptop

Typing `export ...` in every new terminal gets old. Put your local values in a `.env` file:

```
# .env: never commit this file
vivesbib_db_password=s3cret
vivesbib_jwtPrivateKey=a-long-random-string
```

Node.js (v20.6 and later) can load it itself:

```json
"scripts": {
  "dev": "node --watch --env-file=.env src/server.js"
}
```

| File | In Git? | Contains |
|---|---|---|
| `.env` | **No**: in `.gitignore` | Your real local values |
| `.env.example` | Yes | The variable **names**, with fake values, so others know what to set |

You'll also see the package `dotenv` (`require('dotenv').config()`) in many projects: it does the same. Your final project template has a `.env.example` (P11; committing secrets costs 2 points, H4).

---

## Check yourself

1. Where does `config.get('db.password')` get its value from, and why is that safe to commit?
2. You accidentally committed `.env` with a real password, then deleted it in the next commit. Is the password safe? What should you do?
3. `config.get('name')` returns `'Vivesbib'` while you expected the development value. What's the likely cause?

---

[← Third-party middleware](./03-third-party-middleware.md) · [Chapter 5](./README.md) · [Next: Templating & structure →](./05-templating-structure.md)
