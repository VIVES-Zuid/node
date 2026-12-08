# Deploying on a Linux VM

Track B: your own server. More work than Render, but you see every layer.

---

## Getting a VM

| Provider | Free option | Notes |
|---|---|---|
| Oracle Cloud | *Always Free* VMs | No time limit; needs a credit card to sign up |
| Azure | Azure for Students credit | Sign up with your VIVES account, no credit card |
| Google Cloud | A small *free tier* VM | One region, little memory |
| AWS | Free tier for new accounts | Limited period |

Free offers change often: check the current terms before you sign up. Choose **Ubuntu** (LTS) as the operating system; the commands below assume it.

---

## SSH: a key, then a connection

Create a key pair once, on your laptop (macOS, Linux and Windows PowerShell):

```bash
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub        # the public key: paste this when creating the VM
```

The **public** key goes to the server; the **private** key (`id_ed25519`, without `.pub`) never leaves your laptop.

```bash
ssh ubuntu@<VM-IP>                # Oracle and Azure Ubuntu images use 'ubuntu' or the name you chose
```

---

## Node.js and your code

On the server:

```bash
# Node.js via nvm (chapter 1)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install --lts
node --version

# your code
git clone https://github.com/<you>/<your-repo>.git vivesbib
cd vivesbib
npm ci --omit=dev
```

A private repository needs authentication: create a *deploy key* (an SSH key on the server, added to the repository on GitHub with read-only access), or use a personal access token.

Updating later:

```bash
git pull && npm ci --omit=dev
```

---

## Environment variables

On the server, create `.env` in the project folder (it's in `.gitignore`, so it only exists here):

```bash
nano .env
```

```
NODE_ENV=production
PORT=3000
MONGODB_URI=mongodb+srv://vivesbib:<password>@cluster0.xxxxx.mongodb.net/vivesbib
vivesbib_jwtPrivateKey=<a long random secret>
```

Test it:

```bash
node --env-file=.env src/server.js
```

```
Connected to MongoDB...
Listening on port 3000...
```

`Ctrl+C` to stop. Next page: keep it running.

---

## The firewall

Two firewalls can block your port:

| Layer | Where | Open |
|---|---|---|
| Cloud network | Oracle: *VCN → Security List → Ingress Rules*; Azure: *Networking → Inbound port rules* | TCP 80 and 443 (and 3000 to test) from `0.0.0.0/0` |
| The VM itself | `ufw`, or on Oracle's Ubuntu images `iptables` rules that block everything except SSH | The same ports |

```bash
sudo ufw allow OpenSSH        # first! otherwise you lock yourself out
sudo ufw allow 80,443/tcp
sudo ufw enable
```

Then, from your laptop:

```bash
curl http://<VM-IP>:3000/health
```

`curl` hangs? A firewall. `Connection refused`? Nothing is listening: is the app running?

---

## The problem

```bash
node --env-file=.env src/server.js
```

Close the SSH window, and the app stops with it. A crash, and it's gone. A reboot of the VM, and nobody starts it again.

That's what a process manager solves: next page.

---

## Check yourself

1. Which key do you paste into the cloud console when creating a VM, and which one do you never share?
2. `curl http://<VM-IP>:3000/health` hangs, but on the VM itself `curl localhost:3000/health` works. Where do you look?

---

[← Production prep](./02-production-prep.md) · [Chapter 13](./01-introduction.md) · [Next: PM2 & Nginx →](./04-pm2-nginx.md)
