# Coverage

---

## Which lines did the tests run?

```json
"scripts": {
  "test:coverage": "node --test --experimental-test-coverage --test-coverage-include=\"src/**\" --test-coverage-exclude=\"src/server.js\" \"test/**/*.test.js\""
}
```

```
ℹ start of coverage report
ℹ -----------------------------------------------------------------------
ℹ file                   | line % | branch % | funcs % | uncovered lines
ℹ -----------------------------------------------------------------------
ℹ src/app.js             |  78.26 |    66.67 |   85.71 | 47-52 61-66
ℹ src/models/todo.js     | 100.00 |   100.00 |  100.00 |
ℹ src/services/...js     |  91.30 |    80.00 |  100.00 | 33-35
ℹ -----------------------------------------------------------------------
ℹ all files              |  87.10 |    80.00 |   94.12 |
ℹ end of coverage report
```

| Column | Means |
|---|---|
| line % | Lines that ran at least once |
| branch % | Both sides of every `if`, `? :`, `??` taken |
| funcs % | Functions called at least once |
| uncovered lines | **Where** to look: the most useful column |

`--test-coverage-include` and `--test-coverage-exclude` keep test files and `server.js` out of the numbers.

---

## Using the report

`src/app.js` lines 47–52 are uncovered:

```javascript
} catch (error) {
  res.status(404).json({ error: error.message });   // never ran
}
```

No test sent a request with an unknown id. The report doesn't tell you the code is wrong: it tells you **nobody checked**. Error paths are the lines most often uncovered, and where most bugs hide.

---

## 100% coverage, and still a bug

```javascript
test('complete() works', () => {
  const todo = new Todo('Learn');
  todo.complete();               // the line runs: covered
});                              // but nothing is checked
```

This test covers `complete()` completely. Break `complete()` (set `completed = false`), and the test still passes.

Coverage measures what **ran**, not what was **checked**. That's why lab 12 also does *mutation testing*:

```mermaid
flowchart LR
    T[Your tests pass] --> M["The grader puts a bug<br/>in the code"]
    M --> R[Runs your tests again]
    R -- "a test fails" --> G["Good: your tests<br/>caught it"]
    R -- "all pass" --> B["Your tests don't<br/>check that behaviour"]
```

R2 asks for 80% coverage; R3–R5 ask that your tests **catch** bugs. Both matter, and the second one is the real goal.

---

## How much is enough?

| Coverage | Says |
|---|---|
| Below 60% | Large parts of the code are never tested |
| 70–90% | A reasonable goal for most projects |
| 100% | Rarely worth it: the last 10% is often trivial code or hard-to-reach error paths |

For your final project there's no minimum (P10), but the tests must be meaningful. During the oral defense, expect to be asked: "Change this line. Which test fails?"

---

## Check yourself

1. A test calls every function but has no assertions. What's its coverage, and what's it worth?
2. How would you find out, without the autograder, whether your tests catch a bug in `complete()`?

---

[← Mocking](./05-mocking.md) · [Chapter 12](./01-introduction.md) · [Next: Best practices →](./07-best-practices.md)
