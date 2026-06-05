# SaaS Section Patterns — Complete Reference

> Production-quality catalog of every major SaaS landing-page section.
> Each entry includes purpose, layout variants (ASCII wireframes), design specs,
> key elements, interaction details, performance notes, accessibility guidance,
> and a minimal HTML code skeleton.

---

## Table of Contents

1. [Navigation](#1-navigation)
2. [Hero](#2-hero)
3. [Logo Bar](#3-logo-bar)
4. [Value Proposition](#4-value-proposition)
5. [Features](#5-features)
6. [How It Works](#6-how-it-works)
7. [Testimonials](#7-testimonials)
8. [Pricing](#8-pricing)
9. [Stats / Metrics](#9-stats--metrics)
10. [Compare](#10-compare)
11. [Integrations](#11-integrations)
12. [FAQs](#12-faqs)
13. [CTA](#13-cta)
14. [Resources](#14-resources)
15. [Team](#15-team)
16. [Contact](#16-contact)
17. [Newsletter / Email Capture](#17-newsletter--email-capture)
18. [Divider](#18-divider)
19. [Footer](#19-footer)

---

## 1. Navigation

**Purpose:** Primary wayfinding. Persists across all pages; houses brand mark, links, and primary CTA.

### Layout Variants

#### A — Top Bar (most common)
```
┌──────────────────────────────────────────────────┐
│ [Logo]   Home  Features  Pricing  Blog   [CTA]   │
└──────────────────────────────────────────────────┘
```

#### B — Mega Menu
```
┌──────────────────────────────────────────────────┐
│ [Logo]  Products▾  Solutions▾  Resources▾  [CTA] │
├──────────────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌─────────┐            │
│  │ Product1│ │ Product2│ │ Product3│  Featured   │
│  │  desc…  │ │  desc…  │ │  desc…  │  [image]   │
│  └─────────┘ └─────────┘ └─────────┘            │
└──────────────────────────────────────────────────┘
```

#### C — Mobile Hamburger
```
┌────────────────────┐
│ [Logo]        [☰]  │
└────────────────────┘
        ↓ tap
┌────────────────────┐
│  Home              │
│  Features          │
│  Pricing           │
│  Blog              │
│  ──────────        │
│  [CTA Button]      │
└────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Height | 64–80 px (desktop), 56 px (mobile) |
| Logo height | 28–36 px |
| Nav font | 14–16 px / 500 weight |
| CTA button | 14 px / 600 weight, 12 px 24 px padding |
| Sticky shadow | `0 1px 3px rgba(0,0,0,.08)` on scroll |
| Z-index | 1000 |
| Backdrop blur (glass) | `backdrop-filter: blur(12px)` + `bg: rgba(255,255,255,.72)` |
| Contrast | Text ≥ 4.5:1 against background |

### Key Elements
- Brand logo (SVG, < 5 KB)
- 4–6 nav links max
- Primary CTA button (contrasting color)
- Mobile hamburger trigger (≥ 44 × 44 px touch target)
- Optional: search, theme toggle, language picker

### Interaction Details
- **Sticky:** Shrinks from 80 → 64 px on scroll; transition 200 ms ease
- **Mega menu:** Opens on hover (desktop) / tap (mobile); 150 ms fade-in
- **Mobile drawer:** Slides from right; overlay at `rgba(0,0,0,.4)`; 250 ms ease-out
- **Active link:** Underline offset 4 px, color accent, 150 ms transition

### Performance Notes
- Inline critical CSS for nav to avoid FOUC
- Lazy-load mega-menu images; use `loading="lazy"` or IntersectionObserver
- Avoid layout shift: reserve fixed height in CSS

### Accessibility
- `<nav aria-label="Main navigation">`
- Hamburger: `aria-expanded="false"`, `aria-controls="mobile-menu"`
- Mega menu: `aria-haspopup="true"`, sub-items in `role="menu"`
- Skip link: `<a href="#main" class="sr-only focus:not-sr-only">Skip to content</a>`
- Focus trap inside mobile drawer

### Code Skeleton
```html
<header class="nav" role="banner">
  <a href="#main" class="skip-link">Skip to content</a>
  <a href="/" class="nav__logo" aria-label="Home">
    <img src="/logo.svg" alt="Brand" width="120" height="32" />
  </a>
  <nav aria-label="Main navigation">
    <ul class="nav__links" role="menubar">
      <li role="none"><a href="/features" role="menuitem">Features</a></li>
      <li role="none"><a href="/pricing" role="menuitem">Pricing</a></li>
      <li role="none"><a href="/blog" role="menuitem">Blog</a></li>
    </ul>
  </nav>
  <a href="/signup" class="nav__cta btn btn--primary">Get Started</a>
  <button class="nav__hamburger" aria-label="Open menu"
          aria-expanded="false" aria-controls="mobile-menu">
    <span class="hamburger-icon"></span>
  </button>
</header>
```

---

## 2. Hero

**Purpose:** First impression. Communicates the core value proposition in < 5 seconds. Drives the primary conversion action.

### Layout Variants

#### A — Centered Hero (most popular)
```
┌──────────────────────────────────────────────────┐
│                                                  │
│              [Badge / Eyebrow]                   │
│         ══════════════════════                   │
│          MAIN HEADLINE (H1)                      │
│         ══════════════════════                   │
│       Supporting paragraph text                  │
│       that explains the value.                   │
│                                                  │
│       [Primary CTA]  [Secondary CTA]             │
│                                                  │
│           ┌────────────────────┐                 │
│           │                    │                 │
│           │   Product Image    │                 │
│           │   or Screenshot    │                 │
│           │                    │                 │
│           └────────────────────┘                 │
└──────────────────────────────────────────────────┘
```

#### B — Split / Two-Column Hero
```
┌──────────────────────────────────────────────────┐
│                                                  │
│  [Badge]                    ┌──────────────┐     │
│                             │              │     │
│  MAIN HEADLINE              │  Product     │     │
│  ═══════════                │  Screenshot  │     │
│  Supporting text            │  or 3D       │     │
│  here with details.        │  Visual      │     │
│                             │              │     │
│  [Primary CTA] [Link→]     └──────────────┘     │
│                                                  │
└──────────────────────────────────────────────────┘
```

#### C — Text-Only Hero
```
┌──────────────────────────────────────────────────┐
│                                                  │
│                                                  │
│         MAIN HEADLINE — LARGE (H1)               │
│         ══════════════════════════                │
│         Short paragraph. One or two              │
│         lines only.                              │
│                                                  │
│         [Primary CTA]  [Secondary]               │
│                                                  │
└──────────────────────────────────────────────────┘
```

#### D — Story-Driven Hero
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────┐    │
│  │          Background Video / Lottie       │    │
│  │                                          │    │
│  │     HEADLINE overlaid on media           │    │
│  │     Subtitle text                        │    │
│  │     [CTA Button]                         │    │
│  │                                          │    │
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 80–120 px top, 60–100 px bottom |
| H1 font size | 48–72 px desktop / 32–40 px mobile |
| H1 weight | 700–800 |
| H1 line-height | 1.1–1.2 |
| H1 max-width | 720 px (centered), 560 px (split) |
| Subtitle font | 18–20 px / 400 weight / line-height 1.6 |
| Subtitle max-width | 580 px |
| CTA button | 16–18 px, padding 16 px 32 px, border-radius 8–12 px |
| Image max-width | 1200 px, border-radius 12–16 px, shadow `0 24px 48px rgba(0,0,0,.12)` |
| Badge | 13–14 px, uppercase, letter-spacing 0.5 px, pill shape |
| Contrast | H1 ≥ 7:1, subtitle ≥ 4.5:1 |

### Key Elements
- Eyebrow / badge (optional): "New", "Just launched", category label
- H1 headline: 6–12 words, benefit-driven
- Supporting paragraph: 1–2 sentences
- Primary CTA: High-contrast button
- Secondary CTA: Ghost button or text link with arrow
- Visual: Product screenshot, 3D render, illustration, or video
- Optional: Social proof strip below CTA (avatars + "Join 10k+ teams")

### Interaction Details
- **CTA hover:** Scale 1.02, shadow deepens, 150 ms ease
- **Image entrance:** Fade-up + slight scale (0.96 → 1), 600 ms ease-out, 200 ms delay
- **Text entrance:** Stagger children 80 ms apart, translateY(20px) → 0, opacity 0 → 1
- **Background gradient animation:** Subtle hue shift over 8 s, `animation: gradientShift 8s ease infinite`
- **Video autoplay:** Muted, loop, playsinline; pause when not in viewport

### Performance Notes
- Hero image: Use `<img fetchpriority="high">` — it is the LCP element
- Provide `width` and `height` attributes to prevent CLS
- Use responsive `srcset` for 1x / 2x / mobile
- Inline critical hero CSS
- Defer non-critical JS below the fold

### Accessibility
- H1 must be the only `<h1>` on the page
- Background video: `aria-hidden="true"`, provide text alternative
- CTA: Descriptive text ("Start free trial" not "Click here")
- Sufficient contrast on text overlaid on images (use overlay gradient)
- `prefers-reduced-motion`: disable entrance animations

### Code Skeleton
```html
<section class="hero" aria-labelledby="hero-heading">
  <div class="hero__container">
    <span class="hero__badge">New Feature</span>
    <h1 id="hero-heading" class="hero__title">
      Ship faster with less friction
    </h1>
    <p class="hero__subtitle">
      The all-in-one platform that helps modern teams build,
      deploy, and iterate without the overhead.
    </p>
    <div class="hero__actions">
      <a href="/signup" class="btn btn--primary btn--lg">Start Free Trial</a>
      <a href="/demo" class="btn btn--ghost btn--lg">Watch Demo →</a>
    </div>
    <div class="hero__visual">
      <img src="/hero-screenshot.webp"
           srcset="/hero-screenshot-1x.webp 1x, /hero-screenshot-2x.webp 2x"
           alt="Dashboard showing real-time analytics"
           width="1200" height="760"
           fetchpriority="high" />
    </div>
  </div>
</section>
```

---

## 3. Logo Bar

**Purpose:** Social proof via brand association. Shows who uses / trusts the product. Reduces buyer anxiety.

### Layout Variants

#### A — Scrolling / Marquee
```
┌──────────────────────────────────────────────────┐
│  Trusted by 500+ companies                      │
│  ← [Logo1] [Logo2] [Logo3] [Logo4] [Logo5] →   │
│     (infinite scroll)                            │
└──────────────────────────────────────────────────┘
```

#### B — Static Grid
```
┌──────────────────────────────────────────────────┐
│         Trusted by industry leaders              │
│  [Logo1]  [Logo2]  [Logo3]  [Logo4]  [Logo5]    │
└──────────────────────────────────────────────────┘
```

#### C — Tiered (logos + text)
```
┌──────────────────────────────────────────────────┐
│  Enterprise Partners                             │
│  [Logo1]  [Logo2]  [Logo3]                       │
│  ──────────────────────────                      │
│  Startup Partners                                │
│  [Logo4]  [Logo5]  [Logo6]  [Logo7]              │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 40–60 px vertical |
| Logo height | 24–36 px (uniform) |
| Logo opacity | 0.4–0.6 (grayscale), 1.0 on hover |
| Logo gap | 48–80 px |
| Marquee speed | 30–50 px/s |
| Title font | 14–16 px / 500 weight / muted color |
| Background | Same as surrounding or subtle contrast band |

### Key Elements
- Section title: "Trusted by…", "Powering teams at…", "Used by…"
- 5–8 logos (sweet spot); avoid > 12
- Logos should be recognizable brands in your ICP
- Grayscale by default → color on hover (subtle authority cue)

### Interaction Details
- **Marquee:** CSS `@keyframes` scroll, `animation-play-state: paused` on hover
- **Hover:** Opacity 0.5 → 1.0, grayscale → color, 200 ms ease
- **Entrance:** Fade-in group, 400 ms

### Performance Notes
- Logos: SVG preferred (< 3 KB each), inline if ≤ 5
- Marquee: Use CSS animation, not JS intervals
- `content-visibility: auto` if below fold

### Accessibility
- `<section aria-label="Trusted by">`
- Each logo: `<img alt="Company Name logo" />`
- Marquee: `prefers-reduced-motion: reduce` → static layout
- Do not use `aria-hidden` on logos; they convey meaning

### Code Skeleton
```html
<section class="logo-bar" aria-label="Trusted by leading companies">
  <p class="logo-bar__title">Trusted by 500+ teams worldwide</p>
  <div class="logo-bar__track" aria-roledescription="marquee">
    <div class="logo-bar__scroll">
      <img src="/logos/acme.svg" alt="Acme Corp logo" height="32" width="96" />
      <img src="/logos/globex.svg" alt="Globex logo" height="32" width="96" />
      <img src="/logos/initech.svg" alt="Initech logo" height="32" width="96" />
      <img src="/logos/umbrella.svg" alt="Umbrella logo" height="32" width="96" />
      <img src="/logos/wayne.svg" alt="Wayne Ent logo" height="32" width="96" />
      <!-- duplicate set for seamless loop -->
    </div>
  </div>
</section>
```

---

## 4. Value Proposition

**Purpose:** Crystallize the core benefit in a single bold statement, often backed by metrics. Bridges hero → features.

### Layout Variants

#### A — Statement
```
┌──────────────────────────────────────────────────┐
│                                                  │
│     "We help teams ship 3× faster               │
│      with half the engineering effort."          │
│                                                  │
└──────────────────────────────────────────────────┘
```

#### B — Metrics Row
```
┌──────────────────────────────────────────────────┐
│                                                  │
│     10M+           99.9%           3×            │
│   Requests/day    Uptime       Faster Deploys    │
│                                                  │
└──────────────────────────────────────────────────┘
```

#### C — Before / After
```
┌──────────────────────────────────────────────────┐
│  ┌─────────────────┐   →   ┌─────────────────┐  │
│  │   BEFORE         │       │   AFTER          │  │
│  │ Manual deploys   │       │ One-click CI/CD  │  │
│  │ 4-hour cycles    │       │ 12-min cycles    │  │
│  │ Fragile scripts  │       │ Infra-as-code    │  │
│  └─────────────────┘       └─────────────────┘  │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 60–80 px vertical |
| Statement font | 28–40 px / 600 weight / line-height 1.3 |
| Metric number | 48–64 px / 700 weight |
| Metric label | 14–16 px / 400 weight / muted |
| Max-width | 800 px centered |
| Before/After cards | border-radius 12 px, subtle shadow |

### Key Elements
- Bold statement or headline
- Optional: 3 metrics in a row (number + label)
- Before/After comparison panels
- Subtle background differentiation (light gray band or gradient)

### Interaction Details
- **Counter animation:** Count up from 0 on scroll-into-view, 1.5 s duration, easeOut
- **Before/After:** Slide-in from opposite sides, 500 ms, stagger 100 ms
- **Statement:** Fade-in + subtle scale 0.98 → 1, 600 ms

### Performance Notes
- Use IntersectionObserver to trigger counter animations
- Avoid heavy background images; prefer CSS gradients

### Accessibility
- Metrics: Use `<dl>` with `<dt>` (label) and `<dd>` (value)
- Counter animation: Provide final value in markup; animate visually only
- Before/After: Use descriptive headings, not just "Before" / "After"

### Code Skeleton
```html
<section class="value-prop" aria-labelledby="vp-heading">
  <h2 id="vp-heading" class="value-prop__statement">
    We help teams ship 3× faster with half the engineering effort.
  </h2>
  <dl class="value-prop__metrics">
    <div class="metric">
      <dd class="metric__number" data-target="10000000">10M+</dd>
      <dt class="metric__label">Requests per day</dt>
    </div>
    <div class="metric">
      <dd class="metric__number" data-target="99.9">99.9%</dd>
      <dt class="metric__label">Uptime SLA</dt>
    </div>
    <div class="metric">
      <dd class="metric__number" data-target="3">3×</dd>
      <dt class="metric__label">Faster deploys</dt>
    </div>
  </dl>
</section>
```

---

## 5. Features

**Purpose:** Detail what the product does. Each feature maps to a user benefit. The most content-rich section.

### Layout Variants

#### A — Bento Grid
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────┐  ┌────────┐  ┌────────┐   │
│  │                  │  │        │  │        │   │
│  │   Feature 1      │  │ Feat 2 │  │ Feat 3 │   │
│  │   (large card)   │  │        │  │        │   │
│  │                  │  ├────────┤  ├────────┤   │
│  ├──────────────────┤  │        │  │        │   │
│  │   Feature 4      │  │ Feat 5 │  │ Feat 6 │   │
│  │   (medium)       │  │        │  │        │   │
│  └──────────────────┘  └────────┘  └────────┘   │
└──────────────────────────────────────────────────┘
```

#### B — Alternating (Zig-Zag)
```
┌──────────────────────────────────────────────────┐
│  ┌──────────┐  ┌──────────────────────────┐      │
│  │  Image   │  │  Feature Title            │      │
│  │          │  │  Description text…        │      │
│  └──────────┘  └──────────────────────────┘      │
│                                                  │
│  ┌──────────────────────────┐  ┌──────────┐      │
│  │  Feature Title            │  │  Image   │      │
│  │  Description text…        │  │          │      │
│  └──────────────────────────┘  └──────────┘      │
└──────────────────────────────────────────────────┘
```

#### C — Feature Cards
```
┌──────────────────────────────────────────────────┐
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  │
│  │ [Icon]     │  │ [Icon]     │  │ [Icon]     │  │
│  │ Title      │  │ Title      │  │ Title      │  │
│  │ Desc…      │  │ Desc…      │  │ Desc…      │  │
│  └────────────┘  └────────────┘  └────────────┘  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  │
│  │ [Icon]     │  │ [Icon]     │  │ [Icon]     │  │
│  │ Title      │  │ Title      │  │ Title      │  │
│  │ Desc…      │  │ Desc…      │  │ Desc…      │  │
│  └────────────┘  └────────────┘  └────────────┘  │
└──────────────────────────────────────────────────┘
```

#### D — Tabbed Features
```
┌──────────────────────────────────────────────────┐
│  [Tab 1]  [Tab 2]  [Tab 3]  [Tab 4]             │
│  ────────────────────────────────                │
│  ┌────────────────┐  Feature Title               │
│  │                │  Description text…           │
│  │  Screenshot    │  • Bullet point 1            │
│  │  for Tab 1     │  • Bullet point 2            │
│  │                │  [Learn more →]              │
│  └────────────────┘                              │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 80–120 px vertical |
| Section title (H2) | 32–40 px / 700 weight |
| Feature title (H3) | 20–24 px / 600 weight |
| Feature description | 15–16 px / 400 weight / line-height 1.6 |
| Card padding | 24–32 px |
| Card border-radius | 12–16 px |
| Card gap | 24–32 px |
| Icon size | 40–48 px, or 32 px in compact layout |
| Bento large card | span 2 cols |
| Tab indicator | 2 px bottom border, accent color |
| Max content width | 1200 px |

### Key Elements
- Section heading + optional subtitle
- 3–6 features (sweet spot); up to 9 in grid
- Each feature: icon, title (benefit-driven), description (2–3 lines)
- Optional: screenshot, link to detail page
- Optional: badge on featured/new items

### Interaction Details
- **Card hover:** translateY(-4px), shadow deepens, 200 ms ease
- **Bento grid:** Stagger reveal on scroll, 100 ms between cards
- **Tabs:** Content crossfade 250 ms; tab indicator slides 200 ms
- **Alternating images:** Parallax subtle (10–20 px) on scroll
- **Icons:** Color shift or subtle bounce on card hover

### Performance Notes
- Feature images: `loading="lazy"`, `decoding="async"`
- Use `<picture>` with WebP + fallback
- Tab content: Render all panels, toggle `hidden`; avoid re-renders
- Bento: Use CSS Grid, not absolute positioning

### Accessibility
- Section: `aria-labelledby` pointing to H2
- Cards: Semantic `<article>` or `<div>` with heading hierarchy
- Tabs: `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`
- Keyboard: Arrow keys navigate tabs; Enter/Space activates
- Icons: Decorative → `aria-hidden="true"`; meaningful → `role="img" aria-label="…"`

### Code Skeleton
```html
<section class="features" aria-labelledby="features-heading">
  <header class="features__header">
    <h2 id="features-heading">Everything you need to scale</h2>
    <p>Built for modern teams who move fast.</p>
  </header>
  <div class="features__grid">
    <article class="feature-card">
      <div class="feature-card__icon" aria-hidden="true">⚡</div>
      <h3 class="feature-card__title">Instant Deploys</h3>
      <p class="feature-card__desc">Push to git and go live in seconds with zero-config CI/CD.</p>
    </article>
    <article class="feature-card">
      <div class="feature-card__icon" aria-hidden="true">🔒</div>
      <h3 class="feature-card__title">Enterprise Security</h3>
      <p class="feature-card__desc">SOC 2, SSO, and role-based access out of the box.</p>
    </article>
    <article class="feature-card">
      <div class="feature-card__icon" aria-hidden="true">📊</div>
      <h3 class="feature-card__title">Real-time Analytics</h3>
      <p class="feature-card__desc">Monitor every metric that matters with live dashboards.</p>
    </article>
  </div>
</section>
```

---

## 6. How It Works

**Purpose:** Demystify the product. Show the user journey in 3–5 concrete steps. Reduces cognitive load and builds confidence.

### Layout Variants

#### A — Numbered Steps
```
┌──────────────────────────────────────────────────┐
│        How It Works                              │
│                                                  │
│   ①──────────②──────────③                        │
│                                                  │
│  Sign Up       Connect       Launch              │
│  Create your   Link your     Go live in          │
│  free account  tools         minutes             │
└──────────────────────────────────────────────────┘
```

#### B — Timeline / Vertical
```
┌──────────────────────────────────────────────────┐
│   How It Works                                   │
│                                                  │
│   ●─── Step 1: Sign Up                           │
│   │    Create your account in 30 seconds.        │
│   │                                              │
│   ●─── Step 2: Configure                         │
│   │    Connect your existing tools.              │
│   │                                              │
│   ●─── Step 3: Launch                            │
│        Deploy with one click.                    │
└──────────────────────────────────────────────────┘
```

#### C — Video Steps
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────┐   Step 1 of 3              │
│  │                  │   ═══════════              │
│  │  [Video Player]  │   Sign Up                  │
│  │                  │   Create your free account │
│  └──────────────────┘   in under a minute.       │
│                                                  │
│  [← Prev]   ● ○ ○   [Next →]                    │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 80–100 px vertical |
| Step number | 48–56 px / 700 weight, accent color or pill bg |
| Step title | 20–24 px / 600 weight |
| Step description | 15–16 px / 400 weight |
| Connector line | 2 px, dashed or solid, muted color |
| Step icon/number size | 48 px circle |
| Timeline dot | 12 px, accent fill, 2 px border |
| Gap between steps | 48–64 px horizontal, 40 px vertical |

### Key Elements
- Section heading ("How It Works" / "Get Started in 3 Steps")
- 3–5 steps (3 is ideal)
- Each step: number/icon, title, 1–2 line description
- Optional: illustration or screenshot per step
- Optional: connecting line or progress indicator

### Interaction Details
- **Scroll reveal:** Steps stagger in, 150 ms apart
- **Number pulse:** Circle scales 1 → 1.1 → 1 on enter, 400 ms
- **Timeline:** Line draws on scroll (stroke-dashoffset animation)
- **Video:** Auto-advance to next step on video end; manual nav available

### Performance Notes
- Videos: Lazy-load with poster frame; `preload="none"`
- Use CSS for connector lines, not images
- Timeline draw: Use SVG path with CSS `stroke-dasharray`

### Accessibility
- Use `<ol>` for numbered steps (semantic ordering)
- Timeline: `aria-label="Progress: Step 2 of 3"`
- Video controls: Full keyboard navigation, captions available
- Step icons: Decorative if number is present in text

### Code Skeleton
```html
<section class="how-it-works" aria-labelledby="hiw-heading">
  <h2 id="hiw-heading">Get started in 3 steps</h2>
  <ol class="hiw__steps">
    <li class="hiw__step">
      <span class="hiw__number">1</span>
      <h3>Sign Up</h3>
      <p>Create your free account in under a minute.</p>
    </li>
    <li class="hiw__step">
      <span class="hiw__number">2</span>
      <h3>Connect</h3>
      <p>Link your existing tools with one-click integrations.</p>
    </li>
    <li class="hiw__step">
      <span class="hiw__number">3</span>
      <h3>Launch</h3>
      <p>Go live and start seeing results immediately.</p>
    </li>
  </ol>
</section>
```

---

## 7. Testimonials

**Purpose:** Social proof through customer voices. Builds trust by showing real results and experiences.

### Layout Variants

#### A — Testimonial Cards
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────┐ ┌──────────────┐ ┌──────────┐ │
│  │ ★★★★★        │ │ ★★★★★        │ │ ★★★★★    │ │
│  │ "Quote text  │ │ "Quote text  │ │ "Quote   │ │
│  │  here…"      │ │  here…"      │ │  here…"  │ │
│  │              │ │              │ │          │ │
│  │ [Avatar]     │ │ [Avatar]     │ │ [Avatar] │ │
│  │ Name, Title  │ │ Name, Title  │ │ Name     │ │
│  │ Company      │ │ Company      │ │ Company  │ │
│  └──────────────┘ └──────────────┘ └──────────┘ │
└──────────────────────────────────────────────────┘
```

#### B — Carousel
```
┌──────────────────────────────────────────────────┐
│  ←                                            →  │
│      "This tool transformed our workflow.        │
│       We shipped 50% faster in Q3."              │
│                                                  │
│      [Avatar]  Jane Doe, CTO at Acme             │
│                                                  │
│            ○ ● ○ ○                               │
└──────────────────────────────────────────────────┘
```

#### C — Video Testimonial
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────────────┐                    │
│  │                          │  "Reduced our      │
│  │   [▶ Video Thumbnail]   │   deploy time       │
│  │                          │   by 80%."          │
│  │                          │                    │
│  └──────────────────────────┘  — John Smith      │
│                                  VP Eng, Globex  │
└──────────────────────────────────────────────────┘
```

#### D — Tweet Embed / Social Wall
```
┌──────────────────────────────────────────────────┐
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ @user1   │ │ @user2   │ │ @user3   │         │
│  │ Tweet    │ │ Tweet    │ │ Tweet    │         │
│  │ text…    │ │ text…    │ │ text…    │         │
│  │ ♡ 🔁 💬  │ │ ♡ 🔁 💬  │ │ ♡ 🔁 💬  │         │
│  └──────────┘ └──────────┘ └──────────┘         │
│  ┌──────────┐ ┌──────────┐                      │
│  │ @user4   │ │ @user5   │                      │
│  │ Tweet…   │ │ Tweet…   │                      │
│  └──────────┘ └──────────┘                      │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 80–100 px vertical |
| Quote font | 18–22 px / 400 italic or 500 weight |
| Quote max-width | 640 px |
| Avatar | 48–56 px circle |
| Name | 16 px / 600 weight |
| Title/Company | 14 px / 400 weight / muted |
| Card padding | 32 px |
| Card border-radius | 12 px |
| Star rating | 16 px, #F59E0B amber |
| Carousel transition | 400 ms ease-in-out |
| Masonry gap | 16–24 px |

### Key Elements
- Quote text (verbatim or lightly edited)
- Attribution: avatar, name, title, company, logo
- Optional: star rating, metric highlight ("50% faster")
- Optional: video thumbnail with play button
- Optional: link to full case study

### Interaction Details
- **Carousel:** Swipe (touch), arrow keys, auto-rotate 5 s (pause on hover/focus)
- **Card hover:** Subtle lift translateY(-2px), 200 ms
- **Video:** Click thumbnail → modal or inline expand
- **Tweet cards:** Link to original tweet on click

### Performance Notes
- Avatars: 48 px × 48 px, WebP, `loading="lazy"`
- Video: Poster image only; load iframe/player on click
- Tweet embeds: Use screenshot + link, not Twitter iframe (heavy)
- Carousel: Render visible slide + 1 offscreen; lazy-load rest

### Accessibility
- `<blockquote>` with `<cite>` for attribution
- Carousel: `role="region" aria-label="Customer testimonials"`, `aria-roledescription="carousel"`
- Slides: `role="group" aria-label="Slide 1 of 4"`
- Navigation: `aria-label="Previous slide"`, `aria-label="Next slide"`
- Auto-rotate: Pause button accessible; respect `prefers-reduced-motion`

### Code Skeleton
```html
<section class="testimonials" aria-labelledby="testimonials-heading">
  <h2 id="testimonials-heading">What our customers say</h2>
  <div class="testimonials__grid">
    <blockquote class="testimonial-card">
      <div class="testimonial-card__stars" aria-label="5 out of 5 stars">★★★★★</div>
      <p class="testimonial-card__quote">
        "This tool transformed our workflow. We shipped 50% faster in Q3."
      </p>
      <footer class="testimonial-card__author">
        <img src="/avatars/jane.webp" alt="" width="48" height="48" class="avatar" />
        <div>
          <cite class="author__name">Jane Doe</cite>
          <span class="author__title">CTO at Acme Corp</span>
        </div>
      </footer>
    </blockquote>
    <!-- more cards -->
  </div>
</section>
```

---

## 8. Pricing

**Purpose:** Present plans and pricing clearly. Reduce decision friction. Drive conversion to the right tier.

### Layout Variants

#### A — Pricing Cards (most common)
```
┌──────────────────────────────────────────────────┐
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  │
│  │   Starter  │  │ ★ Pro ★    │  │ Enterprise │  │
│  │            │  │ POPULAR    │  │            │  │
│  │   $0/mo    │  │  $29/mo    │  │  Custom    │  │
│  │            │  │            │  │            │  │
│  │  ✓ Feat 1  │  │  ✓ Feat 1  │  │  ✓ All Pro │  │
│  │  ✓ Feat 2  │  │  ✓ Feat 2  │  │  ✓ SSO     │  │
│  │  ✗ Feat 3  │  │  ✓ Feat 3  │  │  ✓ SLA     │  │
│  │            │  │            │  │            │  │
│  │ [Start]    │  │ [Upgrade]  │  │ [Contact]  │  │
│  └────────────┘  └────────────┘  └────────────┘  │
│                                                  │
│      Monthly ○──●── Annual (Save 20%)            │
└──────────────────────────────────────────────────┘
```

#### B — Comparison Table
```
┌──────────────────────────────────────────────────┐
│  Feature          Starter    Pro     Enterprise  │
│  ─────────────────────────────────────────────   │
│  Users            5          25      Unlimited   │
│  Storage          1 GB       50 GB   Unlimited   │
│  API Access       ✗          ✓       ✓           │
│  SSO              ✗          ✗       ✓           │
│  Support          Email      Chat    Dedicated   │
│  ─────────────────────────────────────────────   │
│  Price            Free       $29/mo  Custom      │
│                  [Start]   [Start]  [Contact]    │
└──────────────────────────────────────────────────┘
```

#### C — Calculator / Slider
```
┌──────────────────────────────────────────────────┐
│  How many users?                                 │
│  ◄──────────●──────────────────► 50 users        │
│                                                  │
│  Your price: $145/month                          │
│  That's $2.90 per user                           │
│                                                  │
│  [Start Free Trial]                              │
└──────────────────────────────────────────────────┘
```

#### D — Pricing Slider (toggle)
```
┌──────────────────────────────────────────────────┐
│     Hobby    Startup    Growth    Enterprise      │
│  ◄────────────────●──────────────────────────►   │
│                                                  │
│              Growth Plan — $79/mo                │
│              ✓ 100 users  ✓ 100 GB               │
│              ✓ Priority support                  │
│              [Get Started]                       │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 80–120 px vertical |
| Card width | 320–380 px |
| Card padding | 32–40 px |
| Card border-radius | 16 px |
| Highlighted card | Elevated shadow, accent border-top 4 px, scale 1.02–1.05 |
| Price font | 40–56 px / 700 weight |
| Period label | 16 px / 400 weight / muted |
| Feature list | 15 px, 12 px gap between items |
| Check icon | 16 px, green (#22C55E) |
| Cross icon | 16 px, muted (#9CA3AF) |
| Toggle switch | 48 × 24 px, 200 ms transition |
| Badge ("Popular") | 12 px uppercase, accent bg, white text, pill |

### Key Elements
- Plan name + price + billing period
- Feature checklist (✓/✗)
- CTA button per plan (primary on recommended)
- Monthly / Annual toggle with savings callout
- Optional: "Most popular" badge
- Optional: money-back guarantee below

### Interaction Details
- **Toggle:** Monthly ↔ Annual with price counter animation (200 ms)
- **Card hover:** Shadow deepens, 200 ms
- **Highlighted card:** Persistent elevation, optional pulse glow on badge
- **Slider:** Range input with real-time price calculation, 16 ms throttle
- **Feature tooltips:** Info icon → tooltip on hover, 150 ms delay

### Performance Notes
- No images needed; keep lightweight
- Price calculation: client-side JS only, no API calls
- `content-visibility: auto` if below fold

### Accessibility
- Cards: `role="region" aria-label="Starter plan"`
- Toggle: `role="switch" aria-checked="true" aria-label="Annual billing"`
- Feature list: `<ul>`, each item clear text ("Included" / "Not included")
- Don't rely on ✓/✗ alone; add `aria-label` or sr-only text
- Slider: `<input type="range" aria-label="Number of users">`

### Code Skeleton
```html
<section class="pricing" aria-labelledby="pricing-heading">
  <h2 id="pricing-heading">Simple, transparent pricing</h2>
  <div class="pricing__toggle">
    <span>Monthly</span>
    <button role="switch" aria-checked="false" aria-label="Annual billing"
            class="toggle-switch" id="billing-toggle"></button>
    <span>Annual <em class="pricing__save">Save 20%</em></span>
  </div>
  <div class="pricing__cards">
    <div class="pricing-card" role="region" aria-label="Starter plan">
      <h3>Starter</h3>
      <p class="pricing-card__price"><span class="price">$0</span>/mo</p>
      <ul class="pricing-card__features">
        <li><span aria-hidden="true">✓</span> 5 users</li>
        <li><span aria-hidden="true">✓</span> 1 GB storage</li>
        <li class="excluded"><span aria-hidden="true">✗</span> <span class="sr-only">Not included:</span> API access</li>
      </ul>
      <a href="/signup?plan=starter" class="btn btn--outline">Get Started</a>
    </div>
    <div class="pricing-card pricing-card--featured" role="region" aria-label="Pro plan, most popular">
      <span class="pricing-card__badge">Most Popular</span>
      <h3>Pro</h3>
      <p class="pricing-card__price"><span class="price">$29</span>/mo</p>
      <ul class="pricing-card__features">
        <li><span aria-hidden="true">✓</span> 25 users</li>
        <li><span aria-hidden="true">✓</span> 50 GB storage</li>
        <li><span aria-hidden="true">✓</span> API access</li>
      </ul>
      <a href="/signup?plan=pro" class="btn btn--primary">Start Free Trial</a>
    </div>
  </div>
</section>
```

---

## 9. Stats / Metrics

**Purpose:** Quantify impact. Show traction, scale, or results with hard numbers. Builds credibility.

### Layout Variants

#### A — Counter Row
```
┌──────────────────────────────────────────────────┐
│   50K+         99.9%        150+         4.9★    │
│   Users        Uptime       Countries    Rating  │
└──────────────────────────────────────────────────┘
```

#### B — Dashboard Preview
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────┐        │
│  │  [Dashboard Screenshot / Mock]       │        │
│  │  ┌──────┐ ┌──────┐ ┌──────┐         │        │
│  │  │ 50K  │ │ 99%  │ │ 12ms │         │        │
│  │  │users │ │uptime│ │ p99  │         │        │
│  │  └──────┘ └──────┘ └──────┘         │        │
│  └──────────────────────────────────────┘        │
└──────────────────────────────────────────────────┘
```

#### C — Infographic Strip
```
┌──────────────────────────────────────────────────┐
│  ┌─────────┐    ┌─────────┐    ┌─────────┐      │
│  │ [Icon]  │    │ [Icon]  │    │ [Icon]  │      │
│  │  50K+   │    │  99.9%  │    │  <50ms  │      │
│  │ Active  │    │ Uptime  │    │ Latency │      │
│  │ Users   │    │ SLA     │    │ p99     │      │
│  └─────────┘    └─────────┘    └─────────┘      │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Number font | 40–64 px / 700–800 weight |
| Label font | 14–16 px / 400 weight / muted |
| Section padding | 60–80 px vertical |
| Gap between stats | 48–80 px |
| Counter duration | 1.5–2 s, easeOutQuart |
| Icon size | 32–40 px |
| Divider between stats | 1 px vertical, muted, 40 px height |

### Key Elements
- 3–4 key metrics (4 max for scannability)
- Large number + descriptive label
- Optional: icon or small chart per metric
- Optional: comparison ("↑ 23% vs last quarter")

### Interaction Details
- **Counter animation:** Count up on scroll-into-view, easeOutQuart, 2 s
- **Number format:** Use locale-aware formatting (e.g., "50,000+" not "50000")
- **Entrance:** Stagger 100 ms between stats

### Performance Notes
- Pure CSS/JS; no heavy libraries for counters
- Use IntersectionObserver; trigger once
- Avoid re-counting on scroll back

### Accessibility
- Use `<dl>` semantic structure
- Final value in DOM (counter is visual enhancement only)
- `aria-live="polite"` on counter if it updates dynamically (e.g., live dashboard)

### Code Skeleton
```html
<section class="stats" aria-label="Key metrics">
  <dl class="stats__grid">
    <div class="stat">
      <dd class="stat__number" data-target="50000">50K+</dd>
      <dt class="stat__label">Active Users</dt>
    </div>
    <div class="stat">
      <dd class="stat__number">99.9%</dd>
      <dt class="stat__label">Uptime SLA</dt>
    </div>
    <div class="stat">
      <dd class="stat__number">150+</dd>
      <dt class="stat__label">Countries</dt>
    </div>
  </dl>
</section>
```

---

## 10. Compare

**Purpose:** Help prospects evaluate against competitors or legacy solutions. Removes objections, positions product favorably.

### Layout Variants

#### A — Feature Matrix
```
┌──────────────────────────────────────────────────┐
│  Feature          Us     Competitor A  Comp B    │
│  ─────────────────────────────────────────────   │
│  Real-time sync   ✓         ✗           ✓       │
│  SSO              ✓         ✓           ✗       │
│  API              ✓         ✓           ✓       │
│  Custom domains   ✓         ✗           ✗       │
│  24/7 support     ✓         ✗           ✓       │
│  ─────────────────────────────────────────────   │
│  Price/mo         $29       $49         $39      │
└──────────────────────────────────────────────────┘
```

#### B — Side-by-Side
```
┌──────────────────────────────────────────────────┐
│  ┌─────────────────────┐ ┌─────────────────────┐ │
│  │   Without Us        │ │   With Us           │ │
│  │   ✗ Manual deploys  │ │   ✓ Auto deploys    │ │
│  │   ✗ 4-hour cycles   │ │   ✓ 12-min cycles   │ │
│  │   ✗ No visibility   │ │   ✓ Full dashboard  │ │
│  │                     │ │                     │ │
│  │   [muted style]     │ │   [accent style]    │ │
│  └─────────────────────┘ └─────────────────────┘ │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Table header | 14 px / 600 weight / sticky top |
| Cell padding | 12–16 px |
| Row divider | 1 px solid #E5E7EB |
| "Us" column | Highlighted background (#F0FDF4 or accent tint) |
| Check icon | 20 px, green #22C55E |
| Cross icon | 20 px, red #EF4444 or muted #D1D5DB |
| Table border-radius | 12 px, overflow hidden |
| Side-by-side gap | 24–32 px |

### Key Elements
- Clear column headers (your brand vs competitors)
- Feature rows with ✓/✗ or descriptive values
- Price row at bottom
- Optional: highlight "winner" column
- CTA below table

### Interaction Details
- **Row hover:** Subtle highlight, 100 ms
- **Sticky header:** On vertical scroll within table
- **Mobile:** Horizontal scroll with pinned first column
- **Entrance:** Fade-in rows stagger 50 ms

### Performance Notes
- Use native `<table>` for SEO and accessibility
- Mobile: `overflow-x: auto` wrapper with scroll indicators
- No images needed; keep lightweight

### Accessibility
- Semantic `<table>`, `<thead>`, `<tbody>`, `<th scope="col/row">`
- Don't rely on color alone; use ✓/✗ text + `aria-label`
- Mobile scroll: `tabindex="0" role="region" aria-label="Comparison table"`

### Code Skeleton
```html
<section class="compare" aria-labelledby="compare-heading">
  <h2 id="compare-heading">See how we stack up</h2>
  <div class="compare__wrapper" tabindex="0" role="region"
       aria-label="Feature comparison table">
    <table class="compare__table">
      <thead>
        <tr>
          <th scope="col">Feature</th>
          <th scope="col" class="compare__highlight">Our Product</th>
          <th scope="col">Competitor A</th>
          <th scope="col">Competitor B</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Real-time sync</th>
          <td class="compare__highlight">✓ <span class="sr-only">Included</span></td>
          <td>✗ <span class="sr-only">Not included</span></td>
          <td>✓ <span class="sr-only">Included</span></td>
        </tr>
      </tbody>
    </table>
  </div>
</section>
```

---

## 11. Integrations

**Purpose:** Show the product fits into the prospect's existing stack. Reduces "will it work with X?" objections.

### Layout Variants

#### A — Logo Grid
```
┌──────────────────────────────────────────────────┐
│  Integrates with your favorite tools             │
│                                                  │
│  [Slack]  [Jira]  [GitHub]  [Figma]  [Notion]    │
│  [Zapier] [HubSpot] [Linear] [Vercel] [AWS]     │
│  [Stripe] [Twilio] [Sentry] [Datadog] [More]    │
└──────────────────────────────────────────────────┘
```

#### B — Categorized
```
┌──────────────────────────────────────────────────┐
│  Communication        Dev Tools       Analytics  │
│  ─────────────        ─────────       ─────────  │
│  [Slack]              [GitHub]        [Amplitude]│
│  [Discord]            [GitLab]        [Mixpanel] │
│  [Teams]              [Bitbucket]     [Segment]  │
└──────────────────────────────────────────────────┘
```

#### C — Searchable
```
┌──────────────────────────────────────────────────┐
│  [🔍 Search integrations…               ]       │
│  All | Communication | Dev Tools | Analytics     │
│                                                  │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐            │
│  │Slack │ │GitHub│ │Jira  │ │Figma │            │
│  │ desc │ │ desc │ │ desc │ │ desc │            │
│  └──────┘ └──────┘ └──────┘ └──────┘            │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Logo tile size | 64–80 px square |
| Logo image | 32–40 px inside tile |
| Tile bg | White or #F9FAFB, 1 px border #E5E7EB |
| Tile border-radius | 12 px |
| Gap | 16–24 px |
| Category heading | 16 px / 600 weight |
| Search input | 16 px, 48 px height, border-radius 8 px |
| Hover | Border accent color, shadow, 150 ms |

### Key Elements
- Section heading + count ("100+ integrations")
- Integration logo tiles
- Optional: category filters / tabs
- Optional: search input
- Link to full integrations page

### Interaction Details
- **Tile hover:** Border color → accent, slight lift, 150 ms
- **Search:** Client-side filter, instant results, debounce 200 ms
- **Category tabs:** Fade-transition grid, 200 ms
- **"View all" link:** Bottom of grid

### Performance Notes
- Logos: SVG sprites or individual SVGs (< 2 KB each)
- Lazy-load below-fold logos
- Search: Client-side only for ≤ 100 items

### Accessibility
- Grid: `role="list"` with `role="listitem"`
- Search: `<input type="search" aria-label="Search integrations">`
- Filter tabs: `role="tablist"` pattern
- Logo tiles: `alt="Slack integration"` on each image

### Code Skeleton
```html
<section class="integrations" aria-labelledby="integrations-heading">
  <h2 id="integrations-heading">100+ integrations</h2>
  <div class="integrations__search">
    <input type="search" placeholder="Search integrations…"
           aria-label="Search integrations" />
  </div>
  <ul class="integrations__grid" role="list">
    <li class="integration-tile" role="listitem">
      <img src="/integrations/slack.svg" alt="Slack" width="40" height="40" />
      <span>Slack</span>
    </li>
    <li class="integration-tile" role="listitem">
      <img src="/integrations/github.svg" alt="GitHub" width="40" height="40" />
      <span>GitHub</span>
    </li>
  </ul>
  <a href="/integrations" class="integrations__link">View all integrations →</a>
</section>
```

---

## 12. FAQs

**Purpose:** Address common objections and questions pre-sale. Reduces support load. Good for SEO (FAQ schema).

### Layout Variants

#### A — Accordion (most common)
```
┌──────────────────────────────────────────────────┐
│  Frequently Asked Questions                      │
│                                                  │
│  ▸ What is included in the free plan?            │
│  ▾ Can I cancel anytime?                         │
│    ┌──────────────────────────────────────┐      │
│    │ Yes! You can cancel your subscription│      │
│    │ at any time with no penalties.       │      │
│    └──────────────────────────────────────┘      │
│  ▸ Do you offer refunds?                        │
│  ▸ What payment methods do you accept?           │
└──────────────────────────────────────────────────┘
```

#### B — Two-Column Grid
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────┐  ┌──────────────────┐      │
│  │ Q: Free plan?    │  │ Q: Cancel?        │      │
│  │ A: Yes, forever  │  │ A: Anytime, no…  │      │
│  │    free tier…    │  │    penalties.     │      │
│  ├──────────────────┤  ├──────────────────┤      │
│  │ Q: Refunds?      │  │ Q: Payment?       │      │
│  │ A: 30-day money  │  │ A: Visa, MC, …   │      │
│  │    back…         │  │                  │      │
│  └──────────────────┘  └──────────────────┘      │
└──────────────────────────────────────────────────┘
```

#### C — Categorized
```
┌──────────────────────────────────────────────────┐
│  [Billing]  [Features]  [Security]  [Support]    │
│  ──────────────────────────────────              │
│  ▸ How does billing work?                        │
│  ▸ Can I upgrade mid-cycle?                      │
│  ▸ Do you offer discounts?                       │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Section padding | 80–100 px vertical |
| Question font | 16–18 px / 500–600 weight |
| Answer font | 15–16 px / 400 weight / line-height 1.6 |
| Accordion max-width | 720 px centered |
| Item gap | 0 (bordered) or 8–12 px (cards) |
| Item padding | 20–24 px |
| Item border | 1 px bottom #E5E7EB |
| Expand/collapse icon | 20 px, rotate 180° on open, 200 ms |
| Open transition | max-height + opacity, 300 ms ease |

### Key Elements
- Section heading
- 5–10 questions (grouped if > 8)
- Each: question (clickable), answer (expandable)
- Optional: expand/collapse chevron or +/−
- Optional: category tabs
- Optional: "Still have questions? Contact us" CTA at bottom

### Interaction Details
- **Accordion:** Click to expand/collapse; 300 ms slide + fade
- **Single open:** Only one item open at a time (optional)
- **Chevron rotation:** 180° on open, 200 ms ease
- **Grid variant:** All answers visible; no interaction needed

### Performance Notes
- Use native `<details>/<summary>` for zero-JS accordion
- FAQ schema markup for SEO: `application/ld+json`
- `content-visibility: auto` for long FAQ lists

### Accessibility
- Use `<details>` + `<summary>` (native a11y) or ARIA accordion pattern
- ARIA: `aria-expanded`, `aria-controls`, `role="region"`
- Keyboard: Enter/Space toggles; focus management
- Answer region: `role="region" aria-labelledby="question-id"`

### Code Skeleton
```html
<section class="faq" aria-labelledby="faq-heading">
  <h2 id="faq-heading">Frequently Asked Questions</h2>
  <div class="faq__list">
    <details class="faq__item">
      <summary class="faq__question">What is included in the free plan?</summary>
      <div class="faq__answer">
        <p>The free plan includes up to 5 users, 1 GB of storage, and access
           to all core features. No credit card required.</p>
      </div>
    </details>
    <details class="faq__item">
      <summary class="faq__question">Can I cancel anytime?</summary>
      <div class="faq__answer">
        <p>Yes! You can cancel your subscription at any time from your
           account settings. No penalties or hidden fees.</p>
      </div>
    </details>
  </div>
  <p class="faq__cta">Still have questions? <a href="/contact">Contact us</a></p>
</section>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "What is included in the free plan?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "The free plan includes up to 5 users, 1 GB of storage…"
    }
  }]
}
</script>
```

---

## 13. CTA (Call to Action)

**Purpose:** Drive conversion at strategic points. Reinforce the primary action throughout the page.

### Layout Variants

#### A — Banner CTA
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────┐    │
│  │                                          │    │
│  │   Ready to get started?                  │    │
│  │   Start your free trial today.           │    │
│  │                                          │    │
│  │   [Start Free Trial]  [Talk to Sales]    │    │
│  │                                          │    │
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

#### B — Inline CTA
```
┌──────────────────────────────────────────────────┐
│  Join 10,000+ teams already using Product.       │
│  [Get Started Free →]                            │
└──────────────────────────────────────────────────┘
```

#### C — Floating CTA
```
                                    ┌──────────────┐
                                    │ [Start Free] │
(page content scrolling behind)     └──────────────┘
                                    (fixed bottom-right)
```

#### D — Sticky Bottom Bar
```
(page content above)
┌──────────────────────────────────────────────────┐
│  Start your free trial    [Get Started]          │
└──────────────────────────────────────────────────┘
(fixed to bottom of viewport)
```

### Design Specs
| Property | Value |
|---|---|
| Banner padding | 48–80 px vertical |
| Banner bg | Gradient, accent color, or dark |
| Banner border-radius | 16–24 px (if card style) |
| Headline | 28–36 px / 700 weight |
| Subtitle | 16–18 px / 400 weight |
| Button | 16–18 px, padding 16 px 32 px |
| Floating button | 56 px circle or pill, shadow `0 4px 16px rgba(0,0,0,.2)` |
| Sticky bar height | 56–64 px |
| Sticky bar z-index | 999 |
| Contrast | Text on colored bg ≥ 4.5:1 |

### Key Elements
- Action-oriented headline ("Ready to…", "Start…", "Join…")
- Optional subtitle / supporting text
- Primary CTA button (high contrast)
- Optional secondary action (link or ghost button)
- Optional: social proof snippet ("Join 10K+ teams")

### Interaction Details
- **Button hover:** Brightness 1.1, scale 1.02, 150 ms
- **Floating CTA:** Appear after scroll 50% of page; slide-up 300 ms
- **Sticky bar:** Appears on scroll past hero CTA; slides up 200 ms
- **Banner gradient:** Subtle animated gradient shift

### Performance Notes
- Minimal; text + button only
- Sticky/floating: Use CSS `position: sticky/fixed`; avoid JS scroll listeners for show/hide (use IntersectionObserver)
- Inline CTA: Part of document flow; no perf concern

### Accessibility
- Use `<a>` for navigation CTAs, `<button>` for actions
- Floating CTA: `aria-label="Start free trial"` if icon-only
- Sticky bar: Don't cover content; ensure dismiss option
- Focus visible on all buttons
- Don't auto-dismiss or time-gate CTAs

### Code Skeleton
```html
<section class="cta-banner" aria-labelledby="cta-heading">
  <div class="cta-banner__content">
    <h2 id="cta-heading">Ready to get started?</h2>
    <p>Start your free 14-day trial. No credit card required.</p>
    <div class="cta-banner__actions">
      <a href="/signup" class="btn btn--primary btn--lg">Start Free Trial</a>
      <a href="/demo" class="btn btn--ghost-light btn--lg">Talk to Sales</a>
    </div>
  </div>
</section>
```

---

## 14. Resources

**Purpose:** Provide educational content, downloads, and documentation. Establishes authority and supports SEO.

### Layout Variants

#### A — Resource Library
```
┌──────────────────────────────────────────────────┐
│  Resources                                       │
│  [All] [Guides] [Webinars] [Templates] [Case…]  │
│                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ [Image]  │ │ [Image]  │ │ [Image]  │         │
│  │ Guide    │ │ Webinar  │ │ Template │         │
│  │ Title    │ │ Title    │ │ Title    │         │
│  │ Desc…    │ │ Desc…    │ │ Desc…    │         │
│  │ [Read →] │ │ [Watch→] │ │ [Get →]  │         │
│  └──────────┘ └──────────┘ └──────────┘         │
└──────────────────────────────────────────────────┘
```

#### B — Download Cards
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────┐  ┌──────────────────┐      │
│  │ [PDF Icon]       │  │ [PDF Icon]       │      │
│  │ 2024 SaaS Report │  │ Security Guide   │      │
│  │ 32 pages         │  │ 18 pages         │      │
│  │ [Download ↓]     │  │ [Download ↓]     │      │
│  └──────────────────┘  └──────────────────┘      │
└──────────────────────────────────────────────────┘
```

#### C — Resource Hub
```
┌──────────────────────────────────────────────────┐
│  ┌─────────────────────────────────┐  Featured   │
│  │                                 │  ─────────  │
│  │   [Featured Resource Image]     │  • Guide 1  │
│  │   Title of Featured Resource    │  • Guide 2  │
│  │   Description…                  │  • Guide 3  │
│  │   [Read Now →]                  │  • Guide 4  │
│  └─────────────────────────────────┘             │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Card width | 320–380 px |
| Card image | Aspect 16:9, border-radius 8 px top |
| Card padding | 20–24 px |
| Title font | 18–20 px / 600 weight |
| Description | 14–15 px / 400 weight, 2-line clamp |
| Category badge | 12 px uppercase, pill, muted bg |
| Grid gap | 24–32 px |

### Key Elements
- Section heading + optional filter tabs
- Resource cards: image, type badge, title, description, CTA link
- Download cards: icon, title, file size, download button
- Optional: featured/hero resource
- Optional: search

### Interaction Details
- **Card hover:** Image scale 1.05 (overflow hidden), shadow, 200 ms
- **Filter tabs:** Fade-transition grid, 200 ms
- **Download button:** Progress indicator on click

### Performance Notes
- Card images: `loading="lazy"`, responsive `srcset`
- Filter: Client-side for ≤ 50 items
- `content-visibility: auto` for long lists

### Accessibility
- Cards: `<article>` with heading
- Filter tabs: `role="tablist"` pattern
- Download links: Descriptive text ("Download 2024 SaaS Report PDF")
- Image alt text describes the resource content

### Code Skeleton
```html
<section class="resources" aria-labelledby="resources-heading">
  <h2 id="resources-heading">Resources</h2>
  <nav class="resources__filters" aria-label="Filter resources">
    <button class="filter-btn active" aria-pressed="true">All</button>
    <button class="filter-btn" aria-pressed="false">Guides</button>
    <button class="filter-btn" aria-pressed="false">Webinars</button>
  </nav>
  <div class="resources__grid">
    <article class="resource-card">
      <img src="/resources/guide-thumb.webp" alt="" loading="lazy"
           width="360" height="200" />
      <span class="resource-card__badge">Guide</span>
      <h3><a href="/resources/getting-started">Getting Started Guide</a></h3>
      <p>Everything you need to go from zero to production in 15 minutes.</p>
    </article>
  </div>
</section>
```

---

## 15. Team

**Purpose:** Humanize the brand. Show the people behind the product. Builds trust, especially for early-stage startups.

### Layout Variants

#### A — Team Cards
```
┌──────────────────────────────────────────────────┐
│  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ [Photo]  │  │ [Photo]  │  │ [Photo]  │       │
│  │ Name     │  │ Name     │  │ Name     │       │
│  │ Title    │  │ Title    │  │ Title    │       │
│  │ [🔗][🐦] │  │ [🔗][🐦] │  │ [🔗][🐦] │       │
│  └──────────┘  └──────────┘  └──────────┘       │
└──────────────────────────────────────────────────┘
```

#### B — Grid with Bio
```
┌──────────────────────────────────────────────────┐
│  ┌──────────┐  Name                              │
│  │ [Photo]  │  Title                             │
│  │          │  Short bio text here about          │
│  │          │  their experience and role.         │
│  └──────────┘  [LinkedIn] [Twitter]              │
└──────────────────────────────────────────────────┘
```

#### C — Carousel
```
┌──────────────────────────────────────────────────┐
│  ← [Photo]  Name, Title  "Personal quote" →     │
│              ● ○ ○ ○                             │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Photo size | 120–160 px (cards), 200 px (grid with bio) |
| Photo shape | Circle or rounded square (border-radius 12–50%) |
| Name font | 18 px / 600 weight |
| Title font | 14 px / 400 weight / muted |
| Card gap | 24–32 px |
| Social icon | 20 px, muted → accent on hover |
| Card padding | 24 px |

### Key Elements
- Section heading ("Meet the Team", "Our People")
- Team member: photo, name, title
- Optional: social links (LinkedIn, Twitter)
- Optional: short bio (1–2 sentences)
- Optional: personal quote

### Interaction Details
- **Photo hover:** Slight scale 1.05, grayscale → color, 200 ms
- **Card hover:** Lift + shadow, 200 ms
- **Social icons:** Color transition on hover, 150 ms

### Performance Notes
- Photos: 160 × 160 px max, WebP, `loading="lazy"`
- Use CSS `object-fit: cover` for consistent aspect ratios
- `content-visibility: auto` if many members

### Accessibility
- Photo `alt`: "Photo of [Name], [Title]"
- Social links: `aria-label="[Name]'s LinkedIn profile"`
- Cards: Not interactive as a whole; links are individual

### Code Skeleton
```html
<section class="team" aria-labelledby="team-heading">
  <h2 id="team-heading">Meet the Team</h2>
  <div class="team__grid">
    <div class="team-card">
      <img src="/team/jane.webp" alt="Photo of Jane Doe, CEO"
           width="160" height="160" loading="lazy" />
      <h3 class="team-card__name">Jane Doe</h3>
      <p class="team-card__title">CEO & Co-founder</p>
      <div class="team-card__social">
        <a href="https://linkedin.com/in/jane" aria-label="Jane's LinkedIn">
          <svg aria-hidden="true"><!-- LinkedIn icon --></svg>
        </a>
        <a href="https://twitter.com/jane" aria-label="Jane's Twitter">
          <svg aria-hidden="true"><!-- Twitter icon --></svg>
        </a>
      </div>
    </div>
  </div>
</section>
```

---

## 16. Contact

**Purpose:** Provide a direct communication channel. Capture leads, support inquiries, and sales conversations.

### Layout Variants

#### A — Contact Form
```
┌──────────────────────────────────────────────────┐
│  Get in Touch           Contact Info             │
│                                                  │
│  [Name            ]     📧 hello@company.com     │
│  [Email           ]     📞 +1 (555) 123-4567     │
│  [Company         ]     📍 San Francisco, CA     │
│  [Message              ]                         │
│  [                     ]                         │
│  [Send Message]                                  │
└──────────────────────────────────────────────────┘
```

#### B — Map + Form
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────┐  ┌──────────────────┐      │
│  │                  │  │ [Name          ] │      │
│  │   [Map Embed]    │  │ [Email         ] │      │
│  │                  │  │ [Message       ] │      │
│  │                  │  │ [Send]           │      │
│  └──────────────────┘  └──────────────────┘      │
└──────────────────────────────────────────────────┘
```

#### C — Embedded Calendar
```
┌──────────────────────────────────────────────────┐
│  Book a Demo                                     │
│  ┌──────────────────────────────────────────┐    │
│  │                                          │    │
│  │   [Calendly / Cal.com Embed]            │    │
│  │                                          │    │
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Form max-width | 480–560 px |
| Input height | 44–48 px |
| Input font | 16 px (prevents mobile zoom) |
| Input border | 1 px solid #D1D5DB |
| Input border-radius | 8 px |
| Input focus | Border accent color, ring `0 0 0 3px rgba(accent, .2)` |
| Label font | 14 px / 500 weight |
| Label gap | 6 px above input |
| Field gap | 16–20 px |
| Submit button | Full-width or auto, 48 px height |
| Error state | Border #EF4444, message 13 px red below input |

### Key Elements
- Section heading + supporting text
- Form fields: name, email, company (optional), message
- Submit button
- Contact info sidebar (email, phone, address)
- Optional: map embed
- Optional: calendar booking widget
- Spam protection (honeypot or reCAPTCHA)

### Interaction Details
- **Input focus:** Border color transition 150 ms, focus ring
- **Validation:** Inline on blur; real-time for email format
- **Submit:** Button loading state → success message or error
- **Success:** Replace form with thank-you message or redirect

### Performance Notes
- Map embed: Lazy-load iframe with IntersectionObserver
- Calendar: Load embed script only when section enters viewport
- reCAPTCHA v3: Load async, defer

### Accessibility
- All inputs: `<label>` explicitly associated via `for`/`id`
- Required fields: `required` attribute + `aria-required="true"`
- Error messages: `aria-describedby` linking input to error
- Form: `aria-label="Contact form"`
- Map: `<iframe title="Office location map">`
- Use `:user-valid` / `:user-invalid` for validation styling

### Code Skeleton
```html
<section class="contact" aria-labelledby="contact-heading">
  <div class="contact__content">
    <div class="contact__info">
      <h2 id="contact-heading">Get in Touch</h2>
      <p>We'd love to hear from you.</p>
      <address>
        <p>📧 <a href="mailto:hello@company.com">hello@company.com</a></p>
        <p>📞 +1 (555) 123-4567</p>
        <p>📍 San Francisco, CA</p>
      </address>
    </div>
    <form class="contact__form" aria-label="Contact form" method="post"
          action="/api/contact">
      <div class="form-field">
        <label for="name">Name</label>
        <input type="text" id="name" name="name" required aria-required="true" />
      </div>
      <div class="form-field">
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required aria-required="true" />
      </div>
      <div class="form-field">
        <label for="message">Message</label>
        <textarea id="message" name="message" rows="4" required
                  aria-required="true"></textarea>
      </div>
      <!-- Honeypot -->
      <div class="form-field" aria-hidden="true" style="display:none">
        <input type="text" name="website" tabindex="-1" autocomplete="off" />
      </div>
      <button type="submit" class="btn btn--primary btn--full">Send Message</button>
    </form>
  </div>
</section>
```

---

## 17. Newsletter / Email Capture

**Purpose:** Capture leads with low commitment. Build an email list for nurture campaigns and product updates.

### Layout Variants

#### A — Inline
```
┌──────────────────────────────────────────────────┐
│  Stay in the loop                                │
│  Get product updates and tips delivered weekly.   │
│                                                  │
│  [your@email.com          ] [Subscribe]          │
│  We respect your privacy. Unsubscribe anytime.   │
└──────────────────────────────────────────────────┘
```

#### B — Modal / Popup
```
        ┌──────────────────────────────┐
        │                         [✕]  │
        │   🎉 Get 20% off             │
        │                              │
        │   Subscribe to our newsletter│
        │   for exclusive deals.       │
        │                              │
        │   [your@email.com       ]    │
        │   [Subscribe]                │
        │                              │
        │   No thanks, I'll pay full   │
        └──────────────────────────────┘
```

#### C — Slide-in
```
                          ┌──────────────────┐
                          │ 📬 Newsletter     │
                          │ Weekly tips +     │
                          │ product updates   │
                          │                  │
                          │ [email@…    ]    │
                          │ [Subscribe]      │
                          │         [✕ Close]│
                          └──────────────────┘
(slides up from bottom-right corner)
```

### Design Specs
| Property | Value |
|---|---|
| Inline section padding | 40–60 px vertical |
| Input width | 280–360 px |
| Input height | 44–48 px |
| Button | Attached to input or below; accent color |
| Modal max-width | 480 px, border-radius 16 px |
| Modal overlay | `rgba(0,0,0,.5)`, z-index 1001 |
| Slide-in width | 320 px, border-radius 12 px top-left |
| Privacy text | 13 px, muted, below input |
| Success state | Replace form with "✓ You're subscribed!" |

### Key Elements
- Headline (benefit-driven: "Stay ahead of the curve")
- Supporting text (what they'll receive, frequency)
- Email input + submit button
- Privacy reassurance text
- Optional: incentive ("Get our free guide")
- Dismiss option for modals/slide-ins

### Interaction Details
- **Modal trigger:** After 30 s on page, or scroll 50%, or exit intent
- **Slide-in:** Appears on scroll past 60% of page
- **Submit:** Inline validation → loading → success message
- **Dismiss:** Stores preference in localStorage for 7–30 days
- **Input focus:** Ring effect, 150 ms

### Performance Notes
- Modal/slide-in: Lazy-render; don't include in initial DOM
- Defer newsletter JS until after main content loads
- No third-party embed iframes in initial load

### Accessibility
- Modal: Focus trap, `role="dialog"`, `aria-modal="true"`, `aria-labelledby`
- Close button: `aria-label="Close newsletter signup"`
- Escape key dismisses modal
- Form: `<label>` for email input (can be visually hidden)
- Success message: `role="status"` or `aria-live="polite"`

### Code Skeleton
```html
<section class="newsletter" aria-labelledby="newsletter-heading">
  <h2 id="newsletter-heading">Stay in the loop</h2>
  <p>Get product updates and tips delivered weekly.</p>
  <form class="newsletter__form" aria-label="Newsletter signup">
    <label for="newsletter-email" class="sr-only">Email address</label>
    <div class="newsletter__input-group">
      <input type="email" id="newsletter-email" name="email"
             placeholder="you@company.com" required aria-required="true" />
      <button type="submit" class="btn btn--primary">Subscribe</button>
    </div>
  </form>
  <p class="newsletter__privacy">
    We respect your privacy. Unsubscribe anytime.
  </p>
</section>
```

---

## 18. Divider

**Purpose:** Create visual breaks between content sections. Adds rhythm and breathing room to long pages.

### Layout Variants

#### A — Visual Divider
```
┌──────────────────────────────────────────────────┐
│                                                  │
│  ─────────────── ◆ ───────────────               │
│                                                  │
└──────────────────────────────────────────────────┘
```
or
```
┌──────────────────────────────────────────────────┐
│  ≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋  │
│  (gradient wave / SVG shape divider)             │
└──────────────────────────────────────────────────┘
```

#### B — Content Divider
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────┐    │
│  │  "The best way to predict the future     │    │
│  │   is to create it." — Peter Drucker      │    │
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

#### C — CTA Divider
```
┌──────────────────────────────────────────────────┐
│                                                  │
│  Ready to see it in action?  [Book a Demo →]     │
│                                                  │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Visual divider height | 1–2 px line, or 40–80 px SVG wave |
| Line color | #E5E7EB (light) / #374151 (dark) |
| Content divider padding | 40–60 px vertical |
| Quote font | 20–24 px / 400 italic |
| CTA divider padding | 32–48 px vertical |
| CTA divider bg | Subtle contrast band |
| SVG wave | Full-width, `preserveAspectRatio="none"` |

### Key Elements
- Visual: Line, shape, gradient, or SVG wave
- Content: Pull quote, statistic, or callout
- CTA: Short text + inline button or link

### Interaction Details
- **SVG wave:** Optional parallax (subtle) on scroll
- **Quote:** Fade-in on scroll, 500 ms
- **CTA link:** Underline on hover, 150 ms

### Performance Notes
- SVG waves: Inline SVG (< 2 KB), not image files
- Use CSS gradients where possible instead of images
- `<hr>` for semantic separation

### Accessibility
- Use `<hr>` for thematic breaks (semantic)
- Decorative SVG: `aria-hidden="true"`
- Pull quote: `<blockquote>` with `<cite>`
- CTA divider: Standard link/button semantics

### Code Skeleton
```html
<!-- Visual Divider -->
<hr class="divider divider--wave" aria-hidden="true" />

<!-- Content Divider -->
<aside class="divider divider--quote">
  <blockquote>
    <p>"The best way to predict the future is to create it."</p>
    <cite>— Peter Drucker</cite>
  </blockquote>
</aside>

<!-- CTA Divider -->
<div class="divider divider--cta">
  <p>Ready to see it in action? <a href="/demo" class="link--arrow">Book a Demo →</a></p>
</div>
```

---

## 19. Footer

**Purpose:** Site-wide navigation, legal links, social presence, and final CTA. Present on every page.

### Layout Variants

#### A — 4-Column Footer
```
┌──────────────────────────────────────────────────┐
│  [Logo]           Product     Resources  Company │
│  Short tagline.   Features    Blog       About   │
│                   Pricing     Docs       Careers  │
│  [🐦][📘][🔗]     Changelog   Guides     Press   │
│                   Integrations Webinars  Contact  │
│  ────────────────────────────────────────────    │
│  © 2024 Company. All rights reserved.            │
│  Privacy Policy · Terms of Service · Cookies     │
└──────────────────────────────────────────────────┘
```

#### B — Minimal Footer
```
┌──────────────────────────────────────────────────┐
│  [Logo]                                          │
│  © 2024 Company · Privacy · Terms · Status       │
│                                     [🐦][📘][🔗] │
└──────────────────────────────────────────────────┘
```

#### C — CTA Footer
```
┌──────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────┐    │
│  │  Ready to get started?                   │    │
│  │  [Start Free Trial]  [Schedule Demo]     │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│  [Logo]    Product   Resources   Company         │
│            Features  Blog        About           │
│            Pricing   Docs        Careers          │
│                                                  │
│  ────────────────────────────────────────────    │
│  © 2024 Company · Privacy · Terms      [🐦][🔗] │
└──────────────────────────────────────────────────┘
```

### Design Specs
| Property | Value |
|---|---|
| Footer padding | 60–80 px top, 32–40 px bottom |
| Background | #111827 (dark) or #F9FAFB (light) |
| Logo height | 24–32 px |
| Column heading | 14 px / 600 weight / uppercase / letter-spacing 0.5 px |
| Link font | 14–15 px / 400 weight |
| Link color | Muted (e.g., #9CA3AF), hover → white or accent |
| Link gap | 8–12 px vertical |
| Social icon | 20–24 px, muted → white on hover |
| Bottom bar border | 1 px top, rgba(255,255,255,.1) |
| Copyright font | 13 px / 400 weight / muted |
| Column gap | 48–64 px |

### Key Elements
- Logo + optional tagline
- 3–5 link columns (Product, Resources, Company, Legal)
- Social media icons
- Legal links (Privacy, Terms, Cookies)
- Copyright notice
- Optional: newsletter signup
- Optional: CTA banner above links
- Optional: status page link, language selector

### Interaction Details
- **Link hover:** Color muted → white/accent, 150 ms
- **Social icon hover:** Color + optional scale 1.1, 150 ms
- **CTA section:** Same as CTA banner pattern

### Performance Notes
- Footer is below fold; safe for `content-visibility: auto`
- Social icons: Inline SVG (< 1 KB each)
- No heavy scripts in footer

### Accessibility
- `<footer role="contentinfo">`
- Link columns: `<nav aria-label="Product">`, `<nav aria-label="Resources">`
- Social links: `aria-label="Follow us on Twitter"`
- Legal links: Standard `<a>` elements
- `<small>` for copyright

### Code Skeleton
```html
<footer class="footer" role="contentinfo">
  <div class="footer__top">
    <div class="footer__brand">
      <a href="/" aria-label="Home">
        <img src="/logo-light.svg" alt="Company" width="120" height="28" />
      </a>
      <p class="footer__tagline">Build faster. Ship smarter.</p>
      <div class="footer__social">
        <a href="https://twitter.com/company" aria-label="Twitter">
          <svg aria-hidden="true"><!-- icon --></svg>
        </a>
        <a href="https://linkedin.com/company/company" aria-label="LinkedIn">
          <svg aria-hidden="true"><!-- icon --></svg>
        </a>
        <a href="https://github.com/company" aria-label="GitHub">
          <svg aria-hidden="true"><!-- icon --></svg>
        </a>
      </div>
    </div>
    <nav class="footer__col" aria-label="Product">
      <h3 class="footer__heading">Product</h3>
      <ul>
        <li><a href="/features">Features</a></li>
        <li><a href="/pricing">Pricing</a></li>
        <li><a href="/changelog">Changelog</a></li>
        <li><a href="/integrations">Integrations</a></li>
      </ul>
    </nav>
    <nav class="footer__col" aria-label="Resources">
      <h3 class="footer__heading">Resources</h3>
      <ul>
        <li><a href="/blog">Blog</a></li>
        <li><a href="/docs">Documentation</a></li>
        <li><a href="/guides">Guides</a></li>
      </ul>
    </nav>
    <nav class="footer__col" aria-label="Company">
      <h3 class="footer__heading">Company</h3>
      <ul>
        <li><a href="/about">About</a></li>
        <li><a href="/careers">Careers</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </div>
  <div class="footer__bottom">
    <small>© 2024 Company, Inc. All rights reserved.</small>
    <nav aria-label="Legal">
      <a href="/privacy">Privacy Policy</a>
      <a href="/terms">Terms of Service</a>
      <a href="/cookies">Cookie Settings</a>
    </nav>
  </div>
</footer>
```

---

## Appendix: Cross-Section Design Tokens

Use consistent tokens across all sections for cohesive design.

```css
:root {
  /* Spacing scale */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  --space-4xl: 80px;
  --space-5xl: 120px;

  /* Typography scale */
  --text-xs: 12px;
  --text-sm: 14px;
  --text-base: 16px;
  --text-lg: 18px;
  --text-xl: 20px;
  --text-2xl: 24px;
  --text-3xl: 32px;
  --text-4xl: 40px;
  --text-5xl: 48px;
  --text-6xl: 64px;

  /* Font weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  --font-extrabold: 800;

  /* Border radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, .05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, .07);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, .1);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, .1);
  --shadow-2xl: 0 25px 50px rgba(0, 0, 0, .15);

  /* Transitions */
  --ease-default: cubic-bezier(.4, 0, .2, 1);
  --ease-in: cubic-bezier(.4, 0, 1, 1);
  --ease-out: cubic-bezier(0, 0, .2, 1);
  --ease-bounce: cubic-bezier(.34, 1.56, .64, 1);
  --duration-fast: 150ms;
  --duration-base: 200ms;
  --duration-slow: 300ms;
  --duration-slower: 500ms;

  /* Z-index scale */
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 300;
  --z-modal-backdrop: 900;
  --z-modal: 1000;
  --z-tooltip: 1100;

  /* Max widths */
  --max-w-prose: 65ch;
  --max-w-content: 1200px;
  --max-w-wide: 1400px;

  /* Section vertical padding */
  --section-py-sm: 40px;
  --section-py-md: 80px;
  --section-py-lg: 120px;

  /* Contrast minimums (WCAG 2.1 AA) */
  /* Normal text: 4.5:1 */
  /* Large text (≥24px or ≥18.66px bold): 3:1 */
  /* UI components & graphics: 3:1 */
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Screen reader only utility */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.sr-only:focus,
.sr-only:active {
  /* For skip links */
  position: static;
  width: auto;
  height: auto;
  padding: inherit;
  margin: inherit;
  overflow: visible;
  clip: auto;
  white-space: normal;
}
```

---

## Appendix: Section Ordering Best Practices

Typical high-converting SaaS page flow:

```
1. Navigation (sticky)
2. Hero
3. Logo Bar (social proof)
4. Value Proposition / Stats
5. Features (primary)
6. How It Works
7. Features (secondary / detail)
8. Testimonials
9. Integrations
10. Pricing
11. Compare (optional)
12. FAQs
13. CTA (final)
14. Newsletter (optional)
15. Footer
```

**Rules of thumb:**
- Place social proof (logos, testimonials) immediately after claims
- Alternate visual weight: heavy section → light section → heavy
- Include a CTA every 2–3 sections
- End with FAQ (objection handling) → CTA (conversion) → Footer
- Use dividers to create breathing room between dense sections
- Mobile: Maintain order but stack layouts; reduce padding by 30–40%

---

*Last updated: 2024-12. Sources: saaspo.com patterns (135+ hero, 121+ features, 74+ testimonials, 67+ CTA, 62+ pricing, 57+ footer, 31+ logo bar, 24+ value prop, 23+ integrations, 20+ FAQ, 19+ how-it-works, 18+ resources, 13+ compare, 12+ divider, 8+ team, 7+ contact), WCAG 2.1 AA guidelines, Core Web Vitals best practices.*
