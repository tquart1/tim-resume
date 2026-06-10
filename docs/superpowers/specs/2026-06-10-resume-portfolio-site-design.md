# Design Spec — Timothy Quartey Resume / Portfolio Site

**Date:** 2026-06-10
**Status:** Approved (design); ready for implementation planning
**Location:** `C:\dev\tim-resume`

## 1. Goal

A personal resume/portfolio website for Timothy Quartey (Software Engineer). Single
page, scroll-down, with a sticky top navigation. Hosted locally for now; built as
plain static files so it can be deployed to GitHub Pages / Netlify later with no
changes.

## 2. Audience & Purpose

Recruiters, hiring managers, and professional contacts. The page must read as
trustworthy and competent at a glance, surface experience and skills quickly, and
showcase completed and in-progress projects.

## 3. Technical Approach

- **Multi-file static site** — no build step, no framework, no dependencies.
- Served locally with `python -m http.server`.
- Theming via CSS custom properties so the entire aesthetic can swap between
  **Editorial** (default), **Clean**, and **Dark** by toggling a class on `<html>`.

### File structure
```
tim-resume/
  index.html                 # markup + content
  styles.css                 # theme tokens + layout + responsive rules
  script.js                  # mobile nav toggle, smooth scroll, active-link
                             #   highlighting, theme switcher
  assets/
    resume.pdf               # provided by Tim; target of the Download button
    favicon (optional)
  content/
    resume-source.md         # source of truth for all copy (already created)
  docs/superpowers/specs/    # this spec
  README.md                  # local run instructions
```

## 4. Visual Direction

- **Default theme: Editorial** — bold, large type; purple gradient accent
  (`#4f46e5 → #7c3aed`); generous whitespace; confident and memorable.
- **Alternate themes kept available:**
  - **Clean** — light, classic, navy accent, recruiter-neutral.
  - **Dark** — near-black background, monospace accents, "developer" feel.
- Themes are defined as token sets; switching is a one-class change. A small theme
  switcher lives in the nav/footer so the look can be flipped live.

## 5. Layout

- **Top nav + single-page scroll** (layout option A).
- Sticky header with brand mark ("TQ") and section links; smooth-scroll to sections;
  active section highlighted as the user scrolls.
- Collapses to a mobile menu under a breakpoint; all sections stack to one column.

## 6. Page Sections (scroll order)

1. **Hero** — name, "Software Engineer", tagline (6+ years; Java, Python, Salesforce,
   web, ServiceNow). Buttons: **Email** (`mailto:`), **GitHub**
   (`https://github.com/tquart1`), **Download Resume (PDF)**.
2. **About** — the summary statement.
3. **Experience** — five roles, newest first. Each: company, title, dates, location,
   bullet list.
   - GDIT — Software Developer Associate (Aug 2024 – Present, Remote)
   - Geolemb LLC — Data Engineer (Jun 2023 – Aug 2024, Beltsville, MD)
   - Sandy Spring Bank — Salesforce Developer (Dec 2021 – Jun 2023, Columbia, MD)
   - Sheppard Pratt — Jr Data Engineer (Jul 2020 – Dec 2021, Towson, MD)
   - SunnyTech Training Center — Technical Support Analyst (Apr 2018 – Jun 2020, Laurel, MD)
4. **Skills** — chips grouped as: Languages & Tech · Software · Databases · Agile Tools.
5. **Projects** — card grid, two groups:
   - **Completed:** Contact Management System (Java Swing); Food Business App (Java OOP).
   - **Future / In Progress:** Django video site; Census unemployment-rate analysis;
     Personal finance tracker; ETL pipeline demo; Interactive data dashboard;
     CI/CD showcase.
6. **Education** — Towson University, BS Computer Science (Dec 2017); Prince George's
   Community College (2011–2014).
7. **Contact / footer** — Email + GitHub links; theme switcher.

## 7. Contact Handling

- Email rendered as a `mailto:` link. No form, no backend (keeps the site pure-static).
- Phone and LinkedIn intentionally omitted (Tim's privacy choice).

## 8. Quality Bar

- Semantic HTML5 landmarks (`header`, `nav`, `main`, `section`, `footer`).
- Responsive: usable from ~320px up; nav collapses; content reflows to one column.
- Accessible: keyboard navigable, visible focus states, sufficient color contrast in
  every theme, `alt`/`aria` where needed, honors `prefers-reduced-motion`.
- No external runtime dependencies; fonts via system stack or a single web font.

## 9. Content Source of Truth

All copy comes from `content/resume-source.md`. Edits to wording should update that
file and `index.html` together.

## 10. Out of Scope (YAGNI, for now)

- Contact form / server / email handler.
- CMS, blog, analytics.
- Deployment pipeline (site is deploy-ready but not deployed).
- Custom domain.

## 11. Open Items (non-blocking)

- `assets/resume.pdf` — Tim to provide; Download button links to it (graceful if absent).
- Optional headshot — none for now; hero is text-only.
- LinkedIn URL — could be added later if Tim changes his mind.
