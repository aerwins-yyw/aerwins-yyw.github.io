# erwin-site: One-Page Pitch

**One-liner:** Erwin's personal, multilingual CV and project portfolio site: a static, framework-free HTML/CSS/JS site presenting his background, experience, and projects in English, Chinese, Indonesian, and French.

## Problem
A resume PDF can't hold interactive detail (project write-ups, filterable experience, a language switcher for reaching Chinese, Indonesian, and French-speaking contacts) and gets stale the moment it's shared. Erwin needed a single, always-current place to point recruiters, collaborators, and academic contacts toward, that works well on mobile, respects light/dark preference, and doesn't require a build pipeline to maintain.

## Solution / System Type
A static multi-page site (Home, About, Experience, Projects, Education, Certificates, Résumé, plus an Aerie newsletter landing page) with no backend, framework, or build step. Shared chrome (nav, footer, language toggle, theme toggle) is injected client-side by a single `main.js` so every page stays visually and behaviorally consistent without duplicating markup. Every piece of user-facing text carries parallel `data-en`/`data-zh`/`data-id`/`data-fr` attributes; a language toggle swaps `textContent` live and persists the choice (and the light/dark theme choice) in `localStorage`.

## Process
1. Content is authored directly into each page's HTML, with each translatable string written once per language as sibling `data-*` attributes on the same element.
2. `main.js` runs on every page load: it applies the saved theme immediately (to avoid a flash of the wrong theme), injects the shared nav/footer, applies the saved language by swapping `textContent` on every `[data-en]` element, sets the active nav link, and wires up scroll fade-in animations.
3. New pages are added by copying the existing `<head>`/`<div class="page">` skeleton, so styling and behavior stay consistent without a template engine.
4. GoatCounter provides lightweight, privacy-respecting page-view analytics via a single async script tag.
5. Deployed as GitHub Pages, pushed directly from this working tree (`aerwins-yyw/aerwins-yyw.github.io`).

## Data Source
All content is first-party and hand-authored: Erwin's own bio, work history, project descriptions, and certificates, written directly into each page's HTML with no CMS or database. Where a project pitch or report exists in more depth, the site links out to it (e.g. `files/*.pdf` reports, GitHub repos, external project sites) rather than duplicating that content here.

## Result
A live, four-language, light/dark, mobile-responsive portfolio site covering About, Experience, Projects (data science and AI-agent work), Education, Certificates, and a downloadable résumé, plus a dedicated landing page for the Aerie newsletter project. Selected projects on the Projects page now link out to their own one-page pitch (problem, approach, process, data, results, challenges) for anyone who wants more depth than a card blurb.

## Challenges & Opportunities
- **Translation sync risk:** because every string lives as attribute pairs on its element rather than in a structured translation file, keeping four languages in sync during future edits is manual and easy to miss on a rushed change.
- **No CMS:** every content update is a direct HTML edit; fine at this scale, but growth in project count or page count will make hand-editing four-language attribute blocks increasingly tedious.
- **Sensitive-content boundary:** the site deliberately excludes some portfolio projects entirely (e.g. a government-facing AI system) and keeps others generic rather than detailed, a boundary that has to be re-checked by hand every time new project content is added.
- **Opportunity:** the language-toggle pattern is proven and reusable; a lightweight JSON-based i18n layer would reduce the per-element attribute duplication if the site keeps growing.

---
*Audience: Internal, not itself linked as a "project" from its own Projects page (that would be circular); useful as a reference for anyone extending the site.*
