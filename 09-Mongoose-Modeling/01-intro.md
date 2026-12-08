# Chapter 9: Mongoose Modeling

How to model related data in MongoDB: embed it, reference it, or both. This is the most important design decision in your final project (P3).

---

## What you'll be able to do

- Choose between embedding and referencing, and **defend** the choice
- Reference another collection and load it with `populate()`
- Embed a document, or an array of documents, and add, change and remove items in it
- Explain what's inside an ObjectId
- Keep several writes consistent with a transaction

---

## One question, two answers

A course has an author. Where do you store the author?

```mermaid
flowchart LR
    subgraph Referencing
      C1["course<br/>author: ObjectId"] -- "populate()" --> A1["authors collection"]
    end
    subgraph Embedding
      C2["course<br/>author: { name, bio }"]
    end
```

| | Embedding | Referencing |
|---|---|---|
| Read a course with its author | 1 query | 2 queries (`populate`) |
| Author changes their name | Update every course | Update 1 document |
| Data can get out of sync | Yes | No |
| Good for | Data that belongs to the parent and is read together with it | Data that is shared, large, or changes on its own |

MongoDB has no foreign keys and no `JOIN`: nothing checks that a referenced author really exists. That's your code's job.

---

## The rule in this course

> **Embed by default. Reference when you have a reason.**

That's the opposite of a relational database, where you always normalize. Good reasons to reference:

| Reason | Example |
|---|---|
| The data is **shared** by many documents and changes | An author with a bio, used by 50 courses |
| The data **grows without limit** | All orders of a customer, all comments on a popular post |
| The data is **used on its own** | A user logs in without loading their courses |
| A document would get **too big** | MongoDB's limit is 16 MB per document |

In your final project, every reference needs its reason written in `SUBMISSION.md` (P3). Expect a question about it in the oral defense.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 8 and lab 08 |
| 0:10–0:30 | Pages 1–3: embedding vs referencing, the hybrid approach |
| 0:30–0:50 | Page 4, live: references and `populate()` |
| 0:50–1:15 | Pages 5–6, live: embedded documents and arrays (the core of lab 09) |
| 1:15–1:35 | Pages 7–8: ObjectIds, transactions |
| 1:35–1:45 | In-class exercise: model it (page 9) |
| 1:45–2:00 | Start lab 09 · **Checkpoint 2** walkthroughs |

At home: lab 09. Step 8 of your final project: all four collections, embedded subdocuments, references (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | Introduction | This page |
| 2 | [Referencing & embedding](./02-referencing-embedding.md) | Both in code, side by side |
| 3 | [Hybrid approach](./03-hybrid-approach.md) | A reference plus a copy of what you show often |
| 4 | [Referencing documents](./04-referencing-documents.md) | `ref`, `populate()` |
| 5 | [Embedding documents](./05-embedding-documents.md) | Subdocuments, updating them |
| 6 | [Arrays of subdocuments](./06-arrays-subdocuments.md) | `push`, `id()`, `pull`, querying with dot notation |
| 7 | [ObjectIds](./07-objectids.md) | What's inside, why the driver creates them |
| 8 | [Transactions](./08-transactions.md) | All or nothing across documents |
| 9 | [Recap & exercise](./09-recap.md) | A decision guide, in-class exercise |
| 10 | [Lab](./10-lab.md) | **Lab 09**: movie reviews |
| 11 | [Extra practice](./11-classroom-lab.md) | Not graded |

---

[Course home](../README.md) · [← Chapter 8](../08-Data-Validation/01-introduction.md) · [Next: Referencing & embedding →](./02-referencing-embedding.md)
