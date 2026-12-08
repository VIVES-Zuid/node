# Testing Async Code and Routes

---

## Async tests

Make the test function `async` and `await` what you test:

```javascript
test('creates a genre', async () => {
  const genre = await Genre.create({ name: 'Comedy' });
  assert.ok(genre._id);
});
```

The test runner waits for the promise. When it rejects, the test fails.

Forget the `await`, and the test ends before the database answers: it passes, even when the code is broken.

---

## Testing a route with `supertest`

`supertest` sends a request to your app **without** starting a server on a port:

```javascript
import request from 'supertest';
import { createApp } from '../../src/app.js';

test('POST /todos creates a todo', async () => {
  const app = createApp();

  const res = await request(app)
    .post('/todos')
    .send({ title: 'Learn testing' });

  assert.equal(res.status, 201);
  assert.equal(res.body.title, 'Learn testing');
  assert.equal(res.body.completed, false);
});
```

| Call | Does |
|---|---|
| `request(app)` | Wraps the Express app |
| `.get(url)`, `.post(url)`, `.put(url)`, `.delete(url)` | The method and path |
| `.send(body)` | A JSON body |
| `.set('x-auth-token', token)` | A header |
| `res.status`, `res.body`, `res.text`, `res.headers` | The response |

That's why `app.js` and `server.js` are separate (chapter 4): the tests need the app, but not `listen`.

---

## A test per status code

For every route, test the happy path **and** the errors:

```javascript
describe('DELETE /todos/:id', () => {
  test('answers 204 and removes the todo', async () => {
    const app = createApp();
    const created = await request(app).post('/todos').send({ title: 'Temp' });

    const res = await request(app).delete(`/todos/${created.body.id}`);
    assert.equal(res.status, 204);

    const after = await request(app).get(`/todos/${created.body.id}`);
    assert.equal(after.status, 404);
  });

  test('answers 404 for an unknown id', async () => {
    const res = await request(createApp()).delete('/todos/9999');
    assert.equal(res.status, 404);
  });
});
```

The first test checks the status **and** that the todo is really gone. A route that answers 204 without deleting anything would pass a status-only test.

---

## Hooks: setup and cleanup

```javascript
import { describe, test, before, after, beforeEach } from 'node:test';

describe('genres API', () => {
  before(async () => { /* once, before all tests: connect */ });
  beforeEach(async () => { /* before every test: empty the collections */ });
  after(async () => { /* once, after all tests: disconnect */ });

  test('...', async () => { ... });
});
```

| Hook | Typical use |
|---|---|
| `before` | Start a database, create the app |
| `beforeEach` | Start every test from the same state |
| `afterEach` | Undo what one test did |
| `after` | Close connections, so the process can exit |

---

## Your own API: an in-memory MongoDB

For your final project, test against a **temporary** database, the way every lab since lab 07 did:

```bash
npm i -D mongodb-memory-server supertest
```

```javascript
const { describe, test, before, after, beforeEach } = require('node:test');
const assert = require('node:assert/strict');
const mongoose = require('mongoose');
const request = require('supertest');
const { MongoMemoryServer } = require('mongodb-memory-server');
const app = require('../src/app');
const { Genre } = require('../src/models/genre');

let mongo;

before(async () => {
  mongo = await MongoMemoryServer.create();
  await mongoose.connect(mongo.getUri());
});

beforeEach(async () => {
  await Genre.deleteMany({});
});

after(async () => {
  await mongoose.disconnect();
  await mongo.stop();
});

test('GET /api/genres returns all genres', async () => {
  await Genre.create([{ name: 'Comedy' }, { name: 'Drama' }]);

  const res = await request(app).get('/api/genres');

  assert.equal(res.status, 200);
  assert.equal(res.body.length, 2);
});
```

Your real database is never touched, and every run starts empty. The first `npm install` downloads a MongoDB binary once.

For protected routes, create a user in the test and use `user.generateAuthToken()` in `.set('x-auth-token', token)`.

---

## Check yourself

1. Why does the DELETE test also send a GET afterwards?
2. What goes wrong when tests share a database and nothing empties it in `beforeEach`?
3. Why must `after` disconnect from MongoDB?

---

[← Assertions](./03-assertions.md) · [Chapter 12](./01-introduction.md) · [Next: Mocking →](./05-mocking.md)
