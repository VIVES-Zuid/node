# Lab 12: Testing a Todo API

---

## The project

This time the code is finished, and **you** write the tests.

```
src/
├── app.js                    createApp(todoService): the routes
├── models/todo.js            class Todo: constructor, complete, uncomplete, update
├── services/todoService.js   class TodoService: an in-memory Map of todos
└── server.js                 starts the app (not tested)
test/
├── unit/todo.test.js         test.todo(...) to replace
├── unit/todoService.test.js
└── integration/todoRoutes.test.js
```

| Route | Success | Errors |
|---|---|---|
| `GET /todos` | 200, array | |
| `POST /todos` | **201**, the todo | 400 without a title |
| `GET /todos/:id` | 200 | 404 |
| `PUT /todos/:id` | 200 | 404 |
| `DELETE /todos/:id` | **204**, no body | 404 |
| `POST /todos/:id/complete` | 200 | 404 |

---

## In-class exercise: bug hunt

20 minutes, in pairs, on the lab 12 starter.

1. Each of you writes **three** tests for `src/models/todo.js` (10 minutes).
2. Swap laptops. Put **one** small bug in your partner's `todo.js` without telling them: change a `true` into `false`, remove a `.trim()`, swap `++` for `--`.
3. Run their tests. Did a test fail? If not, write the test that would have caught it.
4. Undo the bug (`git checkout src/`).

This is exactly what the autograder does for R3–R5.

---

<!-- lab:lab12-testing -->
## Lab 12: Testing

Write unit and integration tests for a Todo API with the Node.js test runner.

- **Starter template:** [MilanVives/node-lab-12-testing](https://github.com/MilanVives/node-lab-12-testing)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: Your test suite passes | 2 |
| R2: Your tests cover at least 80% of the lines | 3 |
| R3: Your tests catch a bug in the Todo model | 2 |
| R4: Your tests catch a bug in the TodoService | 1 |
| R5: Your tests catch a bug in the routes | 2 |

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

## Tips

- Start with the model (no Express, no async), then the service, then the routes.
- For every `throw` in the source code, write a test that makes it happen.
- Check status codes **exactly**: `201` and `204`, not "something in the 200s".
- After a `PUT` or `DELETE`, also check the result: `GET` the todo again.
- Run `npm run test:coverage` and read the *uncovered lines*: each one is a test you haven't written yet.
- Notice: `PUT` with an empty title answers **404**, not 400. Test what the code does now; in your own project, you'd fix it (and that test would then change).

---

## Check yourself

1. Your tests reach 95% coverage but miss the bug the grader puts in `complete()`. What's missing?
2. Which three tests would you write first for your own final project, and why those?

---

[← Best practices](./07-best-practices.md) · [Chapter 12](./01-introduction.md) · [Next chapter: Deployment →](../13-Deployment/01-introduction.md)
