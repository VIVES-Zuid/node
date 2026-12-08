# Lab 08 & Exercise

---

## In-class exercise: a `Movie` model

15 minutes, no AI. Write `src/models/movie.js` with the model **and** the Joi function, following the genre example on page 4:

| Field | Rules |
|---|---|
| `title` | String, required, 2 to 255 characters, trimmed |
| `year` | Number, required, between 1888 and the current year |
| `rating` | String, one of `G`, `PG`, `PG-13`, `R` |
| `numberInStock` | Number, required, at least 0, default 0 |
| `isAvailable` | Required **only** when `numberInStock` is more than 0 |

Then answer: which of these rules can Joi check, which can Mongoose check, and which one is easy in Mongoose but awkward in Joi?

---

<!-- lab:lab08-validation -->
## Lab 08: Data Validation and Persistence

Replace the in-memory arrays of the Vivesbib API with MongoDB and add a customers API with validation.

This lab continues where lab05-middleware ended; the starter contains a working version of that lab.

- **Starter template:** [MilanVives/node-lab-08-validation](https://github.com/MilanVives/node-lab-08-validation)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: The Genre model validates its data | 2 |
| R2: GET genre endpoints read from MongoDB | 2 |
| R3: POST /api/genres saves to MongoDB | 2 |
| R4: PUT and DELETE genres change MongoDB | 1 |
| R5: The customers API works with MongoDB | 3 |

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

- Start from the genre router: get it working with MongoDB first (R2–R4), then copy its shape for customers (R5).
- Keep the Mongoose rules and the Joi rules **identical**: same lengths, same required fields. The tests check both.
- Add every customer endpoint to `requests.http`, including a 400 and a 404.
- `npm test` uses an in-memory database: you don't need MongoDB running to test, only to run `npm run dev`.

---

## Check yourself

1. Explain to a classmate why the genre model is checked twice, by Joi and by Mongoose.
2. In your own final project, which field needs a custom validator or a conditional `required`?

---

[← Testing](./09-testing.md) · [Chapter 8](./01-introduction.md) · [Next chapter: Mongoose modeling →](../09-Mongoose-Modeling/01-intro.md)
