# Installing Packages

---

## Install lodash

[lodash](https://www.npmjs.com/package/lodash) is a library of small helper functions. Lab 03 uses it.

```bash
npm i lodash
```

```
added 1 package, and audited 2 packages in 1s
found 0 vulnerabilities
```

Three things changed:

| What | Why |
|---|---|
| `package.json` got `"dependencies": { "lodash": "^4.18.1" }` | So `npm install` on another machine installs it too |
| A folder `node_modules/lodash/` | The code of the package |
| A file `package-lock.json` | The **exact** versions that were installed (page 4) |

---

## Use it

```javascript
const _ = require('lodash');

_.round(3.14159, 2);   // 3.14
_.round(1.005, 2);     // 1.01
_.chunk([1, 2, 3, 4, 5], 2);    // [[1, 2], [3, 4], [5]]
_.pick({ name: 'Ann', password: 'x' }, ['name']);   // { name: 'Ann' }
```

Why not `Math.round(1.005 * 100) / 100`? Try it: it gives `1`, because `1.005` can't be stored exactly as a floating-point number. lodash handles that for you. That's the point of a package: someone already solved the annoying edge cases.

You'll meet `_.pick` again in chapter 10: to send a user back **without** their password.

---

## Something more fun: sentiment

```bash
npm i sentiment
```

```javascript
const Sentiment = require('sentiment');
const sentiment = new Sentiment();

console.log(sentiment.analyze('This course is amazing and I love Node.js!').score);  // 7
console.log(sentiment.analyze('This is terrible and boring.').score);               // -6
console.log(sentiment.analyze('The sky is blue.').score);                           // 0
```

It works with a word list: every word has a score (`amazing` +4, `love` +3, `terrible` -3...), and the result is the sum. No AI, no API key: just a package someone published.

---

## How `require` finds a package

```javascript
require('node:fs');      // 1. a built-in module
require('./logger');     // 2. a file, relative to this file (starts with ./ or ../)
require('lodash');       // 3. a package in node_modules
```

For a package, Node.js looks in `./node_modules`, then `../node_modules`, and so on up to the root: the `paths` list you saw in `module` in chapter 2.

It then reads `node_modules/lodash/package.json` and loads the file named in `main`.

---

## Inside `node_modules`

```bash
npm i mongoose
ls node_modules
```

You asked for **one** package, but `node_modules` contains dozens: mongoose has its own dependencies (`mongodb`, `bson`...), and those have dependencies too.

```bash
npm list            # your direct dependencies
npm list --all      # the whole tree
```

npm installs everything as flat as possible in one `node_modules` folder, so a package used by five others is installed only once.

---

## Exercise

5 minutes:

1. Create a new project and install `mongoose`.
2. Which version was installed? Check in `package.json` **and** with `npm list`.
3. Open `node_modules/mongoose/package.json`. Which packages does mongoose depend on?
4. How many folders are in `node_modules`? (`ls node_modules | wc -l`, or count in VS Code)

---

## Check yourself

1. Why does `_.round(1.005, 2)` give `1.01` while `Math.round(1.005 * 100) / 100` gives `1`?
2. `require('Lodash')` fails on Linux but works on your Mac. Why?
3. You delete the `node_modules` folder. What do you lose, and how do you get it back?

---

[← package.json](./02-package-json.md) · [Chapter 3](./README.md) · [Next: Semantic versioning →](./04-semantic-versioning.md)
