# 🔴 Module 02: Custom Design Systems ဖန်တီးခြင်း

## Custom Design System ဖန်တီးရန် အကြောင်းရင်း

Built-in design systems ၁၂၉ ခုပါဝင်သော်လည်း သင့်ကိုယ်ပိုင် brand visual language ကို define လုပ်လိုပေမည်။

## Design System Structure

```
design-systems/
└── my-brand/
    └── DESIGN.md
```

## DESIGN.md 9-Section Schema

Design system တစ်ခုချင်းစီသည် sections ၉ ခုဖြင့် ဖွဲ့စည်းထားပါသည် —

### Section 1: Introduction

```markdown
# My Brand Design System

A modern, clean design system for MyBrand SaaS products.
Target audience: developers and tech teams.
Tone: professional, approachable, technically precise.
```

### Section 2: Color Palette

```markdown
## Color Palette

### Primary Colors
- Primary: #2563EB (Blue-600)
- Primary Light: #3B82F6 (Blue-500)
- Primary Dark: #1D4ED8 (Blue-700)

### Secondary Colors
- Secondary: #7C3AED (Violet-600)
- Secondary Light: #8B5CF6 (Violet-500)

### Neutral Colors
- Background: #FFFFFF
- Surface: #F8FAFC (Slate-50)
- Text Primary: #0F172A (Slate-900)
- Text Secondary: #64748B (Slate-500)

### Semantic Colors
- Success: #10B981 (Emerald-500)
- Warning: #F59E0B (Amber-500)
- Error: #EF4444 (Red-500)
- Info: #3B82F6 (Blue-500)
```

### Section 3: Typography

```markdown
## Typography

### Font Families
- Headings: "Inter", system-ui, sans-serif
- Body: "Inter", system-ui, sans-serif
- Code: "JetBrains Mono", "Fira Code", monospace

### Font Scale
- xs: 0.75rem (12px)
- sm: 0.875rem (14px)
- base: 1rem (16px)
- lg: 1.125rem (18px)
- xl: 1.25rem (20px)
- 2xl: 1.5rem (24px)
- 3xl: 1.875rem (30px)
- 4xl: 2.25rem (36px)

### Line Heights
- Tight: 1.25
- Normal: 1.5
- Relaxed: 1.75

### Font Weights
- Normal: 400
- Medium: 500
- Semibold: 600
- Bold: 700
```

### Section 4: Layout

```markdown
## Layout

### Max Widths
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px
- 2xl: 1536px

### Grid
- Columns: 12
- Gutter: 24px
- Margin: 16px (mobile), 32px (tablet), 64px (desktop)

### Spacing Scale
- 0: 0px
- 1: 4px
- 2: 8px
- 3: 12px
- 4: 16px
- 5: 20px
- 6: 24px
- 8: 32px
- 10: 40px
- 12: 48px
- 16: 64px
- 20: 80px
- 24: 96px
```

### Section 5: Components

```markdown
## Components

### Buttons
- Primary: bg-primary, text-white, rounded-lg, px-4 py-2
- Secondary: border-primary, text-primary, rounded-lg, px-4 py-2
- Ghost: text-primary, rounded-lg, px-4 py-2

### Cards
- Background: surface
- Border: 1px solid #E2E8F0
- Border radius: 12px
- Shadow: 0 1px 3px rgba(0,0,0,0.1)
- Padding: 24px

### Input Fields
- Border: 1px solid #CBD5E1
- Border radius: 8px
- Padding: 12px 16px
- Focus: border-primary, ring-2 ring-primary/20
```

### Section 6: Shadows

```markdown
## Shadows

- sm: 0 1px 2px rgba(0,0,0,0.05)
- base: 0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.06)
- md: 0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06)
- lg: 0 10px 15px rgba(0,0,0,0.1), 0 4px 6px rgba(0,0,0,0.05)
- xl: 0 20px 25px rgba(0,0,0,0.1), 0 10px 10px rgba(0,0,0,0.04)
```

### Section 7: Border Radius

```markdown
## Border Radius

- none: 0px
- sm: 4px
- base: 8px
- md: 12px
- lg: 16px
- xl: 24px
- full: 9999px
```

### Section 8: Animations

```markdown
## Animations

### Transitions
- Fast: 150ms ease
- Normal: 250ms ease
- Slow: 350ms ease

### Easing
- ease-in: cubic-bezier(0.4, 0, 1, 1)
- ease-out: cubic-bezier(0, 0, 0.2, 1)
- ease-in-out: cubic-bezier(0.4, 0, 0.2, 1)
```

### Section 9: Special Effects

```markdown
## Special Effects

### Glassmorphism
- background: rgba(255, 255, 255, 0.8)
- backdrop-filter: blur(12px)
- border: 1px solid rgba(255, 255, 255, 0.3)

### Gradient
- Primary gradient: linear-gradient(135deg, #2563EB, #7C3AED)
- Background gradient: linear-gradient(180deg, #F8FAFC, #FFFFFF)
```

## OKLch Color Palette ဖန်တီးခြင်း

OD ၏ visual directions များသည် OKLch color space ကို အသုံးပြုပါသည်။

```markdown
## OKLch Palette

### Primary
- oklch(0.55 0.25 264)  -- Blue

### Secondary
- oklch(0.55 0.25 300)  -- Violet

### Background
- oklch(0.99 0.005 90)  -- Near white

### Text
- oklch(0.15 0.02 264)  -- Near black with blue tint
```

## Design System Registration

Custom design system ကို `design-systems/` folder ထဲထည့်လိုက်ပါက OD က auto-detect လုပ်ပါမည်။

```bash
design-systems/
├── my-brand/
│   └── DESIGN.md    ← ဒီမှာ ထည့်ပါ
├── default/
├── warm-editorial/
└── ...129 systems
```

## Upstream Import

`awesome-design-md` repository မှ design systems များကို import လုပ်နိုင်ပါသည် —

```bash
# Sync script
npx tsx scripts/sync-design-systems.ts
```

## Design System စမ်းသပ်ခြင်း

Custom design system ဖန်တီးပြီးပါက —

1. OD ကို restart လုပ်ပါ (`pnpm tools-dev restart`)
2. Design System picker တွင် သင့် system ပေါ်လာသည်ကို စစ်ဆေးပါ
3. Same prompt ဖြင့် စမ်းကြည့်ပြီး output ကို စစ်ဆေးပါ

---

**နောက် module:** [Deployment →](03-deployment.md)
