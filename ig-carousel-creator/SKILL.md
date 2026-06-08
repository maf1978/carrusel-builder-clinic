---
name: ig-carousel-creator
description: Create reference-first Instagram carousel systems, content strategy, slide copy, image-generation prompts, and QA workflows. Use when Codex needs to plan, write, improve, prompt, refine, or audit IG carousel slides, especially 4:5 carousels made from sharp hooks, audience gaps, content engines, captions, CTAs, follow-up angles, references, and a locked visual anchor.
---

# IG Carousel Creator

## Core Rule

Build the carousel from a locked content chain first, then a locked visual anchor. The words do the strategic work: hook earns the swipe, pain earns attention, insight earns the save, proof earns belief, CTA earns action.

Use the image generator only after the slide copy, micro-hooks, reference roles, and visual rules are explicit.

## Content Intelligence Layer

Use the imported content skills in [content-skills-index.md](references/content-skills-index.md) as modular thinking tools. Load only the specific skill reference needed for the user request.

Recommended sequence for a high-performing carousel:

1. **Goal Lock**: clarify what this carousel is supposed to do: saves, conversion, engagement, authority, lead capture, or follow-up.
2. **Signal Mine or Story Mine**: turn raw market input, client stories, or owner experience into usable angles.
3. **The Bridge**: replace generic hooks with climax-first openings.
4. **Audience Gaps**: find what the reader will silently ask and patch the carousel before design.
5. **Caption + CTA**: create platform-native caption and one clear action.
6. **Freebie Suggester**: if the CTA is lead capture, attach a specific freebie or DM keyword.
7. **Follow-Up Engine**: if a carousel performs, generate the next 5 angles from the validated signal.
8. **Series Planner**: when one topic is too big for one post, turn it into a connected sequence.

For Hawk Guru or owner-operator content, keep using the 7-slide conversion chain unless the user explicitly requests a shorter post:

1. Hook
2. Pain: the moment
3. Pain: the real cost
4. Insight: fix steps 1-2
5. Insight: fix steps 3-4
6. Proof
7. CTA

Default to 7 slides. Use 5 only for a tight single-stat post. Avoid more than 8 unless the user asks for a 10-slide style pack such as Manifesto or Cobalt.

## Workflow

1. Pick one sharp idea.
   - Reject broad topics. Convert them into one specific, defensible point.
   - Example: replace "AI content creation" with "Most people get inconsistent carousels because they ask for all slides at once instead of building from a visual anchor."

2. Write all slide copy before designing.
   - Default strategic structure:
     - Slide 1: Hook
     - Slide 2: Pain moment
     - Slide 3: Real cost
     - Slide 4: Insight / fix steps 1-2
     - Slide 5: Insight / fix steps 3-4
     - Slide 6: Proof
     - Slide 7: CTA
   - Give each slide a headline, support line, and optional tiny bottom note.
   - End slides 1-6 with a micro-hook that earns the next swipe.
   - Keep text short enough for mobile readability.

3. Collect 2-4 references.
   - Prefer Instagram carousels, posters, book covers, website screenshots, brand graphics, or previous slides the user likes.
   - Two references can be thin; four is usually enough. Avoid more than four unless the user gives a clear reason.

4. Assign every reference a job.
   - Reference 1: typography and hierarchy
   - Reference 2: layout and spacing
   - Reference 3: color, texture, and mood
   - Reference 4: pacing and carousel structure
   - Always say what to borrow and what not to copy.

5. Generate 3 distinct slide-1 versions.
   - Use the cover prompt template in [cover-slide-prompt.md](references/cover-slide-prompt.md).
   - Slide 1 sets typography, color, layout, spacing, hierarchy, mood, texture, and visual pacing.

6. Refine the best slide 1.
   - Give specific instructions using: keep, change, do not touch.
   - Do not continue until slide 1 is visually locked.

7. Generate slides 2-N one at a time.
   - Use the locked slide 1 as the visual anchor.
   - Match typography feel, spacing, color treatment, texture, mood, and visual hierarchy.
   - Change only the slide goal, text, composition, and focal concept needed for that slide.

8. QA the full carousel.
   - Lay slides together and find the weak ones.
   - Regenerate only weak slides with precise notes.
   - Check for extra words, bad text rendering, inconsistent fonts, wrong palette, overcrowding, and off-brand composition.

## Prompting Standards

Always include:

- Topic and audience
- Slide number and slide type
- Slide goal
- Exact on-slide text
- Support text
- Optional tiny bottom note
- Micro-hook
- Content role
- Goal and CTA
- Visual direction
- Reference roles
- Borrow list
- Do-not-copy list
- Output size: 1080x1350, 4:5 portrait
- Rules: exact text only, readable text, no random words, no copied branding, no watermarks

Use structured visual fields when the user wants premium image prompts:

- USE CASE
- STYLE
- SCENE
- SUBJECT
- DETAILS
- TEXT (EXACT)
- TYPOGRAPHY
- PALETTE
- IMPERFECTIONS
- CONSTRAINTS
- OUTPUT

For reference-image reverse engineering, use the JSON structure in [json-reference-prompting.md](references/json-reference-prompting.md).

For an editorial magazine-cover look, use [editorial-cover-style.md](references/editorial-cover-style.md) as a style recipe, adapting text, issue details, and format to the carousel.

For a square minimalist carousel cover, use [minimal-cover-template.md](references/minimal-cover-template.md).

For a dark, pure-typography opinion thread, use [manifesto-carousel-style.md](references/manifesto-carousel-style.md).

For a premium B2B editorial case-study carousel, use [cobalt-carousel-style.md](references/cobalt-carousel-style.md).

## Style Pack Selection

Choose a style pack before writing prompts or HTML:

- **Reference-first image carousel**: use for AI-generated 4:5 image slides based on visual references and a locked cover-slide anchor.
- **Editorial cover**: use for magazine-cover-inspired typography, matte paper, Didone display type, and restrained print-editorial hierarchy.
- **Minimal cover**: use for 1080x1080 square carousel covers with strict palette, heavy headline, small handle, arrow cue, and no photos/gradients.
- **Manifesto**: use for founder POVs, personal opinion threads, coaching observations, creator commentary, contrarian takes, and "what I've learned" posts. Output should usually be a single `index.html` with 10 exportable slides.
- **Cobalt**: use for management consultants, financial advisors, law firms, architecture/design studios, premium B2B agencies, case studies, methodologies, and serious industry observations. Output should usually be a single `index.html` with 10 exportable slides.

Do not mix Manifesto and Cobalt casually. Manifesto is loud, black-and-white, uppercase, first-person, and typography-only. Cobalt is cool, architectural, cobalt-accented, light-weight, sentence-case, and B2B.

## Copy Pattern

For a conversion carousel, draft copy in this format:

```text
Carousel idea:
[one specific point]

Audience:
[who this is for]

Goal:
[saves / conversion / engagement / authority / lead capture]

Hook type:
[Question / Shock / Promise / List / Mistake / Curiosity]

Slide 1 - Hook:
Text: [scroll-stopping claim, usually 12 words or fewer]
Micro-hook: [swipe cue]

Slide 2 - Pain moment:
Text: [felt operational moment]
Micro-hook: [lead to next slide]

Slide 3 - Real cost:
Text: [what the pain costs]
Micro-hook: [lead to fix]

Slide 4 - Insight / fix 1-2:
Text: [specific mechanism, numbered if useful]
Micro-hook: [tease strongest step]

Slide 5 - Insight / fix 3-4:
Text: [specific mechanism, save-worthy]
Micro-hook: [lead to proof]

Slide 6 - Proof:
Text: [credible proof or canonical stat]
Micro-hook: [save cue]

Slide 7 - CTA:
Text: [one action only + handle/site if relevant]
```

## Refinement Pattern

When refining a generated slide, write:

```text
Keep:
- [specific strong element]

Change:
- [specific adjustment]

Do not touch:
- [locked element]

Regenerate the slide with the same exact text and no extra words.
```

Good refinement notes are concrete:

- Make the headline larger and more dominant.
- Reduce clutter and keep one strong focal point.
- Make the typography feel less generic and more premium.
- Preserve the palette, margins, texture, and hierarchy from the anchor slide.

## Consistency QA

Before final delivery, verify:

- All slides use the exact requested text only.
- Font feel is consistent from slide to slide.
- Palette remains locked unless a slide intentionally uses a small accent.
- Margins, rhythm, and visual density feel related.
- Slide 1 still reads as the anchor.
- No slide looks like it came from a different template.
- No copied brand marks, URLs, watermarks, random hashtags, emoji, or filler words were introduced.

If a slide fails QA, regenerate that slide only and reference the anchor slide directly.
