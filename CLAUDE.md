# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal single-page resume/portfolio site for **Timothy Quartey** (Software Engineer). Pure static files, no framework, no build step, no dependencies. Hosted locally for now; it is deploy-ready to GitHub Pages / Netlify with no changes.

## Commands

There is no build, lint, or test tooling — do not invent any. To preview:

```
python -m http.server 8000     # run from the repo root, then open http://localhost:8000
```

Use `file://` only as a last resort; serve over HTTP so paths and `fetch`/asset loading behave.

**Environment note:** this is a Windows machine. Prefer the PowerShell tool for shell/git work — the Bash tool runs with a stripped PATH where coreutils (`mkdir`, `date`, etc.) are missing.

## Architecture

Three hand-authored files at the repo root carry the whole site:

- `index.html` — all markup **and** all content inline (no templating). Semantic landmarks: `header > nav`, `main > section`, `footer`.
- `styles.css` — design tokens + layout + responsive rules.
- `script.js` — one vanilla-JS IIFE; no modules, no libraries.

### Two cross-file contracts that must stay in sync

1. **Theme system.** The active theme is the `data-theme` attribute on `<html>` (`green` = default green-and-gold brand, `clean`, `dark`). Each theme is a block of CSS custom properties in `styles.css` (`:root`/`html[data-theme="green"]`, `html[data-theme="clean"]`, `html[data-theme="dark"]`) that redefine the **same token names** — including `--accent` (green: primary), `--rule` (green: gold section/nav underlines), and `--cta-bg`/`--cta-text` (green: gold hero button). Markup and layout never change between themes — only token values. `script.js` cycles the attribute via the nav "Theme" button and persists the choice in `localStorage["theme"]`.
   - To add or rename a theme you must edit **both** the token block in `styles.css` **and** the `THEMES` array in `script.js`. They will silently drift if you touch only one.

2. **Section ID contract.** Each nav link `href="#id"` must match a `<section id="id">` (and the footer's `id="contact"`). These same IDs drive the active-link `IntersectionObserver` in `script.js` (it reads the `href`s, finds the sections, toggles `.is-active`). Adding a section = add the `<section id>` + a matching nav `<li><a href="#id">`; the JS wires up automatically from the hrefs. Current IDs: `hero, about, experience, skills, projects, education, contact`.

### Content source of truth

All copy (summary, the five jobs and their bullets, skills, projects, education) is mirrored from [`content/resume-source.md`](content/resume-source.md) into `index.html` by hand. **When changing wording, update both files** so the source of truth stays authoritative. `content/resume-source.md` also records the locked decisions (e.g., show email + GitHub only — no phone, no LinkedIn; no headshot).

### Assets

`assets/resume.pdf` is provided externally (not in git yet); the hero "Download Resume (PDF)" link targets it and 404s gracefully until the file is added.

## Planning workflow

This repo uses the superpowers brainstorm → spec → plan → execute flow. The approved design and the step-by-step build plan live in `docs/superpowers/specs/` and `docs/superpowers/plans/`. Consult them before non-trivial changes; they capture intent (layout = top-nav single-page scroll; aesthetic = green-and-gold (theme key `green`) with Clean/Dark kept as swappable alternates). `.superpowers/` (brainstorm scratch) is gitignored.

## Conventions

- Commits are authored by Timothy Quartey. Do **not** add `Co-Authored-By: Claude` or "Generated with Claude" trailers.
- Keep it dependency-free and build-step-free unless the user explicitly decides to adopt tooling.
