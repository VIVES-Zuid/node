# The First Test

---

## A test

```javascript
// test/unit/todo.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { Todo } from '../../src/models/todo.js';

test('a new todo is not completed', () => {
  const todo = new Todo('Learn testing');
  assert.equal(todo.completed, false);
});
```

| Part | Does |
|---|---|
| `test(name, fn)` | Registers a test: `fn` runs, and the test **fails** if it throws |
| `assert.equal(actual, expected)` | Throws when they differ |
| The name | A sentence that says what **should** happen |

That's all a test is: code that throws when something is wrong.

---

## ES modules or CommonJS

Lab 12 uses ES modules (`"type": "module"` in `package.json`, chapter 2). In a CommonJS project, such as the Vivesbib labs or your final project, only the imports change:

```javascript
// ES modules                                   // CommonJS
import { test, describe } from 'node:test';      const { test, describe } = require('node:test');
import assert from 'node:assert/strict';         const assert = require('node:assert/strict');
import { Todo } from '../src/models/todo.js';    const { Todo } = require('../src/models/todo');
```

In ES modules the `.js` extension in your own imports is **required**.

---

## Grouping with `describe`

```javascript
import { describe, test } from 'node:test';

describe('Todo', () => {
  describe('constructor', () => {
    test('trims the title', () => {
      assert.equal(new Todo('  Learn  ').title, 'Learn');
    });

    test('throws without a title', () => {
      assert.throws(() => new Todo(''), /Title is required/);
    });
  });

  describe('complete()', () => {
    test('sets completed to true', () => {
      const todo = new Todo('Learn');
      todo.complete();
      assert.equal(todo.completed, true);
    });
  });
});
```

`describe` only groups: the output shows the tree, so you see at once **which** part failed. (`it` is another name for `test`, if you prefer `describe`/`it`.)

---

## Running tests

```json
"scripts": {
  "test": "node --test \"test/**/*.test.js\""
}
```

| Command | Runs |
|---|---|
| `npm test` | Every `*.test.js` file under `test/` |
| `node --test test/unit/todo.test.js` | One file |
| `node --test --test-name-pattern="complete" "test/**/*.test.js"` | Only tests whose name matches: what you used in every lab |
| `node --test --watch "test/**/*.test.js"` | Again after every save |

The quotes around the glob matter: they let Node.js expand `**`, the same way on every operating system.

---

## Reading the output

```
▶ Todo
  ▶ constructor
    ✔ trims the title (0.5ms)
    ✔ throws without a title (0.3ms)
  ▶ complete()
    ✖ sets completed to true (0.8ms)
      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

      false !== true
```

The failure tells you **which** test, **what** was expected and **what** came instead. A good test name plus a clear assertion means you rarely need a debugger.

`test.todo('deleting a todo that does not exist throws')` registers a test you still have to write. It shows up in the output, but doesn't fail. That's what lab 12's starter files contain.

---

## Check yourself

1. What makes a test fail, technically?
2. Why does `import { Todo } from '../src/models/todo'` fail in an ES module, while the CommonJS version works?
3. Write the test name for: "deleting a todo with an unknown id throws an error".

---

[← Introduction](./01-introduction.md) · [Chapter 12](./01-introduction.md) · [Next: Assertions →](./03-assertions.md)
