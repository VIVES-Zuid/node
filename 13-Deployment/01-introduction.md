# Chapter 13: Deployment

Until now, the Vivesbib API ran on `localhost`. This chapter puts it on the internet: a public URL, a database in the cloud, and secrets that never touch your code.

---

## What you'll be able to do

- Make an Express app ready for production: environment variables, `PORT`, `NODE_ENV`, a health check
- Deploy it to a platform (Render) **or** to your own Linux server with PM2 and Nginx
- Connect it to MongoDB Atlas safely
- Find out why a deployment fails, from its logs
- Choose a hosting option, and explain the trade-offs

---

## What changes in production?

| | On your laptop | In production |
|---|---|---|
| Who uses it | You | Anyone with the URL |
| Database | Local or your Atlas cluster | Atlas, reachable from the server |
| Secrets | A `.env` file or `export` | Set on the host, never in Git |
| When it crashes | You restart it | It must restart **by itself** |
| Errors | Full stack trace, handy | `Something went wrong.` (chapter 11) |
| The port | `3000` | Whatever the host tells you: `process.env.PORT` |

---

## Three ways to host a Node.js API

```mermaid
flowchart LR
    subgraph PaaS["Platform (Render)"]
      G[git push] --> B[build + start] --> U1[public URL]
    end
    subgraph VM["Own server (Linux VM)"]
      S[ssh] --> N[Node.js + PM2 + Nginx] --> U2[public IP]
    end
    subgraph SL["Serverless (Vercel, ...)"]
      F[one function per request] --> U3[public URL]
    end
```

| | Platform (PaaS) | Own VM | Serverless |
|---|---|---|---|
| You manage | Your code | Code, Node.js, OS updates, firewall, restarts | Your code, split into functions |
| Effort to start | Minutes | An hour or two | Minutes, but Express needs adapting |
| You learn | How deployment works | How a server works | A different architecture |
| In this course | **Track A** (lab 13) | **Track B** (lab 13) | Page 7 |

Both tracks pass lab 13. Track A is the quickest; track B teaches you more about Linux, and that's useful well beyond this course.

---

## In class (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Questions about chapter 12 and lab 12 |
| 0:10–0:35 | Page 2: production-ready code, the `/health` route |
| 0:35–1:00 | Pages 5–6, live: Atlas for production, deploy to Render, read the logs |
| 1:00–1:30 | Pages 3–4, live: a Linux VM, PM2, Nginx |
| 1:30–1:40 | Page 7: other options |
| 1:40–2:00 | In-class exercise: break and fix a deployment (page 8) · start lab 13 |

At home: lab 13. Step 12 of your final project: deploy it, and put the URL in `SUBMISSION.md` (see the [project schedule](../PROJECT-SCHEDULE.md)).

---

## Pages

| # | Page | Topic |
|---|---|---|
| 1 | Introduction | This page |
| 2 | [Production prep](./02-production-prep.md) | Environment variables, `NODE_ENV`, `/health`, graceful shutdown |
| 3 | [Linux VM](./03-linux-vm.md) | SSH, Node.js, your code, the firewall |
| 4 | [PM2 & Nginx](./04-pm2-nginx.md) | Keep it running, port 80, HTTPS |
| 5 | [Render](./05-render-railway.md) | Deploy from GitHub, environment variables, logs |
| 6 | [The database in production](./06-supabase.md) | Atlas network access, users, data |
| 7 | [Other options](./07-other-options.md) | Other platforms, Docker, serverless |
| 8 | [Lab](./08-lab.md) | Break-and-fix exercise · **Lab 13** |

---

[Course home](../README.md) · [← Chapter 12](../12-Testing/01-introduction.md) · [Next: Production prep →](./02-production-prep.md)
