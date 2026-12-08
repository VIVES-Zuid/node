# Creating Modules

---

## A logger module

`logger.js`:

```javascript
const url = 'http://mylogger.io/log';

function log(message) {
  // in reality: send an HTTP request to url
  console.log(message);
}

module.exports.log = log;
```

`url` stays private: it's an **implementation detail**. Only `log` is part of the module's public API. Export what others need, nothing more.

---

## Using it: `require`

`app.js`:

```javascript
const logger = require('./logger');

console.log(logger);     // { log: [Function: log] }
logger.log('message');   // message
```

- `require()` returns the `module.exports` of the other file.
- `./` means "a file in this folder". Without it, Node.js looks for a built-in module or a package in `node_modules`.
- The `.js` extension is optional.

Use `const` for a `require`: reassigning `logger` by accident then fails immediately with `TypeError: Assignment to constant variable`, instead of breaking later, somewhere else.

---

## Three export patterns

| Pattern | Export | Use |
|---|---|---|
| An object with functions | `module.exports = { add, subtract };` | `const calc = require('./calculator');`<br>`calc.add(2, 3)` |
| One function | `module.exports = log;` | `const log = require('./logger');`<br>`log('message')` |
| A class | `module.exports = Logger;` | `const Logger = require('./logger');`<br>`const logger = new Logger();` |

Choose by what the module **is**: a set of helpers, one action, or a type of object.

Lab 02 uses the first pattern for `calculator.js` and the third for `printer.js`.

---

## `exports` vs `module.exports`

The wrapper gives you `exports` as a shortcut. It's a **reference** to `module.exports`:

```javascript
exports.log = log;           // works: adds a property to module.exports
module.exports.log = log;    // same thing

exports = log;               // does NOT work: exports now points elsewhere,
                             // module.exports is still {}
module.exports = log;        // works
```

`require` always returns `module.exports`. When in doubt, write `module.exports`.

---

## Built-in modules: the `node:` prefix

```javascript
const path = require('node:path');
const fs = require('node:fs');
```

`node:path` and `path` load the same module. The prefix makes it clear that it's built into Node.js and not a package from npm. The lab templates use it.

---

## Another syntax: ES modules

Modern JavaScript has its own module syntax, which you know from the front end:

| | CommonJS | ES modules |
|---|---|---|
| Import | `const fs = require('node:fs');` | `import fs from 'node:fs';` |
| Export | `module.exports = { add };` | `export { add };` or `export function add() {}` |
| In Node.js | Default for `.js` files | `.mjs` files, or `"type": "module"` in `package.json` |

This course uses **CommonJS** (`require`), like most Express code you'll find. Lab 12 uses ES modules, so you'll see both. Don't mix them in one file.

---

## Check yourself

1. Why do we export `log` but not `url`?
2. A classmate writes `exports = { add, subtract };` and gets `{}` when requiring it. Explain why, using the module wrapper.
3. What's the difference between `require('./logger')` and `require('logger')`?

---

[← The module system](./02-module-system.md) · [Chapter 2](./README.md) · [Next: Built-in modules →](./04-builtin-modules.md)
