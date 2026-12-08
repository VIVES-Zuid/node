# Built-in Modules

---

## Modules that come with Node.js

No installation needed. A selection:

| Module | For |
|---|---|
| `path` | Building and splitting file paths |
| `os` | Information about the operating system |
| `fs` | Reading and writing files and folders |
| `events` | Emitting and listening to events (page 5) |
| `http` | Web servers (page 6) |
| `crypto` | Hashing, random values, encryption |

Everything is in the [Node.js API documentation](https://nodejs.org/docs/latest/api/). Get used to reading it: you may use it in the oral defense.

---

## `path`

```javascript
const path = require('node:path');

path.parse(__filename);
// { root: '/', dir: '/Users/you/app', base: 'test.js', ext: '.js', name: 'test' }

path.join('/users', 'you', 'file.txt');   // '/users/you/file.txt'
path.basename('/users/you/file.txt');     // 'file.txt'
path.extname('/users/you/file.txt');      // '.txt'
```

Why not just `'/users' + '/' + 'file.txt'`? Windows uses `\`, macOS and Linux use `/`. `path.join` uses the right one, and cleans up double slashes and `..`.

---

## `os`

```javascript
const os = require('node:os');

console.log(`Total memory: ${os.totalmem()} bytes`);
console.log(`Free memory: ${os.freemem()} bytes`);
console.log(`OS type: ${os.type()}`);        // 'Darwin', 'Linux' or 'Windows_NT'
console.log(`Uptime: ${os.uptime()} seconds`);
```

This is impossible in a browser: a web page may not know how much memory your computer has. Node.js runs **on** the machine, so it can.

---

## `fs`: two versions of almost everything

```javascript
const fs = require('node:fs');

// Synchronous: waits until it's done
const files = fs.readdirSync('./');
console.log(files);

// Asynchronous: hands the work off and calls you back
fs.readdir('./', (err, files) => {
  if (err) return console.log('Error', err);
  console.log('Result', files);
});
```

| | `readdirSync` | `readdir` |
|---|---|---|
| Returns | The result | Nothing: the result comes in the callback |
| Blocks the thread | **Yes** | No |
| Errors | Thrown: use `try/catch` | First parameter of the callback: `err` |

---

## When is sync OK?

Remember the single thread from chapter 1: while `readdirSync` runs, **no other request** gets an answer.

| Situation | Sync? |
|---|---|
| A script that runs once (`node build.js`) | Fine |
| Reading a config file when the server **starts** | Fine |
| Inside a request handler of a busy server | Avoid: use the async version |

Lab 02 uses `readdirSync` in a request handler to keep it simple. In chapter 6 you'll write the async version with `await`:

```javascript
const fs = require('node:fs/promises');
const files = await fs.readdir('./');
```

---

## The error-first callback

Every async function of `fs` follows the same convention: the callback's **first** parameter is the error.

```javascript
fs.readFile('data.json', 'utf8', (err, data) => {
  if (err) {
    console.error('Could not read the file:', err.message);
    return;
  }
  console.log(data);
});
```

Either `err` is set, or `data` is: never both. Always check `err` first. Many older Node.js libraries follow this pattern; in chapter 6 you'll see how promises replace it.

---

## Check yourself

1. Why does `path.join(__dirname, 'public')` work on Windows and macOS, and `__dirname + '/public'` maybe not?
2. A route handler reads a 500 MB log file with `readFileSync`. What do the other users notice?
3. What happens if you forget the `return` after `console.error(...)` in the callback above?

---

[← Creating modules](./03-creating-modules.md) · [Chapter 2](./README.md) · [Next: Events →](./05-events.md)
