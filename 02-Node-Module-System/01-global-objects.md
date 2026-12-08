# Global Objects

---

## Available everywhere

Some objects and functions exist in every file, without importing anything:

```javascript
console.log('Hello');
console.error('Something went wrong');
console.table([{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }]);
```

Timers are global too, in the browser and in Node.js:

```javascript
const timer = setTimeout(() => console.log('after 2 seconds'), 2000);
clearTimeout(timer);                     // cancel it

const interval = setInterval(() => console.log('every second'), 1000);
setTimeout(() => clearInterval(interval), 5000);   // stop after 5 seconds
```

The complete list is in the [Node.js documentation: globals](https://nodejs.org/api/globals.html).

---

## `window` and `globalThis`

In the browser, globals hang on `window`. Node.js has no `window`; its global object is `globalThis` (older code uses `global`, the same object):

| Browser | Node.js |
|---|---|
| `window.console.log('x')` | `globalThis.console.log('x')` |
| `window.setTimeout(...)` | `globalThis.setTimeout(...)` |

`globalThis` works in both, which is why modern code uses it.

---

## The big difference: variables

In the browser, a `var` at the top level of a script becomes a property of `window`:

```javascript
var message = 'test';
console.log(window.message);    // 'test'
```

In Node.js it doesn't:

```javascript
var message = 'test';
console.log(globalThis.message);   // undefined
```

In Node.js, **every file has its own scope**. A variable declared in `app.js` doesn't exist in `logger.js`.

---

## Why that matters

In the browser, scripts share one global scope:

```javascript
// file1.js
function sayHello() { console.log('from file1'); }

// file2.js
function sayHello() { console.log('from file2'); }   // silently replaces the first one
```

With two files that's annoying. With two hundred files and a few libraries, it's unmanageable.

Node.js solves this with **modules**: every file is a module, everything in it is private, and you choose explicitly what another file may use. That's the rest of this chapter.

---

## Check yourself

1. You declare `const port = 3000;` in `server.js`. Can `app.js` use `port`? What would you have to do?
2. Why is it a good thing that a variable doesn't become global by accident?

---

[Chapter 2](./README.md) · [Next: The module system →](./02-module-system.md)
