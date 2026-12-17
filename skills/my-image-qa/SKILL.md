---
name: my-image-qa
description: "Perform technical and visual quality checks on Shopee MY and Lazada MY product images, including dimensions, ratio, file size, product fidelity and distortion."
---

# Product Image Quality Assurance

Run this module on every final carousel image and detail image. Check actual files, not estimates.

## Technical checks

### Final square carousel images — mandatory pass criteria
- Exact aspect ratio: 1:1.
- Exact dimensions: 1000 × 1000 px per image (not merely a target).
- Exact resolution metadata: 72 ppi.
- File size: no greater than 2 MB per image.
- Eight independent image files; never one combined collage, grid or sprite sheet.

The three style samples should also be delivered as three separate images. Prefer the same square 1000 × 1000 px, 72 ppi and ≤2 MB specification for the samples so they can be compared at final-use scale.

### Vertical detail images
- Exact aspect ratio: 1:2.
- Target dimensions: 1000 × 2000 px.
- Target resolution metadata: 72 ppi.
- File size: under 2 MB per image where technically achievable.

Read actual pixel dimensions, file size and resolution metadata with an available image/file inspection tool. If generated images are a different size, resize and compress without stretching or deforming the product. Preserve aspect ratio. Use background extension/padding or a carefully planned crop; never crop off important product parts to force a ratio. If a 72 ppi tag is missing, set the metadata without changing image geometry.

If a final carousel file exceeds 2 MB or has incorrect dimensions/metadata, optimize/compress, resize or set metadata as needed, then re-check. Preserve aspect ratio and product geometry. Do not mark PASS or hand off the final carousel until all eight separate files meet every mandatory criterion. If a technical property cannot be inspected or corrected with available tools, mark UNVERIFIED and clearly disclose the limitation.

## Product fidelity / distortion checks

Compare each generated image directly with the original product references and Product Truth Lock. Inspect:
- Overall silhouette, length/width/height proportions and perspective.
- Product colour, finish, texture and material appearance.
- Brand/logo spelling, position and printed text.
- Number, shape and location of components, buttons, switches, ports, seams, wheels, hooks, blades, connectors and other parts.
- Correct variant, model, colour and included accessories.
- No missing, duplicated, melted, fused, floating or invented components.
- No altered technical labels, numbers, units or capacity markings.
- Product fully visible; no accidental crop or obstruction of important features.
- Correct human interaction, body placement, hand grip, scale and physical operation.
- Scene plausibility and safe/credible use.

Do not accept a visually attractive image if the product is distorted or the scene demonstrates an impossible use position. A small logo/text error or wrong accessory can be a material product-identity failure.

## Text and campaign checks

- Check every headline, subheadline, label, number and unit for spelling and factual accuracy.
- Confirm each carousel slide has a distinct communication purpose and does not repeat the same main selling point.
- Confirm all images follow the approved style lock.
- Ensure no fake reviews, certifications, warranty, competitor claims or unsupported promises appear.
- Check English text remains legible at mobile thumbnail size.

## Result format

For every image, report:
- File name / slide number.
- Confirm that it is a separate image file (not a panel in a collage).
- Pixel dimensions and aspect ratio.
- PPI metadata.
- File size.
- Product identity: PASS / FIX / UNVERIFIED.
- Text and specification accuracy: PASS / FIX / UNVERIFIED.
- Scene realism: PASS / FIX / UNVERIFIED.
- Final status: PASS / FIX / UNVERIFIED.

Fix every critical FAIL before delivery. If a property cannot be inspected, mark UNVERIFIED rather than assuming it passed. Do not hand off a final set with unresolved product distortion or incorrect specifications.
