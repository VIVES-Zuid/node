# PUT, PATCH & DELETE Requests

---

## PUT or PATCH?

| | `PUT` | `PATCH` |
|---|---|---|
| Meaning | Replace the resource | Change some fields |
| Body | The complete resource | Only the fields that change |
| Example | `{ "name": "Node", "duration": 10 }` | `{ "name": "Node" }` |

`PUT` comes first on this page: the client sends the full object, and you validate it with the same schema as `POST`. `PATCH` follows, with its own schema.

---

## The steps of a PUT

1. Look up the course: **404** if it doesn't exist
2. Validate the body: **400** if it's invalid
3. Update the course
4. Send back the updated course

Steps 1 and 2 are the same as in `GET /:id` and `POST`. Instead of copying the Joi schema, move it into a function:

```javascript
function validateCourse(course) {
  const schema = Joi.object({
    name: Joi.string().min(3).required()
  });
  return schema.validate(course);
}
```

Now `POST` and `PUT` validate in exactly the same way, and a new rule only has to be added once.

---

## PUT

```javascript
app.put('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');

  const { error } = validateCourse(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  course.name = req.body.name;
  res.send(course);
});
```

`course` is a reference to the object **in** the array, so changing `course.name` changes the array.

---

## PATCH

`PATCH` changes only the fields the client sends. The schema is different: no field is required, but the body may not be empty.

```javascript
function validateCoursePatch(course) {
  const schema = Joi.object({
    name:     Joi.string().min(3),
    duration: Joi.number().integer().min(1)
  }).min(1);                                  // at least one field
  return schema.validate(course);
}

app.patch('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');

  const { error, value } = validateCoursePatch(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  Object.assign(course, value);               // copy only the fields that were sent
  res.send(course);
});
```

| Body | Result |
|---|---|
| `{ "name": "Node advanced" }` | Only the name changes |
| `{}` | 400: `"value" must have at least 1 key` |
| `{ "id": 99 }` | 400: `"id" is not allowed`; the client can't change the id |

---

## DELETE

```javascript
app.delete('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');

  const index = courses.indexOf(course);
  courses.splice(index, 1);

  res.send(course);
});
```

- `indexOf(course)` gives the position of the course in the array.
- `splice(index, 1)` removes one element at that position.
- By convention, you send back what you deleted.

---

## Test all error cases

```http
### Update: expect 200
PUT http://localhost:3000/api/courses/1
Content-Type: application/json

{ "name": "Updated course" }

### Update with a short name: expect 400
PUT http://localhost:3000/api/courses/1
Content-Type: application/json

{ "name": "ab" }

### Update an unknown course: expect 404
PUT http://localhost:3000/api/courses/99
Content-Type: application/json

{ "name": "Does not exist" }

### Patch only the name: expect 200
PATCH http://localhost:3000/api/courses/1
Content-Type: application/json

{ "name": "Patched course" }

### Patch with an empty body: expect 400
PATCH http://localhost:3000/api/courses/1
Content-Type: application/json

{}

### Delete: expect 200
DELETE http://localhost:3000/api/courses/3

### Delete again: expect 404
DELETE http://localhost:3000/api/courses/3
```

A `.http` file that also contains the requests that **should fail** is the fastest way to check your error handling. Your final project needs one for every endpoint (P12).

---

## The complete API

```javascript
const express = require('express');
const Joi = require('joi');
const app = express();

app.use(express.json());

const courses = [
  { id: 1, name: 'course1' },
  { id: 2, name: 'course2' },
  { id: 3, name: 'course3' }
];

app.get('/api/courses', (req, res) => {
  res.send(courses);
});

app.get('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');
  res.send(course);
});

app.post('/api/courses', (req, res) => {
  const { error } = validateCourse(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const course = { id: Math.max(0, ...courses.map(c => c.id)) + 1, name: req.body.name };
  courses.push(course);
  res.status(201).send(course);
});

app.put('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');

  const { error } = validateCourse(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  course.name = req.body.name;
  res.send(course);
});

app.delete('/api/courses/:id', (req, res) => {
  const course = courses.find(c => c.id === parseInt(req.params.id));
  if (!course) return res.status(404).send('The course with the given ID was not found.');

  courses.splice(courses.indexOf(course), 1);
  res.send(course);
});

function validateCourse(course) {
  const schema = Joi.object({ name: Joi.string().min(3).required() });
  return schema.validate(course);
}

app.listen(3000, () => console.log('Listening on port 3000...'));
```

---

## Check yourself

1. In `PUT`, why do we look up the course **before** validating the body? What would change if you swapped the two?
2. The same three lines (`find`, `if (!course)`, `404`) appear in `GET`, `PUT` and `DELETE`. How could you avoid repeating them? (Chapter 5 gives one answer.)
3. What happens to the courses you created when you restart the server? Why?
4. Why do we use `value` from Joi in `Object.assign` and not `req.body`? What could a client do otherwise?

---

[← POST requests](./03-post-requests.md) · [Chapter 4](./README.md) · [Next: Tools & configuration →](./05-tools-best-practices.md)
