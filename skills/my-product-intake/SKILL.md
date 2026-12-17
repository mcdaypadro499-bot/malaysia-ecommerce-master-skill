---
name: my-product-intake
description: "Inspect uploaded product photos and extract a structured, evidence-labelled product profile before creating Malaysia marketplace assets."
---

# Product Image Intake and Attribute Extraction

## Trigger

Use this module as soon as the user uploads product images for a Shopee MY / Lazada MY listing or image workflow.

## Image inspection

Inspect every supplied image. Identify which images show the same model, which show variants, and which may be competitor/reference images. Do not assume all uploaded products are the user's product; use the user's labels and upload order.

Extract where visible or supplied:
- Product type, category and likely product name.
- Brand name, logo shape and exact spelling.
- Model number, SKU, series or version.
- Colour options and differences between variants.
- Material, dimensions, weight, capacity, power, voltage, speed, torque and other technical values.
- Functions, modes, controls, connectors, ports, buttons, indicators and construction details.
- Accessories, packaging, quantities and gifts.
- Visible warnings, compatibility limits and care instructions.
- Exact text printed on the product, label, packaging and reference images.

Use OCR/visual reading for text, but re-check important numbers and units against the image. Do not infer a technical meaning from a printed marketing label alone (for example, do not convert a battery label into a verified voltage specification without evidence).

## Evidence labels

Every extracted item must be tagged:
- **Image-visible** — clearly shown or legible in an uploaded image.
- **User-confirmed** — explicitly stated or confirmed by the user.
- **Inferred** — reasonable interpretation, not yet confirmed.
- **Unknown** — not available in the evidence.
- **Conflict** — evidence sources disagree.

Keep inferred, unknown and conflicting details out of final marketing claims until confirmed. When multiple images disagree, show the exact conflict and ask which version is correct.

## Product analysis output

Present a compact structured analysis:
1. Product identity: name, category, brand, model.
2. Appearance: colours, shape, key parts, logo and printed wording.
3. Specifications: a table of attribute, extracted value, evidence status and source image.
4. Variants: a matrix of colour/model/size/package option.
5. Package contents: item and quantity.
6. Functional benefits: what each confirmed feature does for the buyer.
7. Candidate selling points: rank by customer value, differentiation and evidence.
8. Missing or conflicting information: ask only the questions that materially affect product truth or sales claims.

Do not invent missing specifications, brand provenance, certification, warranty, stock, shipping time, compatibility or safety claims.

## Human confirmation

Show the Product Truth Lock and ask the user to confirm/correct it before final artwork. Ask one high-impact question at a time. Once confirmed, pass the exact Product Truth Lock into all image and copy modules and save it to the matching product record.

## Product Truth Lock template

- Product name/category:
- Brand and exact logo spelling:
- Model/SKU/version:
- Colours/variants:
- Materials:
- Dimensions/weight:
- Power/capacity/performance:
- Functions/modes:
- Components/controls:
- Package contents and quantities:
- Confirmed use cases/compatibility:
- Confirmed limitations/warnings:
- Unknown/conflicting facts:
- Prohibited visual changes:
