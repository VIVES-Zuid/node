# Your First Node.js Application

---

## Hello from Node.js

```bash
mkdir first-app
cd first-app
code .
```

`app.js`:

```javascript
function sayHello(name) {
  console.log(`Hello ${name}`);
}

sayHello('Vives');
```

Run it in the VS Code terminal:

```bash
node app.js
```

```
Hello Vives
```

No browser, no HTML page: Node.js reads the file and executes it.

---

## Experiment: `window`

Add one line and run it again:

```javascript
console.log(window);
```

```
ReferenceError: window is not defined
```

`window` is a browser object. Node.js has its own objects instead:

| Browser | Node.js |
|---|---|
| `window` | `globalThis` (chapter 2) |
| `document` | — (there is no page) |
| `localStorage` | `fs`: real files on disk |
| — | `process`: the running program (`process.argv`, `process.env`, `process.exit()`) |
| — | `require`, `module`: the module system (chapter 2) |

---

## Input from the terminal: `readline`

A browser has `prompt()`. In Node.js you use the built-in module `readline`:

```javascript
const readline = require('node:readline');

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('What is your name? ', (answer) => {
  console.log(`Hello ${answer}`);
  rl.close();
});
```

- `rl.question()` shows the question and **doesn't wait**: it calls your function when the user presses Enter.
- That's why `rl.close()` goes **inside** the function. Put it after `rl.question(...)`, and the program closes before the user can type.

This is your first asynchronous code: the callback runs *later*. Chapter 6 explains it in detail.

---

## Numbers, `%` and checking input

The answer of `rl.question` is always a **string**:

```javascript
const input = '20201010';

Number(input)            // 20201010
Number(input) % 7        // 4: the remainder after dividing by 7
/^\d{8}$/.test(input)    // true: exactly 8 digits
/^\d{8}$/.test('abc')    // false
```

When something is wrong, tell the operating system with an **exit code**:

```javascript
console.log('Invalid input');
process.exitCode = 1;    // 0 = success, anything else = error
```

Scripts and test tools look at the exit code to know whether your program succeeded.

---

## Debugging in VS Code

`console.log` gets you far, but the debugger shows everything at once:

1. Click left of a line number to set a **breakpoint** (red dot).
2. Open the *Run and Debug* view and choose **JavaScript Debug Terminal**.
3. Run `node app.js` in that terminal: execution stops at the breakpoint.
4. Hover over variables, or step with `F10` (next line) and `F11` (into a function).

| Error | Cause |
|---|---|
| `node: command not found` | Node.js isn't installed, or the terminal is older than the installation |
| `Cannot find module './app.js'` | You're in the wrong folder: check with `pwd` (Windows: `cd`) |
| `ReferenceError: x is not defined` | Typo, or the variable is declared in another scope |

---

<!-- lab:lab01-first-app -->
## Lab 01: First Application

Write your first Node.js program: assign students to one of seven groups based on their date of birth.

- **Starter template:** [MilanVives/node-lab-01-first-app](https://github.com/MilanVives/node-lab-01-first-app)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: groups.js prints the group for a date of birth | 4 |
| R2: groups.js prints the quote of the day for that group | 3 |
| R3: groups.js rejects an invalid date of birth | 3 |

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

1. Why does `rl.close()` have to be inside the callback of `rl.question()`?
2. A user types `2020-10-10`. What does `Number('2020-10-10')` give, and how does the lab's regular expression protect you?
3. What's the difference between `process.exitCode = 1` and `process.exit(1)`? (Hint: try it with a `console.log` after it.)

---

[← Installation & setup](./04-installation-setup.md) · [Chapter 1](./README.md) · [Next chapter: Node module system →](../02-Node-Module-System/README.md)
