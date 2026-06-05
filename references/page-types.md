# SaaS Page Types — Complete Reference

> Production-quality guide for designing and auditing every page a SaaS product typically ships.
> Each section is self-contained: purpose, required vs optional blocks, hard rules, anti-patterns, and mobile notes.

---

## 1. Landing

**Purpose & Conversion Goal**
Convert anonymous visitors into signups, trial starts, or demo requests. Every element on the page must drive a single, measurable CTA.

### Sections

| Required | Optional |
|----------|----------|
| Hero (headline + sub-headline + primary CTA) | Video/animation background |
| Social proof bar (logos, counts, badges) | Product tour embed |
| 3–4 feature highlights with icons | Testimonial carousel |
| Primary CTA repeat (mid-page) | Live metrics ticker |
| Footer with legal links | Comparison teaser |
| Trust badges (SOC2, GDPR, uptime) | FAQ accordion |

### Best Practices
1. **One CTA verb per page** — "Start Free Trial" everywhere, never mix with "Learn More" at equal weight. Split-tests show single-CTA pages convert 13–28 % higher.
2. **Hero headline ≤ 12 words** — Must pass the 5-second test: a stranger should understand the value prop without scrolling.
3. **Above-the-fold CTA contrast ≥ 4.5 : 1** against background, button min-height 48 px, min-width 200 px on desktop.
4. **Load time < 2.5 s (LCP)** — Defer hero video; serve WebP/AVIF hero images ≤ 200 KB.
5. **Social proof within 100 px of CTA** — Proximity lifts trust at decision moment.

### Anti-Patterns
- ❌ Slider/carousel as hero — reduces first-meaningful-paint and splits attention.
- ❌ Navigation with 7 + top-level items — use max 5 + a "Resources" mega-menu.
- ❌ Generic stock photography of people shaking hands.

### Responsive Notes
- Stack hero text above image at ≤ 768 px; CTA full-width with 16 px horizontal padding.
- Logo bar scrolls horizontally or wraps to 2 rows; never truncate logos.
- Sticky mobile CTA bar (56 px height) appears after first scroll past hero.

---

## 2. Pricing

**Purpose & Conversion Goal**
Help prospects self-select the right plan and convert to paid or trial. Reduce sales-assist friction for SMB buyers.

### Sections

| Required | Optional |
|----------|----------|
| Plan cards (2–4 tiers side-by-side) | Annual/monthly toggle with savings badge |
| Feature comparison table | Usage calculator / slider |
| CTA per tier | Enterprise "Contact Sales" callout |
| FAQ section (billing, cancellation) | Money-back guarantee badge |
| Trust badges | Testimonial from each tier |

### Best Practices
1. **Highlight one "recommended" tier** — Use a raised card, colored border (≥ 3 px), and "Most Popular" badge. This anchors choice and lifts mid-tier conversion 18–25 %.
2. **Show annual savings as absolute $** — "$240/yr saves $60" outperforms "Save 20 %" in B2B contexts.
3. **Feature table: ≤ 15 rows visible by default**, with "Show all features" expand. Use ✓ / ✗ / "Unlimited" — never ambiguous icons.
4. **Price font-size ≥ 36 px desktop / 28 px mobile**, weight 700+. Currency symbol at 60 % of price font-size.
5. **Sticky plan header on comparison table** — Keeps tier names visible during long scroll.

### Anti-Patterns
- ❌ Hiding pricing behind "Contact us" for all tiers — SMB buyers bounce 40 %+ when no price is shown.
- ❌ More than 4 tiers — decision paralysis; combine into 3 + Enterprise.
- ❌ Feature names that require domain expertise without tooltips.

### Responsive Notes
- Cards stack vertically at ≤ 768 px; recommended tier first.
- Comparison table switches to accordion per tier or swipe-able columns.
- Toggle (annual/monthly) remains sticky at top of pricing section on mobile.

---

## 3. Product

**Purpose & Conversion Goal**
Educate prospects on capabilities and differentiate from competitors. Drive visitors to Pricing, Demo, or Trial.

### Sections

| Required | Optional |
|----------|----------|
| Hero with product screenshot / video | Interactive demo embed |
| Feature grid (icon + title + 1-liner) | Architecture diagram |
| Deep-dive sections per feature cluster | API / developer callout |
| Social proof (logos or case study link) | Integration badges |
| Bottom CTA banner | Security / compliance section |

### Best Practices
1. **Show the product, not illustrations** — Real UI screenshots with annotated callouts convert 22 % better than abstract graphics.
2. **Feature sections alternate layout** — Image-left / image-right rhythm prevents monotony; each section ≤ 400 px viewport height.
3. **Use progressive disclosure** — Headline → 2-line summary → "Learn more" link to deep-dive. Don't dump specs.
4. **Include at least one animated GIF or short video** (< 15 s autoplay muted) showing the product in action.

### Anti-Patterns
- ❌ Feature list with 20+ bullet points and no visuals — wall of text kills engagement.
- ❌ Jargon-heavy titles ("Hyper-converged orchestration layer") without plain-language subtitle.
- ❌ Missing CTA between feature sections — visitor must scroll to footer to act.

### Responsive Notes
- Screenshots scale to full-width; use `object-fit: contain` to prevent crop.
- Feature grid: 3-col → 2-col at ≤ 1024 px → 1-col at ≤ 640 px.
- Autoplay videos pause on mobile to save bandwidth; show poster with play button.

---

## 4. About

**Purpose & Conversion Goal**
Build brand trust and emotional connection. Secondary goal: attract talent and partners.

### Sections

| Required | Optional |
|----------|----------|
| Mission / vision statement | Founder story with photo |
| Company timeline or milestones | Office photos / virtual tour |
| Leadership team grid | Advisory board |
| Core values (3–5 max) | Investor logos |
| Careers CTA | Company metrics (ARR, users, uptime) |

### Best Practices
1. **Lead with mission, not founding date** — Visitors care about why you exist before when.
2. **Team photos: consistent crop ratio (1 : 1), ≥ 200 × 200 px**, same background or style. Real photos only — no AI-generated faces.
3. **Timeline: max 8 milestones** — Curate for impact (funding, product launches, customer milestones), not every hire.
4. **Values must have concrete examples** — "Customer-first" needs a supporting anecdote or policy, not just a tagline.

### Anti-Patterns
- ❌ Wall of corporate jargon ("synergize", "paradigm shift") — write like humans.
- ❌ Team section without names/roles — feels impersonal.
- ❌ Stock photos of "diverse team collaborating" that clearly aren't your team.

### Responsive Notes
- Team grid: 4-col → 2-col at ≤ 768 px; photos 120 px wide minimum.
- Timeline: horizontal → vertical stack on mobile with left-border accent.
- Values section: card grid → vertical stack; icons remain visible.

---

## 5. Blog

**Purpose & Conversion Goal**
Drive organic traffic via SEO, establish thought leadership, and funnel readers to product pages or newsletter signups.

### Sections — Index Page

| Required | Optional |
|----------|----------|
| Featured / hero post (large card) | Category filters / tabs |
| Post grid (thumbnail + title + excerpt + date) | Author avatars |
| Pagination or infinite scroll | Search bar |
| Newsletter signup CTA | "Most popular" sidebar |
| Category tags | Reading time estimates |

### Sections — Article Page

| Required | Optional |
|----------|----------|
| Title (h1) + author + date + reading time | Table of contents (sticky sidebar) |
| Body content (structured headings h2–h4) | Author bio card |
| Inline CTA (mid-article) | Related posts |
| Social share buttons | Comment section |
| Newsletter signup | Progress bar |

### Best Practices
1. **Index cards: title ≤ 70 chars, excerpt ≤ 160 chars** — Matches search snippet lengths.
2. **Article max content width: 720 px** (65–75 chars per line for readability). Body font ≥ 18 px / 1.6 line-height.
3. **Inline CTA at ~40 % scroll depth** — Readers who reach mid-article are 3× more likely to convert.
4. **Lazy-load images below fold**; thumbnails ≤ 80 KB each; use `srcset` for responsive images.
5. **Structured data (Article schema)** on every post for rich snippets.

### Anti-Patterns
- ❌ No date on posts — erodes trust (is this from 2019?).
- ❌ Pop-up newsletter modal on page load — use exit-intent or scroll-triggered.
- ❌ Category pages returning 0 results.

### Responsive Notes
- Index grid: 3-col → 2-col → 1-col. Thumbnails switch to 16 : 9 aspect ratio on mobile.
- Article: remove sticky TOC sidebar; replace with collapsible TOC at top.
- Share buttons move to bottom of article on mobile (not floating sidebar).

---

## 6. Customers

**Purpose & Conversion Goal**
Provide social proof and help prospects see themselves in existing customers. Drive to case study deep-dives or demo requests.

### Sections

| Required | Optional |
|----------|----------|
| Customer logo wall (min 12) | Video testimonials |
| Featured case studies (3–6 cards) | Industry filter / tabs |
| Metric callouts (ROI, time saved, %) | Customer map / globe |
| Quotes with name + title + headshot | "As seen in" press logos |
| CTA: "See your industry" or "Book demo" | NPS / CSAT score badge |

### Best Practices
1. **Lead with quantified outcomes** — "Cut onboarding time by 60 %" beats "We love Acme Co." every time.
2. **Case study cards: logo + 1-line result + industry tag** — Scannable at a glance.
3. **Include at least one enterprise and one SMB story** to cover both ICP segments.
4. **Headshots on testimonials are mandatory** — Quotes without faces feel fabricated; conversion drops ~15 %.
5. **Organize by industry or use case**, not alphabetically.

### Anti-Patterns
- ❌ All testimonials from the same industry — signals narrow applicability.
- ❌ Vague quotes ("Great product!") without specifics.
- ❌ Case study PDFs behind a gate — friction kills reads; use HTML pages.

### Responsive Notes
- Logo wall: CSS grid with `auto-fill, minmax(100px, 1fr)`; grayscale → color on hover.
- Case study cards: 3-col → 1-col stack; metrics always visible without expanding.
- Video testimonials: thumbnail + play button; lazy load `<iframe>`.

---

## 7. Careers

**Purpose & Conversion Goal**
Attract top talent by showcasing culture, benefits, and open roles. Convert visitors into applicants.

### Sections

| Required | Optional |
|----------|----------|
| Culture hero (photo/video + tagline) | Employee spotlight quotes |
| Open roles list (filterable by team/location) | "Day in the life" video |
| Benefits grid (icons + short descriptions) | Glassdoor rating badge |
| Application CTA per role | Office photos / remote setup |
| DEI commitment statement | Hiring process timeline |

### Best Practices
1. **Job cards: title + team + location + employment type** — No role should require a click to learn basic details.
2. **Filter by department AND location** — Remote-first companies still need timezone/region filters.
3. **Benefits: ≤ 12 items in a 3 × 4 or 4 × 3 grid** with consistent iconography. Lead with top 3 (comp, equity, PTO).
4. **Show real people** — Authentic team photos with names outperform stock imagery 4 : 1 on engagement.
5. **Include salary ranges** where legally required; where not, still consider it — it increases apply rates by 30 %+.

### Anti-Patterns
- ❌ "We're like a family" cliché — signals poor boundaries.
- ❌ 0 open roles with no "General application" fallback — dead-end page.
- ❌ Requiring account creation on a third-party ATS before seeing job details.

### Responsive Notes
- Role list: full-width cards at ≤ 768 px; filters collapse into a slide-out drawer.
- Benefits grid: 3-col → 2-col → 1-col; icons 40 px minimum.
- Culture photos: horizontal scroll carousel on mobile.

---

## 8. Contact

**Purpose & Conversion Goal**
Enable prospects, customers, and press to reach the right team. Convert inquiries into qualified conversations.

### Sections

| Required | Optional |
|----------|----------|
| Contact form (name, email, subject, message) | Office map embed |
| Department selector or routing | Phone number |
| Expected response time | Live chat widget |
| Social media links | Office hours / timezone |
| Privacy policy link | Physical address |

### Best Practices
1. **Form fields ≤ 5** — Every additional field drops completion ~10 %. Name + email + message is the minimum viable set.
2. **Show expected reply time** ("We respond within 4 business hours") — Reduces duplicate submissions.
3. **Success state must be clear** — Green confirmation banner + "We've received your message" + order number or ticket ID.
4. **Use `autocomplete` attributes** on every input for faster mobile fill.
5. **Include a "For urgent issues" alternative** (phone, chat) — Not everything can wait for email.

### Anti-Patterns
- ❌ CAPTCHA as first interaction — use honeypot fields or invisible reCAPTCHA v3 instead.
- ❌ Redirecting to a third-party ticketing page — breaks trust and design continuity.
- ❌ No confirmation email after submission.

### Responsive Notes
- Form fields full-width at ≤ 640 px; labels above inputs (not inline placeholders as labels).
- Map embed: 100 % width, 250 px height on mobile; hide on very small screens (≤ 375 px).
- Submit button: full-width, 48 px height, sticky at bottom of viewport while form is in view.

---

## 9. Integrations

**Purpose & Conversion Goal**
Demonstrate ecosystem breadth to reduce "will it work with my stack?" objections. Drive to docs, marketplace, or trial.

### Sections

| Required | Optional |
|----------|----------|
| Integration search bar | Category tabs (CRM, DevOps, Marketing…) |
| Integration card grid (logo + name + 1-liner) | "Featured" / "New" badges |
| Total integration count | Partner-built vs native tags |
| Individual integration detail page link | API CTA for custom integrations |
| CTA: "Request an integration" | Popularity sorting |

### Best Practices
1. **Logo consistency: 80 × 80 px, same padding, white or transparent background** — Visual harmony builds trust.
2. **Search is mandatory** — If you have 30+ integrations, users will search, not browse.
3. **Each integration detail page: setup steps, data synced, link to docs** — Don't just list names.
4. **Group by category first, then alphabetical within** — Reduces cognitive load.
5. **Show a "Request integration" form** — Captures demand signal for product roadmap.

### Anti-Patterns
- ❌ Listing 200 integrations with no search/filter — overwhelming and useless.
- ❌ Dead links to partner docs — audit quarterly.
- ❌ Mixing "coming soon" with available integrations without clear labeling.

### Responsive Notes
- Card grid: 4-col → 3-col → 2-col; cards maintain square aspect ratio.
- Search bar: sticky at top of grid section on scroll.
- Category tabs: horizontal scroll with fade indicators at edges on mobile.

---

## 10. Partners

**Purpose & Conversion Goal**
Recruit channel, technology, and consulting partners. Convert visitors into partner program applicants.

### Sections

| Required | Optional |
|----------|----------|
| Partner program overview (tiers + benefits) | Partner directory / search |
| Apply CTA (prominent) | Success stories from partners |
| Tier comparison table | Revenue share / commission details |
| Existing partner logos | Training / certification info |
| Contact for partnership inquiries | Co-marketing resources |

### Best Practices
1. **Lead with partner benefits, not your requirements** — "Earn 20 % recurring commission" before "Must have 50+ clients."
2. **Tier table: ≤ 4 tiers** (e.g., Registered, Silver, Gold, Platinum) with clear advancement criteria.
3. **Include an ROI calculator or earnings estimate** — Tangible numbers convert explorers into applicants.
4. **Partner directory: searchable by region, specialty, tier** — Helps end-customers find certified partners.

### Anti-Patterns
- ❌ Hiding commission structure behind an NDA — partners comparison-shop openly.
- ❌ No existing partner logos — signals an empty program.
- ❌ Application form with 20+ fields — keep it ≤ 8 for initial interest capture.

### Responsive Notes
- Tier table: horizontal scroll or accordion on mobile.
- Partner directory: filter drawer slides in from left; cards 1-col.
- Apply CTA: sticky bottom bar on mobile.

---

## 11. 404

**Purpose & Conversion Goal**
Recover lost visitors by guiding them to relevant content. Minimize bounce and preserve session intent.

### Sections

| Required | Optional |
|----------|----------|
| Clear "Page not found" message | Brand-consistent illustration or animation |
| Search bar | Suggested popular pages (3–5 links) |
| Link to homepage | Recent blog posts |
| Navigation remains intact | Humor / branded easter egg |

### Best Practices
1. **Don't strip navigation** — The visitor needs a way out; removing nav increases exit rate to 95 %+.
2. **Include a search bar** — The user likely had intent; let them find it.
3. **Return proper 404 HTTP status code** — Don't soft-404 with a 200 status; it confuses search engines.
4. **Track 404 hits** — Log the URL that triggered the 404 so you can set up redirects for common patterns.

### Anti-Patterns
- ❌ Auto-redirecting to homepage after N seconds without explanation — disorienting.
- ❌ Blank white page with only "404" — wastes recovery opportunity.
- ❌ Overly clever copy that doesn't actually say what happened ("Oops!" with no context).

### Responsive Notes
- Illustration scales down but remains visible; don't hide on mobile.
- Search bar full-width, prominent placement (top third of viewport).
- Suggested links: vertical list with tap targets ≥ 48 px height.

---

## 12. Use Cases

**Purpose & Conversion Goal**
Show prospects how your product solves problems in *their* specific industry or role. Bridge generic product messaging to targeted relevance.

### Sections

| Required | Optional |
|----------|----------|
| Use case hero (industry/role headline + subline) | Workflow diagram |
| Problem statement (pain points) | Before/after comparison |
| Solution walkthrough (product screenshots) | ROI metrics |
| Customer testimonial from that vertical | Video walkthrough |
| CTA: "See it in action" / "Book demo" | Related use cases |

### Best Practices
1. **Speak the prospect's language** — Use industry-specific terminology (not your internal feature names).
2. **Each use case page must have at least one testimonial from that vertical** — Generic quotes undermine the page's purpose.
3. **Include 2–3 quantified outcomes** — "Healthcare teams reduce chart time by 40 %" is 10× more persuasive than "Save time."
4. **Interlink use case pages** — "Also popular with [adjacent role]" cross-sells.
5. **Create ≥ 4 use case pages** before linking from main nav — fewer looks sparse.

### Anti-Patterns
- ❌ Copy-pasting the same content with only the industry name swapped — visitors notice and distrust.
- ❌ Use case pages that don't mention the product until the CTA — feels like generic content marketing.
- ❌ Linking to a use case page that has no relevant case study or testimonial.

### Responsive Notes
- Workflow diagrams: horizontal scroll or simplified vertical version on mobile.
- Screenshots: lightbox on tap for detail; don't shrink below readable size.
- Pain point / solution sections: alternating full-width blocks.

---

## 13. Book a Demo

**Purpose & Conversion Goal**
Convert high-intent visitors into scheduled sales conversations. Maximize form completion rate.

### Sections

| Required | Optional |
|----------|----------|
| Headline reinforcing value ("See [Product] in action") | Embedded calendar (Calendly, HubSpot) |
| Short form (name, email, company, role) | Social proof (logos, quote) |
| What to expect (3 bullet points) | Pre-demo checklist |
| Privacy / no-spam assurance | Video preview of demo |
| Confirmation / next-steps page | Phone number field |

### Best Practices
1. **Form fields: 4–6 max** — Name, work email, company name, company size (dropdown), role. Every extra field costs ~10 % completion.
2. **"What to expect" section is mandatory** — "30-minute personalized walkthrough, no commitment" reduces anxiety.
3. **Confirmation page must set expectations** — "You'll receive a calendar invite within 5 minutes" + a CTA to explore docs while waiting.
4. **Use work-email validation** — Reject `gmail.com`, `yahoo.com` if targeting enterprise; show a polite message.
5. **Place 2–3 customer logos adjacent to the form** — Proximity boosts trust at the moment of commitment.

### Anti-Patterns
- ❌ Asking for phone number as required — B2B SaaS prospects resist this; make it optional.
- ❌ No confirmation email / calendar invite — prospect forgets within 24 hours.
- ❌ Form that redirects to a generic "Thank you" page with no next steps.

### Responsive Notes
- Form fields full-width; two-column layout (form + social proof) collapses to single column.
- Calendar embed: full-width on mobile, min-height 500 px.
- Submit button: full-width, ≥ 48 px tall, contrasting color.

---

## 14. Enterprise

**Purpose & Conversion Goal**
Convert large-organization decision-makers by addressing enterprise-specific concerns: security, compliance, scale, support, and procurement.

### Sections

| Required | Optional |
|----------|----------|
| Enterprise hero (headline targeting scale/security) | Dedicated account team callout |
| Security & compliance badges (SOC2, HIPAA, GDPR, ISO 27001) | Architecture diagram |
| Enterprise features list (SSO, SAML, audit logs, SLAs) | On-prem / VPC deployment options |
| Enterprise customer logos (Fortune 500) | ROI calculator |
| "Contact Sales" CTA (form or Calendly) | Custom pricing teaser |
| Case study from enterprise customer | White paper download |

### Best Practices
1. **Lead with trust, not features** — Enterprise buyers ask "Is it safe?" before "Is it useful?" Security badges above fold.
2. **SLA commitments must be specific** — "99.99 % uptime" with link to status page and historical data.
3. **Procurement-friendly language** — Mention MSAs, vendor questionnaires, procurement portal compatibility.
4. **Dedicated CTA: "Talk to Enterprise Sales"** — Don't route to the same demo form as SMB.
5. **Include a PDF-downloadable security overview** — Buyers need to share with InfoSec teams offline.

### Anti-Patterns
- ❌ Same page as the general landing with an "Enterprise" badge slapped on.
- ❌ No mention of data residency options — deal-breaker for EU and regulated industries.
- ❌ Requiring a free trial instead of offering a guided pilot.

### Responsive Notes
- Security badges: 2-row horizontal scroll on mobile; never crop or hide.
- Enterprise feature list: accordion with expand/collapse per category.
- Form: simplified version on mobile (4 fields max); full version on desktop.

---

## 15. Why Us

**Purpose & Conversion Goal**
Differentiate from competitors and overcome "why not the market leader?" objections. Drive to demo or trial.

### Sections

| Required | Optional |
|----------|----------|
| Headline: clear differentiator statement | Competitor comparison table (tactful) |
| 3–5 unique advantages with evidence | Migration / switching cost estimator |
| Customer quote about switching to you | "Switching from [Competitor]?" guide |
| Product screenshot proving a key advantage | Awards / analyst recognition |
| CTA: trial or demo | G2 / Capterra rating badges |

### Best Practices
1. **Name competitors only if you can factually substantiate claims** — "Unlike [X], we offer native SSO at no extra cost" with link to pricing proof.
2. **Lead with customer language, not marketing language** — Use verbatim quotes from reviews or interviews.
3. **Each advantage must have a "so what?"** — Feature → Benefit → Proof (the FBP framework).
4. **Include at least one migration success story** — Proves switching cost is manageable.

### Anti-Patterns
- ❌ Bashing competitors by name without evidence — legal risk and credibility damage.
- ❌ Vague claims ("We're better, faster, cheaper") with no data.
- ❌ Comparison table with 30 rows — trim to the 8–10 that matter most to buyers.

### Responsive Notes
- Comparison table: swipeable columns or sticky first column on mobile.
- Advantage sections: stacked full-width cards.
- G2 badges: 2-per-row on mobile, linked to review page.

---

## 16. Press

**Purpose & Conversion Goal**
Serve journalists and analysts with ready-to-publish assets. Secondary: build credibility for prospects who research deeply.

### Sections

| Required | Optional |
|----------|----------|
| Press release archive (reverse chronological) | "In the News" / media mentions |
| Media contact info (name, email, phone) | Company fact sheet |
| Boilerplate / company description | Executive headshots (high-res download) |
| Link to Media Kit page | Press event calendar |
| RSS / email subscription for releases | Analyst report links |

### Best Practices
1. **Press releases: headline + date + 2-line summary** in the list view; full text on click.
2. **Media contact must be a real person, not `press@company.com` alone** — Journalists prefer named contacts.
3. **Boilerplate: ≤ 100 words**, updated quarterly. Include founding year, HQ, funding, and customer count.
4. **Embargo notices clearly labeled** — If any release has an embargo, display it prominently.

### Anti-Patterns
- ❌ Press page that hasn't been updated in 12+ months — signals a dead company.
- ❌ Requiring login to access press releases — journalists bounce instantly.
- ❌ Low-res logos that can't be used in print (< 300 DPI).

### Responsive Notes
- Press release list: full-width cards with date badges.
- Media contact: tap-to-call phone number, tap-to-email link.
- Executive headshots: download button instead of right-click save (tracks analytics).

---

## 17. FAQs

**Purpose & Conversion Goal**
Reduce support ticket volume and address pre-purchase objections. Keep prospects on the conversion path.

### Sections

| Required | Optional |
|----------|----------|
| Categorized accordion Q&A | Search bar |
| ≥ 10 questions covering billing, product, security | Contextual CTA per category |
| "Still have questions?" CTA → Contact | Related help center links |
| Last-updated date | Voting (was this helpful?) |

### Best Practices
1. **Use actual customer questions as headings** — Pull from support tickets, not marketing's imagination.
2. **Accordion pattern** (`<details>` / `<summary>`) — One question open at a time to prevent scroll overwhelm.
3. **Categorize into 3–5 groups** (Billing, Product, Security, Getting Started) with anchor links.
4. **Include structured data (`FAQPage` schema)** — Earns rich snippets in search results.
5. **Answers ≤ 150 words each** — Link to docs for deep dives.

### Anti-Patterns
- ❌ "FAQ" page with 3 questions — feels lazy; minimum 10.
- ❌ Questions that are actually product pitches ("Why is [Product] the best?").
- ❌ No link to support/contact for unanswered questions.

### Responsive Notes
- Accordion: full-width with 16 px padding; tap targets ≥ 48 px.
- Category nav: horizontal scroll tabs at top on mobile.
- Search bar: sticky at top of FAQ section.

---

## 18. How it Works

**Purpose & Conversion Goal**
Demystify the product for prospects who understand the problem but not the solution. Convert understanding into trial or demo.

### Sections

| Required | Optional |
|----------|----------|
| 3–5 numbered steps (icon + title + description) | Animated step-by-step diagram |
| Product screenshots per step | Video walkthrough |
| "Get started" CTA after final step | Integration callouts per step |
| Time-to-value callout ("Set up in 5 min") | Before/after visual |

### Best Practices
1. **3–5 steps maximum** — More steps imply complexity; group sub-steps under main steps.
2. **Number the steps visually** — Large numerals (≥ 48 px, accent color) guide the eye left-to-right or top-to-bottom.
3. **Each step: ≤ 30 words of description** — If you need more, the step is too complex; split it.
4. **End with a clear outcome** — Step 5 should show the result/value, not just "Done."
5. **Animate step transitions on scroll** — Fade-in or slide-up with 300 ms ease-out, triggered at 80 % viewport intersection.

### Anti-Patterns
- ❌ Steps that require technical knowledge the target persona doesn't have.
- ❌ "How it Works" that's actually a feature list in disguise.
- ❌ No CTA after the final step — the reader is primed; don't waste the moment.

### Responsive Notes
- Horizontal stepper → vertical stepper at ≤ 768 px.
- Step screenshots: full-width with captions.
- Animated transitions: reduce-motion media query respected; fallback to static.

---

## 19. Compare

**Purpose & Conversion Goal**
Win head-to-head evaluations against specific named competitors. Capture "alternative to [Competitor]" search traffic.

### Sections

| Required | Optional |
|----------|----------|
| Comparison hero ("Us vs [Competitor]") | Side-by-side screenshot |
| Feature comparison table (10–15 rows) | Pricing comparison |
| Key differentiators (3–4 callouts) | Migration guide link |
| Customer quote about switching | G2/Capterra rating comparison |
| CTA: free trial or demo | "Switching from [X]?" content hub |

### Best Practices
1. **Be factual and fair** — Include areas where the competitor is strong. Credibility from honesty > winning every row.
2. **Update quarterly** — Competitor products change; stale comparisons get called out on social media.
3. **SEO-optimize for "[Competitor] alternative"** — This is high-intent, bottom-funnel traffic.
4. **Use a consistent scoring system** — ✓ Full support / ◐ Partial / ✗ None / $ Add-on cost.
5. **Cite sources** — Link to competitor docs or pricing pages for any factual claim.

### Anti-Patterns
- ❌ Making false or unverifiable claims — legal liability and trust destruction.
- ❌ Comparing against a competitor's deprecated product version.
- ❌ No disclosure of when the comparison was last updated.

### Responsive Notes
- Comparison table: sticky first column (your product) on mobile; horizontal scroll for competitor columns.
- Feature rows: minimum 44 px height for tap friendliness.
- Key differentiators: stacked cards below the table on mobile.

---

## 20. Templates

**Purpose & Conversion Goal**
Reduce time-to-value by showing pre-built solutions. Drive signups by letting prospects "start with a template."

### Sections

| Required | Optional |
|----------|----------|
| Template gallery grid (thumbnail + title + category) | Search + filter (category, industry, use case) |
| Template detail page (preview + description) | "Use this template" CTA (direct to signup) |
| Category sidebar or tabs | User rating / popularity sort |
| Total template count | Contributor / author info |
| CTA: "Create your own" | Template preview (live or screenshot) |

### Best Practices
1. **Thumbnails must be real previews** — Not icons or abstract illustrations; show the actual template output.
2. **"Use this template" CTA on every card and detail page** — Lowest-friction path to product.
3. **Category taxonomy: ≤ 8 top-level categories** — More requires search, which you should also have.
4. **Show a template count** ("500+ templates") — Quantity signals platform maturity.
5. **Detail page: include a live preview or interactive demo** — Static screenshots feel outdated.

### Anti-Patterns
- ❌ Templates that require significant customization to be usable — defeats the purpose.
- ❌ No category filtering — unusable beyond 20 templates.
- ❌ Requiring signup before previewing — let visitors browse freely.

### Responsive Notes
- Gallery: 3-col → 2-col → 1-col; cards maintain consistent thumbnail aspect ratio (16 : 9 or 4 : 3).
- Category sidebar collapses to horizontal scroll tabs on mobile.
- Detail page: preview takes full width; description and CTA below.

---

## 21. Changelog

**Purpose & Conversion Goal**
Demonstrate product velocity and transparency. Retain existing users by keeping them informed; attract prospects who value active development.

### Sections

| Required | Optional |
|----------|----------|
| Reverse-chronological entry list | Category filter (Feature, Fix, Improvement) |
| Entry: date + title + description + badge | Email / RSS subscription |
| Version numbers or release names | Screenshot / GIF per entry |
| "New", "Improved", "Fixed" labels | Roadmap link |
| Permalink per entry | Voting / reaction (🎉 👍) |

### Best Practices
1. **Publish at least biweekly** — Gaps longer than a month signal stagnation.
2. **Badges: color-coded** — Green for "New", Blue for "Improved", Orange for "Fixed", Red for "Breaking Change."
3. **Each entry: 2–4 sentences max** — Link to docs for technical details.
4. **Include visuals for major features** — A screenshot or 5-second GIF makes entries 3× more engaging.
5. **"Subscribe" CTA at top** — RSS and email options.

### Anti-Patterns
- ❌ Internal ticket numbers or engineer jargon without context.
- ❌ Bundling 30 changes in one entry — split into digestible items.
- ❌ No way to subscribe — users must remember to check manually.

### Responsive Notes
- Timeline layout with left date column → stacked cards on mobile.
- Badge colors: ensure WCAG AA contrast (≥ 4.5 : 1) on both light and dark backgrounds.
- GIF previews: autoplay on desktop, poster image + play button on mobile.

---

## 22. Media Kit

**Purpose & Conversion Goal**
Provide journalists, partners, and event organizers with brand-compliant assets. Prevent misuse of logo/brand.

### Sections

| Required | Optional |
|----------|----------|
| Logo downloads (SVG, PNG, light/dark variants) | Product screenshots (approved) |
| Brand color palette (hex, RGB, HSL values) | Brand guidelines PDF |
| Typography (font names, weights, sizes) | Executive bios + headshots |
| Usage guidelines (do/don't) | Company fact sheet |
| Download-all ZIP button | Social media templates |
| Brand voice summary | B-roll video footage |

### Best Practices
1. **Logo files: SVG (vector) + PNG (≥ 1024 px wide, transparent background)** for both light and dark backgrounds.
2. **Color specs: Hex, RGB, and HSL** — Designers need all three.
3. **Do/Don't grid: visual examples** — Show correct usage next to incorrect (stretched, recolored, cropped) with ✓/✗ overlays.
4. **One-click ZIP download** — Don't force 8 separate downloads.
5. **Include minimum clear space rules** — e.g., "Logo must have ≥ 24 px padding on all sides."

### Anti-Patterns
- ❌ Only providing JPEG logos — lossy compression and no transparency.
- ❌ No dark-mode logo variant — unusable on dark backgrounds without editing.
- ❌ Requiring email to download the kit — journalists have deadlines.

### Responsive Notes
- Logo preview: side-by-side light/dark variants on desktop → stacked on mobile.
- Color palette: swatches with hex overlay; tap to copy.
- Download buttons: full-width on mobile, grouped by asset type.

---

## 23. Affiliates

**Purpose & Conversion Goal**
Recruit affiliates and content creators to drive referral revenue. Convert visitors into program applicants.

### Sections

| Required | Optional |
|----------|----------|
| Program headline + value prop ("Earn 30 % recurring") | Earnings calculator / estimator |
| Commission structure (clear table) | Affiliate dashboard preview |
| How it works (3–4 steps) | Payout schedule |
| Apply CTA (form with ≤ 6 fields) | Marketing materials / creatives |
| FAQ (cookie duration, payout threshold, terms) | Leaderboard / top affiliate spotlight |
| Terms & conditions link | Integration with affiliate platforms (ShareASale, etc.) |

### Best Practices
1. **Lead with the money** — "Earn 30 % recurring commission on every referral" above the fold; don't bury it.
2. **Cookie duration + payout threshold must be stated explicitly** — "90-day cookie, $50 minimum payout via PayPal or Stripe."
3. **Show an earnings calculator** — Input: referrals/month → Output: projected monthly/annual income. Converts explorers to applicants.
4. **Include marketing creatives preview** — Banners, email templates, social copy examples demonstrate partner support.
5. **Application form: ≤ 6 fields** — Name, email, website, audience size, promotion method, referral source.

### Anti-Patterns
- ❌ Hiding commission rates behind application approval — affiliates comparison-shop before applying.
- ❌ No mention of cookie duration — makes the program seem unprofessional.
- ❌ Paying only in product credits instead of cash — severely limits applicant pool.

### Responsive Notes
- Earnings calculator: sliders work on both touch and desktop; show results in real-time.
- Commission table: horizontal scroll on mobile with sticky first column.
- Apply form: single-column layout; each field full-width.

---

## 24. Experts

**Purpose & Conversion Goal**
Connect prospects with certified consultants, implementation partners, or power users. Drive platform adoption by expanding the services ecosystem.

### Sections

| Required | Optional |
|----------|----------|
| Expert directory (searchable, filterable) | Expert profile pages |
| Expert card (photo, name, specialty, location, rating) | Certification badge system |
| Filter: specialty, region, language, availability | Case studies per expert |
| "Become an expert" CTA | Booking / contact form per expert |
| Verification / certification criteria | Featured expert spotlight |
| Total expert count | Skill tags / technology tags |

### Best Practices
1. **Expert cards: photo + name + specialty + location + verified badge** — All visible without clicking.
2. **Search and filter are non-negotiable** — If you have 20+ experts, users must be able to narrow by region, language, and specialty.
3. **Verification criteria must be public** — "Certified experts have passed a 3-module exam and completed 5+ implementations." Transparency builds trust.
4. **Include a "Become an Expert" CTA** — Grows the directory and signals an active ecosystem.
5. **Show availability status** — "Currently accepting clients" / "Waitlisted" saves both parties time.

### Anti-Patterns
- ❌ Directory with only 3 experts — wait until you have ≥ 10 before launching the page.
- ❌ No photos or bios — feels like a spreadsheet, not a marketplace.
- ❌ Experts listed without any customer-facing contact method — the page becomes useless for prospects.

### Responsive Notes
- Expert grid: 3-col → 2-col → 1-col; cards ≥ 280 px wide.
- Filter panel: slide-out drawer on mobile; applied filters shown as removable chips.
- Profile pages: photo + contact CTA sticky at top; bio and case studies scroll below.

---

## Cross-Cutting Guidelines (All Page Types)

### Performance
| Metric | Target |
|--------|--------|
| LCP (Largest Contentful Paint) | ≤ 2.5 s |
| INP (Interaction to Next Paint) | ≤ 200 ms |
| CLS (Cumulative Layout Shift) | ≤ 0.1 |
| Total page weight (initial load) | ≤ 1.5 MB |
| Hero image / video | ≤ 200 KB (image) / ≤ 2 MB (video) |

### Accessibility
| Requirement | Standard |
|-------------|----------|
| Color contrast (text on background) | ≥ 4.5 : 1 (AA) for body, ≥ 3 : 1 for large text |
| Focus indicators | Visible 2 px outline, offset 2 px |
| Touch targets | ≥ 48 × 48 px |
| Motion | Respect `prefers-reduced-motion` |
| Keyboard navigation | Full tab order, no focus traps |
| Alt text | Descriptive on every informational image |

### SEO
| Element | Rule |
|---------|------|
| Title tag | ≤ 60 chars, includes primary keyword |
| Meta description | ≤ 155 chars, includes CTA language |
| H1 | Exactly one per page |
| Canonical URL | Self-referencing or to preferred version |
| Open Graph tags | og:title, og:description, og:image (1200 × 630 px) |
| Structured data | Appropriate schema for page type (FAQPage, Article, Product, etc.) |

### Animation Defaults
| Property | Value |
|----------|-------|
| Fade-in duration | 300 ms |
| Slide-in distance | 20–30 px |
| Easing (enter) | `cubic-bezier(0.25, 0.1, 0.25, 1)` |
| Easing (exit) | `cubic-bezier(0.55, 0.05, 0.68, 0.19)` |
| Stagger between items | 50–80 ms |
| Scroll trigger threshold | 80 % viewport intersection |
| Hover transition | 150 ms ease |

---

*Last updated: 2025-06. Review quarterly for industry shifts.*
