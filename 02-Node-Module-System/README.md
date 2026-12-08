# Chapter 2: Node Module System

How Node.js splits a program into files, the modules that come with it, events, and a web server without any framework.

---

## What you'll be able to do

- Explain why a variable in one file isn't visible in another
- Export functions and classes from a module and `require` them elsewhere
- Use the built-in modules `path`, `os` and `fs`
- Write a class that emits events, and listen to them
- Build an HTTP server with the `http` module, and explain why we'll switch to Express

---

## In class

Chapter 2 is spread over two sessions:

| Session | Pages | Time |
|---|---|---|
| **1** (with chapter 1) | 1–3: global objects, the module system, your own modules | ~50 min |
| **2** (with chapter 3) | 4–6: built-in modules, events, the `http` module | ~60 min |

Session 2:

| Time | What |
|---|---|
| 0:00–0:10 | Questions about lab 01 |
| 0:10–1:10 | Pages 4–6, live: `path`, `os`, `fs`, a `Logger` with events, an HTTP server |
| 1:10–1:55 | Chapter 3: npm |
| 1:55–2:00 | What to do at home: labs 02 and 03 |

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | [Global objects](./01-global-objects.md) | `console`, timers, `globalThis`, file scope |
| 2 | [The module system](./02-module-system.md) | The `module` object, the module wrapper, `__dirname` |
| 3 | [Creating modules](./03-creating-modules.md) | `module.exports`, `require`, export patterns, ES modules |
| 4 | [Built-in modules](./04-builtin-modules.md) | `path`, `os`, `fs` (sync and async) |
| 5 | [Events](./05-events.md) | `EventEmitter`, arguments, extending it in a class |
| 6 | [The `http` module](./06-http-module.md) | A web server with routes and status codes · **Lab 02** |

---

[Course home](../README.md) · [← Chapter 1](../01-Intro/README.md) · [Start: Global objects →](./01-global-objects.md)
