---
name: my-listing-copy
description: "Write Shopee Malaysia and Lazada Malaysia listing descriptions in a structured five-row format, after carousel and detail-image approval, within 3000 characters."
---

# MY Listing Description / Five-Row Template

## Prerequisites

In the default workflow, write the five-row description after the user approves the eight carousel images and three vertical detail images. Reuse the confirmed product record and Product Truth Lock. If the user explicitly requests description-only work, handle that request without forcing the image stages.

## Rules

- Use English for publishable copy by default.
- Stay within 3,000 characters unless the user specifies another limit.
- Preserve all supplied template information when asked to optimize formatting; do not over-summarize.
- No unsupported claims, fake reviews, certifications, guarantees, stock or delivery promises.
- Clearly distinguish product variants and package quantities.
- Keep measurements and units consistent.
- Explain buyer benefits, but do not hide material limitations or overstate compatibility/performance.

## Default structure

1. **PRODUCT HIGHLIGHTS** — benefit-led bullet points grounded in verified facts.
2. **KEY FEATURES** — materials, functions, use cases, compatibility and design details.
3. **SPECIFICATIONS** — product name, model, material, size, colour, power/capacity and other confirmed data.
4. **PACKAGE CONTENTS** — exact included items and quantities, variant-aware.
5. **NOTES** — installation/use/care warnings, limitations, colour/measurement tolerances and shipping notes if confirmed.

## Output and approval

Return a ready-to-paste English listing description and exact character count. Show the complete five-row copy for user review and revise before moving to title generation. If source copy contains potentially inaccurate statements, flag them separately rather than silently asserting them.
