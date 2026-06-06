# Landing Page Rules

These are the structural rules a landing page must satisfy. They are checklist items, not advice — every rule has a severity:

- **critical** — violating this kills conversion. Justify in writing if you violate it.
- **high** — violating this materially hurts performance. Avoid unless the brand explicitly demands it.
- **medium** — defaults; deviate only with a deliberate reason.

## Page Archetype (read first)

These rules adapt to the `Page Archetype` (set in `icp.md`, stamped atop `landing-page-copy.md`):

- **standard-service** (default) — every rule below applies exactly as written.
- **visual-showcase** — an image-led page (food, catering, events, interiors, photography, portfolios). The rules still apply *except* where a row's **visual-showcase** note relaxes it. The intent shifts from "explain the offer" to "make the visitor want it by seeing it" — but the 5-Second Test, all CTA rules, mobile rules, and accessibility rules are non-negotiable for both.

## The 5-Second Test (foundation)

Within 5 seconds of arriving, a visitor must be able to answer three questions: (1) Is this for me? (2) What problem does this solve — or, for a visual-showcase page, what will I get? (3) What do I do next? Every rule below exists to make those answers obvious.

## Structure

| Rule | Do | Don't | Severity |
|---|---|---|---|
| One page, one goal | A single conversion goal drives every section | Multiple competing goals on the same page | critical |
| No nav links away | Logo + maybe one anchor link to the form | Full site nav, blog links, "Learn more" leaks | critical |
| Section order | Hero → Pain → Solution → How → Proof → Objections → Final CTA → Footer | Reorder for novelty without a brand reason | high |
| Section order (visual-showcase) | Hero → Gallery/Showcase → Solution → Services → Proof → Final CTA → Footer; Pain section optional | Burying the imagery below walls of explanatory copy | high |
| Footer is minimal | Legal/contact only | Sitemap, secondary nav, social walls | medium |

## Hero

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Headline length | ≤10 words, benefit-first | 12+ word taglines, feature lists | critical |
| Audience is named or implied | A visitor in 5 seconds knows "this is for me" | Cleverness that hides the audience | critical |
| Subheadline | 1 line, adds specificity (who/outcome/how) | Restates the headline in different words | high |
| Social proof micro-signal in hero | Logos / "Trusted by N teams" / star rating | No trust marker above the fold | high |
| Hero visual anchor | A concrete visual element beside or behind the text (product mockup, photo, stat callout, illustration, conversion tool preview, oversized typographic treatment) | Text-only hero with no visual anchor — except when copy spec explicitly sets type to `none` with a brand reason | high |

## CTA

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Single primary CTA | Same goal repeated above and below the fold | Multiple competing CTAs above the fold | critical |
| Action verb + benefit | "Get My Free Audit", "Book Free Call" | "Submit", "Click here", "Learn more" | critical |
| CTA contrast | Highest-contrast element on the page | CTA blends into surrounding section | critical |
| CTA text length | 2–4 words | Full sentences as button text | high |
| CTA repeat | Hero + final section minimum | Only one CTA on the entire page | high |
| CTA alignment | Centered when standalone | Left-aligned standalone CTAs (lower CTR) | medium |

## Copywriting

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Reading level | 7th grade or simpler | Industry jargon in above-the-fold copy | critical |
| Pronoun choice | "You / your" | "We / our" dominating the page | high |
| Specificity | "Save 5 hours/week", "35% more leads" | "Save time", "Boost results" | high |
| Paragraph length | 1–2 sentences max | Walls of text in any section | high |
| One idea per block | Each block makes a single point | Two arguments stacked into one paragraph | medium |
| Front-load the point | Most important word first in the sentence | Burying the point after a windup clause | medium |

## Visual / Design

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Single focal point per section | Headline → support → CTA, in that order | Multiple equally-weighted elements competing | high |
| Whitespace | Generous section padding (≥80px desktop) | Edge-to-edge content with no breathing room | high |
| Section contrast | Alternate light/dark or tinted surfaces | Identical backgrounds for every section | medium |
| Visual economy | Convert paragraphs to icon+label, bullets to short lines | Display the full copy verbatim on screen | high |
| Visual economy (visual-showcase) | Trim text, but keep imagery large and frequent — the photos are the content | Shrinking food/work photos into tiny cards or reducing a gallery to icons | high |

## Imagery (visual-showcase only)

These apply only when `Page Archetype: visual-showcase`. On standard-service pages, ignore this whole block.

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Real imagery only | Use the actual photo URLs from business-info.md `Image Inventory` | Invent stock URLs or AI-generate food/work the business never shot | critical |
| Image-led hero | Hero features a real, strong photograph from the inventory | Generic typographic-only hero on an image-led business | high |
| Gallery is prominent | Place the gallery/showcase high on the page so visitors see the work fast | Bury imagery beneath long explanatory sections | high |
| Alt text on every photo | Describe each meaningful image (use its "depicts" phrase) | Empty alt on the imagery that IS the pitch | high |
| Text-over-image contrast | Scrim/overlay so overlaid text holds ≥4.5:1 | Light text straight on a busy photo | critical |
| Gallery performance | Lazy-load below first row, reserve aspect ratios, optimize the LCP hero image | Eager-load a dozen full-res photos on first paint | high |

## Mobile / Responsive

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Mobile-first | Every layout works at 375px | Desktop-first design with mobile as afterthought | critical |
| Body font size | ≥16px on mobile | <16px reading text | critical |
| Touch targets | ≥44px tap targets | Tiny buttons or close-spaced links | critical |
| Stacking | Horizontal layouts collapse cleanly to vertical | Cramped multi-column layouts on phone | high |
| Thumb zone | Primary CTAs reachable with one thumb | CTAs only at the very top of the viewport on mobile | medium |

## Accessibility

| Rule | Do | Don't | Severity |
|---|---|---|---|
| Body text contrast | ≥4.5:1 against its background | Light-on-light or dark-on-dark body text | critical |
| Large text / icon contrast | ≥3:1 | <3:1 on headings, icons, focus rings | high |
| Focus state | Visible focus ring on every interactive element | Removing default outline with no replacement | critical |
| Hover state | Named for every CTA and interactive card | No hover affordance on clickable surfaces | high |
| Alt text intent | Decorative images marked decorative; meaningful images described | Empty alt on meaningful imagery | high |

## Performance

| Rule | Do | Don't | Severity |
|---|---|---|---|
| LCP target | <2.5s LCP on 4G | Hero image >500KB unoptimised | high |
| Below-fold loading | Lazy-load images and heavy media below fold | Eager-load every asset on first paint | medium |
| Animation cost | Transform/opacity only for scroll animations | Animate layout properties (width/height/top) | medium |
