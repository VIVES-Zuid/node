# User Model & Registration

---

## The user model

`src/models/user.js`, in the same shape as the genre model of chapter 8:

```javascript
const mongoose = require('mongoose');
const Joi = require('joi');

const userSchema = new mongoose.Schema({
  name:     { type: String, required: true, minlength: 5, maxlength: 50 },
  email:    { type: String, required: true, minlength: 5, maxlength: 255, unique: true },
  password: { type: String, required: true, minlength: 5, maxlength: 1024 },
  isAdmin:  Boolean
});

const User = mongoose.model('User', userSchema);

function validateUser(user) {
  const schema = Joi.object({
    name:     Joi.string().min(5).max(50).required(),
    email:    Joi.string().min(5).max(255).email().required(),
    password: Joi.string().min(5).max(255).required()
  });
  return schema.validate(user);
}

module.exports = { User, validate: validateUser };
```

| Question | Answer |
|---|---|
| Why `maxlength: 1024` for the password, but `max(255)` in Joi? | The schema stores the **hash**, Joi checks what the user **typed** |
| Why is `isAdmin` not in Joi? | A user must never make themselves admin by sending `"isAdmin": true` |

---

## The register route

`src/routes/users.js`:

```javascript
const express = require('express');
const _ = require('lodash');
const bcrypt = require('bcrypt');
const { User, validate } = require('../models/user');

const router = express.Router();

router.post('/', async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  let user = await User.findOne({ email: req.body.email });
  if (user) return res.status(400).send('User already registered.');

  user = new User(_.pick(req.body, ['name', 'email', 'password']));
  const salt = await bcrypt.genSalt(10);
  user.password = await bcrypt.hash(user.password, salt);
  await user.save();

  res.send(_.pick(user, ['_id', 'name', 'email']));
});

module.exports = router;
```

And in `src/app.js`: `app.use('/api/users', require('./routes/users'));`

The duplicate check answers 400, as lab 10 asks. (Chapter 8 explained why 409 fits as well: either is fine, as long as you're consistent.)

---

## `_.pick`: choosing fields

```javascript
_.pick({ name: 'Ann', email: 'ann@vives.be', password: 'x', isAdmin: true }, ['name', 'email', 'password'])
// { name: 'Ann', email: 'ann@vives.be', password: 'x' }
```

Used twice, for two different reasons:

| Where | Protects against |
|---|---|
| `new User(_.pick(req.body, [...]))` | A client sending fields you didn't expect, such as `isAdmin: true` |
| `res.send(_.pick(user, [...]))` | Sending the password hash back to the client |

---

## Never store a password

If your database leaks (it happens to large companies every year), every password in it is readable, and people reuse passwords everywhere.

A **hash** is a one-way function: easy to compute, impossible to reverse.

```javascript
const bcrypt = require('bcrypt');

const salt = await bcrypt.genSalt(10);
const hashed = await bcrypt.hash('1234', salt);
console.log(salt);     // $2b$10$CU0KWo9xy/uI6s5xB1QeVu
console.log(hashed);   // $2b$10$CU0KWo9xy/uI6s5xB1QeVuiRk3QfYk6w/p93pdeGNLIO7H682XDNq
```

| Part | Why |
|---|---|
| **Salt** | A random value mixed in, so two users with password `1234` get **different** hashes, and precomputed tables of common hashes are useless |
| **10** | The cost: 2¹⁰ rounds. Slow on purpose, so guessing billions of passwords takes too long |
| The hash contains the salt | That's how `bcrypt.compare` can check a password later (page 3) |

Run it twice: different salt, different hash, same password.

---

## Check yourself

1. Why does the register route pick fields from `req.body` instead of passing `req.body` directly?
2. Why is a salt needed, if the hash can't be reversed anyway?
3. Open the `users` collection in Compass after registering. What does the password field look like, and which part is the salt?

---

[← Introduction](./01-intro.md) · [Chapter 10](./01-intro.md) · [Next: Login & JWT →](./03-login-and-jwt.md)
