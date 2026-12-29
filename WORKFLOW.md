# Step-by-Step Manga Panel Polishing Workflow

Follow this 5-stage pipeline in order whenever polishing a rough manga panel sketch.

## Step 1: Pre-Ink Visual Audit
Before generating any pixels, inspect the rough panel sketch and classify every element into three visual priority zones:
1. **Primary Focal Zone:** Faces, eyes, hands, and foreground action. Assign the highest ink contrast, cleanest `maru`-pen facial detail, and deliberate tone separation.
2. **Secondary Midground Zone:** Clothing folds, hair masses, and immediate props. Assign medium G-pen contours, structured fold lines, and stepped halftone shading.
3. **Background & Atmosphere Zone:** Architecture, foliage, sky, or speed lines (`koka-sen`). Simplify line density and lighten tone values so foreground characters pop cleanly off the page.

## Step 2: Structural & Composition Lock
Lock in the underlying geometry from the rough sketch before inking:
- Preserve the exact panel aspect ratio, camera angle, horizon line, and vanishing-point perspective.
- Keep character proportions, limb positions, head tilts, and eye directions faithful to the draft.
- Convert rough hand-drawn panel borders into razor-sharp, straight ruled black frames surrounded by clean `#FFFFFF` gutters.
- Clean up rough speech bubble outlines into smooth, balanced manga balloons with pure `#FFFFFF` interiors (do not invent or garble text if bubbles are empty).

## Step 3: Nib-Hierarchy Inking
Replace messy pencil strokes and construction lines with decisive Japanese manga ink work (see `references/NIB_AND_TONE_GUIDE.md`):
- **Outer Silhouettes & Foreground Contours:** Thick-to-thin tapered G-pen strokes to anchor subjects against the background.
- **Facial Features & Delicate Hair:** Fine, crisp `maru`-pen hairlines for eyelashes, iris rings, brows, nose bridge, and individual hair strands.
- **Architecture & Props:** Clean ruled ink lines with consistent weight for walls, windows, furniture, and mechanical objects.
- **Controlled Organic Feel:** Maintain natural pen taper and crisp corner joins without leaving stray construction scribbles.

## Step 4: Value-Stepped Screentoning & Shading
Apply light, shadow, and texture using pure black fills, hatching, and geometric screentones (see `references/600DPI_PRINT_RULES.md`):
1. Place solid black (`beta`) fills *only* where true deep shadow, black hair, or pitch-black garments belong.
2. Step mid-dark shadows into dense geometric screentones (40%–70% dot or line screens) or directional cross-hatching—never flood mid-tones with solid black.
3. Apply light screentones (10%–25% dot screens) to lit clothing, skin shading, or skies so pure `#FFFFFF` paper is reserved strictly for true specular highlights.
4. Separate every adjacent screentone region with either a drawn ink contour line or a smooth graduated tone blend—never leave a raw, unlined cut between two different screentone patterns.
5. Add crisp white-out (`howaito`) highlights/scrapes on dark hair crowns, eyes, and dark fabric folds.

## Step 5: 600 DPI Print Verification Check
Before finalizing the generated image, verify:
- Are all lines razor-sharp `#000000` ink on `#FFFFFF` background with zero muddy gray blur?
- Are halftone screentones crisp, uniform dot/line grids without wavy moiré interference?
- Are eye catchlights, facial expressions, and hands clean and undistorted?
- Are panel borders straight and speech bubble interiors completely clean?
