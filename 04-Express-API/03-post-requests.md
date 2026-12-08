# POST Requests & Validation

---

## Create a course

```javascript
app.use(express.json());

app.post('/api/courses', (req, res) => {
  const course = {
    id: courses.length + 1,
    name: req.body.name
  };
  courses.push(course);
  res.send(course);
});
```

`app.use(express.json())` reads the JSON body of the request and puts it in `req.body`. Put it at the top, before your routes.

> **Express 5:** without `express.json()`, `req.body` is `undefined`, and `req.body.name` crashes the request with a `TypeError`. (In Express 4 it was an empty object.)

---

## `201 Created`

`res.send(course)` answers `200 OK`. For a `POST` that created something, `201 Created` is more precise:

```javascript
res.status(201).send(course);
```

The client then knows, from the status code alone, that something new exists. Use 201 from now on; the lab accepts both 200 and 201.

| Request | Success status |
|---|---|
| `GET`, `PUT`, `PATCH` | `200 OK` |
| `POST` that creates | `201 Created` |
| `DELETE` | `200 OK` with the deleted item (or `204 No Content` without a body) |

---

## Send a POST from a `.http` file

A browser can only send `GET` from the address bar, so use REST Client:

```http
### Create a course
POST http://localhost:3000/api/courses
Content-Type: application/json

{
  "name": "new course"
}
```

Response: `201 Created`

```json
{ "id": 4, "name": "new course" }
```

The blank line between the headers and the body is required. Forget `Content-Type: application/json`, and `express.json()` ignores the body: `req.body` is `undefined`.

Prefer Postman? *Body → raw → JSON* does the same.

---

## Think about it: the id

```javascript
id: courses.length + 1
```

Start with courses 1, 2 and 3. Delete course 2 (page 4), then create a new course.

- What is `courses.length` at that moment?
- Which id does the new course get?
- What does `GET /api/courses/3` return now?

A safer choice is **one higher than the highest id**:

```javascript
const id = Math.max(0, ...courses.map(c => c.id)) + 1;
```

That's what lab 04 asks. In chapter 7, MongoDB creates the ids for you, and this problem disappears.

---

## Never trust input

What if the client sends:

- no `name` at all?
- `"name": ""`?
- `"name": 42`?
- `"name": "a"`?

You can check it by hand:

```javascript
if (!req.body.name || req.body.name.length < 3) {
  return res.status(400).send('Name is required and must be at least 3 characters.');
}
```

That works for one field. With ten fields and rules for each, it turns into a wall of `if`s. That's what **Joi** is for.

---

## Validation with Joi

```bash
npm i joi
```

```javascript
const Joi = require('joi');

app.post('/api/courses', (req, res) => {
  const schema = Joi.object({
    name: Joi.string().min(3).required()
  });

  const { error } = schema.validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const course = { id: courses.length + 1, name: req.body.name };
  courses.push(course);
  res.status(201).send(course);
});
```

You describe **what valid input looks like**; Joi checks it and explains what's wrong.

---

## What Joi returns

`schema.validate(req.body)` returns an object with `value` and, when the input is invalid, `error`:

| You send | `error.details[0].message` |
|---|---|
| `{ "name": "a" }` | `"name" length must be at least 3 characters long` |
| `{ "name": "" }` | `"name" is not allowed to be empty` |
| `{}` | `"name" is required` |
| `{ "name": 42 }` | `"name" must be a string` |
| `{ "name": "node", "x": 1 }` | `"x" is not allowed` |

Send only the message to the client, not the whole `error` object: it contains internals the client doesn't need.

---

## More Joi rules

```javascript
const schema = Joi.object({
  name:        Joi.string().min(3).max(50).required(),
  email:       Joi.string().email().required(),
  age:         Joi.number().integer().min(18),
  level:       Joi.string().valid('beginner', 'advanced'),
  description: Joi.string().allow('')
});
```

Fields without `.required()` are optional. Fields that aren't in the schema are refused.

The full list is in the [Joi API documentation](https://joi.dev/api/). You'll need it for your final project (P5).

---

## Validate the query string too

The body isn't the only input. `req.query` and `req.params` come from the client as well:

```javascript
const querySchema = Joi.object({
  name:     Joi.string(),
  sortBy:   Joi.string().valid('name', 'id'),
  page:     Joi.number().integer().min(1),
  pageSize: Joi.number().integer().min(1).max(100)
});

app.get('/api/courses', (req, res) => {
  const { error } = querySchema.validate(req.query);
  if (error) return res.status(400).send(error.details[0].message);
  // ... filter, sort, page
});
```

Now `?page=0` and `?pageSize=100000` get a clear 400 instead of a strange result. Joi converts `'2'` to a number for the check, so query values (always strings) pass `Joi.number()`.

Your final project validates **all** input: body, params and query (P5).

---

## Check yourself

1. Which status code does a failed validation return, and why not 404 or 500?
2. A client sends `{ "name": "Node", "price": 10 }`. What happens with the schema above, and how would you allow `price`?
3. You moved `app.use(express.json())` below your routes. What happens on `POST /api/courses`?
4. Why does a `POST` deserve `201` but a `PUT` only `200`?
5. Send the `POST` without the `Content-Type` header. Joi doesn't complain, but the server answers 500. Why? (Hint: what does Joi say about `undefined`?) Chapter 5 shows a fix.

---

[← GET requests](./02-get-requests.md) · [Chapter 4](./README.md) · [Next: PUT & DELETE →](./04-put-delete-requests.md)
