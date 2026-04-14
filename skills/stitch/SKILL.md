---
name: stitch
description: Use when generating UI screens, app layouts, landing pages, or any visual interface design using Google Stitch. Triggers on requests to design or wireframe any screen, page, or app UI. Always load brand-kit and generate a DESIGN.md before creating screens.
---

# Google Stitch

AI-powered UI design tool. Describe a screen in natural language → get production-ready HTML + screenshot. Connects to Claude Code via MCP.

**MCP endpoint:** `https://stitch.googleapis.com/mcp`
**Auth header:** `X-Goog-Api-Key: $STITCH_API_KEY`

---

## Step 1 — Always do this first

1. Load `brand-kit` → get colors, fonts, visual direction for the active project
2. Create or load the project's `DESIGN.md` → Stitch uses this for consistency across screens
3. Confirm device type: **MOBILE** or **DESKTOP**
4. Pick the right model (see Design Modes below)

---

## Step 2 — Create a DESIGN.md

Every project needs one. Build it from `brand-kit` tokens:

```markdown
# Design System — [Project Name]

## Overview
[Brand personality in 2 sentences — pulled from brand-kit]

## Colors
- **Primary** ([hex]): [role]
- **Secondary** ([hex]): [role]
- **Background** ([hex]): Page backgrounds
- **Surface** ([hex]): Cards, modals
- **Text** ([hex]): Primary text

## Typography
- **Headline Font**: [font]
- **Body Font**: [font]

## Elevation
[flat / shadow-based]

## Components
- **Buttons**: [radius, style]
- **Inputs**: [border, padding]
- **Cards**: [elevation, radius]

## Do's and Don'ts
- [brand-specific rules]
```

Pass `designMd` field when calling `create_design_system` to enforce these tokens on every generated screen.

---

## Prompt Formula

```
[Idea] + [Theme] + [Content] + [Layout] + [Navigation]
```

**Idea** — what the screen is
**Theme** — visual direction (pull from brand-kit personality + prompt anchors)
**Content** — specific copy, sections, data to show
**Layout** — grid, columns, hierarchy notes
**Navigation** — what screens link where

### Felix example
```
A cocktail bar homepage.
Dark, moody, film noir aesthetic. Near-black background, amber and gold accents,
condensation-on-glass imagery, jungle plants in corners.
Hero with "Drinks worth staying for." headline, hours, and reservation CTA.
Navigation: Home, Menu, About, Reserve.
Single full-bleed layout, no sidebar.
```

### Ixxa example
```
A specialty coffee shop landing page.
Warm, editorial, artisanal feel. Cream background, terracotta accents, serif headlines.
Hero with pour-over image, sections for coffee menu, plant shop, and about.
Soft film grain aesthetic, linen texture references.
Navigation: Menu, Shop, About, Visit.
```

---

## Design Modes (which model to use)

| Mode | Model | Use when |
|------|-------|----------|
| **Thinking** | `GEMINI_3_1_PRO` | Complex layouts, dashboards, nuanced designs. Best quality. |
| **Flash** | `GEMINI_3_FLASH` | Quick wireframes, rapid iteration, simple screens |
| **Redesign** | Nano Banana Pro | Modernizing existing designs, vibe-based exploration |

Default to `GEMINI_3_1_PRO` for Felix, Ixxa, and any client-facing work.

---

## Style Word Bank (for Redesign mode)

### Layout
- `Bento Grid` — modular card-based, distinct compartments
- `Editorial` — large serifs, generous whitespace, asymmetric
- `Swiss Style` — grid-heavy, Helvetica-ish, flush-left
- `Split-Screen` — vertical divide, color block + full-bleed image

### Texture & Depth
- `Glassmorphism` — frosted glass, backdrop blur
- `Grainy/Noise` — film grain overlay, warm texture
- `Claymorphism` — soft inflated 3D, friendly

### Atmosphere
- `Brutalist` — raw, default fonts, hard edges, ugly-cool
- `Cyberpunk` — dark mode, neon cyan/magenta
- `Retro-Futurism` — 80s synthwave, wireframe grids, VHS

### For Felix specifically
> `Editorial` + `Grainy/Noise` + `Dark Mode OLED` + `Split-Screen`

### For Ixxa specifically
> `Editorial` + `Grainy/Noise` + warm tones + `Swiss Style` grid

---

## MCP Tools Reference

### Project Management
| Tool | Use |
|------|-----|
| `create_project` | New design container |
| `list_projects` | See all your Stitch projects |
| `get_project` | Details + screen instances for a project |

### Screen Management
| Tool | Use |
|------|-----|
| `list_screens` | All screens in a project |
| `get_screen` | HTML + image download URLs for a screen |

### AI Generation
| Tool | Params | Use |
|------|--------|-----|
| `generate_screen_from_text` | `projectId`, `prompt`, `deviceType`, `modelId` | Create new screen from prompt |
| `edit_screens` | `projectId`, `selectedScreenIds[]`, `prompt` | Edit existing screen |
| `generate_variants` | `projectId`, `selectedScreenIds[]`, `prompt`, `variantOptions` | Generate 1–5 design variants |

### Design Systems
| Tool | Use |
|------|-----|
| `create_design_system` | Create brand tokens for a project |
| `apply_design_system` | Apply tokens to existing screens |
| `list_design_systems` | See available design systems |

---

## Variants — when and how

Use variants when:
- You're not sure what direction to take
- You want to see 3 layout options at once
- You're pivoting the whole vibe

```
variantOptions: {
  numVariants: 3,          // 1–5
  creativeRange: "EXPLORE", // REFINE / EXPLORE / REIMAGINE
  aspects: ["LAYOUT", "COLOR_SCHEME"]
}
```

`REIMAGINE` = radical. Use when stuck.
`REFINE` = polish. Use when close but not quite.

---

## Getting the code out

After generating a screen:
1. Call `get_screen` → get `htmlCode.downloadUrl` and `screenshot.downloadUrl`
2. The HTML is a complete document with **Tailwind CSS baked in**
3. Convert to React/Next.js with: *"Convert this HTML to a React component with Tailwind"*
4. Or convert to any framework: Vue, Flutter, SwiftUI, Jetpack Compose

---

## Workflow for a full project (Felix website example)

```
1. list_projects → find or create Felix project
2. create_design_system → Felix tokens from brand-kit (dark, amber, bordeaux)
3. generate_screen_from_text → Homepage (DESKTOP, GEMINI_3_1_PRO)
4. generate_screen_from_text → Menu page
5. generate_screen_from_text → About / Reservations
6. get_screen → download HTML for each
7. Convert HTML → Next.js components
8. apply brand-kit CSS variables over Tailwind config
```

---

## Important notes

- Generation takes **1–3 minutes** — do not retry on timeout, use `get_screen` to check status
- Each `generate_variants` call can produce duplicates if retried — wait, don't retry
- `apply_design_system` needs `selectedScreenInstances` from `get_project` (not screen IDs directly)
- `GEMINI_3_PRO` is deprecated — use `GEMINI_3_1_PRO` or `GEMINI_3_FLASH`

---

## TypeScript SDK (for automated workflows)

```bash
npm install @google/stitch-sdk
export STITCH_API_KEY="your-key"
```

```ts
import { stitch } from "@google/stitch-sdk";

const project = await stitch.createProject("Felix Website");
const screen = await project.generate(`
  Felix cocktail bar homepage. Dark, moody, film noir.
  Near-black background, amber accents, jungle plants.
  Hero: "Drinks worth staying for." CTA: Reserve a table.
`);

const htmlUrl = await screen.getHtml();
const imageUrl = await screen.getImage();
```
