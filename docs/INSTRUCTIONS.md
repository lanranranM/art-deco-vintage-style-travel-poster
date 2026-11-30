# Usage and tool instructions

## Workflow

1. Attach a photo and invoke the skill. Resolve size, photo inclusion, and text from the request; use documented defaults for omissions.
2. Inspect the reference. Describe only observable content; do not invent a destination, identity, or brand.
3. Build one English generation prompt from the complete applicable constraints in `SKILL.md`. Preserve custom poster copy in its original language.
4. Pass the reference image to an available image editing/generation tool. Use its actual supported input schema; no provider API, endpoint, or model is hard-coded by this skill.
5. Inspect the result for geometry, source fidelity, whitespace, flat colors, typography, and unrelated additions. Correct specific issues when the tool is available. Do not silently switch to a paid API or an alternative provider after failures.
6. Deliver the image, actual dimensions, and any remaining limitations. If generation is unavailable, deliver the complete prompt and clearly label it prompt-only. Do not claim an image was created.

## Examples

### Defaults

```text
Use $art-deco-vintage-style-travel-poster with the uploaded photo and default settings.
```

### Illustration only with custom copy

```text
Use $art-deco-vintage-style-travel-poster with the uploaded photo.
Size: A3 portrait
Include original photo: No
Title: QUIET HARBOR
Supporting line: A moment by the sea
```

### No text

```text
Use $art-deco-vintage-style-travel-poster with the uploaded photo.
Aspect ratio: 3:4
Include original photo: No
Text: None. Do not include any lettering.
```

## Image tool integration

The instruction format is portable; rendering support depends on the host agent and its connected tools. The built-in Codex image tool has been used in the example session. Other agents and image services have not been tested for this package.

For Agensi, select a reference-image-capable image generation/editing tool that is actually available in the publishing account. The pasted form lists Google: Gemini 3 Pro Image (Nano Banana Pro), but this package has not been tested against that integration. Verify reference-image support and run the example before claiming provider-specific compatibility. Do not select video, voice, music, search, or data tools: the skill does not require them. Tool availability and usage charges are controlled by the host/service, not this instruction package.

## Files and privacy

Read only the user-selected image and skill instructions. Save generated posters and optional prompts only to the chosen output folder. Do not scan unrelated files or upload a user's entire image library. Sending the selected reference to a connected image tool is part of generation; follow the host's authorization controls. Do not publish outputs or source images to GitHub, social platforms, or marketplaces unless the user requests publication.

## Quality review

Verify actual dimensions from image metadata when available. Check the split at half the total height rather than judging solely by appearance. A 1024 x 1536 result is not a 1200 x 1800 result. Metadata changes alone do not increase image detail. A visually similar upper panel is not proof that every source pixel or object was preserved.

The lower illustration must have white space on the left, an illustration area weighted to the right, and layered supporting contours below. Look specifically for accidental gradients, overly detailed foliage or architecture, heavy type, invented ornaments, and large colored backgrounds. Report any unresolved deviation.
