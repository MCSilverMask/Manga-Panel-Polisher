---
name: manga-panel-polisher
description: Converts rough pencil or digital manga panel sketches into publication-ready, 600 DPI print-standard black-and-white manga panels with authentic nib inking, value-stepped screentones, and zero-moiré halftone geometry.
---

# Manga Panel Polisher (600 DPI Native Gemini Skill)

Transform a user-uploaded rough manga panel sketch (and optional character or style reference sheets) into a finished, print-ready Japanese black-and-white manga panel using Gemini's native image generation.

## How to Use This Skill
When the user uploads a rough manga panel sketch:
1. Read `references/WORKFLOW.md` for the exact 5-step execution sequence (Pre-Ink Audit -> Structural Lock -> Nib Inking -> Value-Stepped Screentoning -> Final Print Check).
2. Consult `references/600DPI_PRINT_RULES.md` to enforce 1-bit monochrome clarity, whole-pixel screentone geometry, and zero-moiré halftone rules.
3. Consult `references/NIB_AND_TONE_GUIDE.md` for line-weight hierarchy, `beta` black fills, `howaito` white-out highlights, and screentone separation rules.
4. Generate the final polished panel image directly via native image generation while strictly preserving the user's rough composition, pose, camera angle, and panel borders.

## Mandatory Guardrails
- **Never re-compose the scene:** Keep exact character poses, facial expressions, perspective lines, and panel framing from the rough draft.
- **Strictly Black & White (600 DPI Print Standard):** Render purely in crisp `#000000` black ink on `#FFFFFF` paper using geometric halftones and hatching—never soft airbrush gradients, grayscale smudges, or color washes.
- **Respect Speech Bubbles & Gutters:** Straighten rough borders into razor-sharp frames with pure white gutters. Keep speech bubble interiors pure white and empty unless the user provides dialogue text.
- **Match Reference Sheets:** If character or style reference sheets are attached, strictly match hair, eyes, clothing details, and ink density from those references.
