# 🟢 Module 01: Open Design မိတ်ဆက်

## Open Design (OD) ဆိုတာဘာလဲ?

**Open Design** သည် Anthropic ၏ **Claude Design** အတွက် **open-source alternative** ဖြစ်ပါသည်။ Claude Design ကို ၂၀၂၆ ခုနှစ် ဧပြီလ ၁၇ ရက်နေ့တွင် Opus 4.7 model ဖြင့် ထုတ်ပြန်ခဲ့ပြီး LLM ကို prose ရေးရာမှ **design artifact** များ ထုတ်လုပ်ရန် ပြောင်းလဲအသုံးပြုခြင်း၏ စွမ်းရည်ကို ပြသခဲ့ပါသည်။

သို့သော် Claude Design သည် —

- **Closed-source** ဖြစ်သည်
- **Paid-only** ဖြစ်သည်
- **Cloud-only** ဖြစ်သည်
- Anthropic ၏ model နှင့် skills များတွင်သာ **locked** ဖြစ်သည်

**Open Design** က ဒီပြဿနာအားလုံးကို ဖြေရှင်းပေးပါသည်။

## OD ၏ အဓိက အင်္ဂါရပ်များ

### 1. Local-First Architecture
OD ကို သင့် computer ပေါ်တွင် directly run လုပ်နိုင်ပါသည်။ `pnpm tools-dev` command တစ်ခုတည်းဖြင့် daemon + web (+ desktop) ကို start လုပ်နိုင်ပါသည်။

### 2. BYOK (Bring Your Own Key) at Every Layer
သင့်ကိုယ်ပိုင် API key များကို အသုံးပြုနိုင်ပြီး provider အမျိုးမျိုး (Anthropic, OpenAI, Azure OpenAI, Google Gemini) ကို support လုပ်ပါသည်။

### 3. 15 Coding-Agent CLIs Support
OD သည် PATH ပေါ်ရှိ coding-agent CLIs များကို auto-detect လုပ်ပြီး design engine အဖြစ် အသုံးပြုပါသည် —

| Agent | Protocol |
|-------|----------|
| Claude Code | Native CLI |
| Codex CLI | Native CLI |
| Devin for Terminal | Native CLI |
| Cursor Agent | Native CLI |
| Gemini CLI | Native CLI |
| OpenCode | Native CLI |
| Qwen Code | Native CLI |
| GitHub Copilot CLI | Native CLI |
| Hermes | ACP |
| Kimi CLI | ACP |
| Pi | RPC |
| Kiro CLI | ACP |
| Kilo | ACP |
| Mistral Vibe CLI | ACP |
| DeepSeek TUI | Native CLI |

### 4. 31 Composable Skills
Prototype mode (27) နှင့် Deck mode (4) skills များ ပါဝင်ပြီး scenario အလိုက် group ခွဲထားပါသည် —

- **Design:** web-prototype, saas-landing, dashboard, mobile-app, gamified-app, social-carousel
- **Marketing:** email-marketing, magazine-poster, image-poster
- **Engineering:** eng-runbook, pm-spec, wireframe-sketch
- **Product:** kanban-board, team-okrs, meeting-notes
- **Finance:** finance-report, invoice
- **HR:** hr-onboarding
- **Personal:** weekly-update, blog-post

### 5. 129 Built-in Design Systems
- 2 hand-authored starters (Neutral Modern, Warm Editorial)
- 70 product systems (Linear, Stripe, Vercel, Airbnb, Tesla, Notion, Apple, Figma, …)
- 57 design skills from awesome-design-skills

### 6. 5 Visual Directions
brand မရှိသော user များအတွက် curated visual direction ၅ ခု —

1. **Editorial Monocle** — elegant, serif-heavy
2. **Modern Minimal** — clean, sans-serif
3. **Warm Soft** — friendly, rounded
4. **Tech Utility** — monospace, data-driven
5. **Brutalist Experimental** — bold, raw

### 7. Media Generation
- **gpt-image-2** — posters, avatars, infographics
- **Seedance 2.0** — 15s text-to-video, image-to-video
- **HyperFrames** — HTML→MP4 motion graphics

## OD ဘာကြောင့် အရေးကြီးလဲ?

Open Design သည် AI-powered design workflow ကို **democratize** လုပ်ပေးပါသည် —

1. **Lock-in မရှိ** — agent, model, provider အားလုံး swap လုပ်နိုင်သည်
2. **Self-hostable** — ကိုယ်ပိုင် server ပေါ်တွင် deploy လုပ်နိုင်သည်
3. **Artifact-first** — text မရေးဘဲ design artifact များကို directly ထုတ်ပေးသည်
4. **Senior Designer Behavior** — prompt stack ဖြင့် AI ကို senior designer တစ်ယောက်လို behave လုပ်စေသည်

## နောက်ခံ Project များ

OD သည် open-source project ၄ ခုပေါ်တွင် အခြေခံထားပါသည် —

| Project | အခန်းကဏ္ဍ |
|---------|-----------|
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Design philosophy, 5-step brand-asset protocol, self-critique |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Deck mode, magazine layouts |
| [open-codesign](https://github.com/OpenCoworkAI/open-codesign) | UX north star, streaming-artifact loop |
| [multica](https://github.com/multica-ai/multica) | Daemon architecture, PATH-scan agent detection |

---

**နောက် module:** [Environment Setup →](02-setup-environment.md)
