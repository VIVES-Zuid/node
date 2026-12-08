# Best Practices

---

## Arrange, act, assert

```javascript
test('update() changes the title and trims it', () => {
  // arrange
  const todo = new Todo('Old');

  // act
  todo.update({ title: '  New  ' });

  // assert
  assert.equal(todo.title, 'New');
});
```

Three blocks, in this order. If a test needs several "act" steps, it's probably testing several things: split it.

---

## Tests must be independent

Every test must pass on its own, in any order. Watch out for **shared state**:

```javascript
// src/models/todo.js
export class Todo {
  static nextId = 1;      // shared by every Todo ever created
  ...
}
```

```javascript
test('the first todo has id 1', () => {
  assert.equal(new Todo('A').id, 1);    // passes alone, fails after another test made a Todo
});
```

| Shared state | Solution |
|---|---|
| A static counter | Don't test the exact value: test that two ids **differ** |
| One app or service for all tests | Create a new one per test, or in `beforeEach` |
| The database | Empty the collections in `beforeEach` |

---

## Good names

| Weak | Strong |
|---|---|
| `test1` | `returns 404 for an unknown id` |
| `delete works` | `DELETE answers 204 and the todo is gone` |
| `error test` | `throws "Title is required" for an empty title` |

When a test fails in six months, its name is the first thing you read. It should say what **should** have happened.

---

## Edge cases

The happy path works for everyone. Bugs live at the edges:

| Input | Try |
|---|---|
| Strings | `''`, `'   '`, very long, with spaces around it |
| Numbers | `0`, negative, not a number, a string that looks like one |
| Ids | Unknown, invalid (`abc`), of a deleted document |
| Lists | Empty, one element, many |
| Auth | No token, invalid token, valid but not allowed (chapter 10) |

For every route in your final project: at least one test for success, one for invalid input and one for "not found" or "not allowed".

---

## What not to test

| Don't test | Because |
|---|---|
| Express, Mongoose, Joi themselves | Their authors already did |
| Private details: which helper was called, in which order | The test breaks on every refactor, while the behaviour is still right |
| Trivial code without logic | Costs time, catches nothing |

Test **your** behaviour: what goes in, what comes out, what's stored.

---

## Check yourself

1. `the first todo has id 1` passes alone and fails in the full suite. Why, and how do you fix the test?
2. Write three test names for `PUT /api/genres/:id` in your own project.

---

[← Coverage](./06-coverage.md) · [Chapter 12](./01-introduction.md) · [Next: Lab →](./08-lab.md)
