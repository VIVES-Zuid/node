# Login & JWT

---

## The login route

`src/routes/auth.js`:

```javascript
const express = require('express');
const Joi = require('joi');
const bcrypt = require('bcrypt');
const { User } = require('../models/user');

const router = express.Router();

router.post('/', async (req, res) => {
  const { error } = validate(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const user = await User.findOne({ email: req.body.email });
  if (!user) return res.status(400).send('Invalid email or password.');

  const validPassword = await bcrypt.compare(req.body.password, user.password);
  if (!validPassword) return res.status(400).send('Invalid email or password.');

  res.send(user.generateAuthToken());
});

function validate(body) {
  const schema = Joi.object({
    email:    Joi.string().min(5).max(255).email().required(),
    password: Joi.string().min(5).max(255).required()
  });
  return schema.validate(body);
}

module.exports = router;
```

Notice: **the same message** for an unknown email and a wrong password. Otherwise an attacker learns which email addresses have an account.

---

## What's a JWT?

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NjUwYTFjMiIsImlzQWRtaW4iOmZhbHNlLCJpYXQiOjE3MTUwMDAwMDB9.4Xq0...
└──────────── header ──────────────┘ └──────────────────────── payload ─────────────────────────────────┘ └ signature ┘
```

| Part | Contains |
|---|---|
| Header | The algorithm: `{ "alg": "HS256", "typ": "JWT" }` |
| Payload | The data: `{ "_id": "6650...", "isAdmin": false, "iat": 1715000000 }` |
| Signature | A hash of header + payload + **the private key** |

Paste a token into [jwt.io](https://jwt.io): the payload is only **encoded** (base64), not encrypted. Anyone can read it.

| So | |
|---|---|
| Never put secrets in the payload | No password, no personal data you wouldn't show the user |
| Nobody can **change** it | Change one character of the payload, and the signature no longer matches |

---

## Creating and checking a token

```javascript
const jwt = require('jsonwebtoken');

const token = jwt.sign({ _id: user._id, isAdmin: user.isAdmin }, privateKey);

const payload = jwt.verify(token, privateKey);   // throws if the token is invalid or changed
```

Whoever knows `privateKey` can create a token for **any** user, including an admin. That's why the key never goes in your code or your repository.

---

## The key in an environment variable

`config/default.json` gets an empty value, `config/custom-environment-variables.json` maps it to an environment variable (as in chapter 5):

```json
{ "name": "Vivesbib", "db": { "version": "default" }, "jwtPrivateKey": "" }
```

```json
{ "db": { "password": "vivesbib_db_password" }, "jwtPrivateKey": "vivesbib_jwtPrivateKey" }
```

Set it before starting the server:

| Shell | Command |
|---|---|
| macOS / Linux | `export vivesbib_jwtPrivateKey=mySecureKey` |
| PowerShell | `$Env:vivesbib_jwtPrivateKey = 'mySecureKey'` |
| `.env` file (chapter 5) | `vivesbib_jwtPrivateKey=mySecureKey`, then `node --watch --env-file=.env src/server.js` |

And refuse to start without it, in `src/server.js`:

```javascript
const config = require('config');

if (!config.get('jwtPrivateKey')) {
  console.error('FATAL ERROR: jwtPrivateKey is not defined.');
  process.exit(1);
}
```

Better to stop at startup than to sign every token with an empty key.

---

## `generateAuthToken` on the model

Registration and login both need a token. Instead of calling `jwt.sign` in two routes, the **user** creates its own token:

```javascript
// src/models/user.js
const jwt = require('jsonwebtoken');
const config = require('config');

userSchema.methods.generateAuthToken = function () {
  return jwt.sign({ _id: this._id, isAdmin: this.isAdmin }, config.get('jwtPrivateKey'));
};
```

This is the **Information Expert** principle: the logic lives with the object that has the data. When the payload changes, you change one place.

Registration returns the token in a header, so a new user is logged in at once:

```javascript
const token = user.generateAuthToken();
res.header('x-auth-token', token).send(_.pick(user, ['_id', 'name', 'email']));
```

Custom headers start with `x-` by convention.

---

## Check yourself

1. Why does the login route give the same message for an unknown email and a wrong password?
2. A student puts the user's password hash in the token payload "for convenience". What's the problem?
3. Your private key is committed to GitHub by accident. What can an attacker do, and what must you do?

---

[← User model & registration](./02-user-model.md) · [Chapter 10](./01-intro.md) · [Next: Auth middleware →](./04-auth-middleware.md)
