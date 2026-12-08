# Callbacks

---

## The problem: the result comes later

```javascript
console.log('Before');
const user = getUser(1);
console.log(user);        // undefined
console.log('After');

function getUser(id) {
  setTimeout(() => {
    console.log('Reading a user from the database...');
    return { id, gitHubUsername: 'ann' };    // returns from the arrow function, not from getUser
  }, 2000);
}
```

`getUser` returns **before** the user is read. The `return` inside the timer goes nowhere.

Three ways to get the result out: **callbacks**, **promises** and **async/await**. Same problem, three generations of solutions.

---

## A callback

Pass a function that `getUser` calls when the result is ready:

```javascript
console.log('Before');
getUser(1, (user) => {
  console.log('User', user);
});
console.log('After');

function getUser(id, callback) {
  setTimeout(() => {
    console.log('Reading a user from the database...');
    callback({ id, gitHubUsername: 'ann' });
  }, 2000);
}
```

```
Before
After
Reading a user from the database...
User { id: 1, gitHubUsername: 'ann' }
```

You've already used callbacks: `rl.question` (chapter 1), `fs.readdir` and `emitter.on` (chapter 2).

---

## One thing after another

Get the user, then their repositories, then the commits of the first repository. Each step needs the result of the previous one:

```javascript
getUser(1, (user) => {
  getRepositories(user.gitHubUsername, (repos) => {
    getCommits(repos[0], (commits) => {
      console.log(commits);
    });
  });
});
```

The synchronous version would look like this:

```javascript
const user = getUser(1);
const repos = getRepositories(user.gitHubUsername);
const commits = getCommits(repos[0]);
console.log(commits);
```

---

## Callback hell

Add error handling and two more steps:

```javascript
getUser(1, (err, user) => {
  if (err) return console.error(err);
  getRepositories(user.gitHubUsername, (err, repos) => {
    if (err) return console.error(err);
    getCommits(repos[0], (err, commits) => {
      if (err) return console.error(err);
      getAuthor(commits[0], (err, author) => {
        if (err) return console.error(err);
        sendEmail(author.email, (err) => {
          if (err) return console.error(err);
          console.log('Done');
        });
      });
    });
  });
});
```

Every step goes one level deeper, and every level repeats the same error check. This shape is called **callback hell**, or the *pyramid of doom*. It's hard to read, hard to change, and easy to get wrong.

---

## Flattening with named functions

```javascript
getUser(1, handleUser);

function handleUser(user) {
  getRepositories(user.gitHubUsername, handleRepositories);
}

function handleRepositories(repos) {
  getCommits(repos[0], handleCommits);
}

function handleCommits(commits) {
  console.log(commits);
}
```

Flatter, but now the flow is spread over four functions, and you jump around to follow it. It helps a bit; promises help a lot.

---

## Check yourself

1. Why does `const user = getUser(1)` give `undefined` in the first example?
2. In the error-first convention, what's the first parameter of a callback, and why first?
3. Lab 06's `getCustomer(id, callback)` waits 4 seconds. What would `const c = getCustomer(1)` contain?

---

[← Sync vs async](./01-sync-vs-async.md) · [Chapter 6](./README.md) · [Next: Promises →](./03-promises.md)
