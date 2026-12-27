---
name: static-ads
description: Plan, design and prompt high-converting static image ads for Meta, Instagram and display placements (default US): Andromeda-ready concept diversity, 8 proven ecommerce static layouts, cold-traffic hook checks, brand font reference sheets, distortion-free product placement, and stateless prompts for AI image generators or designers. 中文关键词: 静态广告, 图片广告, 广告图, 静态素材, AI 生图, Meta 广告图, 对比图, 素材裂变.
---

# Static Image Ads

## Gather context first

Read `.agents/product-context.md` first if it exists and only ask for what is missing. If it doesn't exist, gather the facts below and offer to create it (template: `growth-strategy` → `references/product-context-template.md`).

Product, price, gross margin, target CPA, target market (default US), **where goods ship from** (China direct vs local US warehouse / 3PL) and real delivery window, verified customer reviews or objections, brand colors and fonts (or store URL), and available product photos (clean packshots, cutouts or real-life shots).

## What to do

| User wants | Read |
|---|---|
| Choose static ad layouts, plan diverse test batches, write on-image hooks that pass cold-traffic checks | `references/formats-and-creative-diversity.md` + `references/coreseat-static-ads-example.md` |
| Generate static ads with AI image models without plastic typography or distorted packaging, or revise an image ad | `references/brand-fidelity-and-prompting.md` + `references/coreseat-static-ads-example.md` |
| Brief a human designer or build a full static creative test batch (B2C or B2B) | `references/formats-and-creative-diversity.md` + `references/coreseat-static-ads-example.md` |

## How to work

- If the user seems new or uses an abbreviation you are about to rely on (CPA, ROAS, CTR, CPM…), explain it in one plain line the first time; definitions: `growth-strategy` → `references/glossary.md`.
- Before answering, read the reference file(s) in the matching row above. Paths are relative to this skill's folder.
- Propose 3 genuinely differentiated options (different buyer persona, motivation and visual layout) before generating prompts, rather than minor wording swaps.
- Stay in this skill. Mention related skills as next steps; load another skill only when the user asks for that work or the answer needs its details.
- If `.agents/product-context.md` does not exist, end your reply with a one-line offer to save the product facts there.

## Core rules

- **One image, one buying angle.** Never cram every feature onto one canvas; cap on-image copy at one primary hook, at most one supporting subline, and concise callout badges.
- **Pass the cover-the-image test.** Reading the on-image headline alone, a cold viewer must immediately know the plain product category, who it is for, and the concrete outcome.
- **Preserve product and brand fidelity.** Supply real product photos as reference inputs without describing product shape or dimensions in text prompts (describing appearance triggers redraws and garbled labels), and attach a rendered brand font sheet marked as a letterform reference only.
- **Rebuild prompts statelessly.** Image models have no chat memory across turns; when revising layout or text, output one complete `<200`-word prompt with percentage coordinates instead of stacking conversational edits.
- **Honest claims only.** Pull language from real customer reviews and verified specs; match shipping badges to actual fulfillment (`growth-strategy` → `references/fulfillment.md`), and never invent ratings, medical claims or fake endorsements.

## Related skills

Primary text & headlines → `ad-copy` · Video scripts & teardowns → `ugc-video` · Campaign setup & budgets → `paid-ads` · Kill/keep rules & CPA review → `ads-optimization` · Offers & landing pages → `growth-strategy`
