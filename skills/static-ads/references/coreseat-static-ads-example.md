# Static Image Ads Worked Examples (CoreSeat & Brightwell)

## 1. B2C batch example: CoreSeat (3 differentiated 4:5 Meta static ads)

**Product context (`.agents/product-context.md`):**
- **Product:** CoreSeat ergonomic U-shaped high-density memory-foam seat cushion
- **Price & economics:** $49 retail, 60% gross margin (break-even CPA = $29.40, break-even ROAS = 1.67)
- **Fulfillment:** Ships from US 3PL warehouse in 3–5 business days; 30-day return trial
- **Brand palette & fonts:** Deep forest `#183A2F`, warm cream `#F6F3EC`, highlight `#F2DC7E`, dark ink `#151715`; display headline font `Plus Jakarta Sans ExtraBold`, body font `Inter Medium`
- **Attached references on every run:** `packshots/coreseat-cutout-3quarter.png` + `type-reference.png`

### Batch diversity matrix (Andromeda-ready: 3 personas × 3 motivations × 3 formats)

| Slot | Persona | Buying angle | Layout format | On-image hook (passes cover-the-image test) |
|---|---|---|---|---|
| 1 | 34-yo remote software engineer on a stiff dining/office chair | Cost math vs. buying an $800 ergonomic chair | **Cost / Math Breakdown** | `Fix your 8-hour desk chair for $49 — not an $800 chair upgrade.` |
| 2 | 46-yo rideshare / commuter driver sitting 6+ hours daily | Physical tailbone pressure relief via rear U-cutout | **Annotated Product Callouts** | `6 hours behind the wheel without tailbone ache: CoreSeat memory-foam cushion.` |
| 3 | 39-yo skeptical shopper burned by flat cheap foam pads | Risk reversal + high-density rebound proof | **Verbatim Review Card** | `"Three months of 9-hour workdays and this seat cushion still hasn't flattened."` |

---

### Stateless `<200`-word generation prompt — Slot 1 (Graphic-centric Cost Breakdown)

```text
Task: Create one 2K, 4:5 static ecommerce image ad.
Composition: Warm cream background (#F6F3EC). Top 16% holds the left-aligned headline. Middle 22%–68% is a clean two-column price comparison card: left column muted gray box labeled "New Ergonomic Office Chair: $650–$900", right column crisp white card bordered in #183A2F featuring the referenced CoreSeat cushion centered at 50% height labeled "CoreSeat Memory-Foam Cushion: $49". Bottom 14% holds three horizontal pill badges.
Text: Hook: "Fix your 8-hour desk chair for $49 — not an $800 chair upgrade." Pills: "U-Cutout Tailbone Relief" · "Ships Free from US (3–5 Days)" · "30-Day Trial". Typography follows attached font reference.
Design: Hook in #151715 bold display sans font with "$49" highlighted on a #F2DC7E bar; labels and pills in clean medium sans font (#183A2F). Clear hierarchy: hook, comparison cards, bottom pills.
Constraints: Place referenced CoreSeat product image as-is without redrawing, reshaping, or modifying stitching. Use attached type-reference for FONT letterforms only; do not place the sheet in the ad. Single image, no URLs.
File name: 1_4x5_CoreSeat_RemoteWorker_ChairMath_CostComparison
```

**Paired Meta ad copy (for Ads Manager):**
- **Primary text (short):** Before spending $800 replacing your home office chair, fix the part you actually sit on. CoreSeat's high-density U-cutout memory foam takes direct pressure off your tailbone through 8-hour workdays. Ships from our US warehouse in 3–5 business days with a 30-day trial.
- **Headline:** Upgrade Any Chair for $49 (30-Day Trial)

---

### Stateless `<200`-word generation prompt — Slot 2 (Photo-centric Annotated Callouts)

*(Attach `packshots/coreseat-car-seat-real.jpg` + `type-reference.png`)*

```text
Task: Create one 2K, 4:5 static ecommerce image ad.
Composition: Photo-centric ad built on the referenced car-seat product photo. Top 18% uses a soft dark gradient scrim holding the headline. Product sits naturally on the driver seat across 35%–78% height. Three clean white callout pills with thin pointer lines sit at 42% right, 60% left, and 76% right.
Text: Hook: "6 hours behind the wheel without tailbone ache." Subline: "CoreSeat High-Density Memory-Foam Cushion — $49" Callouts: "Rear U-cutout suspends tailbone" · "Non-slip rubber bottom" · "Washable zip cover". Letterforms follow font reference.
Design: White bold sans font headline over top scrim with "without tailbone ache" backed by a #F2DC7E lozenge in #151715 ink; callout pills in #151715 medium sans font on #FFFFFF cards.
Photography: Candid iPhone photo feel, handheld natural car-window daylight, subtle grain, realistic seat fabric shadows, zero studio glare.
Constraints: Keep referenced CoreSeat cushion appearance as-is; do not redraw product proportions. Use type-reference for FONT letterforms only. Single image, no URLs.
File name: 2_4x5_CoreSeat_CommuterDriver_TailboneCutout_PhotoCallouts
```

---

## 2. B2B lead-gen static ad example: Brightwell Drinkware (Meta / LinkedIn 4:5)

- **Context:** **Brightwell Drinkware** (custom OEM insulated stainless-steel tumblers for US brand merch buyers; MOQ 300 pcs; FOB China or DDP US door-to-door in 25–30 days).
- **Hook (cover-the-image pass):** `"Custom Pantone-matched 40oz stainless tumblers — 300-unit MOQ, DDP to your US warehouse."`
- **Layout:** Full 5-finish sample lineup packshot at center (`assortment rule`: show multiple finishes, not one plain mug) + 3 spec pills (`"300-Unit Low MOQ"` · `"7-Day Physical Sample"` · `"DDP US Door-to-Door Pricing"`).
