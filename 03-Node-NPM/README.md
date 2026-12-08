# Chapter 3: Node Package Manager (npm)

How to use other people's code safely: installing packages, `package.json`, version numbers, and publishing a package of your own.

---

## What you'll be able to do

- Create a project with `package.json` and install packages
- Explain what `node_modules` and `package-lock.json` are, and why only one of them goes into Git
- Read a version range such as `^5.2.1`, and update packages without breaking your app
- Run your app and tests with npm scripts
- Judge whether a package is safe to install, and publish one yourself

---

## In class (session 2, after chapter 2 pages 4–6)

| Time | What |
|---|---|
| 1:10–1:35 | Pages 1–3, live: a new project, `lodash`, `node_modules`, scripts |
| 1:35–1:50 | Pages 4–5: versions, updating, what goes into Git |
| 1:50–1:55 | Page 6 shown briefly: publishing is optional and done at home |
| 1:55–2:00 | What to do at home |

At home: labs 02 and 03. Accept your final project and fill in your domain (step 2 of the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | [What is npm?](./01-what-is-npm.md) | The tool and the registry, commands |
| 2 | [package.json](./02-package-json.md) | Creating it, the fields, npm scripts |
| 3 | [Installing packages](./03-installing-packages.md) | `npm i`, `node_modules`, how `require` finds a package |
| 4 | [Semantic versioning](./04-semantic-versioning.md) | Major.minor.patch, `^` and `~`, `package-lock.json` |
| 5 | [Managing dependencies](./05-managing-dependencies.md) | Updating, dev dependencies, `.gitignore`, security |
| 6 | [Publishing packages](./06-publishing-packages.md) | Your own package on npmjs.com · **Lab 03** |

---

[Course home](../README.md) · [← Chapter 2](../02-Node-Module-System/README.md) · [Start: What is npm? →](./01-what-is-npm.md)
