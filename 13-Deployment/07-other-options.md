# Other Options

---

## The landscape

| Kind | Examples | Your Express app |
|---|---|---|
| Platform (PaaS) | Render, Railway, Koyeb, Heroku | Runs as is |
| Containers | Fly.io, Google Cloud Run, Azure Container Apps | Runs as is, inside a Docker image |
| Virtual machine | Oracle Cloud, Azure, Google Cloud, AWS, DigitalOcean | Runs as is, you manage the server |
| Serverless functions | Vercel, Netlify Functions, AWS Lambda | Must be adapted: no `app.listen`, one function per request |

Free plans come and go: Heroku ended its free plan in 2022, Fly.io no longer gives new accounts free resources, and Glitch stopped hosting projects in 2025. Always check the current terms, and don't build a project around a free plan you can't replace.

---

## Containers and Docker

A **Docker image** packages your app together with Node.js and everything it needs. Wherever Docker runs, the image runs the same way.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV NODE_ENV=production
CMD ["node", "src/server.js"]
```

```bash
docker build -t vivesbib .
docker run -p 3000:3000 --env-file .env vivesbib
```

Every container platform accepts an image like this. Add a `.dockerignore` with `node_modules` and `.env`, so neither ends up in the image. Docker gets its own course; for this one it's optional.

---

## Serverless

Each request starts a function, which stops again when it's done. You pay (or use free quota) per request, and there's no server to manage.

| Advantage | Disadvantage for this course |
|---|---|
| Scales automatically, from zero | Express needs an adapter, `app.listen` disappears |
| Nothing runs when nobody uses it | A database connection per function call: needs care with MongoDB |
| | Time limits per request |

Great for small APIs and front-end projects; less suited to a classic Express + Mongoose API.

---

## Which one?

| Situation | Choose |
|---|---|
| Lab 13 and your final project, quickly | **Render** |
| You want to learn how a server works | **A Linux VM** with PM2 and Nginx |
| You already know Docker | A container platform |
| A front end with a few API routes | Serverless (Vercel, Netlify) |

---

## Check yourself

1. What changes in your code when you move from Render to a VM? And to Vercel?
2. Why is "it's free" a weak reason to choose a platform for a project that must still run in six months?

---

[← The database in production](./06-supabase.md) · [Chapter 13](./01-introduction.md) · [Next: Lab →](./08-lab.md)
