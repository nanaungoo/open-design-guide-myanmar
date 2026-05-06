# 🟢 Module 03: ပထမဆုံး Prototype ဖန်တီးခြင်း

## OD Interface ကို မိတ်ဆက်

Open Design ကို browser တွင် ဖွင့်လိုက်ပါက အောက်ပါ interface ကို တွေ့ရပါမည် —

### Entry View

Entry view တွင် အဓိက component ၃ ခု ပါဝင်ပါသည် —

1. **Skill Picker** — design skill ကို ရွေးချယ်ရန်
2. **Design System Picker** — visual style ကို ရွေးချယ်ရန်
3. **Prompt Input** — သင့် design brief ကို ရိုက်ထည့်ရန်

## ပထမဆုံး Prototype ဖန်တီးခြင်း

### Step 1: Skill ရွေးချယ်ခြင်း

Skill Picker တွင် **web-prototype** (default) ကို ရွေးပါ။ ဤ skill သည် generic single-screen prototype ဖြစ်ပြီး စတင်သင်ယူရန် အကောင်းဆုံးဖြစ်ပါသည်။

### Step 2: Design System ရွေးချယ်ခြင်း

Design System Picker တွင် **Neutral Modern** (default starter) ကို ရွေးပါ။

### Step 3: Prompt ရေးခြင်း

Prompt input တွင် အောက်ပါ ဥပမာကဲ့သို့ ရိုက်ထည့်ပါ —

```
make me a modern landing page for a fitness app called FitFlow
```

### Step 4: Send လုပ်ခြင်း

**Send** ခလုတ်ကို နှိပ်ပါ။ OD သည် —

1. **Discovery Form** ကို ပြပေးပါမည် (Turn-1 discovery)
2. သင့်ကို surface, audience, tone, brand context, scale မေးပါမည်
3. Form ဖြေပြီးပါက agent သည် design ကို စတင်ဖန်တီးပါမည်

## Discovery Form

OD ၏ ထူးခြားချက်မှာ model မတိုင်မီ **interactive question form** ကို ပြခြင်းဖြစ်ပါသည်။ ဤ form တွင် —

- **Surface** — web, mobile, tablet
- **Audience** — target users
- **Tone** — professional, casual, playful
- **Brand Context** — company info
- **Scale** — single page, multi-page

"30 seconds of radios beats 30 minutes of redirects" — စတင်မတိုင်မီ ရှင်းလင်းစွာ သတ်မှတ်ခြင်းဖြင့် နောက်ပိုင်း redirect များကို လျှော့ချနိုင်ပါသည်။

## Direction Picker

brand မရှိပါက agent သည် **Direction Picker** ကို ပြပေးပါမည်။ visual direction ၅ ခုမှ ရွေးချယ်နိုင်ပါသည် —

1. **Editorial Monocle** — elegant, serif fonts, high contrast
2. **Modern Minimal** — clean lines, sans-serif, whitespace
3. **Warm Soft** — friendly, rounded shapes, warm colors
4. **Tech Utility** — monospace, data-driven, terminal aesthetic
5. **Brutalist Experimental** — bold, raw, unconventional

တစ်ခုရွေးလိုက်ပါက **deterministic palette + font stack** ကို automatically ရရှိပါမည်။

## Live Todo Progress

agent သည် design process ကို **live todo cards** ဖြင့် stream လုပ်ပါမည် —

```
✅ Setting up project structure
✅ Building hero section
🔄 Creating feature cards... (in_progress)
⬜ Adding testimonials
⬜ Final styling
```

သင်သည် mid-flight တွင် **redirect** လုပ်နိုင်ပါသည်။

## Sandboxed Preview

agent ပြီးသွားပါက `<artifact>` tag ကို parse လုပ်ပြီး **sandboxed iframe** တွင် render လုပ်ပေးပါမည်။

preview ကို —

- **HTML** အဖြစ် download လုပ်နိုင်သည်
- **PDF** အဖြစ် export လုပ်နိုင်သည်
- **ZIP** အဖြစ် package လုပ်နိုင်သည်
- **Save to disk** — `.od/artifacts/<timestamp>-<slug>/index.html` တွင် သိမ်းဆည်းနိုင်သည်

## Prompt Composition

OD သည် prompt ကို layer ၃ ခုဖြင့် compose လုပ်ပါသည် —

```
BASE_SYSTEM_PROMPT         (output contract: <artifact> wrap, no code fences)
  + Design System body     (DESIGN.md — palette, type, layout)
  + Skill body             (SKILL.md — workflow, output rules)
```

Skill သို့မဟုတ် Design System ပြောင်းလဲလိုက်ပါက နောက် send တွင် new stack ကို အသုံးပြုပါမည်။

## လက်တွေ့ လေ့ကျင့်ခန်း

အောက်ပါ prompts များဖြင့် စမ်းကြည့်ပါ —

```
# Landing Page
make me a SaaS landing page for a project management tool called TaskFlow

# Dashboard
create an analytics dashboard for an e-commerce platform

# Mobile App
design a mobile app screen for a meditation app
```

---

**နောက် module:** [Skills နားလည်ခြင်း →](04-understanding-skills.md)
