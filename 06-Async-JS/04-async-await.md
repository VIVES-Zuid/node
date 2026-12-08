# Async/Await

---

## Promises that read like normal code

The promise chain:

```javascript
getUser(1)
  .then((user) => getRepositories(user.gitHubUsername))
  .then((repos) => getCommits(repos[0]))
  .then((commits) => console.log(commits))
  .catch((err) => console.log('Error', err.message));
```

The same, with `async`/`await`:

```javascript
async function displayCommits() {
  try {
    const user = await getUser(1);
    const repos = await getRepositories(user.gitHubUsername);
    const commits = await getCommits(repos[0]);
    console.log(commits);
  } catch (err) {
    console.log('Error', err.message);
  }
}

displayCommits();
```

It looks synchronous, but it isn't: underneath, it's still promises.

---

## The rules

| Keyword | Means |
|---|---|
| `async function` | This function returns a **promise**, always |
| `await promise` | Pause **this function** until the promise settles; give me the value, or throw the error |

- `await` only works inside an `async` function (or at the top level of an ES module).
- `await` pauses the **function**, not Node.js. While it waits, the event loop runs other code: other requests, other timers.

---

## An async function returns a promise

```javascript
async function getAnswer() {
  return 42;
}

const x = getAnswer();
console.log(x);                 // Promise { 42 }: not 42!

getAnswer().then((v) => console.log(v));   // 42

const y = await getAnswer();    // 42, inside another async function
```

That's why you need `await` (or `.then`) every time you call an `async` function, including your own.

---

## Errors: `try`/`catch`

A rejected promise becomes a thrown error at the `await`:

```javascript
async function notify() {
  try {
    const customer = await getCustomer(1);
    await sendEmail(customer.email);
  } catch (err) {
    console.log('Could not notify:', err.message);
  }
}
```

Without `try`/`catch`, the promise returned by `notify()` is rejected. If nobody handles that, it's an *unhandled rejection*: Node.js prints the error and **stops the process** (exit code 1). On a server, that's every user gone. Chapter 11 shows how Express handles this for you.

---

## Sequential or parallel?

```javascript
// Sequential: 2 s + 2 s = 4 s
const reposAnn = await getRepositories('ann');
const reposBob = await getRepositories('bob');

// Parallel: both start immediately, 2 s in total
const [reposAnn2, reposBob2] = await Promise.all([
  getRepositories('ann'),
  getRepositories('bob')
]);
```

| Use | When |
|---|---|
| `await` one after the other | The next step **needs** the previous result (user → repos → commits) |
| `await Promise.all([...])` | The steps are **independent** |

A classic mistake: `await` inside a `for` loop over 100 independent items. It works, but takes 100 times as long as it needs to.

---

## In an Express route

From chapter 7 on, almost every route looks like this:

```javascript
router.get('/:id', async (req, res) => {
  const genre = await Genre.findById(req.params.id);
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');
  res.send(genre);
});
```

The handler is `async`, so you can `await` the database. While one request waits for MongoDB, Express serves the others.

---

## Common mistakes

| Mistake | Symptom |
|---|---|
| `await` in a function without `async` | `SyntaxError: await is only valid in async functions` |
| Forgetting `await` | You get `Promise { <pending> }` instead of the value, or `genre.name` is `undefined` |
| No `try`/`catch` and no `.catch` | Unhandled rejection: the process stops |
| `await` in a loop over independent items | Correct, but far too slow |

---

## In-class exercise: predict the output

10 minutes, on paper first, then run it.

```javascript
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function main() {
  console.log('A');
  await wait(100);
  console.log('B');
}

console.log('1');
main();
console.log('2');
setTimeout(() => console.log('3'), 0);
Promise.resolve().then(() => console.log('4'));
```

Then: change one line so that `2` is printed **after** `B`.

---

<!-- lab:lab06-async -->
## Lab 06: Asynchronous JavaScript

Rewrite callback-based code with promises and async/await.

- **Starter template:** [MilanVives/node-lab-06-async](https://github.com/MilanVives/node-lab-06-async)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: getCustomer returns a promise | 2 |
| R2: getTopBooks returns a promise | 2 |
| R3: sendEmail returns a promise | 2 |
| R4: notifyCustomer uses async/await | 3 |
| R5: notifyCustomer skips customers who are not gold | 1 |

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

1. Why does `console.log(getAnswer())` print `Promise { 42 }` and not `42`?
2. In lab 06, `notifyCustomer` takes 12 seconds. Could `getTopBooks` run in parallel with `getCustomer`? Should it? (Read R5.)
3. What happens to the other users of your API when one request's `await` waits 3 seconds for the database? And when one request runs a `for` loop for 3 seconds?

---

[← Promises](./03-promises.md) · [Chapter 6](./README.md) · [Next chapter: MongoDB →](../07-MongoDB/README.md)
