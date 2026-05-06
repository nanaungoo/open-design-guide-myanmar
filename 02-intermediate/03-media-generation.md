# 🟡 Module 03: Media Generation

## Overview

Open Design သည် code artifacts များသာမက **image, video, audio** များကိုပါ generate လုပ်နိုင်ပါသည်။ Media generation သည် design loop ၏ အစိတ်အပိုင်�ဖြစ်ပြီး output ကို project workspace ထဲတွင် `.mp4` / `.png` chip အဖြစ် ထုတ်ပေးပါသည်။

## Image Generation (gpt-image-2)

### Supported Providers
- **OpenAI** — gpt-image-2
- **Azure OpenAI** — gpt-image-2

### အသုံးပြုပုံများ
- Posters
- Avatars
- Infographics
- Illustrated maps
- Social media graphics

### Prompt Templates (43)

`prompt-templates/` folder တွင် gpt-image-2 အတွက် ready-to-use prompts ၄၃ ခု ပါဝင်ပါသည်။

## Video Generation (Seedance 2.0)

### Provider
- **ByteDance** — Seedance 2.0

### Capabilities
- **Text-to-Video** — prompt မှ 15s cinematic video ထုတ်ခြင်း
- **Image-to-Video** — image မှ animated video ထုတ်ခြင်း

### Prompt Templates (39)

Seedance 2.0 အတွက် prompts ၃၉ ခု ပါဝင်ပါသည်။

## HyperFrames (HTML→MP4)

### Source
[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

### Capabilities
HTML ကို MP4 motion graphics အဖြစ် ပြောင်းလဲပေးပါသည် —

- Product reveals
- Kinetic typography
- Data charts
- Social overlays
- Logo outros

### Prompt Templates (11)

HyperFrames အတွက် prompts ၁၁ ခု ပါဝင်ပါသည်။

## Total Prompt Gallery

| Type | Count |
|------|-------|
| gpt-image-2 | 43 |
| Seedance 2.0 | 39 |
| HyperFrames | 11 |
| **Total** | **93** |

## Media Skills

### image-poster

```markdown
---
name: image-poster
description: Generate poster images using gpt-image-2
od:
  mode: prototype
  platform: web
  scenario: marketing
  preview:
    type: image
---
```

### video-shortform

```markdown
---
name: video-shortform
description: Generate short-form videos using Seedance 2.0
od:
  mode: prototype
  platform: web
  scenario: marketing
  preview:
    type: video
---
```

### hyperframes

```markdown
---
name: hyperframes
description: HTML to MP4 motion graphics
od:
  mode: prototype
  platform: web
  scenario: design
  preview:
    type: video
---
```

### audio-jingle

```markdown
---
name: audio-jingle
description: Generate audio jingles
od:
  mode: prototype
  platform: web
  scenario: marketing
  preview:
    type: audio
---
```

## Environment Variables

Media generation အတွက် daemon သည် agent ထဲသို့ environment variables များ inject လုပ်ပေးပါသည် —

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `OD_BIN` | `apps/daemon/dist/cli.js` ၏ absolute path |
| `OD_DAEMON_URL` | Running daemon URL |
| `OD_PROJECT_ID` | Active project ID |
| `OD_PROJECT_DIR` | Active project directory |

## Media Generation အလုပ်လုပ်ပုံ

```
User: "create a poster for our product launch"
    ↓
Agent detects media skill
    ↓
Agent calls OD CLI with OD_* env vars
    ↓
OD CLI sends request to daemon
    ↓
Daemon calls provider API (gpt-image-2 / Seedance)
    ↓
Provider returns media
    ↓
Daemon saves to project workspace
    ↓
Agent references media in artifact
```

## Troubleshooting

### `OD_BIN: parameter not set`
```bash
pnpm --filter @open-design/daemon build
pnpm tools-dev restart
```

### Daemon URL is `:0`
`OD_DAEMON_URL` ကို check လုပ်ပါ။ `http://127.0.0.1:0` ဖြစ်နေပါက —

```bash
# Project ကို Open Design app မှ ပြန်ဖွင့်ပါ
# မဟုတ်ရင် restart
pnpm tools-dev restart --daemon-port 7457 --web-port 5175
```

---

**နောက် module:** [Deck Mode →](04-deck-mode.md)
