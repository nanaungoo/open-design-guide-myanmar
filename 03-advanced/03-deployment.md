# 🔴 Module 03: Deployment

## Deployment Options

OD ကို deployment option ၃ မျိုးဖြင့် deploy လုပ်နိုင်ပါသည် —

## 1. Local Deployment

### Development Mode

```bash
# Clone
git clone https://github.com/nexu-io/open-design.git
cd open-design

# Install
corepack enable
pnpm install

# Run (foreground)
pnpm tools-dev run web

# Run (background)
pnpm tools-dev
```

### Production Mode (Local)

```bash
# Build
pnpm --filter @open-design/web build
pnpm --filter @open-design/daemon build

# Run
node apps/daemon/dist/cli.js
```

Production mode တွင် daemon သည် static Next.js export ကို `http://localhost:7456` တွင် serve လုပ်ပါသည်။

## 2. Vercel Deployment

Web layer ကို Vercel တွင် deploy လုပ်နိုင်ပါသည်။

### Setup

```bash
# Vercel CLI install
npm install -g vercel

# Deploy
cd apps/web
vercel
```

### Configuration

`apps/web/next.config.ts` တွင် Vercel-specific config ပါဝင်ပါသည် —

```typescript
const config = {
  output: 'export',  // Static export
  // ... other config
};
```

### Important Notes

- Vercel တွင် web layer သာ deploy လုပ်နိုင်ပါသည်
- Daemon ကို separate server တွင် run လုပ်ရပါမည်
- API proxy URL ကို web app ထဲတွင် configure လုပ်ရပါမည်

## 3. Electron Desktop App

OD တွင် optional Electron shell ပါဝင်ပါသည်။

### Build

```bash
# Desktop build
pnpm tools-dev start desktop
```

### Supported Platforms

| Platform | Architecture |
|----------|-------------|
| macOS | Apple Silicon (arm64) |
| Windows | x64 |

### Download

Pre-built binaries များကို [open-design.ai](https://open-design.ai/) သို့မဟုတ် [GitHub Releases](https://github.com/nexu-io/open-design/releases) မှ download လုပ်နိုင်ပါသည်။

### Electron Architecture

```
┌─────────────────────────────────────┐
│         Electron Shell              │
│  ┌───────────────────────────────┐  │
│  │    Sandboxed Renderer         │  │
│  │    (Chromium)                 │  │
│  └───────────────────────────────┘  │
│              │ IPC                   │
│  ┌───────────────────────────────┐  │
│  │    Sidecar Protocol           │  │
│  │    STATUS/EVAL/SCREENSHOT/    │  │
│  │    CONSOLE/CLICK/SHUTDOWN     │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

## 4. Docker Deployment (Community)

Official Docker support မပါဝင်သော်လည်း community Dockerfile များ ရှိပါသည်။

```dockerfile
FROM node:24-slim

WORKDIR /app
COPY . .

RUN corepack enable
RUN pnpm install
RUN pnpm --filter @open-design/web build
RUN pnpm --filter @open-design/daemon build

EXPOSE 7456
CMD ["node", "apps/daemon/dist/cli.js"]
```

## 5. Nginx Reverse Proxy

Nginx ကို reverse proxy အဖြစ် အသုံးပြုပါက SSE routes ကို **unbuffered** ထားရပါမည်။

```nginx
server {
    listen 80;
    server_name design.example.com;

    location / {
        proxy_pass http://127.0.0.1:7456;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:7456;

        # Critical: SSE unbuffered
        proxy_buffering off;
        gzip off;

        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Common Failure

Nginx `gzip on` သည် chunked SSE responses ကို buffer လုပ်တတ်ပြီး 80-90 seconds ပြီးနောက် `net::ERR_INCOMPLETE_CHUNKED_ENCODING 200 (OK)` error ဖြစ်တတ်ပါသည်။

**ဖြေရှင်းချက် —** `/api/` location ထဲတွင် `gzip off;` နှင့် `proxy_buffering off;` ထည့်ပါ။

## SSL/TLS Setup

Let's Encrypt ဖြင့် SSL ထားပါ —

```bash
# Certbot install
sudo apt install certbot python3-certbot-nginx

# Certificate request
sudo certbot --nginx -d design.example.com

# Auto-renewal
sudo certbot renew --dry-run
```

## Environment Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `OD_BIN` | Daemon CLI path |
| `OD_DAEMON_URL` | Daemon URL |
| `OD_PROJECT_ID` | Active project ID |
| `OD_PROJECT_DIR` | Project directory |
| `OD_CODEX_DISABLE_PLUGINS` | Disable Codex plugins |

---

**နောက် module:** [Extending Open Design →](04-extending-od.md)
