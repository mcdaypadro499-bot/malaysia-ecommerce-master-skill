---
name: malaysia-ecommerce-master-skill
description: "Complete Malaysia Shopee and Lazada product listing workflow: titles, main images, 8-image carousels, vertical detail images, and listing descriptions. Use when a seller uploads product photos/specifications or asks for a complete MY marketplace listing."
---

# Malaysia E-Commerce Master Skill

Use this as the single entry point. Work in stages; do not silently skip product verification.

## 0. Intake and product truth lock
Collect product photos (front, side, details, packaging), product name/category, brand/logo spelling, confirmed material/size/colour/power/capacity, included accessories, variants, target platform, and any prohibited claims. Ask only for missing facts that materially affect accuracy.

Create a PRODUCT TRUTH LOCK:
- Exact product identity, shape, proportions and colour.
- Logo and printed text, including position.
- Parts, controls, ports, seams, connectors and included accessories.
- Confirmed specifications and units.
- Variant matrix and package contents.
- Unknown facts (must be omitted) and forbidden alterations.

Never add parts, accessories, claims, labels or branding not shown or confirmed. Product fidelity overrides decorative creativity.

## 1. Choose deliverables
Default full package:
1. Shopee MY and/or Lazada MY title.
2. Main image(s), 1:1.
3. Eight distinct carousel images, 1:1.
4. Three vertical detail images, 1:2.
5. Listing description using the five-row structure, within 3,000 characters unless platform rules differ.

Confirm only genuinely missing information. If user asks for a specific asset, produce only that asset.

## 2. Copy modules
Use `skills/my-title-generator/SKILL.md` for titles.
Use `skills/my-listing-copy/SKILL.md` for listing descriptions.

## 3. Image modules
Use `skills/my-main-image/SKILL.md`, `skills/my-8-image-carousel/SKILL.md`, and `skills/my-detail-page/SKILL.md`.
Before image generation, present a concise storyboard when the user has asked to confirm a plan or when multiple images are requested and important details remain ambiguous. If user has already approved the workflow/plan, proceed.

Use the available native image-generation/editing tool with supplied product references. If unavailable, return exact prompts and layout plans; never claim to have generated files.

## 4. Malaysia localization
- Publishable image and listing copy: English by default unless the user requests another language.
- Title keywords: primarily English, include one relevant Malay keyword and one Chinese keyword when natural and within limits.
- Avoid pork imagery and culturally inappropriate food/scene choices for Malaysia-facing listings.
- Use MY-relevant contexts, spelling, units, plug standards and ready-stock wording only when factually applicable.
- Do not imply local stock, next-day delivery, warranty, halal status, certification or official brand affiliation unless confirmed.

## 5. QA and handoff
Check product identity, all text spelling, numerical specifications, variant accuracy, image ratio, visual consistency, and file size. For the user's standard delivery, target 1000×1000 px, 1:1, 72 ppi and under 2 MB per square image; vertical detail images 1:2 and under 2 MB where technically achievable. Never distort the product to satisfy layout.
Provide a clear numbered file/asset list and flag any limitation.