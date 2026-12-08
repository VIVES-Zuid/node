# What is Node.js?

---

## A runtime for JavaScript

**Node.js runs JavaScript outside the browser**: on a server, on your laptop, in a container.

| | Is Node.js... |
|---|---|
| a language? | No. The language is JavaScript (or TypeScript). |
| a framework? | No. Express (chapter 4) is a framework; Node.js is what it runs on. |
| a runtime? | **Yes.** A program that executes JavaScript and gives it access to files, network and the operating system. |

It's open source, runs on Windows, macOS and Linux, and was created by Ryan Dahl in 2009.

---

## What it's used for

Mostly the **back end**: the part of an application that the user doesn't see.

```mermaid
flowchart LR
    W[Web app] -- HTTP --> API[Back end / API<br/>Node.js]
    M[Mobile app] -- HTTP --> API
    API --> DB[(Database)]
```

A web app and a mobile app usually talk to the **same API**. The API checks who you are, validates the input, reads and writes the database, and answers in JSON. That's exactly what you'll build in this course.

---

## Where Node.js is strong

| Kind of application | Example | Why Node.js fits |
|---|---|---|
| APIs with many clients | A webshop back end | One process serves many requests at once (page 3) |
| Real-time | Chat, live notifications, multiplayer | Connections stay open cheaply |
| Tools | npm, VS Code, build tools | JavaScript developers write their own tools |
| Prototypes | A first version of a start-up | Fast to build, huge library ecosystem (npm) |

Used in production by, among others, Netflix, PayPal, LinkedIn, Uber and NASA.

---

## Case study: PayPal (2013)

PayPal built the same application twice, in Java and in Node.js, and compared them ([PayPal Tech Blog](https://medium.com/paypal-tech/node-js-at-paypal-4e2d1d08ce4f)):

| | Node.js compared to Java |
|---|---|
| Development | About twice as fast, with fewer people |
| Code | 33 % fewer lines, 40 % fewer files |
| Requests per second | Double |
| Average response time | 35 % lower |

Not every project gets these numbers. The point is: for an application that mostly **waits** (for a database, for other services), Node.js is very efficient. Page 3 explains why.

---

## JavaScript everywhere

| Where | With |
|---|---|
| Front end | React, Vue, Angular |
| Back end | **Node.js**, Express |
| Mobile | React Native |
| Desktop | Electron (VS Code itself is built with it) |

One language across the whole stack means you can share code and knowledge between front end and back end.

---

## Check yourself

1. A classmate says "Node.js is a JavaScript framework". Correct them in one sentence.
2. Name one application you use every day that probably has a Node.js back end. What does its API do?

---

[← Course introduction](./01-course-introduction.md) · [Chapter 1](./README.md) · [Next: Node.js architecture →](./03-nodejs-architecture.md)
