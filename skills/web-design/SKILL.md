---
name: web-design
description: Use when building websites, landing pages, or marketing pages for any project. Applies brand-kit tokens, enforces design quality standards, and produces production-ready Next.js + Tailwind code.
---

# Web Design

Builds production-grade websites. Always load `brand-kit` first for the active project.

---

## Before writing a single line

1. **Load brand-kit** → get colors, fonts, visual direction
2. **Define the page goal** — what does a visitor do or feel when they land here?
3. **Sketch the sections** — hero, problem/value, features, social proof, CTA, footer
4. **Pick an aesthetic direction** — commit to it before coding. One bold direction beats three safe ones.

---

## Stack

- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS + CSS custom properties for brand tokens
- **Fonts:** Google Fonts or local — never system fonts as primary
- **Images:** Next.js `<Image>` component, generated via `google-image-gen` if needed
- **Animation:** Framer Motion for meaningful transitions only — no decoration

---

## Brand token setup

Always declare brand colors as CSS variables, never hardcode hex:

```css
/* globals.css */
:root {
  /* pulled from brand-kit for the active project */
  --color-primary: #C1603A;
  --color-secondary: #7A8C6E;
  --color-background: #F5EFE4;
  --color-text: #2C1A0E;
  --color-accent: #D4A89A;

  --font-display: 'Playfair Display', serif;
  --font-body: 'DM Sans', sans-serif;
}
```

```js
// tailwind.config.ts
theme: {
  extend: {
    colors: {
      primary: 'var(--color-primary)',
      secondary: 'var(--color-secondary)',
      background: 'var(--color-background)',
      brand: {
        text: 'var(--color-text)',
        accent: 'var(--color-accent)',
      }
    },
    fontFamily: {
      display: 'var(--font-display)',
      body: 'var(--font-body)',
    }
  }
}
```

---

## Page structure (standard marketing page)

```
/
├── Hero           — headline, subtext, primary CTA, hero image
├── Value strip    — 3 core benefits, icon + one-liner each
├── Feature blocks — alternating image + copy sections
├── Social proof   — testimonials or press mentions
├── CTA section    — secondary conversion moment
└── Footer         — nav, social links, legal
```

Adapt sections to what the page actually needs. Don't add sections without a reason.

---

## Design rules

**Typography**
- Display font for H1/H2 headlines — bold, large, confident
- Body font for everything else — readable at 16–18px
- Line height: 1.5 for body, 1.1–1.2 for headlines
- Max line length: 65–75 characters for body copy

**Spacing**
- Use an 8px base grid — all spacing in multiples of 4/8/16/24/32/48/64/96
- Sections need breathing room — min `py-24` between major sections
- Never crowd content

**Color usage**
- Background: always brand background token
- Text: always brand text token
- CTAs: primary color
- Accents: sparingly — one accent per section max

**Images**
- Always specify dimensions for `<Image>` — no layout shift
- Art direction: match brand photography style from `brand-kit`
- Generate with `google-image-gen` using brand prompt anchors

**Motion**
- Entrance animations: fade + subtle translateY (never zoom or spin)
- Duration: 300–500ms, ease-out
- Stagger lists: 100ms between items
- No animation on every element — use it to guide the eye

---

## Quality checklist before delivering

- [ ] No hardcoded hex values — all through CSS variables
- [ ] No Inter, Arial, Roboto, or system-ui as primary font
- [ ] Mobile-first responsive — tested at 375px, 768px, 1280px
- [ ] Images have explicit width/height or fill + container
- [ ] CTA is obvious above the fold
- [ ] Visual direction is distinctly on-brand — not generic
- [ ] No placeholder copy ("Lorem ipsum", "Heading here")
- [ ] No TODO comments — implement it or leave it out

---

## Felix website example patterns

```tsx
// Hero — dark, cinematic, full-bleed
<section className="relative min-h-screen bg-[#0A0A0A] flex items-end pb-24">
  <Image src="/hero.jpg" alt="Felix Bar" fill className="object-cover opacity-60" />
  <div className="relative z-10 max-w-4xl mx-auto px-8">
    <h1 className="font-display text-7xl text-[#F0EBE1] leading-tight">
      Drinks worth<br />staying for.
    </h1>
    <p className="font-body text-xl text-[#94A3B8] mt-6 max-w-lg">
      Open Tuesday through Sunday. Late.
    </p>
  </div>
</section>
```

```tsx
// Ixxa hero — warm, editorial
<section className="bg-[#F5EFE4] min-h-screen flex items-center">
  <div className="max-w-6xl mx-auto px-8 grid grid-cols-2 gap-16 items-center">
    <div>
      <h1 className="font-display text-6xl text-[#2C1A0E] leading-tight">
        Specialty coffee.<br />Neighborhood roots.
      </h1>
    </div>
    <Image src="/hero.jpg" alt="Ixxa" width={600} height={700} className="object-cover" />
  </div>
</section>
```
