# Arrays of Subdocuments

This page is lab 09 in a nutshell: a movie with its reviews embedded.

---

## An array of subdocuments

```javascript
const reviewSchema = new mongoose.Schema({
  reviewer: { type: String, required: true },
  rating:   { type: Number, min: 1, max: 5, required: true },
  comment:  String,
  date:     { type: Date, default: Date.now }
});

const Movie = mongoose.model('Movie', new mongoose.Schema({
  title:   { type: String, required: true },
  genre:   String,
  year:    Number,
  reviews: [reviewSchema]
}));
```

`reviews: [reviewSchema]`: an array where **every** element follows `reviewSchema`, and gets its own `_id`.

```javascript
const movie = await Movie.create({
  title: 'Alien', genre: 'Sci-fi', year: 1979,
  reviews: [{ reviewer: 'Ann', rating: 5, comment: 'Classic' }]
});
```

---

## Add, change, remove

```javascript
const movie = await Movie.findById(movieId);

// add
movie.reviews.push({ reviewer: 'Bob', rating: 4 });

// change: find by the subdocument's _id
const review = movie.reviews.id(reviewId);
review.rating = 3;
review.comment = 'Not as good the second time';

// remove
movie.reviews.pull(reviewId);

await movie.save();      // one save for all changes
```

| Method | Does |
|---|---|
| `array.push(obj)` | Adds a subdocument (validated on `save`) |
| `array.id(id)` | Finds a subdocument by its `_id`, or `null` |
| `array.pull(id)` | Removes the subdocument with that `_id` |

Always `save()` the parent: that's where the changes are stored. Use `pull`, not `splice`: you rarely know the index, and `pull` doesn't need it.

---

## Querying inside the array

Dot notation works on arrays too: the condition matches when **any** element matches.

```javascript
// movies with at least one 5-star review
await Movie.find({ 'reviews.rating': 5 });

// movies Ann reviewed
await Movie.find({ 'reviews.reviewer': 'Ann' });
```

And computing over the array is plain JavaScript once you have the document:

```javascript
const movie = await Movie.findById(movieId);
const avg = movie.reviews.length === 0
  ? 0
  : movie.reviews.reduce((sum, r) => sum + r.rating, 0) / movie.reviews.length;
```

(For many movies at once, MongoDB's *aggregation pipeline* can do this in the database. That's beyond this course.)

---

## In an Express route

The endpoints for embedded reviews follow the parent's URL:

```javascript
// POST /api/movies/:id/reviews
router.post('/:id/reviews', validateObjectId, async (req, res) => {
  const { error } = validateReview(req.body);
  if (error) return res.status(400).send(error.details[0].message);

  const movie = await Movie.findById(req.params.id);
  if (!movie) return res.status(404).send('The movie with the given ID was not found.');

  movie.reviews.push(req.body);
  await movie.save();
  res.status(201).send(movie.reviews.at(-1));
});

// DELETE /api/movies/:id/reviews/:reviewId
```

Your final project needs full CRUD on embedded subdocuments (P4): endpoints like these.

---

## Check yourself

1. `movie.reviews.id(reviewId)` returns `null`. Which status code does your API answer?
2. You `push` a review with `rating: 7` and `save()`. What happens, and where does the error come from?
3. Why `pull(reviewId)` and not `splice(index, 1)`?

---

[← Embedding documents](./05-embedding-documents.md) · [Chapter 9](./01-intro.md) · [Next: ObjectIds →](./07-objectids.md)
