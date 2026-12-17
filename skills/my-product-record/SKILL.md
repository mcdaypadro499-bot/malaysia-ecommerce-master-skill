---
name: my-product-record
description: "Maintain a separate, persistent product profile for each e-commerce product, including brand, colours, model, variants and dated user correction history."
---

# Product Master Record and Revision History

## Storage

Use the private repository folder `product-records/`. Create one Markdown file per distinct product using `templates/product-record-template.md`.

Suggested filename: `product-records/<brand>-<model-or-product>-<short-variant>.md`, normalized to lowercase ASCII with hyphens. Check for an existing matching record before creating a new one. Do not merge two models or versions because they look similar.

## When to create/update

1. Build a draft record from image intake.
2. Do not mark uncertain facts as confirmed.
3. Finalize the Product Truth Lock only after user confirmation.
4. Save the confirmed profile and initial change-log entry.
5. After every user-confirmed correction, update the current profile and append a dated history entry.
6. When continuing work on a known product, read the record first and apply all active constraints and prior corrections.

## Required fields

- Product identity: name, category, brand, exact logo text, model, SKU, version.
- Variant matrix: colour, size, model, package option and exact package contents.
- Specifications: material, dimensions, weight, power, capacity, functions and other confirmed attributes.
- Product Truth Lock: parts, controls, ports, accessories, proportions, colour and prohibited changes.
- Selling profile: target buyers, usage scenarios, buyer pain points, approved primary/secondary selling points.
- Marketing restrictions: unsupported claims, known limitations, required warnings and prohibited wording.
- Asset history: carousel storyboard, approved visual style, detail images, five-row description and title versions.
- Change log: date, user's correction/request, old value, new confirmed value, affected assets and whether regeneration is required.
- Open questions: unresolved facts and the next required confirmation.

## Revision rules

- Preserve the previous confirmed value in the change log; do not silently overwrite history.
- Distinguish product redesigns, upgraded versions and colour-only variants.
- A correction to product identity/specifications must trigger a review of all affected images, descriptions and titles.
- A style/layout change does not alter the technical Product Truth Lock.
- A one-off correction for one product must not become a universal rule for unrelated products.
- Reuse historical instructions only when the product record clearly matches the current model/version.

## Privacy and availability

Store product/business listing data only; do not put personal secrets or unrelated personal data into product records. Do not upload raw product photos unless the user explicitly asks.

If GitHub/repository write access is unavailable, state that the record could not be persisted. Do not claim a saved record exists unless the write operation succeeds.
