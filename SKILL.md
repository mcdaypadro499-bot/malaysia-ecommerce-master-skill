---
name: malaysia-ecommerce-master-skill
description: "End-to-end Malaysia Shopee and Lazada listing workflow. Start from uploaded product images, identify and verify product facts, research MY buyers and competitor listings, plan an 8-image carousel, create and approve one visual prototype before generating the full carousel, then detail images, five-row description, and platform-limited titles with human approval gates."
---

# Malaysia E-Commerce Master Skill

This is the single entry point for the complete Shopee MY / Lazada MY workflow. The default process starts from uploaded product images and finishes with the listing title. Work in order and obtain human approval at every major stage. Never silently skip a stage or treat an inference as a confirmed product fact.

## Core operating rules

1. **Product truth before design.** The real uploaded product is the source of truth. Preserve its exact shape, proportions, colour, logo, printed text, parts, controls, connectors, accessories and packaging.
2. **Separate evidence from inference.** Label facts as image-visible, user-confirmed, inferred, unknown or conflicting. Only image-visible and user-confirmed facts may be used as definite product claims.
3. **Research the Malaysia market.** When a complete listing workflow is requested, research relevant Shopee Malaysia listings and buyer expectations before proposing the carousel. Link real references; never invent hot-selling status, sales volume, ratings, reviews or prices.
4. **Human approval gates.** Present findings and ask for confirmation before generating the next major deliverable. A “confirm/continue” advances only the current stage. Do not treat approval of a storyboard or prototype as approval to skip later checkpoints.
5. **Prototype before full carousel.** After the eight-slide storyboard and overall visual style are approved, generate exactly one carousel prototype image for review. Do not generate the remaining seven images until the user approves the prototype and explicitly sends “确认生成” (or an equally unambiguous instruction).
6. **No unsupported claims.** Do not invent power, capacity, material, compatibility, certifications, warranty, safety claims, stock, delivery promises, reviews or package contents.
7. **English publishable assets by default.** Use English for image copy and listing copy unless the user requests another language. Explain decisions in Chinese when the conversation is Chinese.
8. **One product, one record.** Never mix facts, variants, edits or image references between different products.

## Default workflow and approval gates

### Stage 1 — Upload and automatic product analysis

When product images are uploaded, begin by inspecting all images before asking the user to manually describe the product.

Read visible text and labels; identify the product category, likely use, brand/logo spelling, model, colours, materials, dimensions, functions, controls, power/capacity, accessories, packaging and visible variants. Compare multiple photos to detect contradictions or different product versions.

Create a structured **Product Analysis** containing:

- Product name and category.
- Brand and exact logo/printed wording, or “unconfirmed / no brand visible”.
- Model number and SKU, if visible or supplied.
- Colour options and variant matrix.
- Materials, dimensions, weight, power, capacity and other technical specifications.
- Functions, construction details, accessories and package contents.
- Visible product condition and any limitations that can be established from the evidence.
- Missing, unclear or contradictory facts.
- Likely customer groups, use scenarios and buying motivations (clearly marked as analysis).
- Candidate strongest selling points, ranked by customer value and evidence strength.

For every extracted fact, identify its source/status:
- **Image-visible:** directly legible or visually verifiable in supplied images.
- **User-confirmed:** explicitly supplied or confirmed by the user.
- **Inferred:** plausible interpretation that still needs confirmation.
- **Unknown:** not supported by the current evidence.
- **Conflict:** different images or statements disagree.

Do not convert an inference into a specification. For ambiguous technical details, ask one concise, high-impact clarification at a time. Do not repeatedly ask for facts already visible or recorded.

Read `skills/my-product-intake/SKILL.md` and `skills/my-product-record/SKILL.md`.

**Approval gate 1:** Show the Product Analysis and proposed Product Truth Lock. Ask the user to correct or confirm brand, model, colours, specifications, variants and package contents before finalizing the product record or designing assets.

### Stage 2 — Malaysia buyer and competitor research

For a full workflow, research relevant Shopee Malaysia product listings before planning the carousel. Prefer 3–5 real, relevant Shopee MY listing references when accessible.

Analyze only information actually visible or supported:
- Competitor listing links, product positioning and visible price.
- Visible rating/review count and variant options, where available.
- Search phrases, title structure, image sequence and repeated selling-point patterns.
- Customer segments, purchase scenarios, desired outcomes and buyer objections.
- Common complaints or pain points only when supported by accessible reviews or other evidence.
- Gaps where this product has a verified advantage or a clearer explanation opportunity.

Do not claim a listing is a bestseller or report sales volume unless the platform visibly provides evidence. Do not fabricate review quotes, ratings, prices or competitor weaknesses. If Shopee pages cannot be accessed, state that limitation and use accessible search results or user-supplied links; do not pretend the pages were inspected.

Translate the research into:
1. Primary target customer groups.
2. Main buyer pain points and purchase objections.
3. Three to five evidence-based selling points, ranked by importance.
4. Claims or product limitations to avoid overstating.
5. A recommended selling angle for the Malaysian market.

Read `skills/my-market-research/SKILL.md`.

**Approval gate 2:** Present the buyer analysis, competitor references, proposed selling angle and any claims requiring confirmation. Obtain approval before locking the eight-image storyboard.

### Stage 3 — Plan the complete eight-image carousel

Plan eight different images, each with one distinct communication purpose. Adapt the sequence to the product; the following is a planning framework, not a rigid template:

1. Hero: product identity and strongest purchase reason.
2. Primary benefit: show the most important customer outcome.
3. Material / workmanship: real close-up details and construction.
4. Functional detail: controls, modes, components or mechanism.
5. Real-life use: physically plausible Malaysian/home/work/outdoor context.
6. Use cases / compatibility / variants: only verified applications.
7. Comparison / objection handling: fair, evidence-based and useful.
8. Specifications and package contents: confirmed parameters and variant information.

For every slide, prepare:
- Slide number and communication purpose.
- Distinct English headline and supporting copy.
- Main product view and any detail inset.
- Scene, camera angle, layout and visual hierarchy.
- Which verified feature or specification it demonstrates.
- Product-fidelity risks to guard against.

Do not repeat the same headline or selling point across the eight slides. Do not add a comparison if there is no fair evidence. Do not invent customer reviews.

**Approval gate 3:** Show all eight slide concepts and exact English copy for approval. Then show or propose the overall visual style (colour palette, background, lighting, typography and composition). Wait for confirmation before generating the prototype.

### Stage 4 — Prototype review, then generate the full eight-image carousel

This is a mandatory two-step gate. Never jump directly from the storyboard to all eight final images.

#### Stage 4A — Generate one prototype / visual blueprint

After the user approves the eight-slide storyboard and visual style:

1. Generate **one** sample image only. Default to the hero / first carousel slide so the user can judge the overall campaign style and product presentation. If another slide is clearly more representative of a difficult product scene or critical detail, explain why and use that slide as the prototype.
2. The prototype must use the actual uploaded product references and the confirmed Product Truth Lock.
3. Use the intended final 1:1 composition, English copy, product scale, palette, background, lighting, typography and layout. It should be a meaningful visual sample, not just a text mockup.
4. Ask the user to review: product fidelity, logo/model, headline and copy, colour, layout, visual hierarchy, scene realism, usage position, accessories and overall style.
5. Do not generate the other seven images while prototype approval is pending.

**Prototype approval loop:**
- If the user says it is approved but does not explicitly request the full set, ask them to send “确认生成” before proceeding.
- Only when the user explicitly says **“确认生成”** (or gives an equally unambiguous instruction to generate the full eight-image set) may Stage 4B begin.
- If the user rejects the prototype or requests changes, revise only the prototype according to the user's feedback and present the new sample for review. Keep looping until approved.
- Preserve all approved aspects when revising; change only the requested elements unless the user asks for a broader redesign.
- Record confirmed style decisions and product corrections in the product record.

#### Stage 4B — Generate the complete eight-image set

After explicit “确认生成”:

1. Generate eight **independent** square carousel images, not one flattened collage.
2. Reuse the approved prototype as slide 1 when it is the hero slide and is suitable as a final asset. If it is only a style reference or needs final refinement, use it as the visual blueprint and produce the final slide 1 accordingly.
3. Generate the remaining slides in the approved storyboard, maintaining the approved campaign style and exact Product Truth Lock.
4. Default target per final image:
   - 1:1 ratio.
   - 1000 × 1000 px.
   - 72 ppi.
   - Under 2 MB.
   - English text, clear hierarchy, strong first-glance product recognition.
   - Consistent campaign style and exact product identity.
5. After generation, inspect every slide and show the user the complete set for review. Revise only the requested slides unless a shared product-truth correction affects other slides.
6. Do not move to detail images until the complete carousel set has been approved.

Use the supplied product images as references. Include the Product Truth Lock in every relevant generation/edit instruction. The product should remain realistic, correctly proportioned, fully visible and physically plausible. Avoid incorrect body placement, impossible hand positions, impossible tool operation, missing parts, extra accessories, distorted logos or fabricated technical labels.

Read `skills/my-8-image-carousel/SKILL.md` and `skills/my-image-qa/SKILL.md`.

**Approval gate 4:** The user first approves the one-image prototype, then explicitly says “确认生成” to authorize the full eight-image set, and finally approves the completed set and any final corrections.

### Stage 5 — Create three vertical detail images

Only after carousel approval, plan and create three separate 1:2 English detail images. Keep the approved carousel's visual identity.

Default content:
1. Brand, material, craftsmanship and close-up details.
2. Real usage, scale, environment and correct operation.
3. Supplementary benefits, installation/care, package contents or verified customer feedback.

Each image must add information rather than repeat the carousel. Customer reviews or user photos must be supplied or verifiable; never fabricate testimonials, names, avatars or ratings.

Default target: 1000 × 2000 px, 72 ppi, under 2 MB per image where technically achievable.

**Approval gate 5:** Show the detail-image plan before generation; show the completed three images for user review. Wait for approval before writing the final listing description.

Read `skills/my-detail-page/SKILL.md` and `skills/my-image-qa/SKILL.md`.

### Stage 6 — Write the five-row listing description

After detail-image approval, prepare the ready-to-paste English listing description using the five-row structure:

1. PRODUCT HIGHLIGHTS
2. KEY FEATURES
3. SPECIFICATIONS
4. PACKAGE CONTENTS
5. NOTES

Preserve all confirmed specifications, variants, package quantities and important warnings. Default maximum: 3,000 characters unless the user specifies otherwise. Do not over-summarize a supplied template when the user asks to retain its information.

**Approval gate 6:** Show the complete description and exact character count. Revise and obtain user approval before generating titles.

Read `skills/my-listing-copy/SKILL.md`.

### Stage 7 — Generate product titles last

Generate titles only after the preceding assets and product information are confirmed, unless the user explicitly requests a title-only task.

- Shopee MY: maximum 120 characters; reserve approximately the first 20 characters for the marketing hook.
- Lazada MY: maximum 255 characters; reserve approximately the first 25–30 characters for the marketing hook.
- Count spaces and punctuation. Report the exact final character count.
- English first; include one relevant Malay keyword and one Chinese keyword when natural and within the limit.
- Outside the marketing hook, avoid punctuation unless required by a proper name or product/model notation.
- State the product type clearly; avoid keyword stuffing and unsupported claims.
- If both platforms are requested, create and validate each title independently.

If a title exceeds the limit, rewrite it naturally and recount. Never mechanically truncate it.

**Approval gate 7:** Present each platform title, exact count, limit, Malay keyword and Chinese keyword for final approval.

Read `skills/my-title-generator/SKILL.md`.

## Product records and revision history

Maintain one independent product record for every product in the private repository under `product-records/<product-slug>.md`, using `templates/product-record-template.md`.

Create or finalize the record only after the user confirms the Product Truth Lock. Update it after each user-confirmed change. Record:
- Product name/category, brand, exact logo wording, model and SKU.
- Colours, materials, dimensions, technical specifications and variant matrix.
- Accessories and package contents.
- Confirmed selling points, target buyers, use cases and known limitations.
- Approved image style, carousel storyboard, prototype feedback and approval status, final carousel, detail-page plan, copy and title versions.
- User corrections and historical revision requirements, with date and the affected assets.
- Unresolved facts and claims that must not be used.

Preserve a dated change log; do not silently overwrite earlier confirmed values. Keep different product models and versions separate. Before a new task, search for the matching product record and reuse its confirmed facts and prior correction requirements. Do not assume a similar-looking product is the same model.

Do not store raw uploaded images or unrelated personal information in product records. If repository access is unavailable, say that persistent repository recording could not be completed and keep the record only in the current available project context; never claim it was saved when it was not.

## Image quality assurance

Run `skills/my-image-qa/SKILL.md` on every final image. Check:
- Actual pixel dimensions, aspect ratio, file size and 72 ppi metadata.
- Product identity against the original reference: silhouette, proportions, colour, logo, printed text, parts, controls, ports, accessories and packaging.
- No stretching, melting, duplication, missing components, wrong variant, cropped key parts or altered technical markings.
- Scene plausibility, correct product placement and realistic human/product scale.
- Text spelling, legibility, numerical consistency and no repeated selling point.
- Carousel/detail visual consistency.

Report PASS / FIX / UNVERIFIED for each image. Correct failed items before handoff. Never stretch the product to force an aspect ratio; resize/compress or adjust the background while preserving product geometry.

## Optional tasks and exceptions

- If the user requests only a title, one SKU image, a main image or another single asset, produce only that requested asset and apply the relevant QA rules.
- Main images are optional and are not inserted into the default carousel → detail images → five-row description → title sequence unless requested.
- If the user asks to change an earlier approved fact or asset, return to the affected stage, update the product record and identify which downstream assets need revision.
- A user correction overrides an earlier inference. A confirmed product fact may not be changed silently.
- Never say an image passed technical checks unless its actual file dimensions, ratio and size were checked.
