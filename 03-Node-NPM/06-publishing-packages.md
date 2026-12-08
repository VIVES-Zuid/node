# Publishing Packages

Optional: publishing is not graded, but doing it once shows you how the registry works from the other side.

---

## A package of your own

```bash
mkdir round-yourname && cd round-yourname
npm init -y
npm i lodash
```

`index.js`:

```javascript
const _ = require('lodash');

function round2(number) {
  return _.round(number, 2);
}

module.exports = { round2 };
```

In `package.json`, check:

- `name`: unique on npmjs.com, lowercase, no spaces: for example `round-yourname`
- `main`: `"index.js"`
- `version`: `"1.0.0"`

---

## Publish it

```bash
npm login          # opens the browser to log in on npmjs.com
npm publish
```

```
+ round-yourname@1.0.0
```

It's now on `https://www.npmjs.com/package/round-yourname`, and anyone can install it.

| Error | Cause | Solution |
|---|---|---|
| `403 Forbidden ... You do not have permission` | The name is taken | Choose another name, or a scoped name: `@yourname/round` |
| `You cannot publish over the previously published versions` | That version already exists | Raise the version (next slide) |

---

## Use it

In another folder:

```bash
mkdir round-test && cd round-test
npm init -y
npm i round-yourname
```

```javascript
const { round2 } = require('round-yourname');
console.log(round2(3.14159));   // 3.14
```

Exactly like `express` or `lodash`: there's nothing special about a package from a big company.

---

## A new version

Add a function, `round0`, then:

```bash
npm version minor    # 1.0.0 → 1.1.0, and creates a Git tag
npm publish
```

| Change | Command |
|---|---|
| Bug fix | `npm version patch` |
| New function | `npm version minor` |
| Removed or renamed a function | `npm version major` |

In the test project: `npm update` installs 1.1.0, because `^1.0.0` allows minor updates.

---

<!-- lab:lab03-npm -->
## Lab 03: Node Package Manager

Create your own npm package that uses lodash, and publish it to the npm registry.

- **Starter template:** [MilanVives/node-lab-03-npm](https://github.com/MilanVives/node-lab-03-npm)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: round2 rounds to two decimals with lodash | 3 |
| R2: round0 rounds to a whole number | 2 |
| R3: package.json describes your package | 3 |
| R4: node_modules is not committed | 2 |

The README in your repository explains every requirement in detail.

**Work locally**

```bash
npm install
npm test                                                      # all requirements
node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # one requirement
```

**Submit:** commit your work, then run `npm run submit`. You can submit as often as you like; the latest submission counts.

**Feedback:** after a few minutes the **Releases** page of your repository shows your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can add comments in the **Feedback** pull request.
<!-- /lab -->

---

## Check yourself

1. You renamed `round2` to `roundTwo` in your package. Which `npm version` command fits, and why?
2. What would happen to every project using your package if you published that change as a patch?

---

[← Managing dependencies](./05-managing-dependencies.md) · [Chapter 3](./README.md) · [Next chapter: Express →](../04-Express-API/README.md)
