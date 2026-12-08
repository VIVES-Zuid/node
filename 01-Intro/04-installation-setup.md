# Installation & Setup

Self-study: do this **before** the first session.

---

## Install Node.js

Install the current **LTS** version (*Long Term Support*) from [nodejs.org](https://nodejs.org/). The labs need at least v22.

| System | Recommended way |
|---|---|
| Windows | The `.msi` installer from nodejs.org (keep the default options) |
| macOS | `brew install node`, or the `.pkg` installer from nodejs.org |
| Linux | A version manager such as [nvm](https://github.com/nvm-sh/nvm): `nvm install --lts` |

> **Linux:** `sudo apt install nodejs` often installs an **old** version. The labs use features of Node.js 22 and later, such as `node --watch` and the built-in test runner. Check the version after installing.

npm (the package manager, chapter 3) is installed together with Node.js.

---

## Check the installation

Open a **new** terminal and run:

```bash
node --version     # v22.x.x or later
npm --version      # 10.x.x or later
git --version
```

| Problem | Cause |
|---|---|
| `node: command not found` | The terminal was open during the installation: open a new one. Still failing? Node.js isn't in your `PATH`: reinstall. |
| `v18.x` or older | An old installation is found first. Uninstall it, or use nvm. |

---

## VS Code

Download [VS Code](https://code.visualstudio.com/). Another editor (WebStorm, ...) is fine too, but the examples use VS Code.

Install these extensions (`Ctrl+Shift+X`, macOS `Cmd+Shift+X`):

| Extension | What for |
|---|---|
| **REST Client** | Send HTTP requests from a `.http` file: used in every lab from chapter 4 on |
| **ESLint** | Shows mistakes while you type |
| **Prettier** | Formats your code |
| **MongoDB for VS Code** | Look at your database (chapter 7) |
| **Markdown Preview Mermaid Support** | Shows the diagrams in these pages |

---

## Shortcuts worth learning

| Shortcut (Windows / macOS) | Action |
|---|---|
| `` Ctrl+` `` / `` Cmd+` `` | Open the terminal |
| `Ctrl+P` / `Cmd+P` | Open a file by name |
| `Ctrl+Shift+P` / `Cmd+Shift+P` | Command palette: every command |
| `F2` | Rename a variable everywhere |
| `Ctrl+/` / `Cmd+/` | Comment or uncomment a line |
| `Alt+↑/↓` / `Option+↑/↓` | Move a line up or down |
| `F12` | Go to the definition |

In the oral defense you work in your own project under time pressure. Being fast in your editor helps.

---

## JavaScript, TypeScript or JSDoc?

| | JavaScript | TypeScript | JSDoc |
|---|---|---|---|
| What | The language you know | JavaScript + static types, compiled to JavaScript | Comments with types, no compilation |
| In this course | **Yes** | No | Optional, for better autocomplete |

```javascript
/**
 * @param {string} name
 * @returns {string}
 */
function greet(name) {
  return `Hello ${name}`;
}
```

---

## Checklist

- [ ] `node --version` shows v22 or later (the current LTS is best)
- [ ] `npm --version` and `git --version` work
- [ ] VS Code with at least REST Client
- [ ] You can open a terminal inside VS Code

---

[← Node.js architecture](./03-nodejs-architecture.md) · [Chapter 1](./README.md) · [Next: First application →](./05-first-application.md)
