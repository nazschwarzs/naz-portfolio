# Mobile-First Responsiveness Design
**Date:** 2026-12-05  
**Scope:** Refined static e-portfolio with improved mobile and tablet layouts  
**Status:** Design ready for implementation

---

## Intent & Why

Your e-portfolio currently prioritizes desktop experiences. While a menu toggle exists, mobile navigation styling is incomplete, and layout grids don't gracefully adapt to small screens. This causes awkward text overflow, inaccessible touch targets, and floating card overlaps on phones.

We're refining the existing static multi-page structure to work beautifully across all devices—from small phones (320px) through tablets to desktop. This keeps your current separate HTML pages intact while systematically improving the responsive layer.

---

## Goals

- **Mobile navigation:** Fully functional, accessible, smooth `.is-open` overlay with proper styling
- **Touch-friendly:** All buttons and links ≥ 44×44px minimum
- **Layout stacking:** Grids collapse appropriately at each breakpoint; no awkward overflow
- **Typography scale:** Headings and body text remain readable and proportional on mobile
- **Hero section:** Profile frame, floating cards, and orbits reposition cleanly on small screens
- **Consistent experience:** Every page (index, about, projects, skills, journey, contact, services) works equally well on mobile

## Non-Goals

- Converting to a Single Page Application
- Adding new content or features
- Changing the design language, colors, or brand
- Restructuring the multi-page architecture

## Constraints

- Must work across all existing HTML pages
- Preserve all animations and interactions
- Keep Vite as build tool
- No breaking changes to desktop layout
- Maintain accessibility (ARIA labels, semantic HTML already in place)

---

## Approaches Considered

### 1. Progressive Enhancement ✓ **Selected**
**How it works:** Keep all existing desktop styles as-is, layer mobile overrides on top using `max-width` media queries. Start defensive—only change what breaks on mobile.

**Pros:**
- Zero risk to desktop experience
- Easier to verify: compare desktop before/after, then mobile before/after
- Faster to implement
- Clear what changed and why

**Cons:**
- Technically not "mobile-first" in the architecture sense
- CSS is less optimized (desktop styles load on mobile too)

**Why we picked it:** Your desktop layout is polished and works well. We don't need to rearchitect; we just need to fix the mobile experience without disrupting what's already good.

---

### 2. Mobile-First Rewrite
**How it works:** Restructure the entire CSS to define base styles for 320px phones, then use `min-width` media queries to scale up. Mobile styles would be the default; desktop would layer on top.

**Pros:**
- Technically correct architecture
- Smaller CSS footprint for mobile devices
- Forces mobile-first thinking at every rule

**Cons:**
- Requires touching nearly every style rule
- Higher risk of breaking desktop layouts
- Longer development and testing cycle
- Harder to verify because nearly everything changed

**Why we rejected it:** You need this done safely and quickly. The progressive approach is a better fit.

---

## The Design

### Breakpoints & Layout Strategy

```
320px ──────────────────────────────────────────────────────
      Very small phones (iPhone SE, older Android)
      • Single column everywhere
      • Minimal padding
      • Stacked header

480px ──────────────────────────────────────────────────────
      Small phones (iPhone 12 mini, most modern phones)
      • Single column still dominant
      • Some 2-column opportunities (skills, education)
      • Increased padding

768px ──────────────────────────────────────────────────────
      Tablets (iPad mini, standard tablets)
      • 2-column layouts possible
      • Wider content area
      • Better breathing room

1024px ─────────────────────────────────────────────────────
      Large tablets / Small laptops (iPad Pro, desktop)
      • Full 3-column and multi-column layouts
      • Desktop experience (existing styles apply)
```

### Mobile Navigation

**Current state:** `.menu-toggle` button exists, but `.is-open` class has no CSS definition.

**New behavior:**

```css
/* Mobile nav hidden by default on < 768px */
@media (max-width: 767px) {
  .menu-toggle {
    display: block;  /* Currently hidden */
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
    gap: 0;
    background: rgba(6, 14, 24, 0.98);
    backdrop-filter: blur(20px);
    padding: 100px 24px 40px;
    transform: translateX(-100%);
    transition: transform 0.3s ease;
    z-index: 90;
    opacity: 0;
    pointer-events: none;
  }

  .site-nav.is-open {
    transform: translateX(0);
    opacity: 1;
    pointer-events: auto;
  }

  .site-nav a {
    width: 100%;
    padding: 16px 0;
    font-size: 1rem;
    border-bottom: 1px solid var(--line);
  }

  .site-nav .nav-cta {
    width: 100%;
    text-align: center;
    margin-top: 20px;
  }
}

@media (min-width: 768px) {
  .menu-toggle {
    display: none;
  }
  /* Desktop nav remains visible */
}
```

**JavaScript behavior:** Already correct in `src/main.js`—just needs CSS to work.

---

### Hero Section (Mobile)

**Current state:** `grid-template-columns: 1.1fr 0.9fr` creates side-by-side layout. On mobile, this causes cramping.

**New behavior:**

```css
@media (max-width: 767px) {
  .hero {
    grid-template-columns: 1fr;
    padding-block: 60px 60px;
    gap: 40px;
  }

  .hero-art {
    min-height: 320px;
    order: -1;  /* Profile frame appears above text on mobile */
  }

  .profile-frame {
    width: 180px;  /* Reduced from 240px */
  }

  /* Reposition floating cards to avoid overlap */
  .hero-art .card-code {
    left: 50%;
    transform: translateX(-50%) rotate(-4deg) scale(0.75);
    top: 10px;
    width: 180px;
  }

  .hero-art .card-note {
    right: auto;
    left: 50%;
    transform: translateX(-50%) rotate(3deg) scale(0.75);
    bottom: auto;
    top: 160px;
  }

  .hero-art .hero-stamp {
    display: none;  /* Too cramped on mobile */
  }

  .hero h1 {
    font-size: clamp(2rem, 5vw, 3rem);
  }

  .hero-lede {
    font-size: 1rem;
  }

  .hero-actions {
    flex-direction: column;
    width: 100%;
  }

  .button {
    width: 100%;
    justify-content: center;
  }

  .orbit-one,
  .orbit-two {
    display: none;  /* Orbits too large for mobile */
  }
}

@media (max-width: 480px) {
  .profile-frame {
    width: 160px;
  }

  .hero-art .card-code,
  .hero-art .card-note {
    width: 140px;
    transform: scale(0.65);
  }

  .hero h1 {
    font-size: clamp(1.75rem, 4.5vw, 2.5rem);
  }
}
```

---

### Grid Layouts (Principles, Projects, Skills)

**Current state:** 3-column grids on desktop, no mobile fallback.

**New behavior:**

```css
/* Principles, features, education sections */
.principles,
.feature-links,
.education-section {
  grid-template-columns: 1fr;  /* Mobile: single column */
  gap: 16px;
}

@media (min-width: 480px) {
  .principles,
  .feature-links {
    grid-template-columns: repeat(2, 1fr);  /* 2 columns on small mobile+ */
  }
}

@media (min-width: 768px) {
  .principles,
  .feature-links {
    grid-template-columns: repeat(3, 1fr);  /* 3 columns on tablet+ */
  }
}

/* Projects grid */
.project-grid {
  grid-template-columns: 1fr;  /* Mobile: single column */
  gap: 20px;
}

@media (min-width: 768px) {
  .project-grid {
    grid-template-columns: repeat(2, 1fr);  /* 2 columns on tablet+ */
  }
}

@media (min-width: 1024px) {
  .project-grid {
    grid-template-columns: repeat(2, 1fr);  /* Keep 2-column on desktop */
  }
}

/* Featured project spans full width on mobile */
.project-featured {
  grid-column: span 1;  /* Mobile: single column */
  grid-template-columns: 1fr;
  display: flex;
  flex-direction: column;
}

@media (min-width: 1024px) {
  .project-featured {
    grid-column: span 2;
    grid-template-columns: 1.1fr 0.9fr;
    display: grid;
  }
}

/* Skills grid */
.skills-grid {
  grid-template-columns: 1fr;  /* Mobile: single column */
  gap: 16px;
}

@media (min-width: 480px) {
  .skills-grid {
    grid-template-columns: repeat(2, 1fr);  /* 2 columns on small mobile+ */
  }
}

@media (min-width: 768px) {
  .skills-grid {
    grid-template-columns: repeat(2, 1fr);  /* Keep 2-column on tablet */
  }
}
```

---

### Typography & Spacing on Mobile

**Current state:** Font sizes use `clamp()` but may still feel cramped with tight line-height.

**New behavior:**

```css
@media (max-width: 767px) {
  h1 {
    font-size: clamp(2rem, 5vw, 3rem);
    line-height: 1.1;
    margin: 16px 0 20px;
  }

  h2 {
    font-size: clamp(1.5rem, 4vw, 2.2rem);
    line-height: 1.2;
    margin-bottom: 16px;
  }

  h3 {
    font-size: 1rem;
    line-height: 1.3;
  }

  p {
    font-size: 0.95rem;
    line-height: 1.6;
  }

  .body-copy {
    font-size: 0.95rem;
    line-height: 1.7;
  }

  .hero-lede {
    font-size: 1rem;
  }

  .eyebrow {
    font-size: 0.7rem;
    gap: 8px;
  }

  .section-kicker {
    gap: 12px;
  }
}

@media (max-width: 480px) {
  h1 {
    font-size: clamp(1.75rem, 4.5vw, 2.5rem);
    margin: 12px 0 16px;
  }

  h2 {
    font-size: clamp(1.3rem, 3.5vw, 2rem);
  }

  p {
    font-size: 0.9rem;
  }
}
```

**Spacing adjustments:**

```css
@media (max-width: 767px) {
  .page-wrap {
    width: 95%;  /* Wider margins on very small screens */
  }

  .section-block {
    padding-block: 40px 60px;  /* Reduced from 60px 100px */
  }

  .principle,
  .skill-panel,
  .content-panel {
    padding: 20px;  /* Reduced from 28px */
  }

  .intro-grid {
    grid-template-columns: 1fr;  /* Single column */
    gap: 24px;
    margin: 24px 0 32px;
  }

  .skills-layout {
    grid-template-columns: 1fr;  /* Single column */
    gap: 32px;
  }
}

@media (max-width: 480px) {
  .page-wrap {
    width: 100%;
    padding: 0 16px;
  }

  .section-block {
    padding-block: 32px 48px;
  }

  .principle {
    padding: 16px;
  }
}
```

---

### Touch Targets & Buttons

**Current state:** Buttons are 50px min-height, but may be harder to tap on small screens due to layout.

**New behavior:**

```css
@media (max-width: 767px) {
  .button {
    min-height: 48px;
    padding: 12px 20px;
    font-size: 0.95rem;
    width: 100%;  /* Full width on mobile */
  }

  .nav-cta,
  .project-link {
    min-height: 44px;
    min-width: 44px;
  }

  .menu-toggle {
    min-height: 44px;
    min-width: 44px;
    padding: 10px;
  }

  .feature-link {
    padding: 16px 20px;
    font-size: 0.9rem;
  }

  .site-nav a {
    padding: 16px 0;
    min-height: 48px;
    display: flex;
    align-items: center;
  }
}
```

---

### Content Panels (About, Services, Contact)

**Current state:** Two-column layouts like `.content-panel` don't adapt to mobile.

**New behavior:**

```css
@media (max-width: 767px) {
  .content-panel {
    display: flex !important;
    flex-direction: column;
    gap: 24px;
  }

  .content-panel > div {
    width: 100%;
  }

  .contact-links {
    flex-direction: column;
    gap: 16px;
  }

  .contact-links a {
    width: 100%;
    text-align: center;
  }
}
```

---

### Project Cards & Visuals

**Current state:** Dashboard mocks, shapes, and lab windows may overflow on mobile.

**New behavior:**

```css
@media (max-width: 767px) {
  .project-visual {
    min-height: 200px;  /* Reduced from 260px */
    padding: 20px;
  }

  .dashboard-mock,
  .lab-window {
    width: 100%;
  }

  .campus-shapes {
    width: 150px;
    height: 110px;
  }

  .shape {
    width: 50px;
    height: 50px;
    font-size: 1.3rem;
  }

  .visual-index {
    font-size: 2rem;
  }

  .project-info {
    padding: 20px;
    flex-direction: column;
    gap: 16px;
  }

  .project-link {
    width: 44px;
    height: 44px;
  }
}
```

---

### Timeline (Journey Page)

**Current state:** Timeline is left-aligned, but scrolls awkwardly on mobile.

**New behavior:**

```css
@media (max-width: 767px) {
  .timeline {
    max-width: 100%;
    margin-inline: 0;
  }

  .timeline-item {
    padding: 16px 12px;
    margin-left: 0;
  }

  .timeline-item:not(:last-child)::before {
    left: 2px;  /* Narrow timeline line */
  }

  .timeline-date {
    font-size: 0.85rem;
  }

  .timeline-item h2,
  .timeline-item h3 {
    font-size: 1.1rem;
  }
}
```

---

### Education Section (About Page)

**Current state:** `.education-section` is a flex row that wraps poorly on mobile.

**New behavior:**

```css
@media (max-width: 900px) {
  .education-section {
    flex-direction: column !important;
    gap: 16px;
  }

  .education-item {
    min-width: 100%;
  }
}

@media (max-width: 767px) {
  .education-logo {
    width: 70px;
    height: 70px;
  }

  .education-details h3 {
    font-size: 0.95rem;
  }

  .spm-grades-grid {
    grid-template-columns: repeat(2, 1fr);  /* 2-column on mobile */
    gap: 4px;
  }
}
```

---

### Header (Sticky)

**Current state:** Header padding uses `max(5vw, calc(...))` which may feel cramped on mobile.

**New behavior:**

```css
@media (max-width: 767px) {
  .site-header {
    height: 70px;  /* Reduced from 80px */
    padding: 0 16px;
  }

  .brand {
    font-size: 1rem;
    gap: 8px;
  }

  .brand-mark {
    width: 32px;
    height: 32px;
    font-size: 0.95rem;
  }
}
```

---

### Footer

**Current state:** Footer may wrap awkwardly on mobile.

**New behavior:**

```css
@media (max-width: 767px) {
  .site-footer {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
    padding: 20px 16px;
  }

  .site-footer p {
    font-size: 0.75rem;
  }
}
```

---

## Implementation Plan

**Phase 1: Mobile Navigation**
- Add `.is-open` overlay styling
- Hide desktop nav on mobile, show toggle
- Test on all pages at 480px and 320px

**Phase 2: Hero & Layout Stacking**
- Single-column hero on mobile
- Reposition floating cards
- Hide orbits on mobile
- Test profile frame and buttons

**Phase 3: Grid Collapses**
- Principles grid: 3-column → 2-column (480px) → 1-column (mobile)
- Projects grid: 2-column → 1-column (mobile)
- Skills grid: 2-column → 1-column (mobile)
- Education section: row → column (mobile)

**Phase 4: Spacing & Typography**
- Typography scales for small screens
- Padding/margin adjustments
- Line-height increases for readability

**Phase 5: Refinements & Testing**
- Touch targets verified on each page
- Timeline, timeline cards, content panels checked
- Cross-browser testing (Chrome, Safari, Firefox on iOS/Android)
- Form elements (contact page) checked

---

## What's Left to the Builder

- Write all CSS media query rules in `src/style.css`
- Test on actual mobile devices (not just browser dev tools)
- Adjust specific numeric values (widths, padding, font sizes) based on visual testing
- May need minor tweaks to `src/main.js` if mobile nav scroll behavior needs refinement
- Verify no layout shifts or unexpected reflows

---

## Success Criteria

- ✓ Navigation toggle works and looks good on mobile
- ✓ All layouts stack to single column ≤ 480px
- ✓ All buttons and links are ≥ 44×44px
- ✓ Hero section is clean and uncluttered on mobile (no overlapping cards)
- ✓ Typography remains readable on smallest screens
- ✓ Every page (index, about, projects, skills, journey, contact, services) works equally well on mobile
- ✓ No horizontal scrolling on mobile
- ✓ Desktop layout unchanged
- ✓ All existing animations and interactions still work

---

## Notes for Review

This design is **additive and safe**—it only adds `max-width` media queries and doesn't change any existing desktop styles. If something doesn't look right on mobile after implementation, we can adjust individual breakpoints or spacing values without affecting desktop.

The breakpoints (480px, 768px, 1024px) are industry-standard and cover the vast majority of real devices.
