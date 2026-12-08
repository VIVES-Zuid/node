# Assertions

---

## `node:assert/strict`

Always import the **strict** version: `equal` then means `===`, not `==`.

```javascript
import assert from 'node:assert/strict';
```

| Assertion | Passes when | Example |
|---|---|---|
| `equal(a, b)` | `a === b` | `assert.equal(res.status, 201)` |
| `notEqual(a, b)` | `a !== b` | `assert.notEqual(todo.id, other.id)` |
| `deepEqual(a, b)` | Same structure and values | `assert.deepEqual(todo.tags, ['a', 'b'])` |
| `ok(value)` | `value` is truthy | `assert.ok(res.body._id)` |
| `match(string, regex)` | The regex matches | `assert.match(res.text, /not found/)` |
| `throws(fn, expected)` | `fn()` throws | `assert.throws(() => new Todo(''))` |
| `rejects(promise, expected)` | The promise rejects | `await assert.rejects(service.load(99))` |

Every assertion takes an optional last argument: the message shown when it fails. The lab tests you've been using are full of them.

---

## `equal` or `deepEqual`?

```javascript
assert.equal({ a: 1 }, { a: 1 });       // fails: two different objects
assert.deepEqual({ a: 1 }, { a: 1 });   // passes: same content
```

| Compare | Use |
|---|---|
| Numbers, strings, booleans | `equal` |
| Objects, arrays | `deepEqual` |
| Only **some** fields of an object | `equal` on each field, or `deepEqual` on a picked part |

```javascript
// the response contains createdAt, which changes every time: compare what matters
assert.equal(res.body.title, 'Learn');
assert.equal(res.body.completed, false);
```

---

## Testing that something fails

```javascript
assert.throws(() => new Todo(''), /Title is required/);

assert.throws(() => service.findById(99), {
  message: 'Todo not found'
});
```

The second argument says **which** error you expect: a regex for the message, or an object with properties to compare. Without it, any error passes, including a `TypeError` from a typo in your test.

For promises, `rejects`, and don't forget `await`:

```javascript
await assert.rejects(Genre.create({}), { name: 'ValidationError' });
```

---

## Common mistakes

| Mistake | What happens |
|---|---|
| `assert.throws(service.findById(99))` | `findById` runs **before** `throws` gets it, and throws outside the assertion: pass a function, `() => service.findById(99)` |
| `assert.rejects(promise)` without `await` | The test ends before the promise settles: it passes, whatever happens |
| `assert.ok(res.body)` | An empty object `{}` is truthy: this checks almost nothing |
| `assert.equal(todos.length > 0, true)` | Fails with `false !== true`: `assert.ok(todos.length > 0, 'expected todos')` says more |

---

## Check yourself

1. Why does `assert.equal([1, 2], [1, 2])` fail?
2. Why is `assert.throws(() => fn())` without a second argument a weak test?
3. What's wrong with `assert.throws(service.delete(99))`?

---

[← The first test](./02-first-test.md) · [Chapter 12](./01-introduction.md) · [Next: Testing async code and routes →](./04-async-testing.md)
