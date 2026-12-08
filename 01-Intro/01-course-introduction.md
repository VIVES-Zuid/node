# Course Introduction

Node.js · Milan Dima · milan.dima@vives.be

---

## What you'll build

By the end of the semester you have built, tested and deployed your **own REST API** with Node.js, Express and MongoDB: users, login, roles, validation, error handling and tests, live on the internet.

```mermaid
flowchart LR
    A["Node.js<br/>ch. 1–3"] --> B["Express API<br/>ch. 4–6"]
    B --> C["MongoDB<br/>ch. 7–9"]
    C --> D["Auth & errors<br/>ch. 10–11"]
    D --> E["Tests & deploy<br/>ch. 12–13"]
```

---

## How every week works

| | What | Counts? |
|---|---|---|
| **Session** | Theory with live coding, an exercise, the start of the lab | — |
| **Lab** | A small, autograded assignment on the Vivesbib library API | No: feedback only |
| **Project step** | The same technique, applied to **your own** API | Yes: it becomes your final project |

The lab teaches the technique on code you know. The project step makes you use it on your own. The [project schedule](../PROJECT-SCHEDULE.md) tells you which step belongs to which week.

---

## Grading

Your grade comes from the [final project](../FINAL-PROJECT.md) only:

**project score (out of 20) × your mastery in the oral defense**

In the oral defense (15 minutes, on your own laptop) you answer four questions about your own code and make one small change to it, live.

| Mastery | Final grade |
|---|---|
| 90 % or more | Your full project score |
| 50 % to 90 % | Project score × mastery |
| Below 50 % | At most 7/20: a fail |

> **A good project you cannot explain is a failed project.**

---

## About AI

You can use AI tools while you develop, like any other tool. But:

- In the **oral defense** there is no AI. You explain and change your own code.
- Every line you submit can be the subject of a question.
- The three **checkpoints** during the semester (data model, walkthrough, mock defense) are also without AI. They show you early where you stand.

A useful rule: let AI **explain** things to you, and write the code yourself. If you can't explain a line, it doesn't belong in your project yet.

---

## Questions

| What | Where |
|---|---|
| Course content, labs, the project | The **Toledo forum**: someone else probably has the same question |
| Private matters | Mail or Teams |

When you ask about code, add: what you tried to do, what you expected, what happened, the full error message, and the code.

---

## Git in 30 seconds

You need these every week:

```bash
git clone <url>              # get your repository
git status                   # what changed?
git add .                    # stage everything
git commit -m "Add GET /api/genres"
git push                     # upload to GitHub
```

Commit **one feature at a time**, with a message that says what it does. Your commit history is part of the final project (P15).

---

## Working with Classroom 50

Every chapter has a lab. **Classroom 50** hands it out and grades it automatically. Your group has its own classroom: always use the page of your own group in [Classroom 50 invites](../classroom50/README.md).

**Once:** accept the email invitation to the GitHub organization **VivesMDima**, and install Git and Node.js (see [Installation & Setup](./04-installation-setup.md)).

**For every lab:**

1. Open your group's page in [Classroom 50 invites](../classroom50/README.md) and click the accept link of the lab. Classroom 50 creates your own private repository, for example `2627-node-ti-lab04-express-api-<your-username>`.
2. Clone it and install the packages:

   ```bash
   git clone <url of your repository>
   cd <repository>
   npm install
   ```

3. Read the `README.md`: it describes every requirement (R1, R2, ...).
4. Work and test locally. `npm test` runs the same checks as the autograder:

   ```bash
   npm test                                                      # all requirements
   node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # one requirement
   ```

5. Commit your work and submit it:

   ```bash
   git add .
   git commit -m "Describe your change"
   npm run submit
   ```

6. After a few minutes your result appears on the **Releases** page of your repository: your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can comment in the **Feedback** pull request.

You can submit as often as you like; you get feedback on your latest submission. An overview of all labs is in [Labs](../LABS.md).

---

[Chapter 1](./README.md) · [Next: What is Node.js →](./02-what-is-nodejs.md)
