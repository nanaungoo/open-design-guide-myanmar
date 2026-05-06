# 🟢 Module 04: Skills နားလည်ခြင်း

## Skills ဆိုတာဘာလဲ?

**Skills** များသည် Open Design ၏ core building blocks များဖြစ်ပါသည်။ Skill တစ်ခုချင်းစီသည် design artifact အမျိုးအစားတစ်ခုအတွက် **workflow, template, နှင့် output rules** များကို သတ်မှတ်ပေးပါသည်။

OD တွင် skills **31** ခု built-in ပါဝင်ပါသည်။

## Skill Modes

Skills များကို mode ၂ မျိုးခွဲခြားထားပါသည် —

### 1. Prototype Mode (27 skills)
single-page artifact များအတွက် —

| Skill | အသုံးပြုပုံ |
|-------|------------|
| `web-prototype` | Generic single-screen prototype (default) |
| `saas-landing` | SaaS marketing page |
| `dashboard` | Admin/analytics dashboard |
| `pricing-page` | Pricing + comparison |
| `docs-page` | 3-column documentation |
| `blog-post` | Editorial long-form |
| `mobile-app` | Phone-frame single screen |
| `gamified-app` | Gamified mobile prototype |
| `social-carousel` | 3-card social media carousel |
| `magazine-poster` | Magazine-style poster |
| `dating-web` | Dating dashboard |
| `sprite-animation` | 8-bit animated explainer |
| `motion-frames` | CSS animation hero |
| `email-marketing` | HTML email template |
| `invoice` | Invoice document |
| `kanban-board` | Kanban task board |
| `team-okrs` | OKR tracking |
| `pm-spec` | Product spec document |
| `eng-runbook` | Engineering runbook |
| `finance-report` | Financial report |
| `hr-onboarding` | HR onboarding doc |
| `wireframe-sketch` | Wireframe sketch |
| `critique` | Design critique |
| `tweaks` | Design tweaks |
| `design-brief` | Design brief |
| `meeting-notes` | Meeting notes |
| `digital-eguide` | Digital e-guide |

### 2. Deck Mode (4 skills)
horizontal-swipe presentations များအတွက် —

| Skill | အသုံးပြုပုံ |
|-------|------------|
| `guizang-ppt` | Magazine-web-pPT (default for deck mode) |
| `simple-deck` | Minimal horizontal-swipe deck |
| `replit-deck` | Replit-style deck |
| `weekly-update` | Weekly update presentation |

## Scenario Grouping

Skills များကို scenario အလိုက် group ခွဲထားပါသည် —

| Scenario | Skills |
|----------|--------|
| **Design** | web-prototype, saas-landing, dashboard, mobile-app, social-carousel |
| **Marketing** | email-marketing, magazine-poster, image-poster |
| **Engineering** | eng-runbook, pm-spec, wireframe-sketch |
| **Product** | kanban-board, team-okrs, meeting-notes |
| **Finance** | finance-report, invoice |
| **HR** | hr-onboarding |
| **Personal** | weekly-update, blog-post |
| **Sale** | pricing-page |
| **Operation** | docs-page |

## SKILL.md Format

OD skills များသည် Claude Code ၏ [`SKILL.md` convention](https://docs.anthropic.com/en/docs/claude-code/skills) ကို follow လုပ်ပြီး **`od:` frontmatter** extension ထပ်ထည့်ထားပါသည်။

```markdown
---
name: web-prototype
description: Generic single-screen web prototype
od:
  mode: prototype
  platform: web
  scenario: design
  preview:
    type: html
  design_system:
    requires: true
  default_for: prototype
  featured: true
  fidelity: high
  animations: true
  example_prompt: "make me a landing page for..."
---

# Skill Instructions

Your task is to create a web prototype...
```

### od: Frontmatter Fields

| Field | Type | ရှင်းလင်းချက် |
|-------|------|-------------|
| `mode` | string | `prototype` or `deck` |
| `platform` | string | `web`, `mobile`, `desktop` |
| `scenario` | string | Group category |
| `preview.type` | string | `html`, `pdf`, `image` |
| `design_system.requires` | boolean | Design system required or not |
| `default_for` | string | Default skill for this mode |
| `featured` | boolean | Show in featured list |
| `fidelity` | string | `low`, `medium`, `high` |
| `animations` | boolean | CSS animations enabled |
| `example_prompt` | string | Example user prompt |

## Agent Runtime Interaction

Skill ရွေးချယ်လိုက်ပါက OD သည် —

1. `skills/` folder မှ `SKILL.md` ကို load လုပ်သည်
2. Frontmatter ကို parse လုပ်သည်
3. Skill body ကို system prompt ထဲထည့်သည်
4. Agent ကို spawn လုပ်ပြီး design ထုတ်စေသည်

## လက်တွေ့ လေ့ကျင့်ခန်း

Skills အမျိုးမျိုးကို စမ်းကြည့်ပါ —

```
# Skill: saas-landing
make me a landing page for a cloud storage service

# Skill: dashboard
create a sales analytics dashboard

# Skill: mobile-app
design a food delivery app screen

# Skill: social-carousel
create a 3-card Instagram carousel for a coffee brand
```

---

**နောက် module:** [Design Systems အခြေခံ →](05-design-systems-basics.md)
