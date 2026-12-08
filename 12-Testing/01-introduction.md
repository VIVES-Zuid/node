# Chapter 12: Testing

Every lab so far came with tests that told you whether your code worked. This chapter turns it around: **you** write the tests.

---

## What you'll be able to do

- Write unit tests with the built-in Node.js test runner (`node:test`) and `node:assert`
- Test Express routes with `supertest`, against an in-memory database
- Replace a dependency with a fake (a mock) to test code in isolation
- Measure coverage, and explain why 100% coverage doesn't mean "no bugs"
- Write tests that would **fail** if the code had a bug

---

## Why test?

You already test: you run the server, send a request in a `.http` file and look at the answer. Automated tests do the same thing, but:

| Manual | Automated |
|---|---|
| You check what you remember to check | Every check runs, every time |
| After a change, you test again by hand (or don't) | `npm test`: 2 seconds |
| "It worked yesterday" | Proof that it works today |
| Only you know what you checked | The tests **document** what the code should do |

The real value shows up later: when you change something in week 12, the tests tell you what you broke in week 8.

---

## The test pyramid

```mermaid
flowchart TB
    E2E["End-to-end: a real browser or client<br/>few, slow"]
    I["Integration: a route with its database<br/>some"]
    U["Unit: one function or class<br/>many, fast"]
    E2E --- I --- U
```

| Level | Tests | Example in this course |
|---|---|---|
| Unit | One function, class or module, on its own | `new Todo('x').complete()` sets `completed` to `true` |
| Integration | Several parts together | `POST /api/genres` with a token saves to MongoDB and answers 201 |
| End-to-end | The whole application, as a user sees it | Not in this course |

Your final project needs unit **and** integration tests that test real behaviour (P10).

---

## `node:test`: built into Node.js

| | `node:test` | Jest | Vitest |
|---|---|---|---|
| Install | Nothing: part of Node.js | `npm i -D jest` | `npm i -D vitest` |
| Coverage | `--experimental-test-coverage` | Built in | Plugin |
| Used in | This course, every lab's tests | Many existing projects | Projects using Vite |

The ideas (test, assert, mock, coverage) are the same in all three. Once you know one, the others take an afternoon.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 11 and lab 11 |
| 0:10–0:35 | Pages 1–3: the first test, `describe`, assertions |
| 0:35–1:05 | Page 4, live: testing routes with `supertest`, hooks, an in-memory MongoDB |
| 1:05–1:20 | Page 5: mocks and dependency injection |
| 1:20–1:35 | Pages 6–7: coverage, and tests that catch bugs |
| 1:35–1:55 | In-class exercise: bug hunt in pairs (page 8) |
| 1:55–2:00 | Start lab 12 · **Checkpoint 3** (mock defense) explained |

At home: lab 12. Step 11 of your final project: tests for your own API (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | Introduction | This page |
| 2 | [The first test](./02-first-test.md) | `test`, `describe`, running and filtering tests |
| 3 | [Assertions](./03-assertions.md) | `node:assert/strict`, errors, promises |
| 4 | [Testing async code and routes](./04-async-testing.md) | `await`, hooks, `supertest`, an in-memory MongoDB |
| 5 | [Mocking](./05-mocking.md) | Fakes, `mock.fn()`, dependency injection |
| 6 | [Coverage](./06-coverage.md) | Measuring it, and what it doesn't measure |
| 7 | [Best practices](./07-best-practices.md) | Arrange-act-assert, independence, edge cases |
| 8 | [Lab](./08-lab.md) | Bug hunt exercise · **Lab 12** |

---

[Course home](../README.md) · [← Chapter 11](../11-Error-Handling/01-introduction.md) · [Next: The first test →](./02-first-test.md)
