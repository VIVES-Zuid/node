# The Module System

---

## Every file is a module

- Everything you declare in a file is **private** to that file.
- You make something public by **exporting** it.
- Another file uses it by **requiring** it.
- The file you start with `node app.js` is the **main module**.

In OOP terms: a module is like a class where everything is `private`, except what you export.

---

## The `module` object

Every file has its own `module` object. Look at it:

```javascript
// test.js
console.log(module);
```

```
{
  id: '.',
  path: '/Users/you/first-app',
  exports: {},
  filename: '/Users/you/first-app/test.js',
  loaded: false,
  children: [],
  paths: [ '/Users/you/first-app/node_modules', '/Users/you/node_modules', ... ]
}
```

| Property | Meaning |
|---|---|
| `id` | `'.'` for the main module |
| `exports` | What this file makes public: empty to start with |
| `filename` | The full path of this file |
| `paths` | Where `require` looks for packages (`node_modules`, chapter 3) |

`module` is **not** global: `globalThis.module` is `undefined`. Every file gets its own.

---

## How Node.js keeps a file private

Before running a file, Node.js wraps your code in a function:

```javascript
(function (exports, require, module, __filename, __dirname) {
  // your code
  var message = 'test';
});
```

That explains a lot at once:

| Question | Answer |
|---|---|
| Why are my variables private? | They're local variables of that function |
| Where does `require` come from? | It's a parameter of the function |
| Why does every file have its own `module`? | Each file gets its own call, with its own `module` |
| What are `__filename` and `__dirname`? | Parameters too: the path of this file, and of its folder |

---

## `__filename` and `__dirname`

```javascript
console.log(__filename);   // /Users/you/first-app/test.js
console.log(__dirname);    // /Users/you/first-app
```

You'll use `__dirname` to build paths that work wherever the app is started from:

```javascript
const path = require('node:path');
const publicFolder = path.join(__dirname, '..', 'public');   // lab 05 does exactly this
```

`process.cwd()` is different: it's the folder you **started** `node` from, not the folder of the file.

---

## Try it

```javascript
// test.js
console.log('id:', module.id);
console.log('file:', __filename);
console.log('folder:', __dirname);
console.log('cwd:', process.cwd());
console.log('exports:', module.exports);
```

Run it once from its own folder, and once from the parent folder (`node first-app/test.js`). Which values change, and which don't?

---

## Check yourself

1. Explain, with the module wrapper, why `require` works in every file even though it isn't global.
2. When would `__dirname` and `process.cwd()` give a different result?

---

[← Global objects](./01-global-objects.md) · [Chapter 2](./README.md) · [Next: Creating modules →](./03-creating-modules.md)
