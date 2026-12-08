# Lab 13: Deploy Your API

---

## In-class exercise: break and fix

20 minutes, in pairs, once one of you has a deployed app (Render is fastest).

Take turns. One person breaks the deployment in **one** way, without telling; the other finds the cause **from the logs only**, and fixes it:

1. Rename the variable `vivesbib_jwtPrivateKey` to `jwtPrivateKey`.
2. Change one character of the password in `MONGODB_URI`.
3. Remove the database name from `MONGODB_URI`.
4. Change `app.listen(port, ...)` into `app.listen(3000, ...)` and push.

For each one: what did the logs say, and how long did it take to find? This is the skill that matters on the day your final project doesn't start.

---

<!-- lab:lab13-deployment -->
## Lab 13: Deployment

Deploy the Vivesbib API to a hosting platform and prove that it runs.

This lab continues where lab11-error-handling ended; the starter contains a working version of that lab.

- **Starter template:** [MilanVives/node-lab-13-deployment](https://github.com/MilanVives/node-lab-13-deployment)
- **Accept the lab:** use the link on **your own group's page** in [Classroom 50 invites](../classroom50/README.md)

| Requirement | Points |
|---|---|
| R1: GET /health reports that the app is running | 2 |
| R2: DEPLOY_URL.txt contains the URL of your deployed app | 2 |
| R3: The deployed app answers /health | 4 |
| R4: The deployed app serves the genres | 2 |

The README in your repository explains every requirement in detail.

**Work locally**

```bash
npm install
npm test                                                      # all requirements; R3 and R4 call your deployed app
node --test --test-name-pattern="^R1:" "test/**/*.test.js"    # only R1, no deployment needed
```

**Submit:** commit your work, then run `npm run submit`. You can submit as often as you like; the latest submission counts.

**Feedback:** after a few minutes the **Releases** page of your repository shows your score and a PASS/FAIL line per requirement with the reason for each failure. Your teacher can add comments in the **Feedback** pull request.
<!-- /lab -->

---

## Steps

| Track A: Render | Track B: Linux VM |
|---|---|
| R1: add `/health` (page 2), `npm test` | R1: add `/health` (page 2), `npm test` |
| Atlas: production user, network access `0.0.0.0/0` (page 6) | Atlas: production user, the VM's IP in network access |
| New Web Service, variables, health check path (page 5) | VM, SSH, Node.js, clone, `.env` (page 3) |
| | PM2, `pm2 startup`, Nginx (page 4) |
| Put the URL in `DEPLOY_URL.txt`, commit, `npm test`, submit | Put `http://<VM-IP>` in `DEPLOY_URL.txt`, commit, `npm test`, submit |

---

## Tips

- `DEPLOY_URL.txt`: the base URL only, no path, no trailing slash: `https://vivesbib-ann.onrender.com`.
- Free Render plans sleep: open `/health` in your browser just before running `npm test` or submitting.
- Deploy failed? The logs almost always say why: see the table on [page 5](./05-render-railway.md).
- Check `https://<your-url>/api/genres` in the browser: a JSON array, even `[]`, means the database connection works.
- Your final project gets deployed the same way: keep these notes.

---

## Done early?

- HTTPS on your VM with a DuckDNS domain and Certbot (page 4).
- Graceful shutdown on `SIGTERM` (page 2).
- `/health` that also reports the database state, and answers 503 when MongoDB is disconnected.
- A GitHub Actions workflow that runs `npm test` on every push, so Render only deploys tested code.

---

## Check yourself

1. Walk through what happens between `git push` and your new code answering on the live URL.
2. Your deployed app answers `/health` but not `/api/genres`. Name two possible causes.
3. Which of your final project's secrets are where, right now? Make sure none of them is in Git.

---

[← Other options](./07-other-options.md) · [Chapter 13](./01-introduction.md) · [Course home](../README.md) · [Final project](../FINAL-PROJECT.md)
