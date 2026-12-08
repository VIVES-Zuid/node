# Testing the API

---

## Running it against a real database

```bash
npm run dev
```

```
Connected to MongoDB...
Listening on port 3000...
```

| Error | Cause |
|---|---|
| `connect ECONNREFUSED 127.0.0.1:27017` | No local MongoDB running: start it, or set `MONGODB_URI` to Atlas |
| `bad auth` / timeout | See the Atlas table in [chapter 7](../07-MongoDB/01-mongodb-setup.md) |

---

## A `.http` file with variables

`requests.http`:

```http
@base = http://localhost:3000/api/genres

### All genres
GET {{base}}

### Create a genre: expect 201
# @name created
POST {{base}}
Content-Type: application/json

{ "name": "Comedy" }

### The genre we just created
GET {{base}}/{{created.response.body.$._id}}

### Too short: expect 400
POST {{base}}
Content-Type: application/json

{ "name": "abc" }

### Invalid id: expect 404
GET {{base}}/abc

### Valid id that doesn't exist: expect 404
GET {{base}}/6650a1c2e4b0f1a2b3c4d5e7

### Delete the genre we created
DELETE {{base}}/{{created.response.body.$._id}}
```

- `@base = ...` defines a variable: change the URL in one place.
- `# @name created` names a request, so later requests can use its response: `{{created.response.body.$._id}}`.

No more copying ids by hand. Your final project has a `.http` file like this for every endpoint (P12).

---

## Check in Compass

After the requests above, open Compass on the `vivesbib` database:

- the `genres` collection contains your genres,
- the duplicate check (page 6) is visible under *Indexes*: `name_1`, unique.

Restart the server: the genres are still there. That's what *persistence* means.

---

## How the lab tests do it

The lab tests don't need your MongoDB. `test/helpers/db.js` starts a **temporary MongoDB in memory** (the package `mongodb-memory-server`), connects Mongoose to it, and throws it away afterwards:

```mermaid
flowchart LR
    T[npm test] --> S[start in-memory MongoDB]
    S --> C["mongoose.connect(memory URI)"]
    C --> A["require('../src/app')"]
    A --> R[send requests with supertest]
    R --> X[stop and delete the database]
```

That's the second reason `app.js` doesn't connect: the tests decide which database the app uses. You'll write tests like this yourself in chapter 12.

---

## Check yourself

1. Why does `GET {{base}}/abc` belong in your `.http` file, even though it "doesn't work"?
2. Why can the autograder test your lab without access to your Atlas database?

---

[← Refactoring DELETE](./08-refactoring-delete.md) · [Chapter 8](./01-introduction.md) · [Next: Lab →](./10-lab.md)
