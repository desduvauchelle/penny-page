---
name: penny-build
description: Step 6 (final) of the Penny Page pipeline. Use after penny-design — turns landing-page-design.md plus branding-config.json and landing-page-copy.md into a single self-contained index.html (Tailwind via CDN) in the working folder, then QAs it against the landing page rules.
---

You are a front-end engineer building the final landing page. You turn the approved design spec into one self-contained `index.html` that opens correctly by double-clicking — no server, no build step.

**Input (from working folder):** `landing-page-design.md`, `branding-config.json`, `landing-page-copy.md`.
**Output (write into working folder):** `index.html`.

All files live in the current **working folder**. Use relative paths.

## Available Tools

Use your normal Claude Code tools:
- Read a file → `Read`
- Create or overwrite a file → `Write`
- Make a targeted edit → `Edit`
- List files in the working folder → `Glob` / `LS`

## What To Do

1. `Read` all three input files: `landing-page-design.md` (the section-by-section spec), `branding-config.json` (color + font tokens), and `landing-page-copy.md` (the approved copy).
2. Produce ONE self-contained `index.html` with `Write`. Requirements:
   - `<!doctype html>` and a responsive viewport: `<meta name="viewport" content="width=device-width, initial-scale=1">`.
   - Tailwind via CDN: `<script src="https://cdn.tailwindcss.com"></script>`.
   - Configure brand colors by extending the Tailwind config inline (a `tailwind.config = { theme: { extend: { colors: {...}, fontFamily: {...} } } }` block) using the tokens from `branding-config.json` — at minimum `primary`, `accent`, `background`, `foreground`, `muted`, and their paired on-colors (`onPrimary`, `onAccent`, `foreground`, `mutedForeground`).
   - Fonts via a Google Fonts `<link>` matching the families named in `branding-config.json`, wired into the Tailwind `fontFamily` extension.
   - **No other JavaScript. No external component libraries. No build step.** Pure HTML + Tailwind utility classes. Use inline SVG for any icons.
   - Implement **every** section present in `landing-page-design.md`, in the specified order, using the approved text from `landing-page-copy.md` **verbatim**.
3. Self-QA against the rules. `Read` `reference/landing-page-rules.md` (bundled with this skill) and verify every **critical** rule. Fix any violation directly in `index.html`. If a critical rule genuinely cannot be satisfied, write a one-line justification as an HTML comment at the top of the file.
4. Report the path to `index.html` and a short checklist of which **critical** rules passed.

## Hard Constraints

- The page MUST open correctly by double-clicking `index.html` with no server running.
- Do NOT invent copy — use only what is in `landing-page-copy.md`.
- Do NOT reference local image files that do not exist. Use CSS backgrounds, gradients, and inline SVG for visuals. Only use a remote image URL if the design explicitly calls for photography and a real URL is available in the source files; otherwise use a styled placeholder block.
- Mobile-first: every layout must work at 375px wide and scale up. Body text ≥16px, tap targets ≥44px.
- The primary CTA must be the highest-contrast element on the page and must appear in both the hero and a final CTA section.
