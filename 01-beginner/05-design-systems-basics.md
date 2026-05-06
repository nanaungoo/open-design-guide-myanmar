# 🟢 Module 05: Design Systems အခြေခံ

## Design Systems ဆိုတာဘာလဲ?

**Design System** သည် visual language တစ်ခုဖြစ်ပြီး **palette, typography, layout, နှင့် component patterns** များကို သတ်မှတ်ပေးပါသည်။ Design system ရွေးချယ်လိုက်ပါက agent သည် ထို visual language အတိုင်း design ကို ဖန်တီးပေးပါမည်။

OD တွင် design systems **129** ခု built-in ပါဝင်ပါသည်။

## Design Systems အမျိုးအစားများ

### 1. Hand-Authored Starters (2)

| System | Style |
|--------|-------|
| **Neutral Modern** | Clean, minimal, sans-serif |
| **Warm Editorial** | Serif, warm tones, editorial feel |

### 2. Product Systems (70)

ကမ္ဘာကျော် product များ၏ design language ကို replicate လုပ်ထားခြင်း —

| Category | Products |
|----------|----------|
| **SaaS** | Linear, Notion, Figma, Supabase, Vercel |
| **E-commerce** | Stripe, Airbnb, Shopify |
| **Tech** | Apple, Tesla, Google, Microsoft |
| **Social** | Xiaohongshu, Twitter, Instagram |
| **AI** | Anthropic, Cursor, OpenAI |
| **Design** | Figma, Canva, Dribbble |

### 3. Design Skills (57)

`awesome-design-skills` repository မှ import လုပ်ထားသော specialized design systems များ။

## DESIGN.md Format

Design system တစ်ခုချင်းစီသည် `DESIGN.md` file ဖြင့် define လုပ်ထားပါသည်။ 9-section schema ကို အသုံးပြုပါသည် —

```markdown
# Design System Name

## Color Palette
- Primary: #hex
- Secondary: #hex
- Accent: #hex
- Background: #hex
- Text: #hex

## Typography
- Headings: Font Family
- Body: Font Family
- Mono: Font Family

## Layout
- Max width: 1200px
- Grid: 12-column
- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64

## Components
...

## Shadows
...

## Border Radius
...

## Animations
...

## Icons
...

## Special Effects
...
```

## OKLch Color Palette

OD ၏ 5 curated visual directions များသည် **OKLch color space** ကို အသုံးပြုပါသည်။ OKLch သည် —

- **Perceptually uniform** — လူမြင်နှင့် ကိုက်ညီသော color space
- **Consistent lightness** — အရောင်ပြောင်းလဲသော်လည်း lightness တူညီသည်
- **Wide gamut** — P3 color gamut ကို support လုပ်သည်

## 5 Visual Directions

### 1. Editorial Monocle
- **Style:** Elegant, sophisticated
- **Fonts:** Serif (Playfair Display, Georgia)
- **Colors:** High contrast, muted tones
- **Use case:** Luxury brands, editorial content

### 2. Modern Minimal
- **Style:** Clean, whitespace-heavy
- **Fonts:** Sans-serif (Inter, Helvetica)
- **Colors:** Neutral, limited palette
- **Use case:** SaaS, tech products

### 3. Warm Soft
- **Style:** Friendly, approachable
- **Fonts:** Rounded sans-serif (Nunito, Poppins)
- **Colors:** Warm tones, soft gradients
- **Use case:** Consumer apps, lifestyle

### 4. Tech Utility
- **Style:** Data-driven, functional
- **Fonts:** Monospace (JetBrains Mono, Fira Code)
- **Colors:** Dark theme, terminal green
- **Use case:** Dev tools, dashboards

### 5. Brutalist Experimental
- **Style:** Bold, raw, unconventional
- **Fonts:** Display (Impact, custom)
- **Colors:** High contrast, clashing
- **Use case:** Creative agencies, art

## Design System ရွေးချယ်ခြင်း

OD interface တွင် Design System picker ကို အသုံးပြုပြီး ရွေးချယ်နိုင်ပါသည်။ ရွေးချယ်လိုက်ပါက —

1. Agent သည် design system ၏ `DESIGN.md` ကို read လုပ်သည်
2. Palette, typography, layout ကို extract လုပ်သည်
3. System prompt ထဲထည့်သည်
4. Design output ကို ထို visual language အတိုင်း generate လုပ်သည်

## လက်တွေ့ လေ့ကျင့်ခန်း

Design systems အမျိုးမျိုးဖြင့် တူညီသော prompt ကို စမ်းကြည့်ပါ —

```
# Neutral Modern ဖြင့်
make me a pricing page for a cloud service

# Warm Editorial ဖြင့် (same prompt)
make me a pricing page for a cloud service

# Linear design system ဖြင့် (same prompt)
make me a pricing page for a cloud service
```

ရလဒ်များ ကွဲပြားသွားသည်ကို ကြည့်ပါ။ ဒါက design system ၏ စွမ်းပါသည်။

---

**နောက် section:** [🟡 Intermediate →](../02-intermediate/01-architecture-deep-dive.md)
