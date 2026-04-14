---
name: google-image-gen
description: Use when generating or editing images using Google's Gemini image generation API. Called by the designer skill for any visual asset task.
---

# Google Gemini Image Generation

**Brand context lives in `brand-kit`.** Always load that skill first to get colors, photography style, and prompt anchors for the active project before writing any prompt.

---

## Step 1 — Build the prompt

Use this formula, in order:

```
[Subject] + [Setting] + [Lighting] + [Color palette] + [Style/Mood] + [Composition] + [Technical]
```

**Pull from `brand-kit`:**
- Photography style → lighting, surfaces, props
- Prompt anchors → paste directly into prompt
- Colors → reference in palette description

**Lighting is the most important variable.** Always specify it explicitly.

**Never use:** "nice", "beautiful", "stunning" — describe what those look like instead.

### Style anchors that work reliably
- `shot on 35mm film, Kodak Portra 400, grain visible`
- `in the style of a Kinfolk magazine editorial`
- `Wes Anderson color palette and symmetry`
- `cinematic still, anamorphic lens`
- `flat vector illustration, minimal`
- `studio softbox lighting, product photography`

---

## Step 2 — Pick aspect ratio and resolution

| Use case | Ratio | Resolution |
|----------|-------|------------|
| Instagram square | `1:1` | `1K` |
| Instagram story / Reel cover | `9:16` | `1K` |
| Website hero | `16:9` | `2K` |
| Print poster | `2:3` | `2K` or `4K` |
| Twitter/X banner | `3:1` | `1K` |
| Product shot | `1:1` or `4:5` | `2K` |

---

## Authentication

```bash
export GEMINI_API_KEY="your-key-here"  # stored in ~/.zshrc
```

---

## Models

| Model | Use |
|-------|-----|
| `gemini-2.0-flash-preview-image-generation` | Default — fast, high volume |
| `gemini-2.0-flash-exp` | Experimental, slightly more creative |

---

## API Endpoint

```
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
```

---

## Request Structures

### Text → Image
```json
{
  "contents": [{ "parts": [{ "text": "your prompt" }] }],
  "generationConfig": {
    "responseModalities": ["TEXT", "IMAGE"],
    "imageConfig": { "aspectRatio": "16:9", "resolution": "1K" }
  }
}
```

### Image editing
```json
{
  "contents": [{
    "parts": [
      { "text": "edit instruction" },
      { "inline_data": { "mime_type": "image/jpeg", "data": "<base64>" } }
    ]
  }],
  "generationConfig": { "responseModalities": ["TEXT", "IMAGE"] }
}
```

---

## JavaScript

```js
import { GoogleGenerativeAI } from "@google/generative-ai";
import fs from "fs";

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);

async function generateImage(prompt, outputPath = "output.png", aspectRatio = "1:1") {
  const model = genAI.getGenerativeModel({
    model: "gemini-2.0-flash-preview-image-generation",
  });
  const result = await model.generateContent({
    contents: [{ parts: [{ text: prompt }] }],
    generationConfig: {
      responseModalities: ["TEXT", "IMAGE"],
      imageConfig: { aspectRatio },
    },
  });
  for (const part of result.response.candidates[0].content.parts) {
    if (part.inlineData) {
      fs.writeFileSync(outputPath, Buffer.from(part.inlineData.data, "base64"));
      console.log(`Saved: ${outputPath}`);
    }
  }
}
```

---

## Limitations

- All images include invisible **SynthID watermark** (non-removable, Google policy)
- No transparent backgrounds — use white for cutout/sticker work
- Cannot generate real people's likenesses
- Max 14 reference images per request (10 object + 4 character)
