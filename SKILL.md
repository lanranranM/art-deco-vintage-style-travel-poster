---
name: art-deco-vintage-style-travel-poster
description: Create vintage screen-print travel posters from uploaded photos with configurable dimensions, optional inclusion of the original photo, and optional custom text. Default to a portrait poster split exactly 50/50 between photography and illustration; also support illustration-only output and automatically generated English copy. Use for Art Deco Vintage Style Travel Poster creation, prompt writing, or revision, not generic vintage photo filters.
---

# Art Deco Vintage Style Travel Poster

Use an uploaded photo to create either a split photography-and-screen-print poster or an illustration-only poster. The name "Art Deco" does not authorize gold ornament, sunburst rays, symmetrical borders, or other additions that conflict with the visual specification.

The visual specification below is a faithful English translation of the user's authoritative Chinese prompt. Preserve its meaning and every constraint. Invocation parameters override only the corresponding requirements as described below; all other constraints remain in force. Subsequent explicit user changes take precedence. Keep this skill's documentation, default invocation prompt, invocation examples, and generated image-tool prompts in English. Preserve the language of user-supplied poster copy.

## Invocation parameters

Accept natural-language parameters without requiring a fixed syntax. Apply defaults to omitted parameters without asking the user to fill them in.

| Parameter | Accepted input | Default |
| --- | --- | --- |
| Poster size | Pixel width x height, such as 1200 x 1800 px; aspect ratio, such as 2:3; or paper size and orientation, such as A3 portrait | Portrait, 2:3 aspect ratio. Choose a tool-supported pixel size and disclose the actual output dimensions. |
| Include original photo | Yes/no, include photo, or illustration only | Yes: photography in the top half and illustration in the bottom half, each exactly 50% of the total canvas. |
| Text | Custom copy, or separate title and supporting line; an explicit request for no text | Omitted, empty, or "auto": generate a short English title on two lines and one small supporting line based on the image. |

- Size always refers to the entire finished poster, not an individual panel. An explicitly requested landscape or square size overrides the portrait default. When including the photo, retain a top/bottom split rather than switching to a left/right layout.
- For physical dimensions without a specified pixel density, use 300 ppi as the print-export target and disclose this assumption. Changing resolution metadata alone does not create sufficient image detail. If the tool cannot produce the exact requested dimensions, report the actual dimensions and limitation rather than claiming compliance.
- "Do not include the original photo" means omit the photographic panel from the finished poster. The original photo is still required as the reference for subject matter and palette; this is not reference-free generation.
- Preserve supplied copy, spelling, capitalization, and language. Line breaks may change for layout; do not automatically translate or rewrite the wording. When only a title is supplied, automatically generate the missing supporting line unless the user prohibits additions. Present complete supplied copy as written, aiming for a two-line title and a one-line supporting description. If it cannot fit reasonably within the limited text area, ask whether shortening is acceptable; do not silently remove words or fill the negative space with paragraphs.
- An explicit "no text" request suppresses all copy while retaining the left-side negative space. No text is different from omitted text.

## Reference input and composition modes

Inspect the uploaded or explicitly selected reference image first. Identify the subject's identity, structure, pose, principal spatial layers, dominant colors, secondary colors, and background neutrals. If no accessible reference is available, ask the user to upload it; do not invent observations.

### Include original photo: default

For a canvas of width W and height H, the photographic panel occupies the full width and H/2 height at the top; the illustration panel occupies the full width and H/2 height at the bottom. Place the boundary at exactly 50% of total height. Do not add a gutter, title strip, or border that consumes panel height. Choose an even pixel height. If the user specifies an odd pixel height, explain that an exact whole-pixel split is impossible and confirm an acceptable adjacent even height rather than silently changing exact dimensions.

Both panels depict the same subject. Preserve identity, structure, pose, and photographic realism in the upper panel, with only subtle color grading. Background extension is allowed; stretching or distorting the subject is not. No text appears in the photographic panel. The specification's full white canvas applies only within the lower panel in this mode.

### Exclude original photo: illustration only

Remove the photographic panel and the 50/50 split. Apply the original lower-panel illustration layout to the entire target canvas: white background, substantial left-side negative space for text, a bounded illustration area weighted toward the right and extending downward, and a continuous band of horizontally layered contours along the bottom.

Do not leave an empty upper half. Do not spread the artwork across the entire canvas or into the reserved left-side negative space. Preserve all remaining constraints on shapes, outlines, palette, textures, and prohibited additions.

Generate the poster by default. If the user requests only a prompt, a style explanation, or a specification revision, provide that text without generating an image.

## Authoritative visual specification: English translation

This specification describes the default split composition. Before generation, resolve it into one consistent prompt for the selected parameters. For illustration-only mode, remove the photography and equal-split requirements and apply the lower-panel layout to the whole canvas. Custom copy replaces automatic copy generation; no-text mode removes typography while retaining negative space. Do not send contradictory mode instructions to the image tool.

**Prompt:** Create a poster from the uploaded image using a two-part composition. The upper and lower sections must have a strict 1:1 ratio, each occupying exactly 50% of the image.

**Upper half:** Preserve the original subject's identity, structure, pose, realistic texture, natural lighting and shadows, and overall color atmosphere. Apply only subtle, refined color grading for an art-magazine and exhibition-image quality. Extend the background if needed to fit the format; do not stretch, distort, or alter the subject. Include no text whatsoever.

**Lower half:** Reconstruct the uploaded reference as a flat illustration in the style of a vintage screen-printed poster. Highly simplify the uploaded content into a few recognizable major silhouettes, principal layers, and limited internal markings. Preserve its core meaning and necessary spatial layering, but remove original surface details, realistic materials, and complex backgrounds, allowing graphic composition to take over.

Use a white canvas throughout this section, with a large area of negative space for text on the left and an illustration window in the remaining area. Place the visual center of gravity toward the right and extend the composition downward. Along the bottom, create a supporting band of continuous, horizontally layered contours. Do not expand the illustration across the entire canvas or fill the reserved negative space.

Establish the principal contours with black or dark, medium-weight, continuous outlines. Give the lines a slightly uneven, handmade character. Retain only a few internal dividing lines and symbolic texture marks. Use rounded, simplified, flat proportions; avoid realistic perspective, fine rendering, and sophisticated decorative embellishment.

Extract the dominant colors, secondary colors, and background neutrals from the uploaded image. Preserve their warm/cool balance, lightness, saturation, and relationships among distinct hues. Use a limited set of flat color blocks to convey recognition and visual rhythm. Prohibit gradients, volumetric lighting, photographic textures, and complex shadows.

Do not add unrelated suns, moons, circular decorations, people, or buildings.

Generate short English copy based on the meaning of the uploaded content. On the left, use two lines of large, thin, condensed sans-serif lettering plus one small supporting line. Keep font weight light, contrast restrained, and the text footprint limited. Do not turn the copy into a prominent headline or a long paragraph.

Avoid photorealistic imagery, three-dimensional rendering, dense detail, complex textures, symmetrical infographics, heavy typography, full-canvas color fills, and unrelated background objects in the illustration section.

## Execution guidance

1. Resolve the output size, photo-inclusion mode, and copy source. Use the available image editing or generation tool with the original photo as a reference, following its reference-image input rules. If no suitable tool is available, state that only a complete prompt can be provided; do not claim to have generated an image.
2. Send an English prompt containing the selected mode's geometry, every applicable visual constraint, the observed subject and palette, and the final poster copy. Do not replace detailed requirements with generic style labels. Preserve supplied poster text verbatim even when its language is not English.
3. Confine realistic materials, natural light and shadows, and photographic appearance to the photographic panel. The illustration area must not use photorealism, gradients, volumetric lighting, complex shadows, or a photo-filter treatment. In illustration-only mode, these restrictions apply to the entire finished poster.
4. Place text, when enabled, within the left-side negative space of the illustration area. Automatically generated copy consists of a short English title on two lines and one supporting line. Do not assert unverified locations, identities, brands, or dates as facts. Use thin, condensed sans-serif lettering with light weight and restrained contrast. The title is large only relative to the supporting line; it must not overwhelm the artwork. Follow the custom-text rules when copy is supplied. Keep the photographic panel entirely free of text.
5. Preserve the reference image's color relationships. Do not automatically impose brown/yellow tones, faded colors, or low saturation as a generic vintage filter. Convey screen printing through limited flat colors, slightly uneven continuous outlines, and sparse symbolic texture marks. Do not add dense grain, distressed grime, or elaborate ornament.
6. The prohibition on unrelated suns, moons, circular decorations, people, or buildings excludes extraneous additions; it does not require removing people or buildings that are the original image's core subject. Derive the lower supporting band from the reference's meaning and forms rather than inventing mountains, rivers, streets, or scenery.

## Review before delivery

Inspect the actual result against the selected parameters:

- Confirm the final size and orientation. If exact dimensions are unavailable or unsupported, report the actual values or limitation. Do not describe a visual approximation as pixel-level verification.
- With a photo: verify a centered boundary, full-width panels each H/2 high, preserved subject identity, structure, pose, and realism, no distortion, and no text in the photographic panel. Without a photo: verify that no photographic panel or residual split structure remains.
- Confirm a white illustration background, substantial intact left-side negative space, a bounded illustration weighted rightward and extending downward, and continuous horizontally layered supporting contours at the bottom. The illustration must not cover the entire canvas. The ban on full-canvas color fills does not prohibit the white background.
- Confirm a few recognizable major silhouettes, necessary spatial layers, and limited internal markings; medium-weight continuous dark outlines with slight handmade unevenness; and rounded, simplified, flat shapes. Reject realistic perspective, fine rendering, and sophisticated decorative embellishment.
- Confirm that the limited palette comes from the reference and preserves warm/cool balance, lightness, saturation, and relationships among distinct hues. Reject gradients, volumetric lighting, realistic materials, complex shadows or backgrounds, dense detail, complex textures, symmetrical infographics, and three-dimensional rendering in the illustration area.
- Confirm two title lines and one supporting line for automatic English copy; accurate reproduction of custom copy; and no lettering in no-text mode. Typography must remain thin, condensed, light in weight, restrained in contrast, and limited in area. Reject heavy fonts, prominent headlines, long paragraphs, and unrelated additions.

Edit specific failures and inspect again without sacrificing subject fidelity or negative space. If tool limitations leave any requirement unmet, disclose the remaining issue rather than claiming full compliance. Deliver the image or an accessible file, briefly stating actual dimensions and whether the original photo is included. For prompt-only requests, deliver the complete English prompt resolved for the selected parameters, preserving any supplied poster copy in its original language.

## Invocation examples

```text
Use $art-deco-vintage-style-travel-poster to create a poster from the uploaded photo.
Size: 1200 x 1800 px
Include original photo: Yes
Text: Auto
```

```text
Use $art-deco-vintage-style-travel-poster to create a poster from the uploaded photo.
Size: A3 portrait
Include original photo: No
Title: QUIET HARBOR
Supporting line: A moment by the sea
```

```text
Use $art-deco-vintage-style-travel-poster to create an illustration-only poster from the uploaded photo.
Aspect ratio: 3:4
Text: None. Do not include any lettering.
```

```text
Use $art-deco-vintage-style-travel-poster with the uploaded photo and default settings. Generate the text automatically.
```

## Supporting documentation

For installation, tool integration, file permissions, and troubleshooting, see [Usage and tool instructions](docs/INSTRUCTIONS.md). For marketplace publishing only, see [Agensi submission fields](docs/AGENSI-LISTING.md); do not load marketplace copy for ordinary poster generation.

Use only an image tool actually exposed by the current host. Do not invent provider endpoints or silently switch to a paid API after a tool failure. Reading the selected image and writing the requested output are sufficient file permissions; do not scan unrelated images.
