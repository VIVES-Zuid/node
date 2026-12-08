# GET Requests

---

## Route parameters

A `:name` in the path matches any value, and Express puts it in `req.params`:

```javascript
app.get('/api/courses/:id', (req, res) => {
  res.send(req.params.id);
});
```

| URL | `req.params` |
|---|---|
| `/api/courses/1` | `{ id: '1' }` |
| `/api/courses/42` | `{ id: '42' }` |

You can use more than one:

```javascript
app.get('/api/posts/:year/:month', (req, res) => {
  res.send(req.params);   // /api/posts/2027/02 → { year: '2027', month: '02' }
});
```

> Every value in `req.params` is a **string**, even when it looks like a number.

---

## Query strings

Everything after the `?` ends up in `req.query`:

```javascript
app.get('/api/posts/:year/:month', (req, res) => {
  res.send(req.query);
});
```

`/api/posts/2027/02?sortBy=name&limit=10` → `{ sortBy: 'name', limit: '10' }`

| | Route parameter | Query string |
|---|---|---|
| Looks like | `/api/courses/1` | `/api/courses?sortBy=name` |
| Use for | What you need: *which* resource | What's optional: sorting, filtering, paging |
| Missing | The route doesn't match | The value is `undefined` |

---

## Filter and sort with `req.query`

The list endpoint can use the query string to give the client only what it asks for:

```javascript
app.get('/api/courses', (req, res) => {
  let result = courses;

  if (req.query.name) {
    result = result.filter(c => c.name.includes(req.query.name));
  }
  if (req.query.sortBy === 'name') {
    result = [...result].sort((a, b) => a.name.localeCompare(b.name));
  }

  res.send(result);
});
```

| Request | Result |
|---|---|
| `GET /api/courses` | All courses |
| `GET /api/courses?name=node` | Only courses with `node` in their name |
| `GET /api/courses?sortBy=name` | All courses, sorted by name |

Why `[...result].sort()`? `sort()` changes the array it's called on. Without the copy, one request would reorder the data for everyone.

---

## Paging

A list with 10,000 items is too big to send at once. The client asks for one page:

```javascript
const page = parseInt(req.query.page) || 1;
const pageSize = parseInt(req.query.pageSize) || 10;

result = result.slice((page - 1) * pageSize, page * pageSize);
```

| Request | Items |
|---|---|
| `?page=1&pageSize=2` | items 0 and 1 |
| `?page=2&pageSize=2` | items 2 and 3 |
| no query | the first 10 |

`parseInt('abc')` is `NaN`, and `NaN || 1` is `1`: an invalid value falls back to the default. In chapter 7 MongoDB does the filtering, sorting and paging for you (`find`, `sort`, `skip`, `limit`), but the URL design stays the same.

---

## Get one course

```javascript
app.get('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');

  res.send(course);
});
```

Three things to notice:

1. `parseInt()`: `req.params.id` is the string `'1'`, and `1 === '1'` is `false`.
2. `return`: without it, the code continues and calls `res.send()` a second time.
3. `404`: the URL is valid, but the resource doesn't exist.

---

## Status codes you'll use in this course

| Code | Name | When |
|---|---|---|
| `200` | OK | Default: everything worked |
| `201` | Created | A `POST` created something (optional in this chapter) |
| `400` | Bad Request | The input is invalid |
| `401` | Unauthorized | Not logged in (chapter 10) |
| `403` | Forbidden | Logged in, but not allowed (chapter 10) |
| `404` | Not Found | The resource doesn't exist |
| `500` | Internal Server Error | A bug on the server (chapter 11) |

Rule of thumb: **4xx** means the client did something wrong, **5xx** means the server did.

---

## Test it

`requests.http` (VS Code extension **REST Client**):

```http
### All courses
GET http://localhost:3000/api/courses

### One course
GET http://localhost:3000/api/courses/1

### Unknown course: expect 404
GET http://localhost:3000/api/courses/99

### Filter, sort and page
GET http://localhost:3000/api/courses?name=course&sortBy=name&page=1&pageSize=2
```

Click **Send Request** above a request; the response, including the status code, opens on the right.

---

## Check yourself

1. What does `GET /api/courses/abc` return with the code above, and why? (Hint: what is `parseInt('abc')`?)
2. You remove the `return` before `res.status(404)`. What happens for `GET /api/courses/99`?
3. Should `GET /api/courses?pageSize=5` and `GET /api/courses/5` mean the same thing? Why not?
4. What does `GET /api/courses?page=0` return with the paging code above? How would you fix it?

---

[← REST & Express](./01-rest-and-express.md) · [Chapter 4](./README.md) · [Next: POST requests →](./03-post-requests.md)
