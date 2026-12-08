# Managing Dependencies

---

## What is outdated?

```bash
npm outdated
```

```
Package   Current  Wanted  Latest  Location
mongoose  8.9.0    8.18.2  9.13.2  node_modules/mongoose
lodash    4.17.21  4.18.1  4.18.1  node_modules/lodash
```

| Column | Meaning |
|---|---|
| Current | What's installed |
| Wanted | The newest version your range in `package.json` allows |
| Latest | The newest version on the registry |

---

## Updating

| Goal | Command | Changes `package.json`? |
|---|---|---|
| Everything up to *Wanted* (minor and patch) | `npm update` | Only the lock file |
| One package to the latest major | `npm i mongoose@latest` | Yes: `^9.13.2` |
| A specific (older) version | `npm i mongoose@8.9.0` | Yes |
| Remove a package | `npm un mongoose` | Yes |

After a **major** update: read the migration guide of the package, run your tests, and try your app.

---

## Dev dependencies

Some packages are only needed while you develop or test:

```bash
npm i -D supertest
```

```json
"devDependencies": {
  "supertest": "^7.3.1"
}
```

| `dependencies` | `devDependencies` |
|---|---|
| Needed to **run** the app | Needed to **develop** or **test** it |
| express, mongoose, joi | supertest, eslint |
| Installed on the server | Not installed with `npm ci --omit=dev` |

Put a package in the wrong list, and it either crashes in production (missing) or makes the server install more than it needs.

---

## Never commit `node_modules`

`node_modules` can be hundreds of megabytes and tens of thousands of files, and it can be rebuilt from `package.json` and `package-lock.json` with one command.

`.gitignore`:

```
node_modules/
.env
```

Already committed it by accident?

```bash
git rm -r --cached node_modules
git commit -m "Remove node_modules from the repository"
```

Lab 03 checks this (R4), and in the final project it costs a point (H5).

---

## Is this package safe?

Every package you install runs code on your machine and on your server, with all your rights. Before `npm i something`:

| Check | Where |
|---|---|
| Is the name **exactly** right? (`expres`, `lodahs` and `mongose` have been used for malware) | The command you typed |
| Weekly downloads, last publish date | npmjs.com |
| Who maintains it, is the repository active? | The GitHub link on npmjs.com |
| Do you really need it, or is it three lines of code? | Your own judgement |

```bash
npm audit          # known vulnerabilities in your dependencies
npm audit fix      # update to versions without them, where possible
```

AI assistants sometimes suggest packages that **don't exist**. Attackers publish packages under those invented names. Always check a suggested package on npmjs.com before installing it.

---

## Check yourself

1. `supertest` is in `dependencies` instead of `devDependencies`. What's the consequence?
2. `npm audit` reports a vulnerability in a dependency of a dependency. What can you do?
3. You cloned your project on a new laptop. Which two commands get it running?

---

[← Semantic versioning](./04-semantic-versioning.md) · [Chapter 3](./README.md) · [Next: Publishing packages →](./06-publishing-packages.md)
