# Adding Persistence

The Vivesbib API from lab 05 keeps its genres in an array: restart the server, and every change is gone. This page and the next four replace the array with MongoDB.

---

## Connect in `server.js`

```javascript
// src/server.js
const mongoose = require('mongoose');
const app = require('./app');

const uri = process.env.MONGODB_URI || 'mongodb://localhost/vivesbib';
const port = process.env.PORT || 3000;

mongoose.connect(uri)
  .then(() => {
    console.log('Connected to MongoDB...');
    app.listen(port, () => console.log(`Listening on port ${port}...`));
  })
  .catch((err) => {
    console.error('Could not connect to MongoDB...', err.message);
    process.exit(1);
  });
```

Two decisions:

| Decision | Why |
|---|---|
| Connect in `server.js`, not `app.js` | The tests `require('./app')` and connect to their **own** in-memory database |
| Listen only **after** connecting | No requests come in before the database is ready |

---

## A model file

`src/models/genre.js`:

```javascript
const mongoose = require('mongoose');
const Joi = require('joi');

const Genre = mongoose.model('Genre', new mongoose.Schema({
  name: { type: String, required: true, minlength: 5, maxlength: 50 }
}));

function validateGenre(genre) {
  const schema = Joi.object({
    name: Joi.string().min(5).max(50).required()
  });
  return schema.validate(genre);
}

module.exports = { Genre, validate: validateGenre };
```

The **model** (rules for the database) and the **Joi function** (rules for the request) live side by side, so you see at once whether they match. This is the convention lab 08 asks for.

---

## Using it in a router

```javascript
// src/routes/genres.js
const express = require('express');
const { Genre, validate } = require('../models/genre');

const router = express.Router();

// the routes on the next pages

module.exports = router;
```

Delete the `genres` array and the old `validateGenre` from the router: the model file replaces both.

---

## The new layout

```
src/
├── app.js              middleware + routers (no database code)
├── server.js           connects to MongoDB, then listens
├── middleware/
├── models/
│   ├── genre.js        { Genre, validate }
│   └── customer.js     lab 08, R5
└── routes/
    ├── genres.js
    └── customers.js
```

---

## Check yourself

1. Why doesn't `app.js` call `mongoose.connect`?
2. What happens if MongoDB is down when you run `npm start`? And why is that better than starting anyway?

---

[← Custom validators](./03-custom-validators.md) · [Chapter 8](./01-introduction.md) · [Next: Refactoring GET →](./05-refactoring-get.md)
