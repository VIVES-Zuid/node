# Chapter 10: Authentication & Authorization

Users, passwords and tokens: who may read, change and delete what in the Vivesbib API.

---

## What you'll be able to do

- Explain the difference between authentication and authorization
- Store passwords safely with bcrypt, and explain why you never store them as text
- Log a user in and give them a JSON Web Token (JWT)
- Protect routes with an `auth` middleware, and admin-only routes with `[auth, admin]`
- Keep the signing key out of your code, and answer 400, 401 and 403 at the right moments

---

## Two words

| | Question | Example | Fails with |
|---|---|---|---|
| **Authentication** | **Who** are you? | Logging in with email and password | 401 Unauthorized |
| **Authorization** | What **may** you do? | Only an admin may delete a genre | 403 Forbidden |

Authentication comes first: you can't decide what someone may do until you know who they are.

---

## The goal for Vivesbib

| | Create | Read | Update | Delete |
|---|---|---|---|---|
| Visitor | No | Yes | No | No |
| Logged in | Yes | Yes | Yes | No |
| Admin | Yes | Yes | Yes | Yes |

Two new endpoints make it possible:

| Endpoint | Body | Returns |
|---|---|---|
| `POST /api/users` (register) | `{ name, email, password }` | The user (no password), and a token in the header `x-auth-token` |
| `POST /api/auth` (log in) | `{ email, password }` | A token |

---

## The whole flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /api/auth { email, password }
    S->>S: bcrypt.compare(password, hash)
    S-->>C: token (a JWT)
    C->>S: POST /api/genres + header x-auth-token
    S->>S: auth middleware: jwt.verify(token)
    S-->>C: 201 Created
```

The server keeps no list of logged-in users. The token itself proves who you are, because only the server can sign it.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 9 and lab 09 |
| 0:10–0:40 | Page 2, live: the user model, registration, bcrypt |
| 0:40–1:05 | Page 3, live: login, JWT, the private key in an environment variable |
| 1:05–1:25 | Pages 4–6: the `auth` middleware, protecting routes, `/me` |
| 1:25–1:40 | Pages 7–10: logout, `isAdmin`, the `admin` middleware |
| 1:40–1:50 | In-class exercise: break the token (page 11) |
| 1:50–2:00 | Start lab 10 |

At home: lab 10. Step 9 of your final project: users, login, `auth` and `admin` on your routes (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | Introduction | This page |
| 2 | [User model & registration](./02-user-model.md) | `User`, `_.pick`, bcrypt |
| 3 | [Login & JWT](./03-login-and-jwt.md) | `POST /api/auth`, tokens, `config`, `generateAuthToken` |
| 4 | [Auth middleware](./04-auth-middleware.md) | 401 and 400, `req.user` |
| 5 | [Protecting routes](./05-protecting-routes.md) | `auth` on changes, testing with `.http` |
| 6 | [The current user](./06-current-user.md) | `GET /api/users/me` |
| 7 | [Logging out](./07-user-logout.md) | Why the server can't, expiry |
| 8 | [Roles](./08-role-based-auth.md) | `isAdmin` in the user and the token |
| 9 | [Admin middleware](./09-admin-middleware.md) | 403, middleware order |
| 10 | [Applying admin](./10-applying-admin.md) | `[auth, admin]`, the test matrix |
| 11 | [Summary & lab](./11-summary.md) | Recap, in-class exercise, **Lab 10** |

---

[Course home](../README.md) · [← Chapter 9](../09-Mongoose-Modeling/01-intro.md) · [Next: User model & registration →](./02-user-model.md)
