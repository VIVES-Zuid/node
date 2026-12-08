# Chapter 5: Middleware

Everything between "a request arrives" and "your route answers": the middleware pipeline, configuration per environment, and splitting an app into files.

---

## What you'll be able to do

- Explain the middleware pipeline, and why the order of `app.use` matters
- Write your own middleware, for the whole app or for one route
- Use built-in (`json`, `urlencoded`, `static`) and third-party middleware (`helmet`, `morgan`)
- Configure an app per environment with `config`, and keep secrets out of Git
- Split an app into routers, middleware and views

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 4 and lab 04 |
| 0:10–0:40 | Page 1, live: the pipeline, a logger, `next()`, route middleware |
| 0:40–1:00 | Pages 2–3: built-in and third-party middleware |
| 1:00–1:20 | Page 4: environments, `config`, secrets |
| 1:20–1:35 | Page 5: routers and project structure, a quick look at Pug |
| 1:35–1:50 | In-class exercise (page 5) |
| 1:50–2:00 | Start lab 05 |

At home: finish lab 05, then step 4 of your final project: route modules, configuration and one middleware of your own (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | [Middleware basics](./01-middleware-basics.md) | The pipeline, `next()`, order, route middleware, a validation middleware |
| 2 | [Built-in middleware](./02-builtin-middleware.md) | `express.json`, `express.urlencoded`, `express.static` |
| 3 | [Third-party middleware](./03-third-party-middleware.md) | `helmet`, `morgan` |
| 4 | [Environments & config](./04-environments-config.md) | `NODE_ENV`, the `config` package, secrets in environment variables, `.env` |
| 5 | [Templating & structure](./05-templating-structure.md) | `express.Router`, project layout, Pug · **Lab 05** |

---

[Course home](../README.md) · [← Chapter 4](../04-Express-API/README.md) · [Start: Middleware basics →](./01-middleware-basics.md)
