# PM2 & Nginx

---

## Keeping the app running

| Tool | Survives closing SSH | Restarts after a crash | Starts after a reboot |
|---|---|---|---|
| `node src/server.js` | No | No | No |
| `nohup`, `screen`, `tmux` | Yes | No | No |
| **PM2** | Yes | Yes | Yes |

```bash
npm install -g pm2
```

---

## PM2

`ecosystem.config.js` in the project folder, on the server only (add it to `.gitignore`: it contains secrets):

```javascript
module.exports = {
  apps: [{
    name: 'vivesbib',
    script: 'src/server.js',
    env: {
      NODE_ENV: 'production',
      PORT: 3000,
      MONGODB_URI: 'mongodb+srv://...',
      vivesbib_jwtPrivateKey: '...'
    }
  }]
};
```

```bash
pm2 start ecosystem.config.js
```

| Command | Does |
|---|---|
| `pm2 list` | Your apps, status, restarts, memory |
| `pm2 logs vivesbib` | Live output: your `console.log` and `console.error` |
| `pm2 restart vivesbib` | After `git pull` |
| `pm2 stop vivesbib` / `pm2 delete vivesbib` | Stop / remove |
| `pm2 monit` | A live dashboard |

---

## Surviving a reboot

```bash
pm2 startup       # prints a command starting with 'sudo env PATH=...': copy and run it
pm2 save          # remember the apps that are running now
```

Test it: `sudo reboot`, wait a minute, SSH in again, `pm2 list`.

---

## Nginx in front

Nobody types `:3000`. A **reverse proxy** receives requests on port 80 (and 443 for HTTPS) and passes them on to your app:

```mermaid
flowchart LR
    C[Browser / client] -- ":80 / :443" --> N[Nginx]
    N -- "localhost:3000" --> P["PM2: node src/server.js"]
    P --> DB[(MongoDB Atlas)]
```

```bash
sudo apt update && sudo apt install -y nginx
sudo nano /etc/nginx/sites-available/vivesbib
```

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/vivesbib /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t                 # test the configuration
sudo systemctl reload nginx
```

Now `http://<VM-IP>/health` works, and port 3000 can be closed in the firewall again. Behind a proxy, add `app.set('trust proxy', 1)` in `app.js`, so `req.ip` is the client's address and not Nginx's.

---

## HTTPS with Let's Encrypt

HTTPS needs a domain name. A free subdomain from a service such as [DuckDNS](https://www.duckdns.org) works.

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d vivesbib.duckdns.org
```

Certbot gets a free certificate, adds it to the Nginx configuration and renews it automatically. Without HTTPS, every token and password crosses the internet readable (chapter 10).

---

## Check yourself

1. Your app crashes at 3 a.m. What does PM2 do, and where do you find out why it crashed?
2. Why does the app keep listening on `localhost:3000` while users connect to port 80?

---

[← Linux VM](./03-linux-vm.md) · [Chapter 13](./01-introduction.md) · [Next: Render →](./05-render-railway.md)
