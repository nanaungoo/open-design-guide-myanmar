# 🟡 Module 02: Custom Skills ဖန်တီးခြင်း

## Custom Skill ဖန်တီးရန် အကြောင်းရင်း

Built-in skills ၃၁ ခုပါဝင်သော်လည်း သင့်ကိုယ်ပိုင် design workflow အတွက် custom skill ဖန်တီးလိုပေမည်။

## Skill Structure

```
skills/
└── my-custom-skill/
    ├── SKILL.md              # Skill definition (required)
    ├── assets/               # Optional assets
    │   └── template.html
    └── references/           # Optional reference docs
        └── guidelines.md
```

## SKILL.md Format

### Minimal Example

```markdown
---
name: my-landing
description: Custom landing page for my brand
od:
  mode: prototype
  platform: web
  scenario: design
---

# My Landing Page Skill

Create a modern landing page with the following sections:
1. Hero with headline and CTA
2. Features grid (3 columns)
3. Testimonials
4. Pricing table
5. Footer with links
```

### Full Frontmatter Example

```markdown
---
name: product-showcase
description: High-fidelity product showcase page
od:
  mode: prototype
  platform: web
  scenario: marketing
  preview:
    type: html
  design_system:
    requires: true
  default_for: null
  featured: true
  fidelity: high
  speaker_notes: false
  animations: true
  example_prompt: "create a product showcase for iPhone 16 Pro"
---

# Product Showcase Skill

## Task
Create a premium product showcase page...

## Output Requirements
- Single HTML file
- CSS animations for scroll reveals
- Responsive design
- No external dependencies
```

### Frontmatter Field အသေးစိတ်

| Field | Type | Required | ရှင်းလင်းချက် |
|-------|------|----------|-------------|
| `name` | string | ✅ | Skill အမည် (folder name နှင့် ကိုက်ရမည်) |
| `description` | string | ✅ | အကျဉ်းချုပ် |
| `od.mode` | string | ✅ | `prototype` / `deck` / `template` / `design-system` |
| `od.platform` | string | ❌ | `web` / `mobile` / `desktop` |
| `od.scenario` | string | ❌ | Group category |
| `od.preview.type` | string | ❌ | `html` / `pdf` / `image` |
| `od.design_system.requires` | boolean | ❌ | Design system required |
| `od.default_for` | string | ❌ | Default skill for mode |
| `od.featured` | boolean | ❌ | Featured in picker |
| `od.fidelity` | string | ❌ | `low` / `medium` / `high` |
| `od.speaker_notes` | boolean | ❌ | Speaker notes for decks |
| `od.animations` | boolean | ❌ | CSS animations |
| `od.example_prompt` | string | ❌ | Example user prompt |

## Skill Body Writing Guide

### Output Contract

agent ကို output format ရှင်းလင်းစွာ သတ်မှတ်ပေးပါ —

```markdown
## Output Format

Wrap your output in a single <artifact> tag:

<artifact>
<!DOCTYPE html>
<html>
...
</html>
</artifact>

Do not use code fences. Output only the artifact.
```

### Quality Checklist

Skill body ထဲတွင် quality checklist ထည့်ပေးပါ —

```markdown
## Quality Checklist

Before outputting, verify:
- [ ] All images have alt text
- [ ] Colors meet WCAG AA contrast ratio
- [ ] Layout is responsive (mobile-first)
- [ ] No external CDN dependencies
- [ ] Single HTML file, self-contained
```

### Design Constraints

brand-specific constraints များ သတ်မှတ်ပေးပါ —

```markdown
## Design Constraints

- Use only the provided color palette
- Maximum 2 font families
- Minimum spacing: 8px
- Border radius: 8px for cards, 4px for buttons
```

## Skill with Assets

### Template File

```markdown
<!-- assets/template.html -->
<!DOCTYPE html>
<html>
<head>
  <style>
    /* Base styles the agent should extend */
  </style>
</head>
<body>
  <!-- Skeleton structure -->
</body>
</html>
```

SKILL.md ထဲတွင် reference လုပ်ပါ —

```markdown
## Template

Use the template at `assets/template.html` as a starting point.
Extend the styles and add your content.
```

### Reference Documents

```
references/
├── brand-guidelines.md    # Brand colors, fonts, voice
├── component-library.md   # Reusable component specs
└── content-strategy.md    # Content guidelines
```

## Skill Registration

Custom skill ကို `skills/` folder ထဲထည့်လိုက်ပါက OD က auto-detect လုပ်ပါမည်။ daemon သည် `skills.ts` ဖြင့် scan လုပ်ပြီး skill picker ထဲထည့်ပေးပါမည်။

## လက်တွေ့ ဥပမာ

### E-commerce Product Card Skill

```markdown
---
name: product-card
description: E-commerce product card component
od:
  mode: prototype
  platform: web
  scenario: design
  preview:
    type: html
  design_system:
    requires: true
  animations: true
---

# Product Card Skill

Create a product card with:
- Product image with hover zoom
- Title and price
- Star rating
- Add to cart button
- Wishlist icon

## Output
Single HTML file with embedded CSS.
Wrap in <artifact> tag.

## Quality
- Responsive (works on mobile)
- Smooth hover animations
- Accessible (ARIA labels)
- Dark/light mode support
```

---

**နောက် module:** [Media Generation →](03-media-generation.md)
