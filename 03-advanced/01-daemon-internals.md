# 🔴 Module 01: Daemon Internals

## Daemon Architecture

OD ၏ **daemon** သည် Express.js server ဖြစ်ပြီး system ၏ core ဖြစ်ပါသည်။ `apps/daemon/` folder ထဲတွင် တည်ရှိပါသည်။

## Source Structure

```
apps/daemon/src/
├── cli.ts              # `od` binary entry point
├── server.ts           # Express server + API routes
├── agents.ts           # PATH scanner + agent adapters
├── skills.ts           # SKILL.md loader + frontmatter parser
├── design-systems.ts   # DESIGN.md loader
├── sidecar/            # tools-dev daemon sidecar wrapper
└── tests/              # Daemon package tests
```

## CLI Entry Point (`cli.ts`)

`od` binary ၏ entry point ဖြစ်ပါသည်။

```bash
# Build
pnpm --filter @open-design/daemon build

# Run
node apps/daemon/dist/cli.js
```

## Server (`server.ts`)

Express server သည် အောက်ပါ responsibilities များ ရှိပါသည် —

### API Routes

| Route | Method | ရှင်းလင်းချက် |
|-------|--------|-------------|
| `/api/chat` | POST | Agent chat (SSE stream) |
| `/api/proxy/{provider}/stream` | POST | BYOK API proxy |
| `/api/health` | GET | Health check |
| `/api/import/claude-design` | POST | Claude Design ZIP import |
| `/api/projects` | CRUD | Project management |
| `/api/conversations` | CRUD | Conversation management |

### Static Serving

Production mode တွင် `apps/web/out` (Next.js static export) ကို serve လုပ်ပါသည်။

### Security

- **Internal-IP blocking** — SSRF prevention
- **SSRF protection** — daemon edge တွင် block လုပ်ခြင်း

## Agent System (`agents.ts`)

### PATH Scanning

```typescript
// PATH ကို scan လုပ်ပြီး agents detect လုပ်ခြင်
function scanPath(): string[] {
  const pathDirs = process.env.PATH.split(':');
  const agents = [];
  
  for (const dir of pathDirs) {
    for (const agent of SUPPORTED_AGENTS) {
      if (existsSync(join(dir, agent))) {
        agents.push(agent);
      }
    }
  }
  
  return agents;
}
```

### Agent Adapters

Agent တစ်ခုချင်းစီအတွက် adapter pattern ကို အသုံးပြုပါသည် —

```typescript
interface AgentAdapter {
  name: string;
  buildArgs(prompt: string, options: AgentOptions): string[];
  parseOutput(stdout: string): string;
  supportsStreaming: boolean;
}
```

### Spawn Process

```typescript
async function spawnAgent(
  agent: string,
  prompt: string,
  cwd: string,
  env: Record<string, string>
): Promise<ChildProcess> {
  const adapter = getAdapter(agent);
  const args = adapter.buildArgs(prompt, options);
  
  return spawn(agent, args, {
    cwd,
    env: { ...process.env, ...env },
    stdio: ['pipe', 'pipe', 'pipe']
  });
}
```

## Skills System (`skills.ts`)

### SKILL.md Loading

```typescript
function loadSkill(skillDir: string): Skill {
  const mdPath = join(skillDir, 'SKILL.md');
  const content = readFileSync(mdPath, 'utf-8');
  
  // Frontmatter parse
  const { frontmatter, body } = parseFrontmatter(content);
  
  return {
    name: frontmatter.name,
    description: frontmatter.description,
    od: frontmatter.od,
    body: body,
    assets: loadAssets(skillDir),
    references: loadReferences(skillDir)
  };
}
```

### Frontmatter Parser

YAML frontmatter ကို parse လုပ်ပြီး `od:` extension ကို handle လုပ်ပါသည်။

## Design Systems (`design-systems.ts`)

### DESIGN.md Loading

```typescript
function loadDesignSystem(dsDir: string): DesignSystem {
  const mdPath = join(dsDir, 'DESIGN.md');
  const content = readFileSync(mdPath, 'utf-8');
  
  // Parse 9-section schema
  const sections = parseSections(content);
  
  return {
    name: extractName(sections),
    palette: extractPalette(sections),
    typography: extractTypography(sections),
    layout: extractLayout(sections),
    body: content
  };
}
```

## SQLite Persistence

`.od/app.sqlite` တွင် data ကို သိမ်းဆည်းပါသည်။

### Schema

```sql
CREATE TABLE projects (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE conversations (
  id TEXT PRIMARY KEY,
  project_id TEXT REFERENCES projects(id),
  title TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  conversation_id TEXT REFERENCES conversations(id),
  role TEXT NOT NULL,  -- 'user' | 'assistant'
  content TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tabs (
  id TEXT PRIMARY KEY,
  project_id TEXT REFERENCES projects(id),
  type TEXT NOT NULL,
  state TEXT,  -- JSON
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE saved_templates (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## Sidecar Protocol

Daemon သည် `tools-dev` lifecycle ကို manage လုပ်ပါသည်။

### Typed Sidecar Stamps

```typescript
type SidecarStamp = 
  | { type: 'STATUS'; payload: StatusPayload }
  | { type: 'EVAL'; payload: EvalPayload }
  | { type: 'SCREENSHOT'; payload: ScreenshotPayload }
  | { type: 'CONSOLE'; payload: ConsolePayload }
  | { type: 'CLICK'; payload: ClickPayload }
  | { type: 'SHUTDOWN'; payload: null };
```

## Production Mode

Production mode တွင် daemon သည် —

1. Static Next.js export ကို serve လုပ်သည်
2. Single port (7456) တွင် run လုပ်သည်
3. Reverse proxy မလိုအပ်ပါ

```bash
# Production build
pnpm --filter @open-design/web build
pnpm --filter @open-design/daemon build

# Run
node apps/daemon/dist/cli.js
```

---

**နောက် module:** [Custom Design Systems →](02-custom-design-systems.md)
