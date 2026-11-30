# Art Deco Vintage Style Travel Poster

Turn a reference photo into a portrait poster pairing photography with a vintage screen-print illustration, or choose an illustration-only layout. Customize size and copy, or let the agent write a short English title and supporting line.

![Example poster: Winter Stillness](examples/winter-stillness.png)

This is an instruction-based skill, not an image-generation model or a guaranteed pixel-perfect renderer. Its visual language is defined in `SKILL.md`: simplified silhouettes, restrained typography, a limited reference-derived palette, white negative space, and dark handmade outlines. The name does not imply ornate Art Deco decoration.

## Quick start

Install the skill folder in your agent's supported personal or project skill location. For this Codex desktop setup, the installed copy lives at `~/.codex/skills/art-deco-vintage-style-travel-poster/`. Other hosts may use a different location; follow their local skill installation instructions. Keep `SKILL.md` at the root of the skill folder.

Attach a reference photo, then send:

```text
Use $art-deco-vintage-style-travel-poster with the uploaded photo.
Size: 1200 x 1800 px
Include original photo: Yes
Text: Auto
```

The `$skill-name` syntax is the Codex invocation shown here. In other compatible agents, use their skill selector or supported invocation syntax.

## Parameters

| Input | Default | Options |
| --- | --- | --- |
| Poster size | Portrait 2:3; tool-supported resolution | Pixels, aspect ratio, or paper size and orientation |
| Include original photo | Yes | Yes: top photo / bottom illustration, exactly equal target areas. No: illustration-only composition. |
| Text | Auto-generated English copy | Custom title and supporting line; or explicit no text |

Omitted text is automatically generated. `Text: None` explicitly suppresses lettering. Illustration-only output still requires a reference photo and retains substantial left-side white space.

## Requirements and permissions

- A compatible agent that can read `SKILL.md` and inspect the reference image.
- An image-generation/editing tool that accepts reference images for rendered output. Without one, the skill provides a prompt only and discloses that limitation.
- Access to the selected input image and the chosen output folder.

No bundled scripts, package installation, browser access, GitHub account, credentials, or environment variables are required for the skill itself. A chosen image service may have separate account, billing, network, or authorization requirements. The reference image is processed by that service when generation runs.

## Output and limitations

Deliver one poster and disclose actual output dimensions and any unresolved constraints. The design target is an exact 50/50 split when the photo is included. Generative tools can miss exact sizes, panel boundaries, text, reference fidelity, or flat-color requirements; inspect the actual result before printing or publishing.

The included real session example was generated with Codex's built-in image tool. It returned 1024 x 1536 px for a 1200 x 1800 px request. The split was visually close to equal, not independently verified to the pixel. It is a demonstration, not a promise of exact reproduction.

## Documentation

- [Complete operating specification](SKILL.md)
- [Usage and tool instructions](docs/INSTRUCTIONS.md)
- [Agensi listing fields and submission checklist](docs/AGENSI-LISTING.md)

The distribution ZIP contains the skill and supporting documentation. The skill is distributed under the [MIT License](LICENSE), as selected by the repository owner. The USD 4.99 marketplace offering does not revoke the permissions granted by that license. Users remain responsible for rights to their reference images and any image-provider terms.
