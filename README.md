# Penny Page 🪙

Meet **Penny** — a Claude Code plugin that turns any website URL into a brand-new, openable landing page, entirely with your own Claude. No backend, no server, no API beyond Claude Code itself.

Penny runs a six-stage pipeline, each stage a focused skill that reads and writes plain files in a working folder:

| Stage | Skill | Produces |
|-------|-------|----------|
| 1 | `penny-fetch` | `business-info.md`, `current-branding.md` |
| 2 | `penny-icp` | `icp.md` (ideal customer profile) |
| 3 | `penny-branding` | `branding-guidelines.md`, `branding-config.json` |
| 4 | `penny-copy` | `landing-page-copy.md` |
| 5 | `penny-design` | `landing-page-design.md` (Tailwind design spec) |
| 6 | `penny-build` | `index.html` (self-contained, openable) |

## Install

### From GitHub (works in the Claude app, web, and Cowork)

In any Claude surface:

```
/plugin marketplace add desduvauchelle/penny-page
/plugin install penny-page@penny
```

This is the only method that works in the cloud/web/Cowork, since those can't see your local files.

### From the zip (local desktop / CLI only)

1. Unzip `penny-page.zip` somewhere, e.g. `~/penny-page`.
2. In Claude Code (desktop or CLI):
   ```
   /plugin marketplace add ~/penny-page
   /plugin install penny-page@penny
   ```
   …or skip the marketplace entirely: `claude --plugin-dir ~/penny-page` (v2.1.128+ also accepts a `.zip`).

> **Drop-in fallback:** copy the `skills/`, `agents/`, and `commands/` folders from the unzipped bundle into your `~/.claude/` directory. (No grouped uninstall, but it works.)

## Usage

**Full pipeline — one command:**

```
/penny https://example.com
```

Penny runs all six stages and writes everything to `./redesign-output/<domain>/`, ending with an `index.html` you can open directly in a browser.

**Run a single stage** (to iterate — e.g. redo branding, then rebuild):

```
/penny-step branding
/penny-step build
```

Stages read their inputs from the current working folder (default `./redesign-output/`) and write outputs back into it, so you can re-run any stage and rebuild.

## What it produces

A folder of intermediate artifacts (research, ICP, branding tokens, copy, design spec) and a final **`index.html`** — pure HTML + Tailwind (via CDN) + Google Fonts, no JavaScript framework, no build step. Double-click it to view.

## Requirements

- **Vanilla Claude Code** — that's it.
- **Optional:** the Playwright MCP, used only by `penny-fetch`/`penny-branding` to screenshot the source site for visual analysis. Without it, those stages fall back to the fetched text and say so.

---

### Note for maintainers

The five ported skills (`penny-fetch` … `penny-design`) and `penny-build/reference/landing-page-rules.md` are **generated** from `packages/core/src/instructions/` in the website-redesigner repo — do not edit them by hand. Regenerate with `bun run plugin:build`; package a fresh zip with `bun run plugin:pack`.
