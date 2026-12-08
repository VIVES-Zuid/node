# Roles

---

## `isAdmin` on the user

```javascript
const userSchema = new mongoose.Schema({
  name:     { ... },
  email:    { ... },
  password: { ... },
  isAdmin:  Boolean
});
```

Nobody can make themselves admin through the API: `isAdmin` isn't in the Joi schema, and `_.pick` drops it. You make an admin **by hand**, in Compass:

1. Open the `users` collection and click the pencil next to a user.
2. Add a field `isAdmin`, type **Boolean**, value `true`.
3. Click **Update**.

---

## `isAdmin` in the token

```javascript
userSchema.methods.generateAuthToken = function () {
  return jwt.sign({ _id: this._id, isAdmin: this.isAdmin }, config.get('jwtPrivateKey'));
};
```

Because the token is made in one place (page 3), this is the only change. The payload now reads:

```json
{ "_id": "6650a1c2e4b0f1a2b3c4d5e6", "isAdmin": true, "iat": 1776000000 }
```

| Advantage | Trade-off |
|---|---|
| The `admin` middleware reads `req.user.isAdmin`: no database query | A user made admin must **log in again** to get a token with `isAdmin: true` |
| | An admin who loses the role keeps admin rights until the token expires |

---

## More than two roles

For more roles, store a role name or a list of permissions instead of a boolean:

```javascript
role: { type: String, enum: ['member', 'moderator', 'admin'], default: 'member' }
```

The middleware on the next page then checks `req.user.role`. Two roles are enough for lab 10 and most final projects.

---

## Check yourself

1. Why can't a user register with `"isAdmin": true` in the body?
2. You make Ann an admin in Compass. She tries to delete a genre and gets 403. Why, and what must she do?

---

[← Logging out](./07-user-logout.md) · [Chapter 10](./01-intro.md) · [Next: Admin middleware →](./09-admin-middleware.md)
