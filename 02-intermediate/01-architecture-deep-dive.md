# 🟡 Module 01: Architecture အသေးစိတ်

## System Architecture Overview

Open Design သည် **3-tier architecture** ကို အသုံးပြုပါသည် —

```
┌─────────────────────────────────────────┐
│              Browser (Web UI)           │
│     Next.js 16 App Router + React       │
└─────────────────┬───────────────────────┘
                  │ /api/* (SSE, REST)
                  ▼
┌─────────────────────────────────────────┐
│              Daemon (Express)            │
│   Agent spawning · API proxy · SQLite   │
└─────────────────┬───────────────────────┘
                  │ spawn()
                  ▼
┌─────────────────────────────────────────┐
│         Coding Agent CLI                │
│  Claude Code · Codex · Gemini · etc.    │
└─────────────────────────────────────────┘
```

## 1. Web Layer (Next.js 16)

### App Router
Next.js 16 App Router ကို အသုံးပြုပြီး React client-side application ဖြစ်ပါသည်။

### အဓိက Components

| Component | တာဝန် |
|-----------|-------|
| `App.tsx` | Mode, skill, DS pickers + send orchestration |
| `providers/` | Daemon + BYOK API transports |
| `prompts/` | System, discovery, directions, deck framework |
| `artifacts/` | Streaming `<artifact>` parser + manifests |
| `runtime/` | iframe srcdoc, markdown, export helpers |
| `state/` | localStorage + daemon-backed project state |

### Development Rewrites
Development mode တွင် `next.config.ts` သည် —

```
/api/*      → daemon port
/artifacts/* → daemon port
/frames/*   → daemon port
```

ကို rewrite လုပ်ပေးပြီး CORS setup မလိုအပ်ပါ။

## 2. Daemon Layer (Express)

### အဓိက တာဝန်များ

| Responsibility | ရှင်းလင်းချက် |
|---------------|-------------|
| **Agent Spawning** | PATH scan ဖြင့် agent CLI ကို detect ပြီး spawn လုပ်ခြင်း |
| **API Proxy** | `/api/proxy/{anthropic,openai,azure,google}/stream` endpoints |
| **Static Serving** | Web app ကို production mode တွင် serve လုပ်ခြင်း |
| **SQLite Persistence** | Projects, conversations, messages, tabs, templates |
| **Security** | Internal-IP/SSRF blocking |

### Agent Detection

`apps/daemon/src/agents.ts` သည် PATH ကို scan လုပ်ပြီး supported agents များကို auto-detect လုပ်ပါသည် —

```typescript
// Supported agents
const AGENTS = [
  'claude', 'codex', 'devin', 'gemini', 'opencode',
  'cursor-agent', 'qwen', 'copilot', 'hermes',
  'kimi', 'pi', 'kiro', 'kilo', 'mistral-vibe', 'deepseek'
];
```

### SSE (Server-Sent Events)

Agent output ကို SSE ဖြင့် real-time stream လုပ်ပါသည် —

```
Client → POST /api/chat → daemon spawns agent
Agent stdout → SSE → client
```

## 3. Agent Layer

### Local CLI Mode
Agent CLI ကို `spawn()` ဖြင့် project folder ထဲတွင် run လုပ်ပါသည်။ Agent သည် —

- `Read` — file ဖတ်ခြင်း
- `Write` — file ရေးခြင်း
- `Bash` — command run ခြင်း
- `WebFetch` — URL fetch ခြင်း

များကို ပြုလုပ်နိုင်ပါသည်။

### BYOK API Mode
Agent CLI မရှိပါက API proxy ဖြင့် provider တိုက်ရိုက်ချိတ်ဆက်ပါသည် —

```
Client → /api/proxy/{provider}/stream → Provider API → normalized SSE → client
```

## Data Flow

```
User types prompt
    ↓
Frontend builds system prompt (BASE + DESIGN.md + SKILL.md)
    ↓
POST /api/chat to daemon
    ↓
Daemon spawns agent CLI in project folder
    ↓
Agent reads SKILL.md + DESIGN.md + seed template
    ↓
Agent generates <artifact> HTML
    ↓
SSE streams to frontend
    ↓
Artifact parser extracts HTML
    ↓
Sandboxed iframe renders preview
```

## SQLite Schema

`.od/app.sqlite` တွင် အောက်ပါ tables များ ပါဝင်ပါသည် —

| Table | အသုံးပြုပုံ |
|-------|------------|
| `projects` | Project metadata |
| `conversations` | Chat conversations |
| `messages` | Individual messages |
| `tabs` | Open tabs state |
| `saved_templates` | User-saved templates |

## File System Layout

```
.od/
├── app.sqlite              # SQLite database
├── artifacts/              # Saved artifacts
│   └── <timestamp>-<slug>/
│       └── index.html
└── projects/
    └── <id>/               # Per-project working dir
        ├── .od/
        └── (agent cwd)
```

---

**နောက် module:** [Custom Skills ဖန်တီးခြင်း →](02-custom-skills.md)
