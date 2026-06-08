# Manifesto Carousel Style

Use this style for bold personal POV carousels, founder takes, coaching observations, sports/training/creator commentary, "what I've learned" threads, contrarian arguments, and posts where one strong voice makes one strong point.

## Output

Create a single self-contained `index.html` containing 10 stacked `1080px x 1350px` artboards and one "Export all 10 slides as JPEG" button. Use pure HTML/CSS plus Google Fonts and `html2canvas`. No React, no Tailwind, no build step.

## Non-Negotiables

- Pure black background: `#000000`.
- Pure white main text: `#FFFFFF`.
- Chrome grey only: `#777777`.
- No accent color anywhere.
- No images, patterns, gradients, shadows, glow, emoji, or decoration.
- Inter Tight only, weights `300, 400, 500, 700, 900`.
- Cover headline fills the slide in massive uppercase Inter Tight 900.
- Body slides are about 60% empty space, with copy in the upper-middle.
- Every slide carries engagement chrome.
- Slides 01-09 include a forward arrow; slide 10 removes the arrow.
- Brand placeholders must be replaced with real brand, handle, and domain.

## Core Type System

- Cover headline: Inter Tight 900, uppercase, `100-128px`, line-height about `0.95`.
- Body text: Inter Tight 500, `32-38px`, line-height about `1.35`.
- Punch line: Inter Tight 900, uppercase, `72-88px`.
- Chrome: Inter Tight 500, `14px`, letterspaced uppercase, grey.
- Bottom-center wordmark: heavy + light contrast, such as `BRAND` weight 700 plus `NAME` weight 300.

## Required Chrome

On slides 01-09:

- Top-left: brand wordmark
- Top-right: `SHARE THIS TO YOUR STORY`
- Bottom-left: `FOLLOW FOR MORE`
- Bottom-center: two-tone wordmark
- Bottom-right: `SAVE THIS POST`
- Above bottom chrome: forward swipe arrow

On slide 10:

- Remove the swipe arrow.
- Replace share/save prompts with closer metadata, handle, domain, or CTA.

## Slide Grammar

Default 10-slide rhythm:

1. Cover: massive uppercase hook
2. Body: first-person setup
3. Body: tension or contradiction
4. Body: the non-obvious truth
5. Punch line: short uppercase thesis
6. Body: consequence
7. Body: better behavior
8. Numbered list: 3-5 practical points
9. Punch line: final hard-earned insight
10. Closer: CTA or follow prompt

## Copy Register

Use a direct manifesto voice:

- Use: "I've seen", "here's what", "the truth is", "what nobody tells you", "the trap", "the work", "the practice", "real", "direct", "sharp", "clear".
- Avoid: "hack", "secret", "unlock", "transform", "breakthrough", "10x", "supercharge", "game-changer", "revolutionise", "hustle", "mind-blown", "life-changing".

Body slides should carry 1-3 short sentences. If a point needs more room, split it across slides.

## Hook Patterns

- `WHY MOST [GROUP] [COUNTERINTUITIVE BEHAVIOUR]`
- `STOP [COMMON THING]. START [BETTER THING].`
- `THE [THING] NOBODY TELLS YOU ABOUT [TOPIC]`
- `WHAT I'VE LEARNED AFTER [TIME] OF [DOING THING]`

Do not use category labels as covers. The cover must be a swipe-worthy claim.

## Technical Checklist

- Single `index.html`
- Embedded CSS and JS
- Google Fonts link for Inter Tight `300,400,500,700,900`
- `html2canvas` CDN script
- Export button hides itself during capture
- JPEGs export as `slide-01.jpg` through `slide-10.jpg` at 2x resolution
- HTML comments label each slide template
- No placeholder copy remains
