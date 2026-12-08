# package.json

---

## The ID card of your project

```bash
mkdir npm-demo && cd npm-demo
npm init -y
```

`-y` accepts all defaults (without it, npm asks a question per field). Result:

```json
{
  "name": "npm-demo",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "license": "ISC"
}
```

Every project that uses npm has one. It's a plain JSON file: edit it by hand when you need to.

---

## The fields that matter

A `package.json` like the one in your labs:

```json
{
  "name": "node-lab-04-express-api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test \"test/**/*.test.js\""
  },
  "dependencies": {
    "express": "^5.3.0",
    "joi": "^18.2.9"
  },
  "devDependencies": {
    "supertest": "^7.3.1"
  }
}
```

| Field | Meaning |
|---|---|
| `name`, `version` | Required to publish; lowercase, no spaces |
| `private: true` | npm refuses to publish it by accident |
| `main` | The file others get when they `require` your package |
| `scripts` | Commands you run with `npm run <name>` |
| `dependencies` | Packages your app needs to **run** |
| `devDependencies` | Packages you only need to **develop** (tests, tools) |

---

## npm scripts

Scripts give every project the same commands, whatever is behind them:

| You type | npm runs |
|---|---|
| `npm start` | `node src/server.js` |
| `npm run dev` | `node --watch src/server.js` |
| `npm test` | `node --test "test/**/*.test.js"` |

`start` and `test` are special: you can leave out `run`. All others need `npm run <name>`.

Why bother? A hosting platform runs `npm start`, a teammate runs `npm test`, and neither needs to know which file starts your app. Your final project is started exactly like that (H3: "the app starts from a clean clone with the documented steps").

---

## Aside: `const`, `let` and `var`

You'll see all three in code on the internet. In this course:

| | Reassign? | Scope | Use |
|---|---|---|---|
| `const` | No | Block `{ }` | **Default**: `require`, functions, objects, arrays |
| `let` | Yes | Block `{ }` | Counters, values that really change |
| `var` | Yes | Whole function | Don't: old JavaScript |

```javascript
const courses = [];
courses.push({ id: 1 });   // allowed: the array changes, the variable doesn't
courses = [];              // TypeError: Assignment to constant variable
```

`const` means the **variable** can't point to something else, not that the object is frozen.

---

## Check yourself

1. What's the difference between `npm start` and `npm run dev` in a lab template, and when do you use which?
2. Why does a hosting platform want a `start` script instead of `node src/server.js`?

---

[← What is npm?](./01-what-is-npm.md) · [Chapter 3](./README.md) · [Next: Installing packages →](./03-installing-packages.md)
