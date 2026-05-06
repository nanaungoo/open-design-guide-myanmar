# 🟢 Module 02: Environment Setup

## လိုအပ်သော Software များ

Open Design ကို run လုပ်ရန် အောက်ပါ software များ လိုအပ်ပါသည် —

### 1. Node.js 24.x Install ခြင်း

OD သည် Node.js 24.x ကို require လုပ်ပါသည်။ `package.json#engines` တွင် enforce လုပ်ထားပါသည်။

**nvm ဖြင့် install ခြင်း —**

```bash
# nvm install
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
source ~/.bashrc

# Node.js 24 install
nvm install 24
nvm use 24

# version စစ်ဆေးခြင်း
node --version  # v24.x.x ဖြစ်ရပါမည်
```

**fnm ဖြင့် install ခြင်း —**

```bash
# fnm install
curl -fsSL https://fnm.vercel.app/install | bash
source ~/.bashrc

# Node.js 24 install
fnm install 24
fnm use 24
```

### 2. pnpm 10.33.x (Corepack ဖြင့်)

OD သည် `pnpm@10.33.2` ကို `packageManager` field ဖြင့် pin လုပ်ထားပါသည်။ Corepack ကို enable လုပ်ပြီး auto-select လုပ်ပေးပါသည်။

```bash
# Corepack enable
corepack enable

# pnpm version စစ်ဆေးခြင်း
corepack pnpm --version  # 10.33.2 ဖြစ်ရပါမည်
```

> **မှတ်ချက်:** `nvm` / `fnm` သည် optional convenience tools များဖြစ်ပြီး OD setup အတွက် mandatory မဟုတ်ပါ။

### 3. OS Support

| OS | Support Level |
|----|--------------|
| macOS | ✅ Primary |
| Linux | ✅ Primary |
| WSL2 | ✅ Primary (recommended for Windows) |
| Windows Native | ⚠️ Most flows work, WSL2 safer |

### 4. Agent CLI (Optional)

PATH ပေါ်တွင် coding-agent CLI တစ်ခုခု install ထားပါက OD က auto-detect လုပ်ပါမည်။

```bash
# ဥပမာ — Claude Code install
npm install -g @anthropic-ai/claude-code

# ဥပမာ — Gemini CLI install
npm install -g @anthropic-ai/gemini-cli

# Agent ရှိ/မရှိ စစ်ဆေးခြင်း
which claude
which codex
which gemini
```

> Agent CLI မရှိပါက **BYOK API mode** ကို Settings မှ အသုံးပြုနိုင်ပါသည်။

## OD Repository Clone ခြင်း

```bash
git clone https://github.com/nexu-io/open-design.git
cd open-design
```

## ပထမဆုံး Run

```bash
# Dependencies install ခြင်း
corepack enable
pnpm install

# Development mode ဖြင့် run ခြင်း (foreground)
pnpm tools-dev run web
```

Run ပြီးပါက terminal တွင် web URL တစ်ခု ပေါ်လာပါမည်။ Browser ဖြင့် ဖွင့်ကြည့်ပါ။

## Background Mode ဖြင့် Run ခြင်း

```bash
# daemon + web + desktop ကို background တွင် run ခြင်း
pnpm tools-dev

# daemon + web ကိုသာ background တွင် run ခြင်း
pnpm tools-dev start web
```

## အခြား အသုံးဝင်သော Commands များ

```bash
# Status စစ်ဆေးခြင်း
pnpm tools-dev status

# Logs ကြည့်ခြင်း
pnpm tools-dev logs

# Restart လုပ်ခြင်း
pnpm tools-dev restart

# Stop လုပ်ခြင်း
pnpm tools-dev stop

# Diagnostics run ခြင်း
pnpm tools-dev check
```

## Verification

Setup ပြီးပြီဟု သေချာစေရန် —

1. Browser တွင် `http://localhost:7456` (သို့) tools-dev ပြ URL ကို ဖွင့်ပါ
2. Entry view ပေါ်လာပါက setup ပြီးပါပြီ
3. "no agents found on PATH" ပေါ်လျှင် agent CLI install ရန် သို့မဟုတ် BYOK API mode ပြောင်းရန်

---

**နောက် module:** [ပထမဆုံး Prototype →](03-first-prototype.md)
