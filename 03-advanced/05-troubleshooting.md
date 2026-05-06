# 🔴 Module 05: Troubleshooting Guide

## Common Issues & Solutions

### 1. "no agents found on PATH"

**အကြောင်းရင်း —** PATH ပေါ်တွင် supported agent CLI မရှိခြင်း

**ဖြေရှင်းချက် —**

```bash
# Agent တစ်ခုခု install ပါ
npm install -g @anthropic-ai/claude-code   # Claude Code
npm install -g @anthropic-ai/gemini-cli    # Gemini CLI

# သို့မဟုတ် BYOK API mode ပြောင်းပါ
# Settings → Mode → "Anthropic API" / "OpenAI API"
```

### 2. Daemon 500 on /api/chat

**အကြောင်းရင်း —** Agent CLI သည် arguments ကို reject လုပ်ခြင်း

**ဖြေရှင်းချက် —**

```bash
# Daemon logs ကြည့်ပါ
pnpm tools-dev logs

# Agent ရဲ့ argv format ကို စစ်ဆေးပါ
# apps/daemon/src/agents.ts → buildArgs
```

### 3. Media Generation: `OD_BIN` Missing

**အကြောင်းရင်း —** Daemon CLI build မလုပ်ရသေးခြင်း

**ဖြေရှင်းချက် —**

```bash
# Daemon build
pnpm --filter @open-design/daemon build

# Restart
pnpm tools-dev restart --daemon-port 7457 --web-port 5175

# Verify
ls -la apps/daemon/dist/cli.js
curl -s http://127.0.0.1:7457/api/health
```

### 4. Daemon URL is `:0`

**အကြောင်းရင်း —** `OD_DAEMON_URL` ကို `http://127.0.0.1:0` (internal launch hint) အဖြစ် သတ်မှတ်ထားခြင်း

**ဖြေရှင်းချက် —**

```bash
# Project ကို Open Design app မှ ပြန်ဖွင့်ပါ
# မဟုတ်ရင် restart
pnpm tools-dev restart --daemon-port 7457 --web-port 5175
```

### 5. Codex Loads Too Much Plugin Context

**အကြောင်းရင်း —** Codex plugin context များစွာ load လုပ်ခြင်း

**ဖြေရှင်းချက် —**

```bash
OD_CODEX_DISABLE_PLUGINS=1 pnpm tools-dev
```

### 6. Artifact Never Renders

**အကြောင်းရင်း —** Model သည် `<artifact>` tag မပါဘဲ text ထုတ်ခြင်း

**ဖြေရှင်းချက် —**

1. System prompt ကို daemon log မှ စစ်ဆေးပါ
2. ပိုမို capable model ပြောင်းပါ
3. Stricter skill ပြောင်းပါ

### 7. SSE Chunked Encoding Error (Nginx)

**အကြောင်းရင်း —** Nginx `gzip on` သည် SSE responses ကို buffer လုပ်ခြင်း

**ဖြေရှင်းချက် —**

```nginx
location /api/ {
    proxy_buffering off;
    gzip off;
    # ... other config
}
```

### 8. pnpm Version Mismatch

**အကြောင်းရင်း —** Corepack မှ pnpm version ကို auto-select မလုပ်ခြင်း

**ဖြေရှင်းချက် —**

```bash
corepack enable
corepack pnpm --version  # 10.33.2 ဖြစ်ရပါမည်

# မဟုတ်ရင်
corepack prepare pnpm@10.33.2 --activate
```

### 9. Node.js Version Error

**အကြောင်းရင်း —** Node.js 24.x မဟုတ်ခြင်း

**ဖြေရှင်းချက် —**

```bash
node --version  # v24.x.x ဖြစ်ရပါမည်

# nvm ဖြင့်
nvm install 24
nvm use 24

# fnm ဖြင့်
fnm install 24
fnm use 24
```

### 10. Windows ENAMETOOLONG Error

**အကြောင်းရင်း —** Command line length limit ကျော်လွန်ခြင်း

**ဖြေရှင်းချက် —** OD သည် automatic fallback (stdin / prompt-file) ကို support လုပ်ပါသည်။ ဤပြဿနာကို adapter level တွင် handle လုပ်ပါသည်။

## Debug Commands

```bash
# Status check
pnpm tools-dev status

# Logs
pnpm tools-dev logs

# Full diagnostics
pnpm tools-dev check

# Health check
curl -s http://127.0.0.1:7457/api/health

# Environment variables
echo "OD_BIN=$OD_BIN"
echo "OD_PROJECT_ID=$OD_PROJECT_ID"
echo "OD_PROJECT_DIR=$OD_PROJECT_DIR"
echo "OD_DAEMON_URL=$OD_DAEMON_URL"
```

## Getting Help

| Channel | Link |
|---------|------|
| GitHub Issues | [github.com/nexu-io/open-design/issues](https://github.com/nexu-io/open-design/issues) |
| Discord | [discord.gg/qhbcCH8Am4](https://discord.gg/qhbcCH8Am4) |
| Documentation | [open-design.ai](https://open-design.ai/) |

## Performance Tips

1. **Use SSD** — SQLite performance အတွက် SSD အသုံးပြုပါ
2. **Close unused tabs** — Memory usage လျှော့ချရန်
3. **Restart periodically** — Long-running sessions အတွက်
4. **Use local CLI** — API mode ထက် local CLI ပိုမြန်ပါသည်

---

**ပြီးပါပြီ! 🎉** Open Design learning path အားလုံးကို ပြီးမြောက်ပါပြီ။

[← ပြန်သွားရန်](../README.md)
