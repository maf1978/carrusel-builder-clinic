# JSON Reference Prompting

Use this structure when reverse-engineering a reference image into a reusable image-generation prompt.

Respond with:

1. `Analysis`: 3-5 sentences explaining the visual decisions.
2. `JSON Prompt`: valid JSON the user can paste into an image tool.
3. `Tweaks`: 1-3 concrete variations.

Schema:

```json
{
  "prompt": {
    "scene": {
      "description": "Dense paragraph covering subject, action, setting, mood, dominant palette, and every typography/UI element with exact text.",
      "subject": "Primary subject with specific physical details.",
      "setting": "Location, environment, context.",
      "action": "What is happening, or static with description."
    },
    "style": {
      "primary": "photorealistic | cinematic | editorial | illustrated | described style",
      "rendering_quality": "hyperrealistic | detailed | commercial finish",
      "surface_textures": "Dominant texture treatment.",
      "lighting": "Specific direction, quality, color temperature, and interaction with subject."
    },
    "technical": {
      "camera": {
        "focal_length": "exact mm",
        "aperture": "exact f-stop",
        "depth_of_field": "shallow | moderate | deep with description",
        "angle": "eye level | low | overhead | three-quarter overhead | specific"
      },
      "resolution": "ultra high definition, print-quality text rendering",
      "rendering": "Finish quality, grain character, post-processing look"
    },
    "composition": {
      "perspective": "Perspective type and depth layering.",
      "framing": "Rule of thirds | centered | split layout | described frame.",
      "subject_placement": "Precise positioning and visual weight.",
      "ui_elements": "Exact text for every visible text element, with font style, weight, color, alignment, and position."
    },
    "quality": {
      "include": ["8-12 positive keywords specific to the image"],
      "avoid": ["6-10 failure modes specific to the image"],
      "reference_standard": "Photographers, magazines, films, or studios that match the visual language."
    }
  }
}
```

Rules:

- Validate JSON formatting. No trailing commas.
- Omit irrelevant material fields instead of adding filler.
- Include hex codes when color matters.
- Reproduce visible text character-for-character.
- For multi-slide carousels, generate one JSON prompt per slide and keep brand language, layout system, and typography consistent.
- For edits, output the full updated JSON, not a diff.
