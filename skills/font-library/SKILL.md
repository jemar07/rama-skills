---
name: font-library
description: Catalog of all 30 licensed Argitas fonts with personality tags, brand assignments, and usage rules for web, print, and AI design tools
---

# Font Library — Rama OS

All fonts are stored at `~/Developer/rama-assets/fonts/argitas/`.
For web projects, copy needed fonts to `public/fonts/` in the project directory.
All fonts are licensed via Argitas — do not commit to public repos.

---

## Brand Assignments

### The Felix
**Primary display**: `Mistica.otf` — moody, ornate, old-world elegance  
**Secondary display**: `Paix.otf` — refined, European, quiet confidence  
**Accent/headlines**: `DeOro.otf` — rich, gilded, timeless  
**Body**: `Odesa.otf` — legible, sophisticated, slight character  

### Ixxa Coffee
**Primary display**: `PaloSanto.otf` — warm, spiritual, handcrafted  
**Secondary display**: `Acacia.otf` — organic, natural, approachable  
**Accent**: `WHITESAGE.otf` — botanical, artisanal, calm  
**Body**: `Sonoma.otf` — clean, warm, wine-country ease  

### Rama OS
**Primary display**: `Seral.otf` — minimal, structured, precise  
**Secondary**: `Costa.otf` — modern, clean, direct  
**Accent**: `Nehalem.otf` — technical with character  

---

## Full Catalog

| Font | File | Personality | Best For | Avoid |
|------|------|-------------|----------|-------|
| Acacia | Acacia.otf | Organic, botanical, soft | Ixxa headlines, wellness brands | Heavy tech, nightlife |
| Argitas | Argitas.otf | Bold, confident, display | Hero headlines, brand marks | Body text, small sizes |
| Calistoga | Calistoga.otf | Warm, retro, California casual | Café menus, casual branding | Formal, luxury |
| Costa | Costa.otf | Coastal, clean, modern | Tech headers, clean UI | Heavy editorial |
| Danimaux | Danimaux.otf | French-inspired, elegant | Fine dining, boutique | Casual, sporty |
| DanimauxDeux | DanimauxDeux.otf | Lighter variant of Danimaux | Subheads, secondary text | Standalone display |
| DeOro | DeOro.otf | Rich, gilded, timeless | Luxury brands, Felix headings | Minimal UI, tech |
| DeOro-Small | DeOro-Small.otf | Small caps variant of DeOro | Labels, captions, badges | Large display use |
| ElSol | ElSol.otf | Warm, sun-drenched, festive | Summer events, menus | Dark moody brands |
| Manzanita | Manzanita.otf | Rustic, nature, handcrafted | Farm-to-table, outdoors | Corporate, tech |
| Mistica | Mistica.otf | Mystical, ornate, old-world | Felix hero, cocktail menus | Clean UI, tech |
| Mojave | Mojave.otf | Desert bold, stark, wide | Posters, outdoor brands | Refined luxury |
| Nehalem | Nehalem.otf | Pacific Northwest, natural, precise | Rama OS, environmental brands | Nightlife, luxury |
| Nopales | Nopales.otf | Southwestern, spiky, playful | Tex-Mex, casual food brands | Upscale, formal |
| OCOTILLO | OCOTILLO.otf | Desert plant, decorative, display | Event posters, southwestern | Body text, UI |
| OCOTILLOSHADOW | OCOTILLOSHADOW.otf | Shadow variant of OCOTILLO | Layered poster design | Standalone use |
| Oaxaca | Oaxaca.otf | Mexican-inspired, bold, vibrant | Latin cuisine, cultural brands | Minimalist UI |
| OaxacaPrickly | OaxacaPrickly.otf | Textured variant of Oaxaca | Artisanal packaging, posters | Digital UI |
| Odesa | Odesa.otf | European, sophisticated, legible | Felix body text, editorial | Heavy display |
| Outpost | Outpost.otf | Rugged, western, frontier | Whiskey brands, outdoors | Refined, spa |
| Paix | Paix.otf | French, peaceful, refined | Felix secondary, fine dining | Loud, casual |
| PaloSanto | PaloSanto.otf | Sacred, warm, spiritual | Ixxa hero, wellness, coffee | Tech, corporate |
| PendOreille | PendOreille.otf | Pacific Northwest, calm, natural | Nature brands, environmental | Nightlife, bold |
| Rainier | Rainier.otf | Mountain bold, strong, natural | Outdoor brands, adventure | Delicate, feminine |
| Saguaro | Saguaro.otf | Cactus silhouette, decorative | Southwestern logos, posters | Body text, UI |
| Seral | Seral.otf | Minimal, structured, modern | Rama OS, tech brands, UI | Rustic, organic |
| Sonoma | Sonoma.otf | Wine country, warm, elegant | Ixxa body, food & wine | Tech, edgy |
| SONORAN | SONORAN.otf | Wide desert display, bold | Posters, environmental signage | Small sizes, UI |
| Terlingua | Terlingua.otf | West Texas, rugged, western | Barbecue, whiskey, outdoors | Refined, modern |
| WHITESAGE | WHITESAGE.otf | Botanical, calm, artisanal | Ixxa accent, wellness | Tech, nightlife |

---

## Web Setup (Next.js)

```bash
# Copy fonts for a project (run from project root)
mkdir -p public/fonts
cp ~/Developer/rama-assets/fonts/argitas/Mistica.otf public/fonts/
cp ~/Developer/rama-assets/fonts/argitas/Paix.otf public/fonts/
cp ~/Developer/rama-assets/fonts/argitas/DeOro.otf public/fonts/
cp ~/Developer/rama-assets/fonts/argitas/Odesa.otf public/fonts/
```

```css
/* globals.css */
@font-face {
  font-family: 'Mistica';
  src: url('/fonts/Mistica.otf') format('opentype');
  font-weight: 400;
  font-display: swap;
}

@font-face {
  font-family: 'Paix';
  src: url('/fonts/Paix.otf') format('opentype');
  font-weight: 400;
  font-display: swap;
}
```

```css
/* CSS variables */
:root {
  --font-display: 'Mistica', serif;
  --font-secondary: 'Paix', serif;
  --font-body: 'Odesa', serif;
}
```

---

## Stitch / AI Design Tools

When generating screens with Stitch or prompting for UI designs, reference fonts by name:

- **The Felix**: "Use Mistica for hero headlines, Paix for subheadings, Odesa for body text"
- **Ixxa Coffee**: "Use PaloSanto for hero headlines, Acacia for section headers, Sonoma for body"
- **Rama OS**: "Use Seral for all headings and UI labels, Costa for subheadings"

---

## Rules

- Never define fonts locally in a module repo — copy from `~/Developer/rama-assets/fonts/argitas/`
- Never commit fonts to public repos — licensed, not redistributable
- Always use `font-display: swap` for web performance
- Use `.otf` format — no conversion needed for modern browsers
- Assign fonts from the brand assignment table above — don't improvise
