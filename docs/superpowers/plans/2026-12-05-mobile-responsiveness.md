# Mobile-First Responsiveness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refine the existing static e-portfolio for mobile-first responsiveness while preserving the multi-page architecture and desktop experience.

**Architecture:** Progressive enhancement approach — add mobile-specific CSS media queries on top of existing desktop styles without restructuring. All changes are additive and non-breaking.

**Tech Stack:** HTML5, CSS3 (custom properties, media queries, flexbox, grid), Vite, vanilla JavaScript

**Spec:** `docs/superpowers/specs/2026-12-05-mobile-responsiveness-design.md`

## Global Constraints

- Must work across all 7 HTML pages: index.html, about.html, projects.html, skills.html, journey.html, contact.html, services.html
- Preserve all existing animations (reveal, float-card, pulse-glow, spin)
- Keep Vite as build tool with no additional dependencies
- All touch targets must be ≥ 44×44px on mobile
- No horizontal scrolling on any viewport width
- Desktop layout (≥ 1024px) must remain unchanged
- Use `max-width` media queries for progressive enhancement

## Review Focus

1. **Navigation overlay doesn't trap keyboard focus** — When menu opens on mobile, Tab key should cycle through nav links and Escape should close it
2. **Hero floating cards don't overflow viewport** — Card-code and card-note must stay within screen bounds at 320px width
3. **Grid layouts don't create orphan items** — 3-column grids collapsing to 2-column must distribute items evenly
4. **Touch targets on footer links** — Footer brand and text links often undersized; verify minimum 44px height
5. **Orientation change doesn't break layout** — Rotating from portrait to landscape on mobile should maintain proper stacking

---

### Task 1: Mobile Navigation Overlay

**Files:**
- Modify: `src/style.css:216-225` (menu-toggle and site-nav)
- Test: Manual testing on mobile viewport

**Interfaces:**
- Consumes: `.menu-toggle` button with `aria-expanded` attribute (already exists in HTML and JS)
- Produces: `.site-nav.is-open` full-screen overlay with vertical links, smooth slide-in animation

- [ ] **Step 1: Add mobile navigation CSS variables and base styles**

Add to `src/style.css` after line 225 (after `.menu-toggle` block):

```css
/* Mobile Navigation */
@media (max-width: 767px) {
  .menu-toggle {
    display: block;
    min-width: 44px;
    min-height: 44px;
    padding: 10px 14px;
  }

  .site-nav {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: flex-start;
    gap: 0;
    background: rgba(6, 14, 24, 0.98);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    padding: 100px 24px 40px;
    transform: translateX(-100%);
    transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.35s ease;
    z-index: 90;
    opacity: 0;
    pointer-events: none;
    overflow-y: auto;
  }

  .site-nav.is-open {
    transform: translateX(0);
    opacity: 1;
    pointer-events: auto;
  }

  .site-nav a {
    width: 100%;
    padding: 18px 0;
    font-size: 1.05rem;
    font-weight: 600;
    border-bottom: 1px solid var(--line);
    display: flex;
    align-items: center;
    min-height: 52px;
  }

  .site-nav a:hover,
  .site-nav a[aria-current="page"] {
    background: rgba(33, 150, 243, 0.08);
    padding-left: 12px;
  }

  .site-nav .nav-cta {
    width: 100%;
    margin-top: 24px;
    justify-content: center;
    border-radius: 999px;
  }
}

@media (min-width: 768px) {
  .menu-toggle {
    display: none;
  }
}
```

- [ ] **Step 2: Test navigation on mobile viewport**

Open `index.html` in browser, resize to 375px width:
- Verify hamburger menu is visible
- Click toggle — nav should slide in from left
- Click a link — nav should close
- Verify nav covers full screen when open
- Test on 320px width — no horizontal overflow

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: add mobile navigation overlay with slide-in animation"
```

---

### Task 2: Hero Section Mobile Layout

**Files:**
- Modify: `src/style.css:231-532` (hero section including profile-frame, floating cards, orbits)
- Test: Manual testing on mobile viewport

**Interfaces:**
- Consumes: `.hero` grid layout, `.profile-frame`, `.card-code`, `.card-note`, `.orbit` elements
- Produces: Single-column hero on mobile with repositioned floating cards, hidden orbits

- [ ] **Step 1: Add hero section mobile styles**

Add to `src/style.css` after line 532 (after `.hero-stamp b` block):

```css
/* Hero Mobile Layout */
@media (max-width: 767px) {
  .hero {
    grid-template-columns: 1fr;
    padding-block: 60px 60px;
    gap: 40px;
    min-height: auto;
  }

  .hero-copy {
    order: 2;
  }

  .hero-art {
    order: 1;
    min-height: 280px;
  }

  .orbit {
    display: none;
  }

  .profile-frame {
    width: 160px;
    aspect-ratio: 9 / 16;
  }

  .hero-art .card-code {
    left: 50%;
    transform: translateX(-50%) rotate(-4deg);
    top: -10px;
    width: 160px;
    padding: 12px;
  }

  .hero-art .card-code pre {
    font-size: 0.68rem;
  }

  .hero-art .card-note {
    right: auto;
    left: 50%;
    transform: translateX(-50%) rotate(3deg);
    bottom: auto;
    top: 140px;
    padding: 12px 16px;
    font-size: 0.8rem;
  }

  .hero-art .hero-stamp {
    display: none;
  }

  h1 {
    font-size: clamp(1.75rem, 5vw, 2.75rem);
    margin: 14px 0 18px;
  }

  .hero-lede {
    font-size: 0.95rem;
    line-height: 1.65;
  }

  .hero-actions {
    flex-direction: column;
    width: 100%;
    gap: 12px;
  }

  .hero-actions .button {
    width: 100%;
  }

  .hero-meta {
    gap: 10px;
    margin-top: 28px;
    font-size: 0.75rem;
  }

  .eyebrow {
    font-size: 0.68rem;
    gap: 8px;
    flex-wrap: wrap;
  }
}

@media (max-width: 480px) {
  .hero {
    padding-block: 48px 48px;
    gap: 32px;
  }

  .hero-art {
    min-height: 240px;
  }

  .profile-frame {
    width: 140px;
  }

  .hero-art .card-code {
    width: 140px;
    transform: translateX(-50%) rotate(-4deg) scale(0.92);
  }

  .hero-art .card-note {
    width: 130px;
    transform: translateX(-50%) rotate(3deg) scale(0.92);
    top: 120px;
  }

  h1 {
    font-size: clamp(1.5rem, 4.5vw, 2.25rem);
  }
}
```

- [ ] **Step 2: Test hero section on mobile viewport**

Open `index.html` in browser:
- Test at 375px — verify single column, profile frame above text
- Test at 320px — verify no overlap between cards and profile frame
- Verify floating cards are visible and readable
- Test that orbits are hidden
- Verify buttons are full-width and stacked
- Test landscape orientation — layout should remain stable

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: add hero section mobile layout with stacked content"
```

---

### Task 3: Grid Layouts Mobile Collapse

**Files:**
- Modify: `src/style.css:575-705` (principles, project-grid, skills-grid, feature-links, education-section)
- Test: Manual testing on all pages with grid layouts

**Interfaces:**
- Consumes: `.principles`, `.project-grid`, `.skills-grid`, `.feature-links`, `.education-section` grid containers
- Produces: Responsive grids that collapse from multi-column to single-column on mobile

- [ ] **Step 1: Add responsive grid styles**

Add to `src/style.css` after line 705 (after `.project-link:hover` block):

```css
/* Responsive Grid Layouts */
@media (max-width: 767px) {
  .principles {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  .feature-links {
    grid-template-columns: 1fr;
    gap: 14px;
  }

  .project-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .project-featured {
    grid-column: span 1;
    display: flex;
    flex-direction: column;
  }

  .project-featured .project-visual {
    min-height: 180px;
  }

  .skills-grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  .skills-layout {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .education-section {
    flex-direction: column !important;
    gap: 16px;
  }

  .education-item {
    min-width: 100%;
  }

  .intro-grid,
  .page-title-grid {
    grid-template-columns: 1fr;
    gap: 24px;
    margin: 24px 0 32px;
  }
}

@media (min-width: 480px) and (max-width: 767px) {
  .principles,
  .feature-links {
    grid-template-columns: repeat(2, 1fr);
  }

  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 768px) {
  .principles,
  .feature-links {
    grid-template-columns: repeat(3, 1fr);
  }

  .project-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

- [ ] **Step 2: Test grid layouts on mobile viewport**

Test each page at different widths:

**index.html at 375px:**
- Principles section: single column
- Feature links: single column

**index.html at 480px:**
- Principles: 2-column
- Feature links: 2-column

**projects.html at 375px:**
- Project grid: single column
- Featured project: stacked (visual on top, info below)

**skills.html at 375px:**
- Skills grid: single column
- Skills layout: single column

**about.html at 375px:**
- Education section: stacked vertically

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: add responsive grid collapse for mobile layouts"
```

---

### Task 4: Typography & Spacing Mobile Optimization

**Files:**
- Modify: `src/style.css:289-574` (typography and spacing sections)
- Test: Manual testing on mobile viewport for readability

**Interfaces:**
- Consumes: Typography scale variables and spacing classes
- Produces: Optimized font sizes, line-heights, and spacing for mobile screens

- [ ] **Step 1: Add mobile typography and spacing styles**

Add to `src/style.css` after line 574 (after `.body-copy` block):

```css
/* Mobile Typography & Spacing */
@media (max-width: 767px) {
  .section-heading,
  .page-title {
    font-size: clamp(1.75rem, 4.5vw, 2.75rem);
  }

  h2 {
    font-size: clamp(1.4rem, 3.5vw, 2rem);
    margin-bottom: 14px;
  }

  h3 {
    font-size: 1rem;
  }

  p,
  .body-copy {
    font-size: 0.92rem;
    line-height: 1.65;
  }

  .section-block {
    padding-block: 40px 60px;
  }

  .principle,
  .skill-panel,
  .content-panel,
  .note-box {
    padding: 20px;
  }

  .inner-page {
    padding-block: 50px 80px;
    min-height: auto;
  }

  .content-panel,
  .note-box {
    padding: 24px 20px;
  }

  .section-kicker {
    gap: 12px;
  }

  .kicker-line {
    flex: 1;
  }
}

@media (max-width: 480px) {
  .page-wrap {
    width: 95%;
  }

  .section-block {
    padding-block: 32px 48px;
  }

  .inner-page {
    padding-block: 40px 60px;
  }

  .principle,
  .skill-panel,
  .content-panel {
    padding: 16px;
  }

  .section-heading,
  .page-title {
    font-size: clamp(1.5rem, 4vw, 2.25rem);
  }

  h2 {
    font-size: clamp(1.25rem, 3vw, 1.75rem);
  }

  p {
    font-size: 0.88rem;
  }
}
```

- [ ] **Step 2: Test typography on mobile viewport**

Open `index.html`, `about.html`, `projects.html` at 375px:
- Verify headings are readable but not oversized
- Check body text line-height is comfortable for reading
- Verify section spacing doesn't feel cramped
- Test at 320px — text should not overflow or require horizontal scroll

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: optimize typography and spacing for mobile screens"
```

---

### Task 5: Touch Targets & Buttons Mobile Optimization

**Files:**
- Modify: `src/style.css:316-362` (button styles), other interactive elements
- Test: Manual touch testing on mobile device or emulator

**Interfaces:**
- Consumes: `.button`, `.nav-cta`, `.project-link`, `.feature-link`, footer links
- Produces: All interactive elements ≥ 44×44px on mobile

- [ ] **Step 1: Add mobile touch target styles**

Add to `src/style.css` after line 362 (after `.button-ghost:hover` block):

```css
/* Mobile Touch Targets */
@media (max-width: 767px) {
  .button {
    min-height: 48px;
    padding: 14px 24px;
    font-size: 0.95rem;
    width: 100%;
    justify-content: center;
  }

  .button-primary,
  .button-ghost {
    width: 100%;
  }

  .feature-link {
    padding: 18px 20px;
    min-height: 52px;
  }

  .feature-link i {
    font-size: 1rem;
  }

  .project-link {
    width: 48px;
    height: 48px;
    min-width: 48px;
    min-height: 48px;
  }

  .site-footer .brand {
    min-height: 44px;
    display: inline-flex;
    align-items: center;
  }

  .contact-links a {
    min-height: 44px;
    display: inline-flex;
    align-items: center;
    padding: 12px 0;
  }

  .tag-row span,
  .skill-pills span,
  .timeline-tag {
    padding: 8px 14px;
    min-height: 36px;
    display: inline-flex;
    align-items: center;
  }
}
```

- [ ] **Step 2: Test touch targets on mobile**

On touch device or Chrome DevTools device mode:
- Tap each button — should be easy to hit without zooming
- Tap nav links in mobile menu — should have clear tap area
- Tap footer brand link — should be easy to hit
- Verify no accidental double-taps needed
- Test in Chrome DevTools: inspect element → check computed dimensions ≥ 44px

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: ensure all touch targets meet 44px minimum on mobile"
```

---

### Task 6: Content Panels & Special Sections Mobile

**Files:**
- Modify: `src/style.css:688-1250` (content panels, timeline, contact page)
- Test: Manual testing on about, journey, contact, services pages

**Interfaces:**
- Consumes: `.content-panel`, `.timeline`, `.contact-hero`, `.contact-links`, project visuals
- Produces: Stacked layouts for content panels, optimized timeline, centered contact layout

- [ ] **Step 1: Add mobile styles for content panels and special sections**

Add to `src/style.css` after line 1250 (after `.small-note` block):

```css
/* Content Panels & Special Sections Mobile */
@media (max-width: 767px) {
  /* Content panels */
  .content-panel {
    display: flex !important;
    flex-direction: column;
    gap: 20px;
  }

  .content-panel > div {
    width: 100%;
  }

  .content-panel h2 {
    font-size: 1.25rem;
  }

  /* Project cards */
  .project-visual {
    min-height: 180px;
  }

  .dashboard-mock,
  .lab-window {
    width: 90%;
  }

  .campus-shapes {
    width: 140px;
    height: 100px;
  }

  .shape {
    width: 45px;
    height: 45px;
    font-size: 1.2rem;
  }

  .visual-index {
    font-size: 2rem;
  }

  .project-info {
    padding: 20px;
    flex-direction: column;
    gap: 16px;
  }

  .project-info h2,
  .project-info h3 {
    font-size: 1.15rem;
  }

  /* Timeline */
  .timeline {
    max-width: 100%;
    margin-inline: 0;
  }

  .timeline-item {
    padding: 16px 10px;
    margin-left: 0;
  }

  .timeline-dot {
    width: 12px;
    height: 12px;
    margin-top: 4px;
  }

  .timeline-item:not(:last-child)::before {
    left: 5px;
    top: 22px;
  }

  .timeline-date {
    font-size: 0.85rem !important;
  }

  .timeline-item h2,
  .timeline-item h3 {
    font-size: 1.05rem;
  }

  .timeline-item p:not(.timeline-date) {
    font-size: 0.88rem;
  }

  /* Contact page */
  .contact-hero {
    padding: 60px 0;
  }

  .contact-hero::after {
    font-size: clamp(4rem, 12vw, 10rem);
  }

  .contact-links {
    flex-direction: column;
    gap: 14px;
  }

  .contact-links a {
    width: 100%;
    text-align: center;
  }

  /* Education details */
  .education-logo {
    width: 70px;
    height: 70px;
  }

  .education-details h3 {
    font-size: 0.92rem;
    min-height: auto;
  }

  .education-details p {
    font-size: 0.8rem;
  }

  .gpa-badge {
    padding: 5px 12px;
  }

  .gpa-value {
    font-size: 0.95rem;
  }

  .spm-grades-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 4px;
  }

  .spm-grade-item {
    padding: 5px;
  }

  .spm-grade {
    font-size: 0.78rem;
  }

  .spm-subject {
    font-size: 0.55rem;
  }
}

@media (max-width: 480px) {
  .project-visual {
    min-height: 160px;
  }

  .visual-label {
    font-size: 0.6rem;
    left: 12px;
    top: 12px;
  }

  .timeline-item {
    padding: 14px 8px;
  }

  .contact-hero {
    padding: 48px 0;
  }
}
```

- [ ] **Step 2: Test special sections on mobile**

Test each page at 375px:

**about.html:**
- Content panels stack vertically
- Education section cards are full-width
- SPM grades grid is 2-column

**journey.html:**
- Timeline items have proper spacing
- Timeline dots and lines are visible
- Date and title are readable

**contact.html:**
- Contact links stack vertically
- CTA buttons are full-width

**services.html:**
- Service cards stack
- CTA panel is readable

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: add mobile layouts for content panels and special sections"
```

---

### Task 7: Header & Footer Mobile Optimization

**Files:**
- Modify: `src/style.css:126-139` (header), `1250-1264` (footer)
- Test: Manual testing on all pages

**Interfaces:**
- Consumes: `.site-header`, `.site-footer`, `.brand` elements
- Produces: Compact header and stacked footer on mobile

- [ ] **Step 1: Add header and footer mobile styles**

Add to `src/style.css` after line 1264 (after `.site-footer p` block):

```css
/* Header & Footer Mobile */
@media (max-width: 767px) {
  .site-header {
    height: 68px;
    padding: 0 16px;
  }

  .brand {
    font-size: 1rem;
    gap: 10px;
  }

  .brand-mark {
    width: 34px;
    height: 34px;
    font-size: 0.95rem;
    border-radius: 8px;
  }

  .site-footer {
    flex-direction: column;
    align-items: flex-start;
    gap: 14px;
    padding: 24px 16px;
  }

  .site-footer p {
    font-size: 0.75rem;
    margin: 0;
  }

  .site-footer .brand {
    margin-bottom: 4px;
  }
}

@media (max-width: 480px) {
  .site-header {
    height: 64px;
    padding: 0 12px;
  }

  .brand {
    font-size: 0.95rem;
  }

  .brand-mark {
    width: 32px;
    height: 32px;
    font-size: 0.9rem;
  }

  .site-footer {
    padding: 20px 12px;
    gap: 12px;
  }

  .site-footer p {
    font-size: 0.7rem;
  }
}
```

- [ ] **Step 2: Test header and footer on mobile**

Test at 375px on any page:
- Header is compact, brand is visible
- Menu toggle is easily tappable
- Footer brand, copyright, and tagline stack vertically
- All footer elements are readable

Test at 320px:
- Header doesn't overflow
- Footer text wraps properly

- [ ] **Step 3: Commit**

```bash
git add src/style.css
git commit -m "feat: optimize header and footer for mobile screens"
```

---

### Task 8: Final Verification & Cross-Page Testing

**Files:**
- No file changes — verification only
- Test: Manual testing across all pages and breakpoints

**Interfaces:**
- Consumes: All mobile styles from Tasks 1-7
- Produces: Verified consistent mobile experience across all pages

- [ ] **Step 1: Test all pages at key breakpoints**

Create a testing checklist and verify each:

**Breakpoint: 320px (very small phone)**
- [ ] index.html — no horizontal scroll, hero stacked, nav works
- [ ] about.html — content panels readable, education stacked
- [ ] projects.html — cards stacked, visuals visible
- [ ] skills.html — skills grid single column
- [ ] journey.html — timeline readable
- [ ] contact.html — links stacked, buttons full-width
- [ ] services.html — service cards stacked

**Breakpoint: 375px (standard phone)**
- [ ] All pages — verify layouts from 320px still work
- [ ] Check that 2-column grids haven't kicked in prematurely

**Breakpoint: 480px (large phone)**
- [ ] index.html — principles and feature links should be 2-column
- [ ] skills.html — skills grid should be 2-column
- [ ] Verify touch targets are still adequate

**Breakpoint: 768px (tablet)**
- [ ] All pages — verify 3-column grids are restored
- [ ] Nav toggle should be hidden, desktop nav visible
- [ ] Hero should show side-by-side layout

**Breakpoint: 1024px (desktop)**
- [ ] All pages — verify desktop layout is unchanged
- [ ] Compare to original layout visually

- [ ] **Step 2: Test orientation change on mobile**

On mobile device or DevTools:
- Open index.html in portrait mode at 375px
- Rotate to landscape — verify layout remains stable
- Open mobile nav in portrait, rotate — nav should remain functional
- Test on other pages

- [ ] **Step 3: Test touch interactions**

On touch device:
- Tap all buttons — verify adequate touch targets
- Swipe/scroll — verify no horizontal scroll on any page
- Pinch-zoom should be disabled (meta viewport already set)
- Test mobile nav open/close gestures

- [ ] **Step 4: Run build and preview**

```bash
npm run build
npm run preview
```

Open preview in browser at mobile width and verify everything works.

- [ ] **Step 5: Final commit**

```bash
git add docs/superpowers/specs/2026-12-05-mobile-responsiveness-design.md docs/superpowers/plans/2026-12-05-mobile-responsiveness.md
git commit -m "docs: add mobile responsiveness design and implementation plan"
```

---

## Summary

This plan implements comprehensive mobile-first responsiveness across all 7 pages of your e-portfolio using a progressive enhancement approach. Each task is independently testable and commits to a clear deliverable.

**Total tasks:** 8  
**Estimated changes:** ~400 lines of CSS additions to `src/style.css`  
**Risk level:** Low — all changes are additive and non-breaking to desktop

The implementation preserves your existing desktop experience while ensuring the portfolio works beautifully on phones (320px+), tablets (768px+), and all devices in between.
