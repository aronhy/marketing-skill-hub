# Brand Fidelity & Stateless Image-Ad Prompting

AI-generated ecommerce ads fail for two predictable reasons: **plastic default typography** and **redrawn, distorted product packaging**. Use a reference-locked workflow to eliminate both.

## 1. Local brand asset setup (pairs with `.agents/product-context.md`)

 alongside `.agents/product-context.md`, keep a lightweight creative folder for each brand or hero SKU:

```text
assets/ads/<product-slug>/
├── packshots/              # Real cutouts on plain background + real handheld photos
├── type-reference.png      # Rendered sample sheet of the brand's actual fonts
├── review-bank.md          # Verbatim customer quotes grouped by pain, outcome & objection
├── design-notes.md         # Durable visual/claim red lines (updated only when a rule is permanent)
└── batch-plan.json         # Tracks personas, angles & layouts already produced
```

## 2. Four rules that remove the "AI plastic" look

### Rule 1: Supply a rendered `type-reference.png` for real brand fonts
Image generation models cannot install `.ttf` or `.woff2` files, but multimodal image models copy letterforms from a reference image.
1. Inspect the store's actual computed CSS (`font-family`, weight, and `text-transform` on H1 and body text — never guess by eye).
2. Render one clean reference card (`type-reference.png`) showing the real display headline font and body font at their actual weights and casing.
3. Attach `type-reference.png` alongside the product photo on every generation, and state explicitly in the prompt: **`Use the attached type-reference image for FONT letterforms only — do not place the reference sheet itself inside the ad.`**

### Rule 2: Never describe the product's physical appearance in the prompt
When you attach a real product photo and also describe its shape, curves, cap, dimensions or label layout in words, the image model treats your text as instructions to redraw the object from scratch—warping proportions and corrupting logo text.
- **Do:** Attach the real packshot or cutout and refer to it only by name and placement:
  `Place the referenced CoreSeat cushion image centered at 56% height. Do not redraw, resize proportions, or alter any product details, stitching, or label text — place it as-is.`
- **Do not:** Describe materials, contours, aspect ratio or label typography of the product itself.

### Rule 3: Direct handheld phone realism for lifestyle scenes
When generating or extending a lifestyle scene around a real product reference, default studio prompts produce glossy, uncanny stock imagery. Specify casual handheld camera physics instead:
- `Candid iPhone photo, handheld natural framing, subtle sensor grain, uneven indoor daylight, textured shadows, zero studio glare, no airbrushed skin or specular plastic sheen.`
- Place text overlays over the calmest area of the frame, using a solid high-contrast lozenge, subtle dark scrim, or keyword highlight bar so mobile thumbnails stay legible.

### Rule 4: Rebuild prompts statelessly under 200 words
Each image generation call is stateless. Conversational patches (`"make the top text smaller and stop tilting the box"`) degrade composition within 2–3 turns.
- Keep a structured parameter row for each ad (`persona | angle | layout | hook | subline | callouts | palette`).
- Whenever a revision is needed, update the parameter row and assemble a **fresh, self-contained description of the final target image** in **under 200 words**, using **percentage coordinates** (`top 14%`, `left 48%`, `bottom 12%`) and always including the literal word **`font`** when specifying typography.

## 3. Seven-part stateless prompt skeleton (`<200 words`)

Assemble every generation prompt in this exact order:

1. **Task:** `Create one 2K, 4:5 static ecommerce image ad.`
2. **Composition:** Layout name, background hex color or real-scene setting, and percentage positions for every visual block (2–5 blocks total).
3. **Text:** Exact verbatim strings and casing for `Hook`, optional `Subline`, and `Callouts` (note that letterforms follow the font reference).
4. **Design:** Hex colors for text and highlight bars, visual hierarchy order (`hook → product → callouts`), and typography description containing the word `font`.
5. **Photography (only for photo-centric ads):** Handheld iPhone realism cues, natural lighting, no studio polish.
6. **Constraints:** `Place referenced product photo as-is without redrawing or altering labels. Use attached type-reference for FONT letterforms only; do not show the sheet. Single image, no URLs, no watermarks.`
7. **File name:** `[index]_[aspect]_[product]_[persona]_[angle]_[layout]` (for clean ad-manager upload and creative-log tracking).

## 4. Batch tracking template (`batch-plan.json`)

For batches of 5+ ads, write the plan first so sessions can resume without repeating angles or layouts:

```json
{
  "product": "coreseat-cushion",
  "aspect": "4x5",
  "targetCount": 6,
  "rules": { "uniqueAnglePerAd": true, "maxSameLayout": 1 },
  "slots": [
    { "id": 1, "persona": "remote-dev-8hr", "angle": "tailbone-relief", "layout": "annotated-callouts", "status": "done" },
    { "id": 2, "persona": "rideshare-driver", "angle": "cost-vs-new-seat", "layout": "us-vs-old-way-split", "status": "pending" }
  ]
}
```
