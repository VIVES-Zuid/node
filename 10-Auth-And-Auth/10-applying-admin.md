# Applying Admin

---

## The genres router, protected

```javascript
const auth = require('../middleware/auth');
const admin = require('../middleware/admin');
const validateObjectId = require('../middleware/validateObjectId');

router.get('/', async (req, res) => { ... });
router.get('/:id', validateObjectId, async (req, res) => { ... });
router.post('/', auth, async (req, res) => { ... });
router.put('/:id', [auth, validateObjectId], async (req, res) => { ... });

router.delete('/:id', [auth, admin, validateObjectId], async (req, res) => {
  const genre = await Genre.findByIdAndDelete(req.params.id);
  if (!genre) return res.status(404).send('The genre with the given ID was not found.');
  res.send(genre);
});
```

Lab 10 asks the same for `/api/customers`: an API on the internet must never let anonymous visitors change data.

---

## The test matrix

Every protected route gets these tests, in your `.http` file and later in your automated tests (chapter 12):

| Token | `isAdmin` | Expected | Body |
|---|---|---|---|
| None | | 401 | `Access denied. No token provided.` |
| `not-a-token` | | 400 | `Invalid token.` |
| Valid | `false` | 403 | `Access denied.` |
| Valid | `true`, id doesn't exist | 404 | `The genre with the given ID was not found.` |
| Valid | `true` | 200 | The deleted genre |

```http
### Admin token: log in as the admin
# @name admin
POST {{base}}/auth
Content-Type: application/json

{ "email": "admin@vives.be", "password": "12345" }

### Delete as admin: expect 200
DELETE {{base}}/genres/{{genreId}}
x-auth-token: {{admin.response.body.*}}
```

---

## Who may do what

| Endpoint | Visitor | Logged in | Admin |
|---|---|---|---|
| `GET /api/genres` | Yes | Yes | Yes |
| `POST`, `PUT /api/genres` | 401 | Yes | Yes |
| `DELETE /api/genres/:id` | 401 | 403 | Yes |
| `GET /api/users/me` | 401 | Yes (their own) | Yes (their own) |

Your final project's `SUBMISSION.md` contains a table like this one for all your endpoints.

---

## Check yourself

1. A logged-in user without admin rights sends `DELETE` for a genre that doesn't exist. 403 or 404? Why?
2. Fill in the "who may do what" table for the endpoints of your own project.

---

[← Admin middleware](./09-admin-middleware.md) · [Chapter 10](./01-intro.md) · [Next: Summary & lab →](./11-summary.md)
