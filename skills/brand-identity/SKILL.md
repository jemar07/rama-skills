---
name: brand-identity
description: Use when creating or evolving brand identity — logos, color systems, type scales, brand guidelines, or visual language for any project. References brand-kit for existing brands.
---

# Brand Identity

Creates and documents brand systems. For existing projects, load `brand-kit` first — this skill extends it. For new projects, this skill builds it from scratch.

---

## Brand identity components (in build order)

```
1. Brand positioning  →  who is this for, what do they feel
2. Color system       →  primary, secondary, background, text, accent, semantic
3. Typography system  →  display font, body font, scale, weights
4. Logo direction     →  wordmark, icon, lockup rules
5. Photography style  →  lighting, surfaces, post-processing
6. Voice & tone       →  personality traits, writing rules
7. Output to brand-kit →  update the source of truth
```

---

## Color system rules

Every brand needs exactly these color roles — no more, no less:

| Role | Purpose |
|------|---------|
| `primary` | Main brand color — CTAs, active states, key UI |
| `secondary` | Supporting brand color — accents, hover states |
| `background` | Page/app background |
| `surface` | Cards, modals, raised elements |
| `text` | Primary body text |
| `muted` | Secondary text, labels, placeholders |
| `accent` | Highlight, tags, decorative use |
| `success` | Positive feedback `#22C55E` unless overridden |
| `warning` | Caution states `#F59E0B` unless overridden |
| `danger` | Errors, destructive actions `#EF4444` unless overridden |

**Contrast requirements:**
- Text on background: minimum 4.5:1 (WCAG AA)
- Large text/headlines: minimum 3:1
- Interactive elements: minimum 3:1 against adjacent colors
- Check with: `https://webaim.org/resources/contrastchecker/`

---

## Typography system rules

Pick **two fonts maximum**:
- **Display** — for headlines, hero text, brand moments. Serif, display sans, or expressive.
- **Body** — for everything else. Must be readable at 16px. Humanist or geometric sans.

Never use:
- Inter (too generic, used everywhere)
- Arial, Roboto, Helvetica, system-ui as the primary display font
- More than two typefaces in a brand system

**Type scale (8px base):**
```
xs:   12px / 1.4
sm:   14px / 1.5
base: 16px / 1.6
lg:   18px / 1.5
xl:   24px / 1.3
2xl:  32px / 1.2
3xl:  48px / 1.1
4xl:  64px / 1.05
5xl:  80px / 1.0
```

---

## Good font pairings by brand personality

| Personality | Display | Body |
|-------------|---------|------|
| Warm / artisanal | Playfair Display, Cormorant | DM Sans, Lato |
| Dark / moody | Editorial New, Canela | Sohne, GT America |
| Technical / precise | Space Grotesk, Neue Haas | IBM Plex Sans, Inter |
| Bold / modern | Clash Display, Satoshi | Plus Jakarta Sans |
| Luxury | Didot, Freight Display | Optima, Garamond |

---

## Logo direction

When creating logo direction (not the final logo — that's a designer's job):

1. **Wordmark first** — the brand name, set in the display font, refined
2. **Monogram option** — 1–2 letter mark for favicon, app icon, small use
3. **Lockup rules** — horizontal and stacked versions, minimum size, clear space
4. **Color variants** — full color, dark background, single color, reverse white

Document all variants and usage rules in `brand-kit`.

---

## When creating a new brand

Start with positioning, not aesthetics:

```
1. Who is the customer? (specific, not "everyone")
2. What do they feel when they experience this brand?
3. What three words describe the brand personality?
4. Who is the brand NOT for?
5. What does it stand next to (competitive set)?
```

Only after answering these: pick colors, pick fonts, set visual direction.

---

## Updating brand-kit

When a brand identity decision is finalized, update `brand-kit` immediately:
- Add/update color tokens
- Add/update typography tokens
- Add/update photography style and prompt anchors
- Note any rules or exceptions

`brand-kit` is the source of truth. This skill generates, `brand-kit` stores.
