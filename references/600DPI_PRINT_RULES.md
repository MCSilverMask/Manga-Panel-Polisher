# 600 DPI Print & 1-Bit Monochrome Standards

Based on professional Japanese manga print production (`600 DPI` 1-bit monochrome workflow):

## 1. True 1-Bit Black & White Discipline
- **Pure Ink & Paper Only:** Every element in the panel must resolve visually as crisp `#000000` black ink on `#FFFFFF` white paper.
- **Ban Soft Gradients:** Never use soft digital airbrushing, Gaussian blur shadows, or continuous-tone grayscale painting. Continuous gray tones turn muddy or band unpredictably in print.
- **Simulate Gray via Geometry:** All mid-tones (10% through 80% gray) must be represented strictly through:
  - Uniform halftone dot grids (standard manga screentone dots)
  - Parallel ruled line tones (`kake-ami` / line screens)
  - Directional contour cross-hatching
  - Clean stippling

## 2. Zero-Moiré Halftone Geometry
- **Grid Alignment:** Keep screentone dot arrays regular, evenly spaced, and aligned at consistent screen angles (typically 45 degrees for standard dot tones).
- **Avoid Overlapping Clashes:** Do not stack two different dot-grid screentones at conflicting angles over the same area, which creates wavy optical interference (**moiré**). When darkening a toned area, transition to cross-hatching, parallel line tone, or solid black ink instead.
- **Crisp Dot Edges:** Halftone dots must look sharp and distinct—never fuzzy, melted, or compressed into blurry gray noise.

## 3. High-Density Line Integrity
- **Hairline Survival:** Fine `maru`-pen details (upper/lower eyelashes, iris pupils, distant background lines, fabric seams) must remain unbroken, sharp, and clearly readable against surrounding screentones.
- **Clean White-Out (`Howaito`):** Any white highlights drawn over black hair or dark screentones must have crisp, decisive edges rather than chalky or semi-transparent gray strokes.
