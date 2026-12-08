# The Current User

---

## `GET /api/users/me`

A logged-in user wants to see their own profile. The obvious route is unsafe:

```http
GET /api/users/6650a1c2e4b0f1a2b3c4d5e6
```

Change the id, and you see someone else's profile. Instead, take the id from the **token**:

```javascript
// src/routes/users.js
const auth = require('../middleware/auth');

router.get('/me', auth, async (req, res) => {
  const user = await User.findById(req.user._id).select('-password');
  res.send(user);
});
```

| Part | Why |
|---|---|
| `req.user._id` | Comes from the verified token, so the user can't change it |
| `.select('-password')` | Everything except the password hash |

```json
{ "_id": "6650a1c2e4b0f1a2b3c4d5e6", "name": "Vives", "email": "student@vives.be", "__v": 0 }
```

Put `/me` **before** any `/:id` route in the same router: otherwise Express matches `me` as an id.

---

## The same idea, everywhere

"Users may only change their own data" works the same way: compare the owner with `req.user._id`.

```javascript
router.delete('/:id', [auth, validateObjectId], async (req, res) => {
  const review = await Review.findById(req.params.id);
  if (!review) return res.status(404).send('Review not found.');
  if (!review.user.equals(req.user._id)) return res.status(403).send('Access denied.');

  await review.deleteOne();
  res.send(review);
});
```

`equals` compares an ObjectId with a string or another ObjectId; `===` would compare two objects and always be `false`.

---

## Check yourself

1. Why is `GET /api/users/:id` a privacy problem, and `GET /api/users/me` not?
2. Which routes in your own final project need an ownership check like the one above?

---

[← Protecting routes](./05-protecting-routes.md) · [Chapter 10](./01-intro.md) · [Next: Logging out →](./07-user-logout.md)
