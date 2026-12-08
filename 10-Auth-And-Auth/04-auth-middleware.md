# Auth Middleware

---

## One check, many routes

Every route that changes data needs the same check: is there a token, and is it valid? Written in every route, that's dozens of copies. A middleware (chapter 5) does it once.

`src/middleware/auth.js`:

```javascript
const jwt = require('jsonwebtoken');
const config = require('config');

function auth(req, res, next) {
  const token = req.header('x-auth-token');
  if (!token) return res.status(401).send('Access denied. No token provided.');

  try {
    req.user = jwt.verify(token, config.get('jwtPrivateKey'));
    next();
  } catch {
    res.status(400).send('Invalid token.');
  }
}

module.exports = auth;
```

---

## What happens

```mermaid
flowchart LR
    R[Request] --> T{"x-auth-token<br/>header?"}
    T -- no --> E401[401 Access denied]
    T -- yes --> V{"jwt.verify"}
    V -- throws --> E400[400 Invalid token]
    V -- ok --> U["req.user = payload"] --> N["next(): the route"]
```

| Status | When | Message (lab 10) |
|---|---|---|
| 401 | No token at all | `Access denied. No token provided.` |
| 400 | A token, but not valid (changed, wrong key, garbage) | `Invalid token.` |
| 403 | Valid token, but not allowed (page 9) | `Access denied.` |

`req.user` is the decoded payload: `{ _id, isAdmin, iat }`. Every route after `auth` can use it, and can trust it: it was signed by your server.

---

## Check yourself

1. Why does `jwt.verify` sit inside a `try`?
2. What is in `req.user`, and why can a route trust `req.user._id` but not `req.body.userId`?

---

[← Login & JWT](./03-login-and-jwt.md) · [Chapter 10](./01-intro.md) · [Next: Protecting routes →](./05-protecting-routes.md)
