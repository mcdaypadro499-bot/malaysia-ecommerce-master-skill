# Malaysia E-Commerce Master Skill

A Malaysia-first, product-faithful workflow for Shopee MY and Lazada MY sellers.

This repository combines original marketplace-specific operating rules with reusable image-workflow patterns. It covers:

1. Product title generation for Shopee and Lazada.
2. Main-image planning and generation prompts.
3. Eight-image carousel planning and generation prompts.
4. Vertical product-detail image planning.
5. Listing description / five-row product copy.

## Design priorities

- Preserve the real product: shape, proportions, colour, logo, parts, accessories and packaging must match the supplied references.
- Use only confirmed product facts. Never invent specifications, certifications, safety claims, performance claims, customer reviews or package contents.
- Localize publishable copy for Malaysia: English first, with relevant Malay and Chinese search terms where the marketplace/title rules call for them.
- Keep image sets coherent in visual style but give every image a distinct communication purpose.
- Review the final image at full size and thumbnail size before delivery.

## Quick start

Read the root [SKILL.md](SKILL.md) for the complete workflow. Individual modules are in `skills/`:

- `my-title-generator`
- `my-main-image`
- `my-8-image-carousel`
- `my-detail-page`
- `my-listing-copy`

Malaysia-specific limits and templates are in `references/` and `templates/`.

## Upstream image-workflow reference

This project references and vendors selected MIT-licensed patterns from [xianyu110/ecommerce-image-skills](https://github.com/xianyu110/ecommerce-image-skills), especially its product-identity lock, scene planning, image-set orchestration and long-image workflow. The upstream license and attribution are retained under `third_party/ecommerce-image-skills/`.

Other repositories were reviewed for capability ideas. Repositories with proprietary or unclear licensing are not copied into this project.

## Scope

This is an agent skill/template repository, not a direct Shopee or Lazada API integration. The agent should use its available image-generation capability; if image generation is unavailable, it should return production-ready prompts and an asset plan rather than claim an image was generated.
