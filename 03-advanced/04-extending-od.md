# 🔴 Module 04: Extending Open Design

## Extension Points

OD ကို extension point အမျိုးမျိုးမှ extend လုပ်နိုင်ပါသည် —

## 1. Custom Skills

Skills အသစ်ထည့်ခြင်း (Module 02 ကို ကြည့်ပါ) —

```
skills/
└── my-custom-skill/
    ├── SKILL.md
    ├── assets/
    └── references/
```

## 2. Custom Design Systems

Design systems အသစ်ထည့်ခြင်း (Module 02 ကို ကြည့်ပါ) —

```
design-systems/
└── my-brand/
    └── DESIGN.md
```

## 3. Claude Design Import

Claude Design export ZIP ကို import လုပ်နိုင်ပါသည်။

### How It Works

1. Claude Design မှ ZIP export လုပ်ပါ
2. OD welcome dialog တွင် ZIP ကို drop လုပ်ပါ
3. `POST /api/import/claude-design` endpoint ကို call လုပ်ပါ
4. ZIP ကို real project အဖြစ် parse လုပ်ပါ
5. Agent ကို edit ဆက်လက်လုပ်ခိုင်းပါ

### Import API

```typescript
// POST /api/import/claude-design
// Body: multipart/form-data with ZIP file
// Response: { projectId: string, conversationId: string }
```

## 4. BYOK API Proxy Extension

Provider အသစ်ထည့်လိုပါက `apps/daemon/src/server.ts` တွင် route အသစ်ထည့်ပါ —

```typescript
// New provider proxy route
app.post('/api/proxy/new-provider/stream', async (req, res) => {
  const { baseUrl, apiKey, model, messages } = req.body;
  
  // Normalize to standard SSE format
  const response = await fetch(`${baseUrl}/chat/completions`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ model, messages, stream: true })
  });
  
  // Pipe to client as normalized SSE
  response.body.pipe(res);
});
```

## 5. Agent Adapter Extension

Agent အသစ်ထည့်လိုပါက `apps/daemon/src/agents.ts` တွင် adapter ထည့်ပါ —

```typescript
// New agent adapter
const adapters: Record<string, AgentAdapter> = {
  // ... existing adapters
  
  'my-agent': {
    name: 'my-agent',
    buildArgs: (prompt, options) => ['--prompt', prompt],
    parseOutput: (stdout) => extractArtifact(stdout),
    supportsStreaming: false
  }
};
```

## 6. Custom Prompt Templates

`prompt-templates/` folder ထဲတွင် media generation prompts ထည့်နိုင်ပါသည် —

```
prompt-templates/
├── gpt-image-2/
│   ├── poster-modern.md
│   └── avatar-cartoon.md
├── seedance/
│   ├── product-reveal.md
│   └── logo-animation.md
└── hyperframes/
    ├── kinetic-text.md
    └── data-chart.md
```

### Template Format

```markdown
---
name: poster-modern
type: gpt-image-2
description: Modern poster with bold typography
---

# Modern Poster

Create a modern poster with:
- Bold headline text
- Clean geometric shapes
- Limited color palette (3-4 colors)
- High contrast
- Professional typography
```

## 7. Custom Device Frames

`assets/frames/` folder ထဲတွင် device frames ထည့်နိုင်ပါသည် —

```
assets/frames/
├── iphone-15-pro.svg
├── pixel-8.svg
├── ipad-pro.svg
├── macbook.svg
├── browser-chrome.svg
└── my-custom-device.svg    ← custom frame
```

## 8. Skill Frontmatter Extension

`apps/daemon/src/skills.ts` တွင် frontmatter fields အသစ်ထည့်နိုင်ပါသည် —

```typescript
interface OdFrontmatter {
  mode: 'prototype' | 'deck' | 'template' | 'design-system';
  platform?: string;
  scenario?: string;
  preview?: { type: string };
  design_system?: { requires: boolean };
  default_for?: string;
  featured?: boolean;
  fidelity?: 'low' | 'medium' | 'high';
  speaker_notes?: boolean;
  animations?: boolean;
  example_prompt?: string;
  
  // Custom extension
  custom_field?: string;
}
```

## 9. Web Layer Extension

`apps/web/src/` တွင် React components အသစ်ထည့်နိုင်ပါသည် —

```
apps/web/src/
├── App.tsx              # Main orchestrator
├── components/          # Custom components
├── providers/           # API transports
├── prompts/             # Prompt templates
├── artifacts/           # Artifact parser
├── runtime/             # Runtime helpers
└── state/               # State management
```

## 10. E2E Testing Extension

Playwright tests ထည့်နိုင်ပါသည် —

```
e2e/
├── playwright.config.ts
├── tests/
│   ├── skill-picker.spec.ts
│   ├── artifact-render.spec.ts
│   └── export.spec.ts
└── fixtures/
```

## Package Architecture

OD သည် monorepo (pnpm workspace) ဖြစ်ပြီး packages များ ပါဝင်ပါသည် —

```
packages/
├── contracts/          # Shared web/daemon contracts
├── sidecar-proto/      # Sidecar protocol contract
├── sidecar/            # Generic sidecar runtime
└── platform/           # Process/platform primitives
```

### Contract Package

Web နှင့် daemon ကြား shared types များ —

```typescript
// packages/contracts/src/types.ts
export interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
}

export interface Project {
  id: string;
  name: string;
  createdAt: Date;
}
```

## Contributing

OD တွင် contribute လုပ်လိုပါက —

1. Fork လုပ်ပါ
2. Branch အသစ်ဖန်တီးပါ (`git checkout -b feature/my-feature`)
3. Changes လုပ်ပါ
4. Tests run ပါ (`pnpm typecheck && pnpm test`)
5. PR တင်ပါ

---

**နောက် module:** [Troubleshooting Guide →](05-troubleshooting.md)
