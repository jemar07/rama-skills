---
name: designer
description: Use when any design task is requested — websites, apps, branding, images, marketing assets, UI components, or visual content for any project. Entry point for all design work.
---

# Designer

Master skill for all design work. Every design request starts here.

---

## Step 1 — Resolve context (always)

Before touching any tool or writing any code, answer these four questions:

1. **Project** — Ixxa, Felix, Rama OS, or other? If unclear, ask.
2. **Task type** — website, app UI, image generation, brand asset, marketing material?
3. **Deliverable** — what exactly needs to exist when done?
4. **Constraints** — existing files to match, dimensions, platform, deadline?

Then load the matching brand profile from `brand-kit` and font assignments from `font-library` and proceed.

---

## Step 2 — Apply ui-ux-pro-max intelligence

Before routing, run `ui-ux-pro-max` to get:
- Industry-specific reasoning rules for the project type
- Anti-patterns to avoid (e.g. what NOT to do for a bar vs. a SaaS vs. a café)
- Style recommendations to fill gaps brand-kit doesn't specify
- Accessibility checklist for the deliverable type

**Priority rule:** If `ui-ux-pro-max` recommends something that conflicts with `brand-kit`, `brand-kit` wins. Felix stays dark. Ixxa stays warm. Rama stays precise. `ui-ux-pro-max` fills in what brand-kit is silent on.

---

## Step 3 — Route to the right skill

```
Design request received
        ↓
   What is it?
        ↓
┌────────────────────────────────────────────────────────────┐
│ Website / landing page / marketing page  → web-design      │
│ App UI, dashboard, mobile UI             → app-design      │
│ Logo, color system, typography           → brand-identity  │
│ Image, photo, visual asset               → google-image-gen│
│ UI screens, prototypes, HTML export      → stitch          │
│ Involves multiple of the above           → do in order:    │
│   brand-identity → web-design/app-design → images         │
└────────────────────────────────────────────────────────────┘
```

Load the matching sub-skill and follow it. Don't improvise the process.

---

## Step 4 — Apply brand and fonts before any output

Pull from `brand-kit` for the active project:
- Color tokens → CSS variables, Tailwind config, design decisions
- Photography/visual style → prompt anchors for any images
- Voice → copy tone in any text content

Pull from `font-library` for the active project:
- Use the brand-assigned fonts (Felix → Mistica/Paix/DeOro/Odesa, Ixxa → PaloSanto/Acacia/WHITESAGE/Sonoma, Rama OS → Seral/Costa)
- For web: copy the correct `.otf` files from `~/Developer/rama-assets/fonts/argitas/` to `public/fonts/`
- For Stitch/image gen: reference fonts by name in the prompt
- Never use Inter, Arial, Roboto, or system-ui as a primary font — the library has the right choices

Never use generic colors, system fonts, or neutral aesthetics. Every output should be unmistakably on-brand.

---

## Step 5 — Quality bar before delivering

Before marking any design task complete:

---

## How to call this skill

Just describe the task naturally:

> "Build a website for Felix"
> "Design the Ixxa menu page"
> "Create a social post graphic for Ixxa's new single-origin"
> "Make an event poster for Felix"
> "Design the Rama OS dashboard"

The word "design", a project name, or a visual deliverable will trigger this skill automatically.

---

## Step 5 — Quality bar before delivering

- [ ] Brand tokens applied — no hardcoded hex values outside of CSS vars
- [ ] No generic fonts (no Inter, Arial, Roboto, system-ui as primary)
- [ ] Visual direction matches the brand profile (not just "looks good")
- [ ] Responsive if it's a web/app deliverable
- [ ] Images requested match brand photography style
- [ ] Copy tone matches brand voice
- [ ] ui-ux-pro-max accessibility checklist passed

---

## Sub-skills at a glance

| Skill | Priority | Use for |
|-------|----------|---------|
| `brand-kit` | Always first | Brand colors, photography style, voice per project |
| `font-library` | Always second | Licensed Argitas fonts — brand assignments, web setup, prompt language |
| `ui-ux-pro-max` | Always third | Industry rules, anti-patterns, accessibility, style library |
| `web-design` | As needed | Websites, landing pages, marketing pages |
| `app-design` | As needed | App UI, dashboards, mobile screens |
| `stitch` | As needed | AI-generated UI screens, prototypes, HTML export |
| `brand-identity` | As needed | Logos, color systems, type systems |
| `brand-voice` | As needed | Copy tone, voice guidelines |
| `google-image-gen` | As needed | AI image generation, photo editing |
