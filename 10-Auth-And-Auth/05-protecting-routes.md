# Protecting Routes

---

## `auth` on the routes that change data

A route can have middleware between the path and the handler:

```javascript
// src/routes/genres.js
const auth = require('../middleware/auth');

router.get('/', async (req, res) => { ... });                        // public
router.get('/:id', validateObjectId, async (req, res) => { ... });   // public

router.post('/', auth, async (req, res) => { ... });
router.put('/:id', [auth, validateObjectId], async (req, res) => { ... });
router.delete('/:id', [auth, validateObjectId], async (req, res) => { ... });   // + admin, page 10
```

The handlers themselves don't change: if they run, the user is logged in.

Several middleware functions go in an array, and run in that order.

---

## Testing with a `.http` file

Log in once, and reuse the token with a named request (chapter 8):

```http
@base = http://localhost:3000/api

### Log in
# @name login
POST {{base}}/auth
Content-Type: application/json

{ "email": "student@vives.be", "password": "12345" }

### No token: expect 401
POST {{base}}/genres
Content-Type: application/json

{ "name": "Action" }

### Invalid token: expect 400
POST {{base}}/genres
Content-Type: application/json
x-auth-token: not-a-token

{ "name": "Action" }

### Valid token: expect 201
POST {{base}}/genres
Content-Type: application/json
x-auth-token: {{login.response.body.*}}

{ "name": "Action" }
```

The login response is plain text, the token itself: `{{login.response.body.*}}` takes the whole body.

---

## Check yourself

1. Why are the `GET` routes left public?
2. In which order do `auth` and `validateObjectId` run in the `PUT` above, and does it matter?

---

[← Auth middleware](./04-auth-middleware.md) · [Chapter 10](./01-intro.md) · [Next: The current user →](./06-current-user.md)
