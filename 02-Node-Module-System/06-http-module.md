# The `http` Module

---

## A server is an EventEmitter

```javascript
const http = require('node:http');

const server = http.createServer();

server.on('connection', () => {
  console.log('New connection...');
});

server.listen(3000, () => console.log('Listening on port 3000...'));
```

Open `http://localhost:3000` in the browser: the terminal prints `New connection...`.

`http.Server` extends `net.Server`, which extends `EventEmitter`. Everything from page 5 applies: `connection`, `request` and `close` are just events.

---

## Handling requests

Usually you pass a function to `createServer`. Node.js calls it for every request, with two objects:

```javascript
const server = http.createServer((req, res) => {
  if (req.url === '/') {
    res.end('Hello World');
    return;
  }
  if (req.url === '/api/courses') {
    res.setHeader('Content-Type', 'application/json');
    res.end(JSON.stringify([1, 2, 3]));
    return;
  }
  res.statusCode = 404;
  res.end('Not found');
});
```

| `req`: the request | `res`: your answer |
|---|---|
| `req.url`: `'/api/courses'` | `res.statusCode = 404` |
| `req.method`: `'GET'`, `'POST'`... | `res.setHeader(name, value)` |
| `req.headers` | `res.end(body)`: send and finish |

Always finish with `res.end()`. Without it, the browser keeps waiting until it times out.

---

## Starting the server only when you run the file

Lab 02's `webserver.js` ends like this:

```javascript
if (require.main === module) {
  server.listen(4000, () => console.log('Listening on http://localhost:4000'));
}

module.exports = server;
```

| Started with | `require.main === module` | Result |
|---|---|---|
| `node webserver.js` | `true`: this file is the main module | The server listens on port 4000 |
| `require('./webserver')` from a test | `false` | Nothing listens; the test starts the server itself |

That's why the tests can start and stop your server without a port conflict. In chapter 4 you'll see the same idea as two files: `app.js` and `server.js`.

---

## A small JSON API

```javascript
const server = http.createServer((req, res) => {
  res.setHeader('Content-Type', 'application/json');

  if (req.method === 'GET' && req.url === '/api/users') {
    res.end(JSON.stringify([{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }]));
  } else if (req.method === 'GET' && req.url.startsWith('/api/users/')) {
    const id = parseInt(req.url.split('/')[3]);
    // ... find the user, 404 if not found
  } else {
    res.statusCode = 404;
    res.end(JSON.stringify({ error: 'Not found' }));
  }
});
```

It works. But look at what you have to do yourself: compare methods, split URLs, convert to JSON, set headers, and later read the body of a `POST` in chunks.

---

## Why Express?

| With `http` | With Express (chapter 4) |
|---|---|
| `if (req.method === 'GET' && req.url === '/api/users')` | `app.get('/api/users', ...)` |
| `req.url.split('/')[3]` | `req.params.id` |
| `JSON.stringify(...)` + `setHeader` | `res.send(object)` |
| Read the body in chunks yourself | `app.use(express.json())` → `req.body` |
| One growing `if/else` | One route per endpoint, spread over files |

Express is built **on top of** the `http` module: underneath, it's still `http.createServer`.

---

<!-- lab:lab02-modules -->
## Lab 02: Node Module System

Practice the module system: write your own modules, use EventEmitter and build an HTTP server with built-in modules.

- **Starter template:** [MilanVives/node-lab-02-modules](https://github.com/MilanVives/node-lab-02-modules)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: calculator.js exports the four operations | 2 |
| R2: printer.js emits stringConverted | 3 |
| R3: webserver.js answers / and unknown routes | 2 |
| R4: webserver.js reports the server status | 3 |

The README in your repository explains every requirement in detail.

**Work locally**

```bash
npm install
npm test                                                      # all requirements
node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # one requirement
```

**Submit:** commit your work, then run `npm run submit`. You can submit as often as you like; the latest submission counts.

**Feedback:** after a few minutes the **Releases** page of your repository shows your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can add comments in the **Feedback** pull request.
<!-- /lab -->

---

## Check yourself

1. What happens in the browser if your handler forgets `res.end()` for one URL?
2. In lab 02, why must `server.listen` be inside `if (require.main === module)`?
3. Without Express, how would you know which HTTP method a request used?

---

[← Events](./05-events.md) · [Chapter 2](./README.md) · [Next chapter: npm →](../03-Node-NPM/README.md)
