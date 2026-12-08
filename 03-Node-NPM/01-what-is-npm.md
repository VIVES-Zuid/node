# What is npm?

---

## Two things with one name

| | npm the **tool** | npm the **registry** |
|---|---|---|
| What | A command in your terminal | A website with millions of packages: [npmjs.com](https://www.npmjs.com/) |
| Does | Installs, updates and removes packages, runs scripts, publishes | Stores every published version of every package |
| You use it | `npm install express` | Search a package, read its README, check who maintains it |

The npm tool comes with Node.js:

```bash
npm --version
```

---

## What's on the registry

Anyone can publish a package. You'll use a handful in this course:

| Package | What for | Chapter |
|---|---|---|
| `express` | Web framework | 4 |
| `joi` | Input validation | 4 |
| `config`, `morgan` | Configuration, request logging | 5 |
| `mongoose` | MongoDB | 7 |
| `bcrypt`, `jsonwebtoken`, `lodash` | Passwords, tokens, helpers | 10 |
| `supertest` | Testing an API | 12 |

"Anyone can publish" is also a risk: see [page 5](./05-managing-dependencies.md).

---

## The commands you need

| Command | Short | Does |
|---|---|---|
| `npm init -y` | | Create `package.json` |
| `npm install express` | `npm i express` | Install a package and add it to `package.json` |
| `npm install` | `npm i` | Install everything `package.json` lists (after a `git clone`) |
| `npm i -D supertest` | | Install a dev dependency (page 5) |
| `npm uninstall express` | `npm un express` | Remove a package |
| `npm run dev` | | Run the script `dev` from `package.json` |
| `npm test` | `npm t` | Run the script `test` |
| `npm outdated` | | Show packages with newer versions |
| `npm view express` | | Information about a package on the registry |

The pattern is always the same: `npm <command> <package>@<version>`, for example `npm i express@5`.

---

## Global packages

`-g` installs a package for your whole computer instead of for one project:

```bash
npm i -g npm@latest      # update npm itself
npm -g list --depth=0    # what's installed globally?
```

Only use `-g` for **command-line tools** you use in many projects. Everything your app needs at runtime goes in the project, so that `npm install` on another machine, or on a server, gets it too.

> **macOS/Linux:** if `npm i -g` fails with `EACCES`, don't fix it with `sudo`. Install Node.js with nvm or Homebrew (chapter 1); then global installs work without extra rights.

---

## Check yourself

1. Why should `express` never be installed with `-g`?
2. You clone a classmate's project and `node index.js` says `Cannot find module 'express'`. What did you forget?

---

[Chapter 3](./README.md) · [Next: package.json →](./02-package-json.md)
