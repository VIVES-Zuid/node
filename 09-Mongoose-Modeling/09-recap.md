# Recap & Exercise

---

## Decision guide

```mermaid
flowchart TD
    Q1{"Read together with<br/>the parent?"} -- no --> R[Reference]
    Q1 -- yes --> Q2{"Can it grow<br/>without limit?"}
    Q2 -- yes --> R
    Q2 -- no --> Q3{"Shared by many parents<br/>and changes often?"}
    Q3 -- yes --> H["Reference<br/>(+ copy what you show: hybrid)"]
    Q3 -- no --> E[Embed]
```

---

## Cheat sheet

| Task | Code |
|---|---|
| Reference in a schema | `author: { type: mongoose.Schema.Types.ObjectId, ref: 'Author' }` |
| Load a reference | `.populate('author', 'name -_id')` |
| Embed one document | `author: authorSchema` |
| Embed an array | `reviews: [reviewSchema]` |
| Add to an array | `movie.reviews.push({...}); await movie.save();` |
| Find in an array | `movie.reviews.id(reviewId)` |
| Remove from an array | `movie.reviews.pull(reviewId); await movie.save();` |
| Query inside | `Movie.find({ 'reviews.rating': 5 })` |
| Update inside | `{ $set: { 'author.name': 'X' } }` |
| Validate an id | `mongoose.Types.ObjectId.isValid(id)` |
| Several writes, all or nothing | `mongoose.connection.transaction(async (session) => { ... })` |

---

## Common mistakes

| Mistake | Effect |
|---|---|
| Saving a subdocument instead of the parent | Nothing is stored |
| A field not in the schema | Silently dropped |
| Referencing everything "like in SQL" | `populate` everywhere, slow and complex |
| Embedding something that grows forever | Documents keep growing toward the 16 MB limit |
| No check that a referenced id exists | References to nothing |
| `{ session }` missing in a transaction | That write isn't protected |

---

## In-class exercise: model it

10 minutes, in pairs, on paper. A **sports club** has:

- members (name, email, date of birth, address)
- teams (name, age category, coach: a member)
- matches (date, opponent, score, the players who took part)
- training sessions per team (date, location, attendance)

For every relation: embed or reference? Write one sentence of justification per choice, exactly as `SUBMISSION.md` of your final project asks (P3). Then compare with another pair: where do you disagree, and who has the better argument?

---

## Check yourself

1. Explain the hybrid approach with an example from your own project.
2. Which of your own collections could be **embedded** instead of referenced? What would you gain?

---

[← Transactions](./08-transactions.md) · [Chapter 9](./01-intro.md) · [Next: Lab →](./10-lab.md)
