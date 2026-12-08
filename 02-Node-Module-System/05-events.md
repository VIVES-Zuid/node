# Events

---

## Something happened

An **event** is a signal that something happened:

- the server received a request
- a file has been read
- a connection was opened or closed

Much of Node.js works like this: some code **emits** an event, other code **listens** for it and reacts. The `http` server on page 6 is built on exactly this.

---

## `EventEmitter`

```javascript
const EventEmitter = require('node:events');
const emitter = new EventEmitter();

emitter.on('messageLogged', () => {        // register a listener
  console.log('Listener called');
});

emitter.emit('messageLogged');             // raise the event
```

```
Listener called
```

| Method | Does |
|---|---|
| `on(name, listener)` | Call `listener` every time `name` is emitted |
| `emit(name, ...args)` | Call all listeners of `name`, **right now**, in order |
| `once(name, listener)` | Like `on`, but only the first time |

`EventEmitter` starts with a capital letter: it's a **class**. You create objects with `new`.

---

## Order matters

`emit` calls the listeners that exist **at that moment**:

```javascript
emitter.emit('messageLogged');        // no listeners yet: nothing happens

emitter.on('messageLogged', () => {
  console.log('Listener called');     // never printed
});
```

Register first, emit after.

---

## Sending data with an event

```javascript
emitter.on('messageLogged', (arg) => {
  console.log('Listener called', arg);
});

emitter.emit('messageLogged', { id: 1, url: 'http://mylogger.io' });
```

```
Listener called { id: 1, url: 'http://mylogger.io' }
```

Send **one object** instead of several separate arguments. The listener can then pick what it needs, and you can add a field later without breaking anything:

```javascript
emitter.on('messageLogged', ({ id }) => console.log(`message ${id}`));
```

---

## The trap: two emitters

`logger.js` emits, `app.js` listens. A first attempt:

```javascript
// logger.js
const EventEmitter = require('node:events');
const emitter = new EventEmitter();

function log(message) {
  console.log(message);
  emitter.emit('messageLogged', { id: 1 });
}
module.exports = log;
```

```javascript
// app.js
const EventEmitter = require('node:events');
const emitter = new EventEmitter();
emitter.on('messageLogged', (arg) => console.log('Listener called', arg));

const log = require('./logger');
log('message');       // prints 'message', but the listener is never called
```

There are **two** `EventEmitter` objects. `app.js` listens to one, `logger.js` emits on the other.

---

## The solution: a class that *is* an emitter

```javascript
// logger.js
const EventEmitter = require('node:events');

class Logger extends EventEmitter {
  log(message) {
    console.log(message);
    this.emit('messageLogged', { id: 1, url: 'http://mylogger.io' });
  }
}

module.exports = Logger;
```

```javascript
// app.js
const Logger = require('./logger');
const logger = new Logger();

logger.on('messageLogged', (arg) => console.log('Listener called', arg));
logger.log('message');
```

```
message
Listener called { id: 1, url: 'http://mylogger.io' }
```

`extends EventEmitter` gives `Logger` the methods `on` and `emit`. `this` is the one `logger` object: `app.js` listens on the same object that emits. Lab 02's `Printer` works exactly like this.

---

## Check yourself

1. What does `emit` do when nobody listens? Is that an error?
2. In `Logger`, why `this.emit(...)` and not `emitter.emit(...)`?
3. Your listener crashes with an exception. Does the code after `this.emit(...)` in `log()` still run? Try it. (Hint: `emit` calls the listeners synchronously.)

---

[← Built-in modules](./04-builtin-modules.md) · [Chapter 2](./README.md) · [Next: The http module →](./06-http-module.md)
