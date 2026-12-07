---
name: anti-ai-design
description: Use for any web UI work (website, landing page, web app screen, component, redesign or visual fix) so the result looks designed by someone who cared instead of AI-generated. Starts from references and a visual idea, names the 19 default styles coding agents fall back on, and checks the result against a quality bar. Lite edition.
---

# Anti-AI design (Lite)

Coding agents fall back on a small set of default styles: purple gradients, a cream background with one italic serif word, a pill badge above a centered headline, three icon cards, 01 / 02 / 03 labels. Visitors read that cluster as "made by AI". A general request such as "make it not look AI-made" usually swaps one default for another.

Removing the defaults is half the job. A page with no tells and nothing to look at loses to the templated version every time. So this skill does two things: it gives the page a real visual idea (references, imagery, composition, type with character) and it keeps the defaults out. The goal is a page people prefer, not a page with a clean score.

Version 3.1 Lite, December 2026.

## Principles

1. Do not add the listed patterns by default. Do not carry them over from a starter template or a previous project.
2. The user's explicit requirements and an approved brand win. When asked to reproduce a layout exactly, follow it and put your concerns in the report.
3. An exception needs a concrete reason: a brand asset, a real sequence, a real state, a requirement. "Modern", "premium" and "looks nicer" are not reasons.
4. Never invent prices, clients, results, logos, testimonials or numbers. An empty section beats a fake one.
5. Fix the cause. Removing an arrow while keeping its decorative circle is not a fix. Recoloring a row of identical sections does not fix the structure.
6. Removing patterns is not design. The page must pass the quality bar in `references/quality.md`: it looks better than where you started, has a visual anchor in the first screen and one memorable element.
7. Keep useful conventions: navigation arrows, status markers and clear icons stay. Do not create random differences for the sake of novelty.
8. Make reversible design decisions yourself. Ask only when the brief is genuinely unclear.
9. Stay in scope. A local fix does not need a full redesign or a new stack.
10. Report only what you actually checked. Unchecked items stay open.

## Recognizable tells

Check these first. Several independent sources name each of them, including Anthropic's own prompting guides for Opus 5.5 and 4.8 and a scored study of 1,590 Show HN landing pages. One tell alone can be fine; the cluster is what reads as generated. These are reflexes to drop, not techniques to ban: a serif, a warm palette or a photo of a person is fine when it is a deliberate, specific choice for this subject. Do not swing to the opposite extreme (corporate blue on gray, no images, no type contrast): that is a lifeless page, and it fails the quality bar.

| What you see | Do instead |
| --- | --- |
| Cream or warm off-white background, terracotta accent, display serif | Take the palette from the subject or the photo. If it stays warm, make it specific (a material, a light) and change at least two parts of the cluster. |
| One italic or colored word inside a headline | Keep the headline in one style. Get contrast from size, weight or width. |
| 01 / 02 / 03 numbering on sections or steps that are not a sequence | Number only real sequences. Otherwise let the titles carry the section. |
| Monospace labels and captions | Monospace only for code, data and identifiers. Labels use the main type. |
| Pill-shaped buttons everywhere | One radius scale with 2–3 values. Pills only for real chips and tags. |
| Colored stripe on the left or top edge of cards | Separate content with layout, spacing or a real image, not an accent stripe. |
| Inter, Geist or Space Grotesk on everything | A display face with character for this subject, a neutral text face. |
| Purple or indigo gradient, button or text | Color from the brand or the photo. One accent, no gradient text. |
| Pill badge above the hero headline | Delete it, or state a real fact (a date, a price, a status) in plain text. |
| Everything centered in the hero | Left-align, or build an asymmetric composition around the visual anchor. |
| Three identical cards with an icon on top | Vary the structure: a list, a table, a product view, one large example. |
| Uppercase eyebrow above every section | Let the heading carry the section. Use an eyebrow only where it adds information. |
| Row of big numbers | Show a number only with its source and its context. |
| Glow, colored shadows, frosted glass | One neutral shadow rule and flat surfaces. |
| Permanent dark theme with gray body text | Light unless the subject calls for dark. Body text at 4.5:1 contrast or more. |
| The same fade-up on every section | At most one orchestrated moment. Content stays visible without JavaScript. |
| Five stars on every testimonial, placeholder avatars | Real quotes with a name and context, or no testimonials. |
| Check marks in tinted circles | A plain list or a comparison table. |
| A headline that would fit any product | Name the specific outcome for this product and this audience. |

**Quick count.** Count matches on the hero and one mid-page section. In the Show HN study 0–1 matches read as clean, 2–3 as noticeable and 4 or more as heavy. Hand off with at most one match that has no written reason. With 8 or more matches, patching sections one by one rarely works because the generator brings the pattern back in the next section: replace the shared tokens instead and persist the rules (step 5).

## Workflow

### 1. Context

Write down the product, the audience, the primary action, the real proof you have (product screens, photos, sourced numbers) and what must be kept. When editing an existing site, read its tokens, components and approved copy first. Do not invent business facts; mark assumptions in the report.

### 2. References, then a visual idea

- Pick 3–5 strong references first: the best sites in the client's category and one or two from outside it (an Awwwards site, a Behance case study, a good editorial site). Write one line per reference on what you borrow. See `references/quality.md`, section 1.
- Propose four clearly different directions. Each one states an image idea (what the visitor sees first besides text), a composition, a type pairing with character, a palette with its source, and a signature element (`quality.md`, section 2). "Background hex, accent hex, font" alone is not a direction.
- Pick the direction that would win on first glance, or let the user pick, and build only that one.
- Write a short token plan: 4–6 named colors in hex, type roles (at most two families, 6–8 sizes), a radius scale (2–3 values), one shadow rule, a spacing scale.
- Check the plan against the tells table above. If it lands on the tasteful default (cream, serif with an italic second line, caps eyebrow, smiling portrait), change at least two of its parts.
- Motion: at most one orchestrated moment on load or reveal. Feedback to user actions is always fine.

### 3. Build

- Get the visual anchor in first: a photograph, the product in use or a real illustration (`quality.md`, section 3). Generated images are fine when they are art-directed and consistent with the palette. A form inside a colored box is not an anchor.
- Build the hero and one content section, check them with real copy and the critique loop, then extend the system to the rest of the page. Most product pages need 4–7 sections with varied layouts.
- Style every control. No browser-default radio buttons, checkboxes or selects on a marketing page.

### 4. Check

- Count the tells on the rendered page at about 1440 px and at about 390 px, using the table above. Check body text contrast with your browser's developer tools.
- Run the critique loop (`quality.md`, section 8): screenshots next to the references and next to the version you started from, three weakest spots, fix, repeat.
- Test edge cases: long names, a missing photo, an empty list, an error state.
- Hand off only when the page passes the bar in `quality.md`, even if the tells count is already zero.

### 5. Persist

Write the chosen scales and the named bans into the project's rules file (CLAUDE.md, AGENTS.md, DESIGN.md or a Grok Build / Cursor rule), so the next generation stays on them.

## Report

Give every finding one status: **Fixed**, **Kept with reason**, **Not applicable** or **Not checked**. For kept items use one line: `tell | element or page | reason | what was checked`. In the final message list the significant fixes, the kept exceptions and the open checks. Do not report a "percent AI-free" score.

## Files

- `references/quality.md`: the quality bar, references, imagery, composition, type, color, finish and the critique loop; read it on every page you build
