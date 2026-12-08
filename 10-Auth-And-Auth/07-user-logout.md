# Logging Out

---

## The server can't log you out

The server doesn't store tokens: it only checks signatures. So there's nothing on the server to delete.

**Logging out = the client deletes its token.** Without it, the next request gets a 401.

| | Sessions | JWT |
|---|---|---|
| Server stores | Every logged-in session | Nothing |
| Log out | Delete the session on the server | Delete the token on the client |
| Effect | Immediate | A copied token stays valid until it expires |
| Several servers | Must share session storage | Each server only needs the key |

---

## A token that expires

Without an expiry, a stolen token works **forever**:

```javascript
jwt.sign({ _id: this._id, isAdmin: this.isAdmin }, key, { expiresIn: '1h' });
```

After an hour, `jwt.verify` throws `TokenExpiredError`, and the `auth` middleware answers 400.

| Measure | Why |
|---|---|
| Short expiry (`15m` to `1h`) | Limits what a stolen token can do |
| HTTPS only | Nobody can read the token on the way (chapter 13) |
| Refresh tokens | A long-lived second token, stored on the server so it **can** be revoked, used to get new short-lived tokens |

Refresh tokens are beyond this course; for your final project, an expiry is enough.

---

## Check yourself

1. A user clicks "log out", but an attacker copied their token yesterday. Can the attacker still use it?
2. Why does storing every token in the database undo the main advantage of JWT?

---

[← The current user](./06-current-user.md) · [Chapter 10](./01-intro.md) · [Next: Roles →](./08-role-based-auth.md)
