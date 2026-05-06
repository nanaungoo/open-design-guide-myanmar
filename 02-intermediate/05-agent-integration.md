# 🟡 Module 05: Agent Integration

## Supported Agents

OD သည် coding-agent CLIs **15** ခုကို support လုပ်ပါသည်။ PATH ပေါ်တွင် install ထားပါက auto-detect လုပ်ပြီး "one click" ဖြင့် swap လုပ်နိုင်ပါသည်။

## Agent List

| # | Agent | Protocol | Detection |
|---|-------|----------|-----------|
| 1 | Claude Code | Native CLI | `which claude` |
| 2 | Codex CLI | Native CLI | `which codex` |
| 3 | Devin for Terminal | Native CLI | `which devin` |
| 4 | Cursor Agent | Native CLI | `which cursor-agent` |
| 5 | Gemini CLI | Native CLI | `which gemini` |
| 6 | OpenCode | Native CLI | `which opencode` |
| 7 | Qwen Code | Native CLI | `which qwen` |
| 8 | GitHub Copilot CLI | Native CLI | `which copilot` |
| 9 | Hermes | ACP | `which hermes` |
| 10 | Kimi CLI | ACP | `which kimi` |
| 11 | Pi | RPC | `which pi` |
| 12 | Kiro CLI | ACP | `which kiro` |
| 13 | Kilo | ACP | `which kilo` |
| 14 | Mistral Vibe CLI | ACP | `which mistral-vibe` |
| 15 | DeepSeek TUI | Native CLI | `which deepseek` |

## Execution Modes

### 1. Local CLI Mode (Default)

Agent CLI ကို PATH ပေါ်တွင် တွေ့ပါက ဤ mode ကို အသုံးပြုပါသည်။

```
Frontend → daemon /api/chat → spawn(<agent>, ...) → stdout → SSE → artifact parser → preview
```

**အလုပ်လုပ်ပုံ —**
1. User prompt ပို့သည်
2. Daemon သည် system prompt (BASE + DESIGN.md + SKILL.md) compose လုပ်သည်
3. Agent CLI ကို project folder ထဲတွင် spawn လုပ်သည်
4. Agent stdout ကို SSE stream ဖြင့် frontend သို့ပို့သည်
5. `<artifact>` parser က HTML extract လုပ်သည်
6. Sandboxed iframe တွင် render လုပ်သည်

### 2. BYOK API Mode (Fallback)

Agent CLI မရှိပါက ဤ mode ကို အသုံးပြုပါသည်။

```
Frontend → daemon /api/proxy/{provider}/stream → provider SSE → normalized → artifact parser → preview
```

**Supported Providers —**
- Anthropic (`/api/proxy/anthropic/stream`)
- OpenAI (`/api/proxy/openai/stream`)
- Azure OpenAI (`/api/proxy/azure/stream`)
- Google Gemini (`/api/proxy/google/stream`)

## Agent Spawning

`apps/daemon/src/agents.ts` တွင် agent spawning logic ပါဝင်ပါသည်။

### buildArgs Function

Agent အမျိုးအစားအလိုက် CLI arguments ကို build လုပ်ပေးပါသည် —

```typescript
function buildArgs(agent: string, prompt: string): string[] {
  switch (agent) {
    case 'claude':
      return ['--print', '--output-format', 'text', prompt];
    case 'codex':
      return ['--quiet', prompt];
    case 'gemini':
      return ['--prompt', prompt];
    // ... other agents
  }
}
```

### Windows ENAMETOOLONG Fallback

Windows တွင် command line length limit ကြောင့် prompt ကို stdin / prompt-file ဖြင့် pass လုပ်ပေးပါသည်။

## Agent Runtime Capabilities

Agent သည် project folder ထဲတွင် အောက်ပါ capabilities များ ရရှိပါသည် —

| Capability | ရှင်းလင်းချက် |
|------------|-------------|
| **Read** | File ဖတ်ခြင်း |
| **Write** | File ရေးခြင်း |
| **Bash** | Command run ခြင်း |
| **WebFetch** | URL fetch ခြင်း |

## Agent ရွေးချယ်ခြင်း

OD UI တွင် agent picker ကို အသုံးပြုပြီး ရွေးချယ်နိုင်ပါသည်။ ရွေးချယ်လိုက်ပါက daemon သည် ထို agent ကို spawn လုပ်ပါမည်။

## Codex Plugin Disable

Codex သည် plugin context များစွာ load လုပ်တတ်ပါသည်။ Disable လုပ်လိုပါက —

```bash
OD_CODEX_DISABLE_PLUGINS=1 pnpm tools-dev
```

## BYOK API Setup

Settings တွင် API key များ ထည့်ပေးပါ —

1. **Provider** ရွေးပါ (Anthropic / OpenAI / Azure / Google)
2. **Base URL** ထည့်ပါ
3. **API Key** ထည့်ပါ
4. **Model** ရွေးပါ

API proxy သည် SSE stream ကို normalize လုပ်ပြီး same artifact parser ကို ပို့ပေးပါသည်။

---

**နောက် section:** [🔴 Advanced →](../03-advanced/01-daemon-internals.md)
