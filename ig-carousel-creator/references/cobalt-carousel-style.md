# Cobalt Carousel Style

Use this style for premium B2B editorial carousels: consulting, financial advisory, law, architecture, design studios, executive coaching, premium agencies, private wealth, case studies, service frameworks, industry observations, and methodology breakdowns.

## Output

Create a single self-contained `index.html` containing 10 stacked `1080px x 1350px` artboards and one "Export all 10 slides as JPEG" button. Use pure HTML/CSS plus Google Fonts and `html2canvas`. No React, no Tailwind, no build step.

## Non-Negotiables

- Base background is pure black: `#000000`.
- Cobalt `#1D4DFF` is the only accent color.
- Use photographic cobalt gradient image backgrounds, not CSS gradients.
- Use Inter Tight only, with restrained weights `300, 400, 500, 600`.
- Display headlines are light-weight, sentence case, never uppercase, never bold.
- Use editorial bracket notation: `[ 2026 ]`, `[ 01 ]`, `[ CASE · 04 ]`.
- Use small numerators in parentheses: `(01)`, `(02/10)`.
- Body copy sits in hard-aligned columns; use justified text on column slides.
- Include a small condensed uppercase brand wordmark on every slide.
- Default deck uses exactly 2 B&W editorial photo slides.
- No warm colors, emoji, text shadows, generic stock-photo energy, or startup-style gradients.

## Required Gradient Assets

Use these exact image URLs for gradient slides:

```css
.gradient-01 { background-image: url('https://playground.bravebrand.com/assets/prompt-media/cobalt-blue-01.webp'); }
.gradient-02 { background-image: url('https://playground.bravebrand.com/assets/prompt-media/cobalt-blue-02.webp'); }
.gradient-03 { background-image: url('https://playground.bravebrand.com/assets/prompt-media/cobalt-blue-03.webp'); }
.gradient-04 { background-image: url('https://playground.bravebrand.com/assets/prompt-media/cobalt-blue-04.webp'); }
```

Every gradient slide must use both `gradient-slide` and a `gradient-0X` class. Do not replace these with CSS `radial-gradient()` or AI-generated gradient substitutes.

## Color System

- Black: `#000000`
- White: `#FFFFFF`
- Soft white: `#E8E8EC`
- Grey chrome: `#6A6A70`
- Cobalt: `#1D4DFF`
- Deep cobalt: `#0020A8`
- Dark cobalt: `#000D4D`

## Type System

- Cover headline: Inter Tight 400, sentence case, `72-104px`.
- Section headline: Inter Tight 400, sentence case, `48-68px`.
- Body lead: Inter Tight 500, around `28px`.
- Body text: Inter Tight 400, around `22px`.
- Body column: Inter Tight 300 or 400, around `18px`, justified.
- Brand mark: Inter Tight 600, condensed uppercase, letterspaced.

Bold display type breaks this style. Keep it cool and architectural.

## Slide Grammar

Default 10-slide rhythm:

1. Cover: gradient-01, hook, case notation, read-on cue
2. Frame/thesis: gradient-02, main argument
3. Column text: gradient-03, justified problem explanation
4. Statement: gradient-02, large principle
5. Photo pivot: B&W editorial image with dark overlay
6. Service list: gradient-04, 3-5 numbered services or principles
7. Blue field: solid cobalt slide with black/deep-cobalt text
8. Photo pivot: B&W editorial image with caption or quote
9. List with stat: gradient-01, quantified proof
10. Closer: gradient-01, CTA and contact details

Use at least four gradient variants across the deck. Do not repeat the same variant twice in a row except intentional cover/closer bookending.

## Photography

Use only two photo slides by default. Treat images as B&W editorial:

```css
filter: grayscale(100%) contrast(1.05) brightness(0.85);
```

Recommended default URLs:

- Slide 05: `https://images.unsplash.com/photo-1551836022-d5d88e9218df?w=1400&h=1750&fit=crop`
- Slide 08: `https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=1400&h=1750&fit=crop`

Avoid handshakes, smiling-at-camera headshots, generic office interiors, and warm lifestyle imagery.

## Export Requirement

The export script must pre-inline remote gradient and photo assets before calling `html2canvas`; otherwise CSS background images can export as blank black. Include helpers equivalent to:

- `fetchAsDataURL`
- `getInlinedURL`
- `inlineGradients`
- `inlinePhotos`
- `ensureInlined`

The export click handler must call `await ensureInlined()` before the canvas loop. Keep `useCORS: true` and wrap export in `try/catch` with a clear error message.

## Copy Register

Use premium B2B language:

- Use: "practice", "system", "architecture", "review", "considered", "provisional", "structure", "align", "compound", "revisit", "discipline", "evidence", "engagement".
- Avoid: "hack", "secret", "unlock", "transform", "breakthrough", "10x", "supercharge", "game-changer", "revolutionise", "hustle", "crush", "dominate".

The cover must be a hook, not a topic label. Good patterns:

- `What most [audience] get wrong about [high-stakes decision].`
- `The [number] decisions that compound over [time].`
- `What's changing in [industry] in [year].`
- `The single failure mode that costs [audience] [outcome].`

## Technical Checklist

- Single `index.html`
- Embedded CSS and JS
- Google Fonts link for Inter Tight
- `html2canvas` CDN script
- Cobalt export button
- Asset pre-inlining before export
- Reusable bracket notation and numerators
- Brand wordmark on every slide
- Two B&W photo pivots
- Real case-study copy, no placeholders
- HTML comments label each slide template and gradient variant
