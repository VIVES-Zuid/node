# Final Project Schedule — Academic Year 2026-2027

VIVES University of Applied Sciences · Node.js · Milan Dima (milan.dima@vives.be)

You build the final project **during the semester, next to the labs**, not after them. In every session you practise a technique in the lab on the Vivesbib API, and in the same week you apply it to **your own** API. At the end of the lessons your project is almost finished and you have explained every part of it at least once.

This schedule does not add requirements and does not change the grading: the [Final project](./FINAL-PROJECT.md) stays the only official description. Your grade is still your project score multiplied by your oral mastery. The three checkpoints give feedback only.

---

## Your group

| Group | Class group | Lessons | Your schedule |
|---|---|---|---|
| **TI** | 2SD (2SDa, 2SDb, STVSD) | On campus, **Fridays** 11:00–13:00, 5 February – 14 May 2027 | [Sessions 1–12](#overview-ti-and-acs) |
| **ACS** | 1ACS | On campus, **Tuesdays** 11:00–13:00, 2 February – 11 May 2027 | [Sessions 1–12](#overview-ti-and-acs) |
| **AO** | 3AOTI, 2MDSD (Microdegree Software Development) | Distance learning, **at your own pace** | [Self-paced track](#ao-self-paced-track) |

TI and ACS follow the same 12 sessions in the same weeks: ACS on Tuesday, TI on Friday. AO students follow the same 12 steps in the same order, but choose their own pace (see [AO: self-paced track](#ao-self-paced-track)).

Exam dates, and therefore your deadline (one week before your oral defense), are published on **Toledo**.

---

## How it works

- **Lab first, then the project.** Finish the lab of the session first. It shows the technique in a small, known codebase. Then do the project step yourself, in your own domain.
- **One step, a few commits.** Every project step is one or more features, and each feature gets its own commit (P15). Push at least once a week.
- **Can you explain it?** Every step ends with one question about your own project, like the questions in the oral defense. Answer it out loud, without notes and without AI. If you can't, your project isn't ready for the next step yet.
- **Endpoint count.** The *Endpoints* column shows roughly where your project should be (the minimum is 17 at the deadline, see P2). It's a guide, not a requirement per session.

> **AI while you build the project:** AI may *explain* a concept or an error message to you. Write the code yourself. Every line you commit comes up in the oral defense, and there you have no AI.

---

## Overview (TI and ACS)

| Session | ACS (Tue) | TI (Fri) | Chapter and lab | Project step | Requirements | Endpoints |
|---|---|---|---|---|---|---|
| 1 | 2 Feb | 5 Feb | 01 Intro, 02 Modules (pages 1–3) · lab 01 | Think about a domain | — | 0 |
| — | — | — | *No session in the week of 8 February* | | | |
| 2 | 16 Feb | 19 Feb | 02 Modules (pages 4–6), 03 npm · labs 02–03 | Accept the project, choose your domain, set up the repository | P1, P11 | 0 |
| 3 | 23 Feb | 26 Feb | 04 Express API · lab 04 | First resource: in-memory CRUD with Joi and `.http` requests | P2, P4, P5, P12 | 5 |
| 4 | 2 Mar | 5 Mar | 05 Middleware · lab 05 | Route modules, configuration, your own middleware | P9, P11 | 5 |
| 5 | 9 Mar | 12 Mar | 06 Async JS · lab 06 | Design the data model on paper · **Checkpoint 1** | P1, P2, P3 | 5 |
| 6 | 16 Mar | 19 Mar | 07 MongoDB · lab 07 | MongoDB Atlas, first models, move to the database | P3, P4, P11 | 7 |
| 7 | 23 Mar | 26 Mar | 08 Validation · lab 08 | Schema constraints, Joi everywhere, ObjectId validation | P3, P5 | 9 |
| — | — | — | *Easter break, 29 March – 9 April: catch up* | | | |
| 8 | 13 Apr | 16 Apr | 09 Modeling · lab 09 | All four collections, embedded subdocuments, references · **Checkpoint 2** | P2, P3, P4 | 14 |
| 9 | 20 Apr | 23 Apr | 10 Auth · lab 10 | Users, login, JWT, three roles · **Checkpoint 2** | P6, P7 | 17 |
| 10 | 27 Apr | 30 Apr | 11 Error handling · lab 11 | Central error handler, try to crash your own API | P8 | 17+ |
| 11 | 4 May | 7 May | 12 Testing · lab 12 | Unit and integration tests · **Checkpoint 3: mock defense** | P10 | 17+ |
| 12 | 11 May | 14 May | 13 Deployment · lab 13 | Deploy, documentation, `npm run check` passes · **Checkpoint 3: mock defense** | P13, P14 | 17+ |
| — | until the deadline | | — | Finish, fix, practise explaining | all | 17+ |

**Deadline:** one week before your oral defense in the June exam period (date on Toledo).

**Easter break:** there are no sessions for two weeks. Use them to finish steps 1–7. After the break, the course moves quickly through modeling, auth and error handling. A data model that is not finished by session 8 will cost you more later.

---

## Step by step

The steps are the same for every group. The dates are for TI and ACS; AO students follow the same order at their own pace.

### Step 1 — Intro and modules (lab 01)

*ACS Tue 2 Feb · TI Fri 5 Feb*

**Project:** nothing to build yet. Think about a domain you know well: a sports club, a library, a webshop, a festival, a repair shop... Write down the 4 or more *things* it is about (members, teams, matches, venues...).

**Can you explain it?** *"What is the difference between `module.exports` and `exports`?"* (Not about your project yet, but you'll use modules everywhere.)

### Step 2 — Built-in modules, events, http and npm (labs 02, 03)

*ACS Tue 16 Feb · TI Fri 19 Feb*

**Project:**

- Accept the final project through **your own group's page** in [Classroom 50 invites](./classroom50/README.md), clone it, run `npm install` and `npm test`.
- Fill in **Student**, **GitHub username** and **Group** in `SUBMISSION.md`.
- Under **Data model**, write the domain in 3–5 sentences: what the API is for, and who uses it.
- Check that `.env` is in `.gitignore` before you write any secret in it (H4).

**Commit:** `Describe domain in SUBMISSION.md`

**Can you explain it?** *"What is the difference between `dependencies` and `devDependencies` in your `package.json`, and why is `^` in front of the version numbers?"*

### Step 3 — Express API (lab 04)

*ACS Tue 23 Feb · TI Fri 26 Feb*

**Project:** pick your **main resource** (the one your domain is most about) and build CRUD for it with an **in-memory array**, exactly like lab 04 does for genres:

- `GET` all, `GET` by id, `POST`, `PUT`, `DELETE`: 5 endpoints.
- Joi validation on the body of `POST` and `PUT`.
- Correct status codes: 400 for invalid input, 404 for an unknown id.
- A request in `requests/<resource>.http` for every endpoint, including at least one request that must fail with 400.

**Commits:** one per endpoint, or per pair of endpoints.

**Can you explain it?** *"Send a `PUT` with an invalid body to your main resource. Show me in your code which line decides it is a 400 and not a 404."*

### Step 4 — Middleware (lab 05)

*ACS Tue 2 Mar · TI Fri 5 Mar*

**Project:**

- Split your app into `src/routes/`, and keep `src/app.js` small (P11).
- Read the port and other settings from environment variables. Update `.env.example`.
- Write **one** middleware of your own that has a real purpose, for example request logging. Don't add middleware just to have some (P9).

**Can you explain it?** *"In what order do the middleware functions in your `app.js` run for a `POST` request? What happens if you move `express.json()` below your routes?"*

### Step 5 — Asynchronous JavaScript (lab 06) · Checkpoint 1

*ACS Tue 9 Mar · TI Fri 12 Mar*

**Project:** this is a lighter coding step. Design your **data model on paper** before you touch MongoDB:

- At least **4 collections**, and every collection relates to at least one other one (P2).
- For every relation, choose **embedded** or **referenced**, and write the reason in `SUBMISSION.md` under **Data model**. Remember: embedding is the default, and you reference only when you have a reason (P3).
- List the endpoints you plan, about 17–20. This is your plan for the rest of the semester.

**Checkpoint 1: data model review.** Push `SUBMISSION.md` before your session 5 (AO: whenever you reach this step). You get written feedback in the **Feedback** pull request of your project repository: is the domain useful (P1), are there enough linked collections (P2), and do your embed/reference choices hold (P3)? Changing your model now costs an hour; changing it after Easter costs a weekend.

**Can you explain it?** *"Why did you embed X but reference Y? What would go wrong if you did it the other way round?"*

### Step 6 — MongoDB (lab 07)

*ACS Tue 16 Mar · TI Fri 19 Mar*

**Project:**

- Create a free MongoDB Atlas cluster. Put the connection string in `.env` as `MONGODB_URI`, **never** in your code or in `SUBMISSION.md` (C5, H4).
- Write the Mongoose schema and model for your main resource and replace the in-memory array with the database.
- Add a second collection with its model and at least its `GET` and `POST` endpoints.

**Can you explain it?** *"Your `GET /:id` route now has `async` and `await`. What does Node.js do while it waits for MongoDB, and what happens if you forget the `await`?"*

### Step 7 — Data validation (lab 08)

*ACS Tue 23 Mar · TI Fri 26 Mar · then the Easter break*

**Project:**

- Add schema constraints to every model: `required`, `min`/`max`, `enum`, `unique` where they make sense (P3).
- Joi validation on **all** input: body, params and query (P5).
- Validate every ObjectId in a URL **before** it reaches the database (P5). Test it in your `.http` file with `GET /<resource>/abc`.
- Complete CRUD for your second collection.
- **Head start on P10:** the template has one example test in `test/`. Copy it and add one test for an endpoint you wrote in this step. Chapter 12 explains testing in detail, but starting now means you won't have to write all your tests at the end.

**During the Easter break:** make sure steps 1–7 are done and pushed, and that you have acted on the feedback from checkpoint 1.

**Can you explain it?** *"Your Mongoose schema and your Joi schema both validate the same field. Why do you need both? Which one runs first?"*

### Step 8 — Mongoose modeling (lab 09) · Checkpoint 2

*ACS Tue 13 Apr · TI Fri 16 Apr*

**Project:**

- Add the remaining collections, so you have **at least 4**, linked as you designed them in step 5.
- Full CRUD on **embedded subdocuments**: add, change and remove an item in an embedded array (P4).
- Use `populate()` where you reference another collection.
- Update `SUBMISSION.md` if your model changed since checkpoint 1, and say why.
- About 14 endpoints, each with a request in `requests/*.http`.

**Checkpoint 2: code walkthrough (2 minutes, without AI).** During session 8 or 9 you open your own project and answer **one** question about it, like the question below. The teacher picks students at random, or you sign up. Everyone does this checkpoint once in session 8 or 9. No grade, only feedback.

**Can you explain it?** *"Show me the route that removes an item from an embedded array. What happens if the parent document exists but the item doesn't?"*

### Step 9 — Authentication and authorization (lab 10)

*ACS Tue 20 Apr · TI Fri 23 Apr*

**Project:**

- A `users` collection, registration and login with a JWT. Passwords are hashed with bcrypt, tokens expire, and the secret comes from an environment variable (P6).
- **At least 3 roles**, for example visitor, user and admin. Decide per endpoint which role may call it and protect it with your middleware (P7).
- Make sure a user can't promote themselves: sending `"role": "admin"` when registering must not work (P7). Add that request to your `.http` file.
- Create the **test user** and **test admin** accounts and put them in `SUBMISSION.md`. Never use a real password.
- You now reach about **17 endpoints**: the minimum for P2.

**Can you explain it?** *"Walk me through what happens, line by line, when someone calls your admin-only route with a valid token of a normal user."*

### Step 10 — Error handling (lab 11)

*ACS Tue 27 Apr · TI Fri 30 Apr*

**Project:**

- **One central error handler** (P8). Remove repeated `try/catch` blocks and ad-hoc error responses from your routes.
- Use the correct status codes: 400, 401, 403, 404, 409 (for example a duplicate email), 500.
- **Try to crash your own API:** send an empty body, the wrong types, an invalid ObjectId, a missing token, an expired token, an extra unknown field. Add each attack to your `.http` files. The API must never crash (P8).

**Can you explain it?** *"Register twice with the same email. Which status code do you return, and which line in your code produces it?"*

### Step 11 — Testing (lab 12) · Checkpoint 3: mock defense

*ACS Tue 4 May · TI Fri 7 May*

**Project:**

- **Unit tests** for functions with logic (validation, a helper, a model method).
- **Integration tests** for your most important endpoints: the happy path *and* the failures (400, 401, 403, 404). Test real behaviour, not that Express works (P10).
- `npm test` passes from a clean clone.

**Checkpoint 3: mock defense (10 minutes, without AI).** You get **one question** about your own code and **one small live change**, exactly as in the real oral defense (see [section 6 of the final project](./FINAL-PROJECT.md#6-oral-defense)), and the score you *would* get. It doesn't count. It shows you, while there's still time, what "mastery" means and which parts of your project you need to study.

Mock defenses take place in **sessions 11 and 12**: half of the group in each session. Sign up for a slot on Toledo.

**Can you explain it?** *"Pick one of your integration tests. What does it set up, what does it send, and what would make it fail?"*

### Step 12 — Deployment (lab 13)

*ACS Tue 11 May · TI Fri 14 May: last session*

**Project:**

- Deploy your API (Render, or a Linux VM with PM2 and Nginx: see chapter 13) with a production database and production environment variables (P14).
- Write `docs/DEPLOYMENT.md` step by step, so someone else could deploy it from a clean clone (P14, H3).
- Write `docs/API.md`: every endpoint with an example request and response (P13).
- Put the live URL in `SUBMISSION.md` and run `npm run check` until C1–C6 pass. Then `npm run submit`.

**Can you explain it?** *"Your API runs on <platform>. Where does it get `MONGODB_URI` and the JWT secret from there, and why are they not in your repository?"*

### After the last session — until the deadline

- Fix what checkpoint 3 and the self-check pointed out. Fill in **Known limitations** honestly.
- **Practise the oral:** open a random file of your project and explain it out loud, line by line, without AI. Then make a small change, for example add a required field with Mongoose and Joi validation and show the 400 in your `.http` file. You should manage that in about five minutes.
- Submit at the latest **one week before your oral defense**. Keep the API online until two days after it (H1, H2).

---

## AO: self-paced track

AO students (3AOTI and 2MDSD, the Microdegree Software Development) don't have weekly sessions. You follow the **same 12 steps in the same order**, at your own pace, and you do the checkpoints online.

**Plan backwards from your deadline.** Your deadline is one week before your oral defense (date on Toledo). Count the weeks you have left and spread the 12 steps over them, for example:

| Weeks until your deadline | Pace |
|---|---|
| 12 or more | One step a week, like TI and ACS |
| 8 | Steps 1–4 in the first two weeks (they're short), then one step a week |
| Fewer than 8 | Combine steps 1–4 and steps 10–11. Don't skip step 5 (data model) or the checkpoints |

Write your own dates next to the steps and keep to them. Without a weekly session it's easy to postpone, and the project can't be done in the last two weeks.

**Checkpoints for AO:**

| Checkpoint | When | How |
|---|---|---|
| **Checkpoint 1** | As soon as you finish step 5 | Push `SUBMISSION.md` and post in the Toledo forum (or mail) that it is ready. You get written feedback in the **Feedback** pull request. |
| **Checkpoint 2** | After step 8 or 9 | 2-minute walkthrough on **Teams** with screen sharing. Book a slot through Toledo. |
| **Checkpoint 3** | After step 11, at least **3 weeks before your deadline** | 10-minute mock defense on **Teams**, same format as the real oral. Book a slot through Toledo. |

If you fall more than two steps behind your own plan, let your teacher know through the Toledo forum or by mail, so you can look at the plan together.

---

## The checkpoints at a glance

| | TI and ACS | AO | What | Format | Counts? |
|---|---|---|---|---|---|
| **Checkpoint 1** | Before session 5 (9/12 Mar) | After step 5 | Domain and data model in `SUBMISSION.md` | Written feedback in the Feedback pull request | No |
| **Checkpoint 2** | Session 8 or 9 (13–23 Apr) | After step 8 or 9 | One question about your own code | 2 minutes, without AI (AO: on Teams) | No |
| **Checkpoint 3** | Session 11 or 12 (4–14 May) | ≥ 3 weeks before your deadline | One question + one small live change | 10-minute mock defense, without AI (AO: on Teams) | No |

None of the checkpoints counts towards your grade, but they are the best preparation for the one that does. A student who skips them meets the oral defense format for the first time in the exam.

---

## Behind schedule?

- **Keep the order.** Don't jump ahead to auth or deployment with an incomplete data model. Every step builds on the previous one.
- **Catch up on the project, not only the lab.** If you have to choose, finish the project step first and come back to the lab afterwards. The lab is practice; the project is what gets graded.
- **Use the gaps.** The week of 8 February and the Easter break have no sessions: they're the best moments to catch up.
- **Ask early** on the Toledo forum, with your code, the error and what you already tried.

---

*This schedule is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Author: Milan Dima, VIVES University of Applied Sciences.*
