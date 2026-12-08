# Summary & Lab 10

---

## What you built

```
src/
├── server.js               stops when jwtPrivateKey is missing
├── middleware/
│   ├── auth.js             token → req.user, or 401 / 400
│   └── admin.js            req.user.isAdmin, or 403
├── models/
│   └── user.js             User, validate, generateAuthToken
└── routes/
    ├── users.js            POST / (register), GET /me
    ├── auth.js             POST / (log in)
    └── genres.js           auth on changes, [auth, admin] on DELETE
config/
├── default.json                      "jwtPrivateKey": ""
└── custom-environment-variables.json "jwtPrivateKey": "vivesbib_jwtPrivateKey"
```

---

## Security checklist

| | Check |
|---|---|
| Passwords | Hashed with bcrypt, never sent back, never in a token |
| Login errors | One message for "unknown email" and "wrong password" |
| Private key | In an environment variable, not in Git; the server refuses to start without it |
| Input | `_.pick` on what you accept: no `isAdmin` from the client |
| Routes | Every change needs `auth`; every delete or admin action `[auth, admin]` |
| Ownership | "Own data only" compares with `req.user._id`, never with an id from the body |

---

## In-class exercise: break the token

10 minutes, in pairs.

1. Register, log in, and paste your token into [jwt.io](https://jwt.io). What can you read?
2. On jwt.io, change `isAdmin` to `true` and copy the new token. Try to delete a genre with it. What does the server answer, and why?
3. Restart the server with a **different** `vivesbib_jwtPrivateKey`. Does your old token still work?
4. Explain to each other what an attacker could do with the real private key.

---

<!-- lab:lab10-auth -->
## Lab 10: Authentication and Authorization

Add users, login with JSON Web Tokens, and protect the Vivesbib API with authentication and an admin role.

This lab continues where lab08-validation ended; the starter contains a working version of that lab.

- **Starter template:** [MilanVives/node-lab-10-auth](https://github.com/MilanVives/node-lab-10-auth)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: POST /api/users registers a user | 2 |
| R2: POST /api/auth logs a user in | 2 |
| R3: The auth middleware protects changes to genres | 2 |
| R4: GET /api/users/me returns the current user | 2 |
| R5: Only admins can delete genres | 2 |

The README in your repository explains every requirement in detail.

**Work locally**

```bash
npm install
npm test                                                      # all requirements
node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # one requirement
```

**Submit:** commit your work, then run `npm run submit`. You can submit as often as you like; the latest submission counts.

**Feedback:** after a few minutes the **Releases** page of your repository shows your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can add comments in the **Feedback** pull request.
<!-- /lab -->

---

## Tips

- The messages are tested **exactly**, including the final period: copy them from the lab README.
- `npm test` sets its own private key; for `npm run dev` you set `vivesbib_jwtPrivateKey` yourself (page 3).
- Make one admin in Compass, and log in again afterwards to get a token with `isAdmin: true`.

---

## Check yourself

1. Explain the difference between authentication and authorization with an example from your own project.
2. Why does `generateAuthToken` belong on the user model and not in a route file?
3. Which status codes mean: no token, invalid token, not an admin?
4. How does `/me` prevent users from reading other users' data?

---

[← Applying admin](./10-applying-admin.md) · [Chapter 10](./01-intro.md) · [Next chapter: Error handling →](../11-Error-Handling/01-introduction.md)
