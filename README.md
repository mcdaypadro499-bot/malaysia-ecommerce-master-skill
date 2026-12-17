# Malaysia E-Commerce Master Skill

A Malaysia-first, product-faithful workflow for Shopee MY and Lazada MY sellers. The default workflow starts from uploaded product images and proceeds through product analysis, MY market research, eight carousel images (with exactly three separate visual style samples for user selection before full production), three vertical detail images, a five-row listing description and platform-limited titles—with human approval at each stage.

## Default production sequence

1. Upload product photos → automatic product/specification extraction and Product Truth Lock.
2. Shopee MY competitor research → target buyers, buying motivations, pain points and selling-point ranking.
3. Plan eight distinct carousel slides → approve copy and visual style.
4. Generate exactly three separate style samples (A/B/C) → user selects one style or requests revisions.
5. After style selection, generate eight polished, independent carousel image files; every final image must be exactly 1000×1000 px, 72 ppi and ≤2 MB.
6. Create three vertical detail images → review and approve.
7. Write the five-row listing description → approve.
8. Generate Shopee/Lazada titles → exact character counts and final approval.

The three style samples are separate images, not a collage. Do not generate the final eight slides until the user selects one style. Style selection authorizes full production unless the user explicitly asks you to wait. The final carousel must contain eight independent image files, never one 2×4 grid or combined image. Single-asset requests remain supported.

## Modules

- `skills/my-product-intake` — image recognition and product attribute extraction.
- `skills/my-market-research` — Shopee MY competitor links, buyer analysis and selling angles.
- `skills/my-product-record` — per-product profiles and dated correction history.
- `skills/my-8-image-carousel` — eight-image storyboard, prototype review and full carousel production.
- `skills/my-detail-page` — three 1:2 vertical detail images.
- `skills/my-listing-copy` — five-row product description.
- `skills/my-title-generator` — Shopee 120 / Lazada 255 character-limited titles.
- `skills/my-image-qa` — dimensions, file size, product fidelity and distortion checks.
- `skills/my-main-image` — optional main-image workflow.

## Product records

Keep one record per distinct product in `product-records/<product-slug>.md`, based on `templates/product-record-template.md`. Record confirmed brand, model, colours, specifications, variants and dated user correction history. Never mix different product versions. Do not claim a record was saved unless the repository write succeeded.

## Design priorities

- Preserve the real product: shape, proportions, colour, logo, parts, accessories and packaging must match supplied references.
- Use only confirmed product facts. Never invent specifications, certifications, safety claims, performance claims, customer reviews or package contents.
- Localize publishable copy for Malaysia: English first, with relevant Malay and Chinese search terms where title rules call for them.
- Keep image sets coherent in visual style but give every image a distinct communication purpose.
- Check actual final image dimensions, aspect ratio, ppi metadata and file size; inspect for product distortion before delivery.

## Malaysia-specific rules

- Shopee MY title: maximum 120 characters; approximately first 20 characters for a marketing hook.
- Lazada MY title: maximum 255 characters; approximately first 25–30 characters for a marketing hook.
- Final square carousel images: exact 1:1, exact 1000×1000 px, 72 ppi metadata, ≤2 MB per file, eight independent image files.
- Vertical detail images: 1:2, target 1000×2000 px, 72 ppi, under 2 MB where achievable.
- Avoid pork imagery and culturally inappropriate food/scene choices for Malaysia-facing listings.
- Use MY-relevant contexts, spelling, units, plug standards and ready-stock wording only when factually applicable.
- Do not imply local stock, next-day delivery, warranty, halal status, certification or official brand affiliation unless confirmed.

## Scope

This is an agent skill/template repository, not a direct Shopee or Lazada API integration. The agent must use its available image-generation, file-inspection and web-research capabilities. If a capability is unavailable, disclose the limitation instead of claiming it was completed.
