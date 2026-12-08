# Chapter 4: Building APIs with Express

In chapter 2 you built a server with the `http` module and a chain of `if` statements. In this chapter you replace that with **Express** and build a complete CRUD API: create, read, update and delete.

---

## What you'll be able to do

- Explain what a REST API is and which HTTP method belongs to which operation
- Build an Express app with `GET`, `POST`, `PUT` and `DELETE` routes
- Read route parameters, query strings and a JSON body
- Validate input with Joi and answer with the right status code
- Test every endpoint with a `.http` file

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 3 and lab 03 |
| 0:10–1:15 | Pages 1–4, with live coding: one courses API, built step by step |
| 1:15–1:30 | In-class exercise *authors* (page 5) |
| 1:30–1:40 | "Check yourself" questions in pairs, then together |
| 1:40–2:00 | Start lab 04 |

At home: finish lab 04, then step 3 of your final project: your first resource with in-memory CRUD (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | [REST & Express](./01-rest-and-express.md) | REST, a first Express app, `req` and `res` |
| 2 | [GET requests](./02-get-requests.md) | Route parameters, query strings, filtering, sorting and paging, 404 |
| 3 | [POST requests](./03-post-requests.md) | Request body, `201 Created`, testing with `.http`, validation with Joi |
| 4 | [PUT, PATCH & DELETE requests](./04-put-delete-requests.md) | Replacing, changing and deleting, reusing validation |
| 5 | [Tools & configuration](./05-tools-best-practices.md) | `node --watch`, environment variables, project layout, debugging a request, in-class exercise · **Lab 04** |

---

## Tools

| Tool | What for | Install |
|---|---|---|
| Express 5 | Web framework | `npm i express` |
| Joi | Input validation | `npm i joi` |
| REST Client | Send requests from a `.http` file in VS Code | VS Code extension |
| `node --watch` | Restart the server on every save | Built into Node.js |

Postman works too, but the labs and the final project use `.http` files (P12).

---

## The running example

All pages build one API for **courses**, kept in an array in memory:

```javascript
const courses = [
  { id: 1, name: 'course1' },
  { id: 2, name: 'course2' },
  { id: 3, name: 'course3' }
];
```

In lab 04 you build the same API for the **genres** of the Vivesbib library. In chapter 8 the array is replaced by MongoDB.

---

[Course home](../README.md) · [← Chapter 3: npm](../03-Node-NPM/README.md) · [Start: REST & Express →](./01-rest-and-express.md)
