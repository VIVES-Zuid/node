# Lab 09: Movie Review Database

---

## The scenario

You build the data layer of a movie review site. Every movie contains its reviews **embedded**, as an array of subdocuments: reviews are always read together with their movie, a movie has a limited number of them, and a review never exists on its own.

```mermaid
flowchart LR
    M["movie<br/>title, genre, year"] --> R["reviews: [ ]"]
    R --> R1["review 1<br/>reviewer, rating, comment"]
    R --> R2["review 2"]
    R --> R3["review 3"]
```

The schemas are given in `src/movies.js`. Don't change them: implement the functions.

---

<!-- lab:lab09-modeling -->
## Lab 09: Mongoose Modeling

Model a movie review database with embedded documents and work with arrays of subdocuments.

- **Starter template:** [MilanVives/node-lab-09-modeling](https://github.com/MilanVives/node-lab-09-modeling)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: createMovie saves a movie with an embedded review | 2 |
| R2: addReview adds a review to a movie | 2 |
| R3: updateReview changes one review | 2 |
| R4: removeReview deletes one review | 1 |
| R5: getTopRated finds movies with a 5-star review | 2 |
| R6: getAverageRating computes the average rating | 1 |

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

## Hints

| Requirement | Look at |
|---|---|
| R1 | `Movie.create({ ..., reviews: [firstReview] })` |
| R2–R4 | [Arrays of subdocuments](./06-arrays-subdocuments.md): `push`, `id()`, `pull`, and **save the movie** |
| R5 | Dot notation: `{ 'reviews.rating': 5 }` |
| R6 | `reduce` over `movie.reviews`, and don't divide by zero |

Every function **returns** its result; the tests call them directly against an in-memory database.

Done early? Add `getMoviesReviewedBy(reviewer)`, and think about how you'd expose these functions as REST endpoints (`/api/movies/:id/reviews/:reviewId`).

---

[← Recap & exercise](./09-recap.md) · [Chapter 9](./01-intro.md) · [Extra practice →](./11-classroom-lab.md)
