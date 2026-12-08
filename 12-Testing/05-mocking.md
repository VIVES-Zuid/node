# Mocking

---

## Why replace a dependency?

Some code depends on things that are slow, unpredictable or outside your control: a database, an email service, a payment API, the current time.

A **test double** stands in for the real thing:

| Name | Is | Example |
|---|---|---|
| Fake | A simple working version | An in-memory `TodoService`, an in-memory MongoDB |
| Stub | Returns fixed answers | `findById` always returns the same todo |
| Mock / spy | Records how it was called | "Was `sendEmail` called once, with this address?" |

You've used a fake since lab 07: `mongodb-memory-server` is a real MongoDB that only lives during the tests.

---

## Dependency injection

Lab 12's app takes its service as a **parameter**:

```javascript
export function createApp(todoService = new TodoService()) {
  const app = express();
  // routes use todoService
  return app;
}
```

In production, nobody passes anything: the default is used. In a test, you pass your own:

```javascript
test('GET /todos returns what the service returns', async () => {
  const fakeService = { findAll: () => [{ id: 1, title: 'From the fake' }] };
  const app = createApp(fakeService);

  const res = await request(app).get('/todos');

  assert.deepEqual(res.body, [{ id: 1, title: 'From the fake' }]);
});
```

Now this test checks **only** the route: if it fails, the bug is in `app.js`, not in the service. That's *dependency injection*: a function receives what it depends on, instead of creating it itself.

---

## `mock.fn()`: recording calls

```javascript
import { test, mock } from 'node:test';

test('POST /todos stores the new todo', async () => {
  const create = mock.fn((todo) => todo);
  const app = createApp({ create });

  await request(app).post('/todos').send({ title: 'Learn' });

  assert.equal(create.mock.callCount(), 1);
  assert.equal(create.mock.calls[0].arguments[0].title, 'Learn');
});
```

| Property | Contains |
|---|---|
| `fn.mock.callCount()` | How often it was called |
| `fn.mock.calls[i].arguments` | The arguments of call `i` |
| `fn.mock.calls[i].result` | What it returned |
| `mock.method(object, 'name')` | Replaces a method of an existing object with a mock; `mock.restoreAll()` puts the original back |

---

## Don't overdo it

```javascript
// tests the implementation, not the behaviour
assert.equal(service.todos.set.mock.callCount(), 1);
```

| Mock | Don't mock |
|---|---|
| Things outside your app: email, payments, other APIs | Your own simple classes |
| Slow or random things: time, network | What you're testing right now |
| To make one error case happen (the database fails) | Everything: then you only test your mocks |

A test full of mocks passes as long as the code calls the right functions, even if the result is wrong. Prefer testing **what comes out** (the response, the stored data) over **which functions were called**.

---

## Check yourself

1. Why does `createApp(todoService = new TodoService())` make the app easier to test?
2. Give one thing in your own final project that you would mock in a test, and one thing you wouldn't.

---

[← Testing async code and routes](./04-async-testing.md) · [Chapter 12](./01-introduction.md) · [Next: Coverage →](./06-coverage.md)
