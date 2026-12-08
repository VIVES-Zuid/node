# Semantic Versioning

---

## Major.Minor.Patch

```
5.2.1
│ │ └─ patch: bug fix, nothing else changes
│ └─── minor: new features, existing code keeps working
└───── major: breaking changes, your code may need changes
```

| From → to | Kind | Example | Safe? |
|---|---|---|---|
| 5.2.1 → 5.2.2 | Patch | A bug fixed | Yes |
| 5.2.1 → 5.3.0 | Minor | A new option added | Should be |
| 5.2.1 → 6.0.0 | Major | A function removed or renamed | Read the changelog first |

This is a promise by the package author, not a guarantee. That's why you test after every update.

---

## A real major version: Express 4 → 5

Express 5 (2024) is a major version. Some changes:

| Express 4 | Express 5 |
|---|---|
| `req.body` is `{}` without `express.json()` | `req.body` is `undefined` |
| Errors in `async` handlers crash or hang the request | Express catches them and calls the error handler (chapter 11) |
| `app.get('*', ...)` | `app.get('/*splat', ...)` |

Code written for Express 4 mostly works, but not always. That's exactly what the major number warns you about.

---

## Version ranges in package.json

```json
"dependencies": {
  "express": "^5.2.1",
  "mongoose": "~9.2.1",
  "lodash": "4.18.1"
}
```

| Notation | Allows | Example: may become |
|---|---|---|
| `^5.2.1` (caret: npm's default) | Minor and patch | 5.2.9, 5.9.0, **not** 6.0.0 |
| `~9.2.1` (tilde) | Patch only | 9.2.7, **not** 9.3.0 |
| `4.18.1` | Exactly this version | only 4.18.1 |
| `*` | Anything | Don't |

---

## `package-lock.json`

`^5.2.1` is a **range**. Without anything else, two people running `npm install` a month apart could get different versions.

`package-lock.json` records the **exact** version of every installed package, including the dependencies of dependencies:

| | `package.json` | `package-lock.json` |
|---|---|---|
| Contains | What you **allow** (`^5.2.1`) | What is **installed** (`5.2.1`, with a checksum) |
| Written by | You (and `npm i <pkg>`) | npm, never by hand |
| Commit to Git? | Yes | **Yes** |

```bash
npm ci      # install exactly what package-lock.json says (CI servers, deployment)
```

---

## Look it up

```bash
npm list                        # installed versions in this project
npm view mongoose version       # latest version on the registry
npm view mongoose versions      # every published version
npm view mongoose dependencies  # what it depends on
```

---

## Check yourself

1. Your `package.json` says `"express": "^5.0.0"`. Express 5.4.0 and 6.0.0 are out. Which one does `npm update` install?
2. Why do you commit `package-lock.json`, but not `node_modules`?
3. A package goes from 2.9.0 to 3.0.0. What do you do before updating?

---

[← Installing packages](./03-installing-packages.md) · [Chapter 3](./README.md) · [Next: Managing dependencies →](./05-managing-dependencies.md)
