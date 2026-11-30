# Agensi submission fields

Prepared from the supplied upload form. This file is copy-ready listing content, not evidence that the listing has been submitted. Price: USD 4.99, one-time purchase, interpreting the owner's reply to the USD example. Tool usage charges are separate.

## Step 1: Skill ZIP and tools

| Field | Value |
| --- | --- |
| ZIP | `art-deco-vintage-style-travel-poster.zip` |
| Package entrypoint | `art-deco-vintage-style-travel-poster/SKILL.md` |
| Tool category | Image |
| Rendering requirement | An image-generation/editing tool that accepts a reference image |
| Agensi tool selection | Select a verified reference-image-capable tool available in the account. Google: Gemini 3 Pro Image (Nano Banana Pro) is a candidate shown in the supplied form; integration is untested. Do not claim it has been tested. |
| Other tools | No video, voice, music, SEO, lead-generation, or market-data tools required. |

Do not list Codex's built-in image tool as an Agensi integration unless the platform actually exposes it. This package contains provider-neutral instructions, not an Agensi-specific API integration.

## Step 2: Skill details

### Skill Name

Art Deco Vintage Style Travel Poster

### Summary

Turn your photo into a vintage screen-print travel poster with a 50/50 photo-and-illustration layout or illustration-only design. Choose dimensions, add your own copy, or generate short English text automatically.

### Full Description

Create a coordinated travel poster from a photo without rebuilding the art direction from scratch. This skill gives your agent a detailed visual specification for translating recognizable scenery into simplified silhouettes, flat color blocks, dark handmade outlines, restrained typography, and generous white space.

By default, the poster is portrait 2:3, with photography in the upper half and a vintage screen-print illustration in the lower half. Both panels depict the same subject. For an illustration-only design, turn off the photographic panel while keeping the reference-derived shapes and palette.

**What you can customize**

- Size: pixel dimensions, aspect ratio, or paper size and orientation.
- Photo inclusion: a two-panel comparison or an illustration-only poster.
- Copy: provide your title and supporting line, let the agent generate short English copy, or request no text.

**What is included**

- A reusable English `SKILL.md` operating specification.
- Ready-to-use invocation examples and a parameter guide.
- Quality checks for composition, reference fidelity, whitespace, typography, and color treatment.
- A real generated example with candid output limitations.

**Who it is for**

Travel creators, photographers, design enthusiasts, and anyone exploring a consistent poster treatment for reference photos.

**Before you buy**

This is an instruction package. Rendering requires a compatible agent and an image tool that accepts reference images. Image-tool fees, where applicable, are separate from the skill price. Exact dimensions, a pixel-perfect split, flawless lettering, and exact photo preservation are design targets rather than guaranteed model outputs. The agent is instructed to inspect results and disclose remaining deviations. No location identification or image-rights clearance is included.

### Logo

Optional: not supplied. Do not use the rectangular sample poster as a claimed 512 x 512 logo.

### Screenshots

Cover screenshot: `examples/winter-stillness.png` (1024 x 1536 px). Caption: "Real generated example: photography above, vintage illustration below. Output size and fidelity depend on the image tool."

Only one screenshot is supplied. Do not imply that optional variants were generated or tested.

### Demo video

Optional: leave blank. No demo video was produced.

## Step 3: See it in action

### The request

Attach a photo of a snow-covered traditional palace courtyard, then send:

```text
Use $art-deco-vintage-style-travel-poster with the uploaded photo.
Size: 1200 x 1800 px
Include original photo: Yes
Text: Auto
```

### The result

The following is the complete demonstrated deliverable, with its observed limitations. Upload the actual example image into the listing; a relative Markdown path by itself will not upload an asset.

#### Winter Stillness

A portrait poster combining a photographic interpretation of the snowy courtyard in the upper panel with a simplified vintage screen-print illustration below. The lower composition uses a white background, dark outlines, snow-white roof shapes, muted golden ochre, red pillars, gray terraces, and green accents derived from the reference. Its artwork is weighted toward the right, with the copy placed in the left-side white space.

![Winter Stillness: complete generated poster](../examples/winter-stillness.png)

**Poster copy**

```text
WINTER
STILLNESS
Snow over quiet courtyards
```

| Setting | Requested | Delivered |
| --- | --- | --- |
| Orientation | Portrait | Portrait |
| Dimensions | 1200 x 1800 px | 1024 x 1536 px |
| Photo included | Yes | Photographic upper panel present |
| Composition | Exact 50/50 | Visually close to equal; not independently verified at pixel level |
| Text | Auto | Two-line English title and one supporting line |
| Rendering tool | Available image tool | Codex built-in image generation |

The original request's exact pixel dimensions were not achieved. Generative framing can change details, so the upper panel should not be represented as a pixel-identical copy of the reference. Review the file at its actual size before printing or publishing. For a future variant, specify illustration-only output, supply your own wording, or explicitly request no text. Further edits require another image-tool run and may incur provider charges.

## Step 4: Compatibility

**Compatibility Note**

English SKILL.md instructions for compatible agents. Image output requires reference-image-capable generation/editing. Tested in a Codex session; other agents and Agensi image integrations are untested. No bundled runtime or API key required by the skill itself.

Instruction portability is not a claim of tested rendering support across Claude Code, Cursor, Copilot, Gemini CLI, or every SKILL.md host. Use each host's supported invocation and installation mechanism.

## Step 5: Pricing

| Field | Value |
| --- | --- |
| Pricing model | One-time |
| Amount | 4.99 |
| Currency | USD |
| Tool usage charges | Separate; do not describe image generation as unlimited or included |

## Tags, categories, and use cases

Suggested tags: `travel-poster`, `screen-print`, `vintage`, `photo-to-illustration`, `graphic-design`, `image-generation`, `custom-typography`.

Suggested categories: Design; Image Generation; Photography. Select the closest options actually available in the form.

Use cases: travel-photo posters; personal photography keepsakes; editorial mood exploration; coordinated destination imagery; illustration studies from reference photos.

## Permissions

| Form field | Value |
| --- | --- |
| Requires | A SKILL.md-compatible AI agent with image-input support |
| Requires | A reference-image-capable image generation/editing tool for rendered posters |
| Optional | File output access for saving generated images and prompts |
| Note for buyers | No scripts or packages to install. Rendering needs a compatible image tool; provider access and usage charges may apply. Without one, the skill can provide a complete generation prompt only. |
| Nothing to install | No additional software package; do not imply that no image tool is required |
| Read Files | Yes: the selected reference image and skill instructions |
| Write Files | Yes when saving posters or prompts |
| Terminal / Shell | Not required by this skill |
| Browser | Not required |
| Network Access | Used by the selected hosted image tool; direct unrestricted network access is not required by the instructions |
| Environment Variables | Not required by this skill |
| Accounts/services | Only the image service actually selected for rendering; no GitHub, email, social, or cloud-drive connection required |
| Other tool domain | Leave blank until an actual integration is selected; do not invent an endpoint |
| File scopes | Selected input image only; `outputs/*.png`; `outputs/*.jpg`; `outputs/*.webp`; `outputs/*.txt` (adjust to the user's chosen output folder) |
| Notes | The agent reads the chosen reference, sends it to the selected image tool for generation, and saves the result if requested. No unrelated files or background account access are needed. |

## Extra details

Language: English instructions and default generated copy; user-supplied copy retains its language.

Package type: instruction-only skill with optional host UI metadata, documentation, and a real example image.

Support scope: parameter usage and documented visual workflow. No guaranteed printing service, model availability, exact pixel fidelity, or provider pricing. The repository owner selected the MIT License. Preserve the license notice in distributions. The one-time marketplace price does not restrict permissions granted under MIT; reference-image rights and provider terms remain separate.

## FAQ

**Do I have to supply a photo?**
Yes. Both composition modes use the photo as the reference for recognizable subject matter and palette.

**Can I remove the original photo from the finished poster?**
Yes. Set `Include original photo: No`. The output uses the illustration layout across the entire canvas while retaining its left-side negative space.

**What happens if I do not provide text?**
The agent generates a short English title on two lines and one supporting line. To suppress text, explicitly use `Text: None`.

**Can I supply my own wording?**
Yes. Provide a title and supporting line. The agent preserves the wording and language; it may adjust line breaks. If the text is too long, it should ask before shortening it.

**Will I always receive the exact size I request?**
No. The skill requests your dimensions and tells the agent to verify the actual output. Some image tools only return supported sizes. The included real example returned 1024 x 1536 px for a 1200 x 1800 px request.

**Does the purchase include image-generation credits?**
No. The skill price covers the instruction package. Any image-tool usage charges are separate and governed by the host or provider.

**Is every compatible agent tested?**
No. The included example was produced in Codex. Other hosts need a suitable image tool and have not been validated for this package.

**What happens if an image tool fails?**
The agent should disclose the failure and preserve any existing result, without claiming a successful refinement or silently switching to another paid service.

## Submission readiness

- ZIP contains a valid `SKILL.md`; package must remain below 50 MB.
- Name and summary fit the supplied 60- and 300-character limits.
- Upload the example image as the screenshot and demo asset; do not paste local filesystem paths into a public listing.
- Logo and demo video are optional and intentionally not supplied.
- Verify the chosen Agensi image integration and its actual permissions before claiming provider-specific compatibility.
- Pricing is one-time USD 4.99. Publication and marketplace review are separate from uploading this repository to GitHub.
