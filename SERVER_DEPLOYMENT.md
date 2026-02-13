# Server deployment guide – editor.scalez.in

Deploy the video editor on your own Linux server with nginx and PM2. Domain: **editor.scalez.in**.

---

## 1. What to install on the server

On Ubuntu/Debian:

```bash
# System
sudo apt update && sudo apt upgrade -y

# Node.js 20 (LTS)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# pnpm
sudo npm install -g pnpm

# Nginx
sudo apt install -y nginx

# PM2 (process manager)
sudo npm install -g pm2

# Git
sudo apt install -y git

# Certbot (SSL for HTTPS)
sudo apt install -y certbot python3-certbot-nginx
```

Check versions:

```bash
node -v   # v20.x
pnpm -v
nginx -v
pm2 -v
```

---

## 2. Clone and build the app

```bash
# Create app directory (change path if you prefer)
sudo mkdir -p /var/www
sudo chown $USER:$USER /var/www
cd /var/www

# Clone (use your repo URL)
git clone https://github.com/DnyaneshwarWantace/video-editor.git video_editor
cd video_editor

# Install dependencies
pnpm install

# Build
pnpm build
```

---

## 3. Environment variables

Create production env file:

```bash
nano /var/www/video_editor/.env.local
```

Add (replace placeholders with real values):

```env
# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_anon_key

# Auth – use your production URL
NEXTAUTH_SECRET=generate_a_long_random_secret
NEXTAUTH_URL=https://editor.scalez.in
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# AWS Lambda (video rendering)
REMOTION_AWS_ACCESS_KEY_ID=your_aws_key
REMOTION_AWS_SECRET_ACCESS_KEY=your_aws_secret

# Optional
OPENAI_API_KEY=your_openai_key
PEXELS_API_KEY=your_pexels_key
```

Generate a secret:

```bash
openssl rand -base64 32
```

Secure the file:

```bash
chmod 600 /var/www/video_editor/.env.local
```

---

## 4. PM2 – run the app

Edit PM2 config so `cwd` matches your app path:

```bash
nano /var/www/video_editor/ecosystem.config.js
```

Set `cwd` to your app directory, e.g.:

```js
cwd: '/var/www/video_editor',
```

Start with PM2:

```bash
cd /var/www/video_editor
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

Useful commands:

```bash
pm2 status
pm2 logs video_editor
pm2 restart video_editor
```

App will listen on **port 3000** (see `PORT` in `ecosystem.config.js`).

---

## 5. Nginx – reverse proxy for editor.scalez.in

Create a site config:

```bash
sudo nano /etc/nginx/sites-available/editor.scalez.in
```

Paste (replace `editor.scalez.in` if your domain is different):

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name editor.scalez.in;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 300s;
        proxy_connect_timeout 75s;
    }

    client_max_body_size 100M;
}
```

Enable the site and test:

```bash
sudo ln -s /etc/nginx/sites-available/editor.scalez.in /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Point **editor.scalez.in** in your DNS to this server’s IP (A record). Then open `http://editor.scalez.in`; you should see the app.

---

## 6. HTTPS with Let’s Encrypt

After DNS is correct:

```bash
sudo certbot --nginx -d editor.scalez.in
```

Follow prompts. Certbot will adjust the nginx config for HTTPS. Test auto-renewal:

```bash
sudo certbot renew --dry-run
```

Then set in `.env.local`:

```env
NEXTAUTH_URL=https://editor.scalez.in
```

Restart the app:

```bash
pm2 restart video_editor
```

---

## 7. Checklist

| Step | Action |
|------|--------|
| 1 | Install Node 20, pnpm, nginx, PM2, git, certbot |
| 2 | Clone repo, `pnpm install`, `pnpm build` |
| 3 | Create `.env.local` with production values |
| 4 | Set `cwd` in `ecosystem.config.js`, then `pm2 start ecosystem.config.js` |
| 5 | Add nginx config for `editor.scalez.in` → `http://127.0.0.1:3000` |
| 6 | DNS A record: `editor.scalez.in` → server IP |
| 7 | Run `certbot --nginx -d editor.scalez.in` |
| 8 | Set `NEXTAUTH_URL=https://editor.scalez.in`, restart PM2 |

---

## 8. Updating the app later

```bash
cd /var/www/video_editor
git pull
pnpm install
pnpm build
pm2 restart video_editor
```

---

## 9. Troubleshooting

- **502 Bad Gateway** – App not running or wrong port. Check `pm2 status` and `pm2 logs video_editor`. Ensure app listens on 3000.
- **NEXTAUTH / redirect issues** – `NEXTAUTH_URL` must be exactly `https://editor.scalez.in` (no trailing slash). Restart PM2 after changing.
- **Large uploads** – `client_max_body_size 100M` is set in nginx; increase if needed. Next.js `serverRuntimeConfig.maxFileSize` is already 100mb.
- **Out of memory** – `ecosystem.config.js` uses `max_memory_restart: '4G'`. Ensure the server has enough RAM.

---

## 10. Security – keep Next.js and deps updated

Older Next.js versions have had critical issues (e.g. RCE in React Server Components). This project is pinned to a **patched** Next.js version (15.3.6+). When you update the app:

1. Keep `next` on a patched release. Check [Next.js security advisories](https://github.com/vercel/next.js/security/advisories) and [CVE-2025-66478](https://nextjs.org/blog/CVE-2025-66478) for fixed versions.
2. After upgrading, run `pnpm install`, `pnpm build`, then `pm2 restart video_editor`.
3. If the app was ever exposed on the internet before patching, rotate secrets (Supabase keys, NEXTAUTH_SECRET, AWS keys, etc.).
