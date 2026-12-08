# Admin Middleware

---

## `src/middleware/admin.js`

```javascript
function admin(req, res, next) {
  if (!req.user.isAdmin) return res.status(403).send('Access denied.');
  next();
}

module.exports = admin;
```

| Status | Means | Example |
|---|---|---|
| 401 Unauthorized | We don't know who you are | No token |
| 403 Forbidden | We know who you are, and the answer is no | Valid token, not an admin |

(The name "Unauthorized" for 401 is a historical mistake in HTTP: it really means "unauthenticated".)

---

## Order matters

`admin` reads `req.user`, which `auth` sets. So `auth` must run first:

```javascript
router.delete('/:id', [auth, admin, validateObjectId], async (req, res) => { ... });
```

```mermaid
flowchart LR
    R[DELETE] --> A{auth}
    A -- no token --> E401[401]
    A -- bad token --> E400[400]
    A -- ok --> AD{admin}
    AD -- not admin --> E403[403]
    AD -- admin --> H[handler]
```

Swap them, `[admin, auth]`, and `req.user` is `undefined`: `req.user.isAdmin` throws a `TypeError`, and every request gets a 500.

---

## Check yourself

1. What's the difference between 401 and 403, in one sentence each?
2. Why do you never use `admin` without `auth` in front of it?

---

[← Roles](./08-role-based-auth.md) · [Chapter 10](./01-intro.md) · [Next: Applying admin →](./10-applying-admin.md)
