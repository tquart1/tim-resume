# Resume / Portfolio Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build Timothy Quartey's single-page, scroll-down resume/portfolio website as static files, served locally and deploy-ready.

**Architecture:** Three hand-authored static files — `index.html` (semantic markup + content), `styles.css` (CSS-custom-property theme tokens for Editorial/Clean/Dark + layout + responsive rules), and `script.js` (mobile nav, smooth scroll, active-section highlighting, theme switcher). No framework, no build step, no runtime dependencies. Verified by serving with `python -m http.server` and checking in a browser.

**Tech Stack:** HTML5, CSS (custom properties, fl/grid, media queries), vanilla JavaScript (ES modules not required), Python's `http.server` for local preview.

**Content source of truth:** All verbatim copy (summary, the five jobs and their bullets, skill lists, education) lives in [`content/resume-source.md`](../../../content/resume-source.md). When a task says "populate from resume-source.md", copy the exact text from that file. Do not paraphrase.

**Theme model:** The default theme (Editorial) is defined in `:root`. Alternate themes are defined under `html[data-theme="clean"]` and `html[data-theme="dark"]`, overriding the same token names. `script.js` toggles the `data-theme` attribute and persists the choice in `localStorage`. Markup and layout never change between themes — only token values.

---

## File Structure

```
tim-resume/
  index.html                 # all markup + content (create in Task 1, fill across Tasks 4-9)
  styles.css                 # theme tokens + layout + responsive (Tasks 2-3, polished Task 10)
  script.js                  # nav + scroll + theme behavior (Task 8)
  assets/
    resume.pdf               # provided by Tim later; Download button degrades gracefully if absent
  content/
    resume-source.md         # EXISTS — source of truth for copy
  README.md                  # local run instructions (Task 1)
  docs/superpowers/...        # spec + this plan (exist)
```

Section ID contract (nav links and `<section id>` must match exactly across HTML and JS):
`#hero`, `#about`, `#experience`, `#skills`, `#projects`, `#education`, `#contact`.

---

### Task 1: Scaffold project shell, README, and local serving

**Files:**
- Create: `index.html`
- Create: `README.md`
- Create: `assets/.gitkeep`

- [ ] **Step 1: Create `index.html` skeleton with semantic landmarks and section IDs**

```html
<!DOCTYPE html>
<html lang="en" data-theme="editorial">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Timothy Quartey — Software Engineer</title>
  <meta name="description" content="Timothy Quartey — Software Engineer with 6+ years in Java, Python, Salesforce, web development, and ServiceNow." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <nav class="nav" aria-label="Primary">
      <a class="nav__brand" href="#hero">TQ</a>
      <button class="nav__toggle" aria-expanded="false" aria-controls="nav-menu" aria-label="Open menu">
        <span></span><span></span><span></span>
      </button>
      <ul class="nav__menu" id="nav-menu">
        <li><a href="#about">About</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#education">Education</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
      <button class="theme-toggle" id="theme-toggle" aria-label="Switch theme">Theme</button>
    </nav>
  </header>

  <main>
    <section id="hero" class="section section--hero"><!-- Task 4 --></section>
    <section id="about" class="section"><!-- Task 4 --></section>
    <section id="experience" class="section"><!-- Task 5 --></section>
    <section id="skills" class="section"><!-- Task 6 --></section>
    <section id="projects" class="section"><!-- Task 7 --></section>
    <section id="education" class="section"><!-- Task 9 --></section>
  </main>

  <footer id="contact" class="site-footer"><!-- Task 9 --></footer>

  <script src="script.js"></script>
</body>
</html>
```

- [ ] **Step 2: Create `README.md`**

````markdown
# Timothy Quartey — Resume / Portfolio Site

A single-page static resume/portfolio site. No build step.

## Run locally

From this folder:

```
python -m http.server 8000
```

Then open http://localhost:8000

## Files
- `index.html` — content and markup
- `styles.css` — themes (Editorial / Clean / Dark) + layout
- `script.js` — navigation, smooth scroll, theme switcher
- `assets/resume.pdf` — downloadable resume (drop your PDF here)
- `content/resume-source.md` — source of truth for all copy

## Themes
Switch with the Theme button in the nav. Default is Editorial.

## Deploy later (optional)
Because it is fully static, it can be hosted free on GitHub Pages or Netlify
with no changes.
````

- [ ] **Step 3: Create `assets/.gitkeep`** (empty file, so the assets folder is tracked before `resume.pdf` exists).

- [ ] **Step 4: Serve and verify the skeleton loads**

Run (from `C:\dev\tim-resume`):
```
python -m http.server 8000
```
Open `http://localhost:8000`. Expected: a blank page with no console errors (404 for `styles.css`/`script.js` is acceptable at this step since they don't exist yet — they are created next). Stop the server with Ctrl+C.

- [ ] **Step 5: Commit**

```
git add index.html README.md assets/.gitkeep
git commit -m "Scaffold resume site shell, README, and section landmarks"
```

---

### Task 2: Theme tokens and base styles

**Files:**
- Create: `styles.css`

- [ ] **Step 1: Define design tokens for all three themes**

```css
/* ---- Design tokens ---- */
:root,
html[data-theme="editorial"] {
  --bg: #ffffff;
  --bg-alt: #faf9ff;
  --surface: #ffffff;
  --border: #e7e3f7;
  --text: #15233a;
  --text-muted: #5a6b82;
  --accent: #4f46e5;
  --accent-2: #7c3aed;
  --accent-contrast: #ffffff;
  --hero-bg: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  --hero-text: #ffffff;
  --hero-text-muted: #e3e0ff;
  --chip-bg: #f1eefc;
  --chip-text: #4f46e5;
  --font-sans: system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --font-mono: ui-monospace, "Cascadia Code", Consolas, monospace;
  --radius: 12px;
  --maxw: 1040px;
}

html[data-theme="clean"] {
  --bg: #ffffff;
  --bg-alt: #f7f8fa;
  --surface: #ffffff;
  --border: #dfe4ec;
  --text: #15233a;
  --text-muted: #5a6b82;
  --accent: #1e3a5f;
  --accent-2: #2c5282;
  --accent-contrast: #ffffff;
  --hero-bg: #ffffff;
  --hero-text: #15233a;
  --hero-text-muted: #5a6b82;
  --chip-bg: #eef2f7;
  --chip-text: #1e3a5f;
}

html[data-theme="dark"] {
  --bg: #0d1117;
  --bg-alt: #11161d;
  --surface: #161b22;
  --border: #30363d;
  --text: #e6edf3;
  --text-muted: #8b949e;
  --accent: #3fb950;
  --accent-2: #58a6ff;
  --accent-contrast: #0d1117;
  --hero-bg: #0d1117;
  --hero-text: #e6edf3;
  --hero-text-muted: #8b949e;
  --chip-bg: #1b222c;
  --chip-text: #58a6ff;
}
```

- [ ] **Step 2: Add reset, base typography, and layout helpers**

```css
/* ---- Base ---- */
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
}
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--text);
  background: var(--bg);
  line-height: 1.6;
}
a { color: var(--accent); }
img { max-width: 100%; display: block; }

.section {
  max-width: var(--maxw);
  margin: 0 auto;
  padding: 72px 24px;
  scroll-margin-top: 72px; /* offset for sticky header */
}
.section--alt { background: var(--bg-alt); max-width: none; }
.section--alt > * { max-width: var(--maxw); margin-inline: auto; }
.section__title {
  font-size: clamp(1.4rem, 1rem + 1.6vw, 2rem);
  font-weight: 800;
  letter-spacing: -0.5px;
  margin: 0 0 28px;
}
.section__title::after {
  content: "";
  display: block;
  width: 44px; height: 4px;
  background: var(--accent);
  margin-top: 10px;
  border-radius: 2px;
}
```

- [ ] **Step 3: Serve and verify tokens load**

Run `python -m http.server 8000`, open `http://localhost:8000`. Expected: no 404 for `styles.css`, page background white, no console errors. Ctrl+C to stop.

- [ ] **Step 4: Commit**

```
git add styles.css
git commit -m "Add theme tokens (Editorial/Clean/Dark) and base styles"
```

---

### Task 3: Header / nav styling

**Files:**
- Modify: `styles.css` (append)

- [ ] **Step 1: Style the sticky header, nav, mobile toggle, and theme button**

```css
/* ---- Header / nav ---- */
.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: color-mix(in srgb, var(--bg) 88%, transparent);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}
.nav {
  max-width: var(--maxw);
  margin: 0 auto;
  padding: 12px 24px;
  display: flex;
  align-items: center;
  gap: 16px;
}
.nav__brand {
  font-weight: 900;
  font-size: 1.1rem;
  color: var(--accent);
  text-decoration: none;
}
.nav__menu {
  list-style: none;
  display: flex;
  gap: 20px;
  margin: 0 0 0 auto;
  padding: 0;
}
.nav__menu a {
  text-decoration: none;
  color: var(--text-muted);
  font-weight: 600;
  font-size: 0.95rem;
  padding: 4px 2px;
  border-bottom: 2px solid transparent;
}
.nav__menu a:hover { color: var(--text); }
.nav__menu a.is-active { color: var(--accent); border-bottom-color: var(--accent); }
.theme-toggle {
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  border-radius: 999px;
  padding: 6px 14px;
  font-weight: 600;
  cursor: pointer;
}
.nav__toggle { display: none; }

/* ---- Mobile nav ---- */
@media (max-width: 720px) {
  .nav__toggle {
    display: inline-flex;
    flex-direction: column;
    gap: 4px;
    margin-left: auto;
    background: none;
    border: 0;
    cursor: pointer;
    padding: 6px;
  }
  .nav__toggle span {
    width: 22px; height: 2px; background: var(--text); display: block;
  }
  .nav__menu {
    position: absolute;
    top: 100%; left: 0; right: 0;
    flex-direction: column;
    gap: 0;
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    margin: 0;
    display: none;
  }
  .nav__menu.is-open { display: flex; }
  .nav__menu li { border-top: 1px solid var(--border); }
  .nav__menu a { display: block; padding: 14px 24px; }
  .theme-toggle { margin-left: 8px; }
}
```

- [ ] **Step 2: Verify**

Serve and open at desktop width: nav links sit on the right, Theme button visible. Narrow the window below 720px: links collapse and a hamburger appears (menu won't open yet — that's Task 8). No console errors.

- [ ] **Step 3: Commit**

```
git add styles.css
git commit -m "Style sticky header, nav, and mobile hamburger"
```

---

### Task 4: Hero and About content + styles

**Files:**
- Modify: `index.html` (`#hero`, `#about`)
- Modify: `styles.css` (append)

- [ ] **Step 1: Fill the hero section markup**

```html
<section id="hero" class="section section--hero">
  <p class="hero__eyebrow">Software Engineer · 6+ years</p>
  <h1 class="hero__name">Timothy Quartey</h1>
  <p class="hero__tagline">
    Building and improving reliable software across Java, Python, Salesforce,
    web development, and ServiceNow.
  </p>
  <div class="hero__actions">
    <a class="btn btn--primary" href="mailto:Timothy.quartey@hotmail.com">Email me</a>
    <a class="btn btn--ghost" href="https://github.com/tquart1" target="_blank" rel="noopener">GitHub</a>
    <a class="btn btn--ghost" href="assets/resume.pdf" download>Download Resume (PDF)</a>
  </div>
</section>
```

- [ ] **Step 2: Fill the About section** — copy the exact summary paragraph from the `## Summary` section of `content/resume-source.md`.

```html
<section id="about" class="section">
  <h2 class="section__title">About</h2>
  <p class="about__text"><!-- paste the Summary paragraph verbatim from content/resume-source.md --></p>
</section>
```

- [ ] **Step 3: Add hero + button + about styles**

```css
/* ---- Hero ---- */
.section--hero {
  background: var(--hero-bg);
  color: var(--hero-text);
  max-width: none;
  padding: 96px 24px;
}
.section--hero > * { max-width: var(--maxw); margin-inline: auto; }
.hero__eyebrow {
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.8rem;
  color: var(--hero-text-muted);
  margin: 0 0 10px;
}
.hero__name {
  font-size: clamp(2.4rem, 1.5rem + 4vw, 4rem);
  font-weight: 800;
  letter-spacing: -1.5px;
  line-height: 1.02;
  margin: 0;
}
.hero__tagline {
  font-size: clamp(1rem, 0.9rem + 0.6vw, 1.25rem);
  color: var(--hero-text-muted);
  max-width: 40ch;
  margin: 16px 0 28px;
}
.hero__actions { display: flex; flex-wrap: wrap; gap: 12px; }
.btn {
  display: inline-block;
  padding: 11px 20px;
  border-radius: 999px;
  font-weight: 700;
  text-decoration: none;
  border: 1px solid transparent;
}
.btn--primary { background: #fff; color: var(--accent); }
.btn--ghost { border-color: color-mix(in srgb, var(--hero-text) 40%, transparent); color: var(--hero-text); }
.btn--ghost:hover { background: color-mix(in srgb, var(--hero-text) 12%, transparent); }

/* ---- About ---- */
.about__text { font-size: 1.1rem; max-width: 70ch; color: var(--text); }
```

- [ ] **Step 4: Verify** — serve, confirm hero shows the purple gradient with name/tagline/three buttons, and the About paragraph matches `resume-source.md` word-for-word. The Download button may 404 until `resume.pdf` is added — acceptable.

- [ ] **Step 5: Commit**

```
git add index.html styles.css
git commit -m "Add hero and about sections"
```

---

### Task 5: Experience content + styles

**Files:**
- Modify: `index.html` (`#experience`)
- Modify: `styles.css` (append)

- [ ] **Step 1: Build the experience section.** Repeat the `article.job` block below for ALL FIVE roles, newest first, copying company, title, dates, location, and every bullet verbatim from the `## Work Experience` section of `content/resume-source.md` (GDIT → Geolemb → Sandy Spring Bank → Sheppard Pratt → SunnyTech).

```html
<section id="experience" class="section section--alt">
  <h2 class="section__title">Experience</h2>
  <div class="jobs">

    <article class="job">
      <div class="job__head">
        <h3 class="job__title">Software Developer Associate · GDIT</h3>
        <span class="job__meta">Aug 2024 – Present · Remote</span>
      </div>
      <ul class="job__bullets">
        <!-- one <li> per bullet, verbatim from resume-source.md GDIT entry -->
      </ul>
    </article>

    <!-- Repeat <article class="job"> for Geolemb LLC, Sandy Spring Bank,
         Sheppard Pratt, and SunnyTech Training Center, in that order. -->

  </div>
</section>
```

- [ ] **Step 2: Add experience styles**

```css
/* ---- Experience ---- */
.jobs { display: flex; flex-direction: column; gap: 28px; }
.job {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 22px 24px;
}
.job__head {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  gap: 6px 16px;
  margin-bottom: 12px;
}
.job__title { font-size: 1.15rem; font-weight: 700; margin: 0; }
.job__meta { color: var(--text-muted); font-size: 0.9rem; font-weight: 600; }
.job__bullets { margin: 0; padding-left: 20px; }
.job__bullets li { margin: 6px 0; }
```

- [ ] **Step 3: Verify** — serve; confirm all five roles render in order with correct dates and that bullet text matches `resume-source.md`. Spot-check the GDIT and SunnyTech entries against the source.

- [ ] **Step 4: Commit**

```
git add index.html styles.css
git commit -m "Add experience section with all five roles"
```

---

### Task 6: Skills content + styles

**Files:**
- Modify: `index.html` (`#skills`)
- Modify: `styles.css` (append)

- [ ] **Step 1: Build the skills section** with four groups. Populate each group's chips verbatim from the `## Skills & Software` section of `content/resume-source.md` (split each semicolon-separated item into its own chip).

```html
<section id="skills" class="section">
  <h2 class="section__title">Skills &amp; Software</h2>
  <div class="skills">
    <div class="skills__group">
      <h3 class="skills__label">Languages &amp; Tech</h3>
      <ul class="chips"><!-- one <li class="chip"> per item from "Skills / Technologies / Networking" --></ul>
    </div>
    <div class="skills__group">
      <h3 class="skills__label">Software</h3>
      <ul class="chips"><!-- items from "Software" --></ul>
    </div>
    <div class="skills__group">
      <h3 class="skills__label">Databases</h3>
      <ul class="chips"><!-- items from "Databases" --></ul>
    </div>
    <div class="skills__group">
      <h3 class="skills__label">Agile Tools</h3>
      <ul class="chips"><!-- items from "Agile Tools" --></ul>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add skills styles**

```css
/* ---- Skills ---- */
.skills { display: flex; flex-direction: column; gap: 24px; }
.skills__label { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 1.5px; color: var(--text-muted); margin: 0 0 10px; }
.chips { list-style: none; display: flex; flex-wrap: wrap; gap: 8px; margin: 0; padding: 0; }
.chip {
  background: var(--chip-bg);
  color: var(--chip-text);
  border-radius: 999px;
  padding: 6px 14px;
  font-size: 0.88rem;
  font-weight: 600;
}
```

- [ ] **Step 3: Verify** — serve; four labeled groups, chips wrap cleanly, every item present from source.

- [ ] **Step 4: Commit**

```
git add index.html styles.css
git commit -m "Add skills section with grouped chips"
```

---

### Task 7: Projects content + styles

**Files:**
- Modify: `index.html` (`#projects`)
- Modify: `styles.css` (append)

- [ ] **Step 1: Build the projects section** with two groups, using the `## Projects` content from `content/resume-source.md` plus the three added future ideas.

```html
<section id="projects" class="section section--alt">
  <h2 class="section__title">Projects</h2>

  <h3 class="projects__group-label">Completed</h3>
  <div class="cards">
    <article class="card">
      <h4 class="card__title">Contact Management System</h4>
      <p class="card__desc">Desktop application built with Java Swing.</p>
      <ul class="card__tags"><li>Java</li><li>Swing</li></ul>
    </article>
    <article class="card">
      <h4 class="card__title">Food Business Application</h4>
      <p class="card__desc">Java project showcasing object-oriented programming concepts.</p>
      <ul class="card__tags"><li>Java</li><li>OOP</li></ul>
    </article>
  </div>

  <h3 class="projects__group-label">Future / In Progress</h3>
  <div class="cards">
    <article class="card">
      <h4 class="card__title">Client Video Site</h4>
      <p class="card__desc">A video-based website built with Python and Django.</p>
      <ul class="card__tags"><li>Python</li><li>Django</li></ul>
    </article>
    <article class="card">
      <h4 class="card__title">Unemployment Data Analysis</h4>
      <p class="card__desc">Using U.S. Census Bureau data to distinguish African American / Black American unemployment rates.</p>
      <ul class="card__tags"><li>Python</li><li>Data Analysis</li></ul>
    </article>
    <article class="card">
      <h4 class="card__title">Personal Finance Tracker</h4>
      <p class="card__desc">An app to track and categorize spending.</p>
      <ul class="card__tags"><li>App</li><li>Finance</li></ul>
    </article>
    <article class="card">
      <h4 class="card__title">ETL Pipeline Demo</h4>
      <p class="card__desc">Public dataset cleaned in Python, loaded to a database, surfaced on a dashboard.</p>
      <ul class="card__tags"><li>Python</li><li>ETL</li><li>SQL</li></ul>
    </article>
    <article class="card">
      <h4 class="card__title">Interactive Data Dashboard</h4>
      <p class="card__desc">An RShiny or Streamlit visualization — a potential home for the Census analysis.</p>
      <ul class="card__tags"><li>R / Python</li><li>Dataviz</li></ul>
    </article>
    <article class="card">
      <h4 class="card__title">CI/CD Showcase</h4>
      <p class="card__desc">A repository with GitHub Actions auto-testing and deploying on each push.</p>
      <ul class="card__tags"><li>CI/CD</li><li>GitHub Actions</li></ul>
    </article>
  </div>
</section>
```

- [ ] **Step 2: Add projects styles**

```css
/* ---- Projects ---- */
.projects__group-label { font-size: 1rem; font-weight: 700; margin: 8px 0 16px; color: var(--text-muted); }
.projects__group-label + .cards { margin-bottom: 36px; }
.cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 18px; }
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px;
}
.card__title { margin: 0 0 8px; font-size: 1.05rem; }
.card__desc { margin: 0 0 14px; color: var(--text-muted); font-size: 0.95rem; }
.card__tags { list-style: none; display: flex; flex-wrap: wrap; gap: 6px; margin: 0; padding: 0; }
.card__tags li { background: var(--chip-bg); color: var(--chip-text); border-radius: 6px; padding: 3px 10px; font-size: 0.78rem; font-weight: 600; }
```

- [ ] **Step 3: Verify** — serve; two labeled groups, cards form a responsive grid, all eight cards present.

- [ ] **Step 4: Commit**

```
git add index.html styles.css
git commit -m "Add projects section with completed and future work"
```

---

### Task 8: JavaScript — mobile nav, active-link highlight, theme switcher

**Files:**
- Create: `script.js`

- [ ] **Step 1: Write `script.js`**

```js
(function () {
  // ---- Mobile nav toggle ----
  var toggle = document.querySelector(".nav__toggle");
  var menu = document.getElementById("nav-menu");
  if (toggle && menu) {
    toggle.addEventListener("click", function () {
      var open = menu.classList.toggle("is-open");
      toggle.setAttribute("aria-expanded", String(open));
    });
    // Close the menu after choosing a link (mobile)
    menu.addEventListener("click", function (e) {
      if (e.target.tagName === "A") {
        menu.classList.remove("is-open");
        toggle.setAttribute("aria-expanded", "false");
      }
    });
  }

  // ---- Active-section highlighting ----
  var links = Array.prototype.slice.call(document.querySelectorAll('.nav__menu a[href^="#"]'));
  var sections = links
    .map(function (a) { return document.querySelector(a.getAttribute("href")); })
    .filter(Boolean);

  if ("IntersectionObserver" in window && sections.length) {
    var byId = {};
    links.forEach(function (a) { byId[a.getAttribute("href").slice(1)] = a; });
    var observer = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) {
          links.forEach(function (a) { a.classList.remove("is-active"); });
          var active = byId[entry.target.id];
          if (active) active.classList.add("is-active");
        }
      });
    }, { rootMargin: "-45% 0px -50% 0px" });
    sections.forEach(function (s) { observer.observe(s); });
  }

  // ---- Theme switcher ----
  var THEMES = ["editorial", "clean", "dark"];
  var root = document.documentElement;
  var themeBtn = document.getElementById("theme-toggle");
  var saved = null;
  try { saved = localStorage.getItem("theme"); } catch (e) {}
  if (saved && THEMES.indexOf(saved) !== -1) {
    root.setAttribute("data-theme", saved);
  }
  function label() {
    var cur = root.getAttribute("data-theme") || "editorial";
    return "Theme: " + cur.charAt(0).toUpperCase() + cur.slice(1);
  }
  if (themeBtn) {
    themeBtn.textContent = label();
    themeBtn.addEventListener("click", function () {
      var cur = root.getAttribute("data-theme") || "editorial";
      var next = THEMES[(THEMES.indexOf(cur) + 1) % THEMES.length];
      root.setAttribute("data-theme", next);
      try { localStorage.setItem("theme", next); } catch (e) {}
      themeBtn.textContent = label();
    });
  }
})();
```

- [ ] **Step 2: Verify behavior in the browser** — serve and check:
  1. Clicking **Theme** cycles Editorial → Clean → Dark and the whole palette changes; reload keeps the last theme.
  2. Scrolling updates the active (underlined) nav link per section.
  3. Below 720px the hamburger opens/closes the menu, and tapping a link closes it.
  No console errors.

- [ ] **Step 3: Commit**

```
git add script.js
git commit -m "Add nav toggle, active-section highlight, and theme switcher"
```

---

### Task 9: Education + Contact footer

**Files:**
- Modify: `index.html` (`#education`, footer `#contact`)
- Modify: `styles.css` (append)

- [ ] **Step 1: Fill the education section** (copy from `## Education` in `content/resume-source.md`).

```html
<section id="education" class="section">
  <h2 class="section__title">Education</h2>
  <div class="edu">
    <article class="edu__item">
      <h3 class="edu__title">Towson University — BS, Computer Science</h3>
      <span class="job__meta">December 2017 · Towson, MD</span>
      <ul class="job__bullets">
        <li>Engaged in tech seminars every semester to learn the newest technologies and trends.</li>
        <li>Participated in the Towson University Computer Science Club.</li>
      </ul>
    </article>
    <article class="edu__item">
      <h3 class="edu__title">Prince George's Community College</h3>
      <span class="job__meta">2011 – 2014 · Largo, MD</span>
    </article>
  </div>
</section>
```

- [ ] **Step 2: Fill the footer**

```html
<footer id="contact" class="site-footer">
  <div class="site-footer__inner">
    <h2 class="section__title">Get in touch</h2>
    <p class="site-footer__contact">
      <a href="mailto:Timothy.quartey@hotmail.com">Timothy.quartey@hotmail.com</a>
      <span aria-hidden="true">·</span>
      <a href="https://github.com/tquart1" target="_blank" rel="noopener">github.com/tquart1</a>
    </p>
    <p class="site-footer__note">© <span id="year"></span> Timothy Quartey · Greenbelt, MD</p>
  </div>
</footer>
```

- [ ] **Step 3: Add a tiny year-stamp line to `script.js`** (inside the existing IIFE, before its closing `})();`):

```js
  var yearEl = document.getElementById("year");
  if (yearEl) yearEl.textContent = String(new Date().getFullYear());
```

- [ ] **Step 4: Add education + footer styles**

```css
/* ---- Education ---- */
.edu { display: flex; flex-direction: column; gap: 20px; }
.edu__item { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px 22px; }
.edu__title { margin: 0 0 6px; font-size: 1.1rem; }

/* ---- Footer ---- */
.site-footer { background: var(--bg-alt); border-top: 1px solid var(--border); padding: 56px 24px; }
.site-footer__inner { max-width: var(--maxw); margin: 0 auto; }
.site-footer__contact { font-size: 1.1rem; display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
.site-footer__note { color: var(--text-muted); font-size: 0.9rem; margin-top: 8px; }
```

- [ ] **Step 5: Verify** — serve; education entries render, footer shows email + GitHub + current year, and the contact links work.

- [ ] **Step 6: Commit**

```
git add index.html styles.css script.js
git commit -m "Add education section and contact footer"
```

---

### Task 10: Cross-theme, responsive, and accessibility pass

**Files:**
- Modify: `styles.css` / `index.html` as needed for fixes found

- [ ] **Step 1: Check all three themes** — serve, cycle Editorial/Clean/Dark, and confirm text is readable on every section in each theme (especially chips, cards, and muted text on the Dark theme). Adjust token values if any contrast is poor.

- [ ] **Step 2: Responsive check** — at ~360px, 768px, and 1200px widths confirm: hero scales, nav collapses correctly, cards/chips reflow, no horizontal scrollbar.

- [ ] **Step 3: Accessibility check** — confirm: every section has a heading, nav has `aria-label`, the hamburger toggles `aria-expanded`, focus is visible on links/buttons (add `:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }` to `a, button, .btn` if missing), and `prefers-reduced-motion` disables smooth scroll. Optionally run the `accessibility-auditor` skill against `http://localhost:8000`.

```css
a:focus-visible, button:focus-visible, .btn:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
```

- [ ] **Step 4: Add a placeholder so the Download button never dead-links in review** — confirm `assets/.gitkeep` exists; document in README that Tim drops `resume.pdf` into `assets/`. (No code; the `download` link degrades to a 404 only until the real PDF is added — acceptable and noted.)

- [ ] **Step 5: Final commit**

```
git add styles.css index.html
git commit -m "Polish themes, responsive behavior, and accessibility"
```

---

## Done / Definition of Complete

- `index.html`, `styles.css`, `script.js`, `README.md` exist and are committed.
- Serving with `python -m http.server 8000` shows the full site: hero, about, all five jobs, grouped skills, eight project cards, education, and contact footer.
- Theme button cycles Editorial/Clean/Dark and persists; nav highlights the active section; mobile menu works.
- All copy matches `content/resume-source.md`.
- Outstanding (non-blocking): Tim adds `assets/resume.pdf`; optional later deploy to GitHub Pages/Netlify.
