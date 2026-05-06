# 🟡 Module 04: Deck Mode

## Deck Mode ဆိုတာဘာလဲ?

**Deck Mode** သည် horizontal-swipe presentation များ ဖန်တီးရန်အတွက် OD ၏ mode တစ်ခုဖြစ်ပါသည်။ Prototype mode က single-page artifact များ ထုတ်သကဲ့သို့ deck mode က **multi-slide presentation** များ ထုတ်ပေးပါသည်။

## Built-in Deck Skills

### 1. guizang-ppt (Default)

[op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) မှ bundled လုပ်ထားခြင်းဖြစ်ပါသည်။

**အင်္ဂါရပ်များ —**
- Magazine-style layouts
- WebGL hero backgrounds
- P0/P1/P2 checklists
- Single-file HTML output
- PDF export
- Speaker notes support

**Structure —**
```
skills/guizang-ppt/
├── SKILL.md
├── assets/
│   └── template.html
└── references/
    ├── themes.md
    ├── layouts.md
    ├── components.md
    └── checklist.md
```

### 2. simple-deck

Minimal horizontal-swipe deck —

- Clean, simple design
- Keyboard navigation
- Touch swipe support
- Single HTML file output

### 3. replit-deck

Replit-style presentation deck —

- Code-focused slides
- Syntax highlighting
- Terminal aesthetic

### 4. weekly-update

Weekly update presentation —

- Status updates
- Metrics dashboard
- Task progress
- Next week preview

## Deck Framework

OD တွင် built-in deck framework ပါဝင်ပြီး `prompts/deck-framework.ts` တွင် define လုပ်ထားပါသည်။

### Navigation
- **Keyboard** — Arrow keys, Space, Escape
- **Touch** — Swipe left/right
- **Mouse** — Click navigation dots

### Slide Types
| Type | အသုံးပြုပုံ |
|------|------------|
| Title | Opening slide |
| Content | Standard content |
| Two-column | Split layout |
| Image | Full-bleed image |
| Code | Code snippet |
| Quote | Pull quote |
| Stats | Metrics display |

## Presentation ဖန်တီးခြင်း

### Prompt Examples

```
# Pitch Deck
create a 10-slide pitch deck for our AI startup seeking $5M seed round

# Product Launch
make a product launch presentation for our new mobile app

# Weekly Update
create a weekly update deck with this week's progress and metrics
```

### Skill ရွေးချယ်ခြင်း

Skill Picker တွင် **Deck** mode ကို ရွေးပါ။ ထို့နောက် deck skill တစ်ခုခုကို ရွေးပါ။

## Output Format

Deck mode သည် output ကို —

1. **Single HTML file** — အားလုံးပါဝင်သော standalone file
2. **PDF export** — print-ready format
3. **Sandboxed iframe preview** — live preview

အဖြစ် ထုတ်ပေးပါသည်။

## Speaker Notes

Deck skills များတွင် speaker notes support ပါဝင်ပါသည်။ `od.speaker_notes: true` သတ်မှတ်ထားပါက agent သည် slide တစ်ခုချင်းစီအတွက် speaker notes များ ထည့်ပေးပါမည်။

## guizang-ppt Skill အသေးစိတ်

### Template

`assets/template.html` တွင် base HTML structure ပါဝင်ပြီး agent ကို extend လုပ်ခိုင်းပါသည်။

### References

| File | အကြောင်းအရာ |
|------|-------------|
| `themes.md` | Color themes, font stacks |
| `layouts.md` | Slide layout patterns |
| `components.md` | Reusable components |
| `checklist.md` | P0/P1/P2 quality checklist |

### Checklist System

guizang-ppt သည် **P0/P1/P2 priority system** ကို အသုံးပြုပါသည် —

- **P0** — Must have (critical)
- **P1** — Should have (important)
- **P2** — Nice to have (optional)

---

**နောက် module:** [Agent Integration →](05-agent-integration.md)
