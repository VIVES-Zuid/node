# Render

Track A: a platform builds and runs your app from GitHub. You never see the server.

---

## How a platform works

```mermaid
flowchart LR
    P[git push] --> GH[GitHub] --> R[Render]
    R --> B["build: npm install"] --> S["start: npm start"] --> H{"GET /health<br/>ok?"}
    H -- yes --> L[live at https://...onrender.com]
    H -- no --> F[deploy failed: read the logs]
```

Every push to `main` deploys again. HTTPS, a URL, restarts after a crash: all included.

---

## Deploying, step by step

1. Sign up at [render.com](https://render.com) with your GitHub account.
2. **New → Web Service**, choose your repository.
3. Fill in:

| Field | Value |
|---|---|
| Name | `vivesbib-<yourname>`: part of your URL |
| Region | Frankfurt (closest to Belgium, and to an Atlas cluster in Europe) |
| Branch | `main` |
| Build command | `npm install` |
| Start command | `npm start` |
| Instance type | Free |

4. Under **Environment**, add the variables (next slide).
5. Under **Advanced → Health Check Path**: `/health`.
6. **Create Web Service**, and watch the logs.

---

## Environment variables

| Key | Value |
|---|---|
| `MONGODB_URI` | Your Atlas connection string, with the database name (page 6) |
| `vivesbib_jwtPrivateKey` | A long random secret (page 2) |
| `NODE_ENV` | `production` |

Don't set `PORT`: Render sets it, and your `server.js` reads it. Changing a variable redeploys the app.

---

## Reading the logs

The **Logs** tab shows everything your app writes. Most failed deploys explain themselves:

| Log line | Cause | Fix |
|---|---|---|
| `FATAL ERROR: jwtPrivateKey is not defined` | The variable is missing or misspelled | Check the name: `vivesbib_jwtPrivateKey` |
| `Could not connect to MongoDB... bad auth` | Wrong user or password in `MONGODB_URI` | Atlas: *Database Access* |
| `Could not connect to MongoDB...` after a timeout | Atlas refuses Render's IP address | Atlas: *Network Access* (page 6) |
| `No open ports detected` | The app doesn't listen on `process.env.PORT` | Page 2 |
| `Cannot find module 'mongoose'` | A dependency in `devDependencies`, or not in `package.json` | `npm install mongoose` (without `-D`), commit `package.json` and the lock file |

---

## The free plan sleeps

After about 15 minutes without traffic, a free Render service goes to sleep. The next request wakes it up, and takes up to a minute.

Fine for a course project; open your URL once in the browser before a demo or an oral defense. A paid plan stays awake.

---

## Railway and others

Railway works the same way (GitHub, variables, logs), with a nice dashboard and databases one click away. It offers trial credit, then charges by usage. See [Other options](./07-other-options.md) for more platforms.

---

## Check yourself

1. Render shows "Deploy failed". What do you open first?
2. Why must you **not** set `PORT` yourself on Render?
3. Your app answers after 50 seconds, then instantly. What happened?

---

[← PM2 & Nginx](./04-pm2-nginx.md) · [Chapter 13](./01-introduction.md) · [Next: The database in production →](./06-supabase.md)
