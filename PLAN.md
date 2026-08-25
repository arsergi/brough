# Brough Law Firm — Website Refresh Plan

**Status:** Draft v1 · 2026-08-24
**Source of requirements:** `INFO.md` (client email excerpts) + audit of the live site at https://broughlawfirm.com/

---

## 1. Current-State Audit

Findings from crawling the live site (2026-08-24):

| Area | Finding |
|---|---|
| Platform | WordPress 7.0.2 |
| Theme | `miako` + `miako-child` (purchased ThemeForest-class theme) |
| Page builder | WPBakery Page Builder (`js_composer`) |
| Hero | LayerSlider 6.7.5 |
| Options framework | Redux 4.5.13 |
| Forms | Contact Form 7 |
| Payments | LawPay (external link from Contact page) |
| Blog | **0 posts.** Blog infrastructure exists but is unused. |
| Attorneys | `team` custom post type, 11 attorneys, ~300-word bios |
| Demo cruft | ~30 leftover theme demo pages still published (`home-1`…`home-6`, `law-grid-1..7`, `team-slider-1..6`, `price-table-1/2`, `wishlist`, `about-page-1/2`) |
| Brand color | `#b3b37e` (sage/olive-gold) on white/grays (`#797979`, `#313131`) |
| Logo | `logo.jpg` (raster, 2019) — no vector master in use |

**Content depth (word counts):**

- What We Do (`/about-the-brough-law-firm/`) — **121 words** for the entire practice. Four practice areas in one paragraph each, no dedicated pages.
- Training — **146 words** + a bulleted topic list.
- Cases — 2,377 words. A flat alphabetical list of ~200 appellate citations. **Zero hyperlinks.**
- Publications — 1,640 words, flat list, no links.
- Presentations — 1,316 words, flat list, no links.
- Attorneys index — a horizontal dropdown; index page itself is 85 words of names.
- Contact — 110 words; "Make a Payment" is buried here.

**The core problem:** this is a 2019 demo-theme install where the firm's actual expertise is under-represented (121 words describing what the firm does) while low-value flat lists dominate the content. The refresh is as much a *content* project as a design project.

### 1.1 Firm facts (verify before publishing)

- Founded 1988 by Michael B. Brough.
- 11 attorneys: Ashley Anderson, Alan A. Andrews, Albert M. Benshoff, Michael Bowen, Brady N. Herman, G. Nicholas (Nick) Herman, Kevin R. Hornik, Robert E. Hornik Jr., Lydia E. Lavelle, T.C. Morphis Jr., Jenna Yovanovich.
- 3 offices: Chapel Hill (main — 1526 E. Franklin St., Suite 200, Chapel Hill, NC 27514, (919) 929-3905, fax (919) 942-5742), Concord, Greensboro. **Concord and Greensboro addresses are not on the current site — collect them.**
- Practice: zoning, planning, land use, local government law, litigation & appeals. General counsel to 28 municipalities and 1 county.

---

## 2. Goals

Derived directly from the client emails, in priority order:

1. **Contemporary, dynamic home page** — the single most-repeated request. Reference sites: [Smith Anderson](https://www.smithlaw.com/), [Cauley Pridgen](https://cauleypridgen.com/), [Sands Anderson](https://www.sandsanderson.com/).
2. **Articles / Blog** section for practice-area developments.
3. **Careers** section that can be switched on and off without a developer.
4. **Deeper What We Do** — one dedicated page per practice area (Cauley Pridgen model).
5. **Make a Payment promoted to the top banner.**
6. **Attorneys dropdown becomes a vertical list.**
7. **Consolidate Cases + Publications + Presentations into one tab**, with each case hyperlinked to its nccourts.gov page or PDF.
8. **Rework Training** — more copy on the board-training process, plus linked sanitized sample modules.
9. **New "Our Firm"** page — history, general summary.
10. **New "Quick Links"** page — prospectus, prospective-client questionnaire, etc.
11. **ADA compliance to public-entity standard.**
12. **Logo refresh** — keep the current mark's identity; refresh palette; add "BLF" and stylized-lowercase-"b" secondary marks in several palette colorways.

### Success criteria

- Lighthouse ≥ 95 across Performance / Accessibility / Best Practices / SEO on the home page and one page of each template.
- Zero axe-core violations at WCAG 2.1 AA on every template.
- Every practice area has ≥ 400 words of substantive copy.
- ≥ 80% of listed appellate cases carry a working citation link.
- A non-technical editor can publish an article, add an attorney, and toggle Careers on/off without touching code.
- 100% of existing indexed URLs either preserved or 301-redirected.

---

## 3. Recommended Stack

### 3.1 Primary recommendation: Astro + Sanity, statically deployed

| Layer | Choice | Why |
|---|---|---|
| Framework | **Astro 5** (static output, islands for the few interactive bits) | Ships ~zero JS by default. Best-in-class accessibility and Core Web Vitals baseline. Content Collections give type-safe content. |
| CMS | **Sanity** (hosted Studio, free/low tier at this scale) | Structured content — a Case is a *record* with `citation`, `court`, `year`, `nccourtsUrl`, `attorneys[]`, not a line of prose in a WYSIWYG. This is exactly what the Cases/Publications/Presentations consolidation needs. Editors get a clean UI. |
| Styling | **Tailwind CSS 4** + a small hand-authored token layer | Design tokens map 1:1 to the refreshed brand palette; no theme-option sprawl. |
| Hosting | **Cloudflare Pages** (or Netlify) | Free/cheap, global CDN, atomic deploys, instant rollback, automatic TLS. |
| Forms | **Netlify Forms / Cloudflare Turnstile + a serverless handler** → email to firm | No CF7, no spam plugin, no PHP. |
| Payments | Keep **LawPay** hosted link | Never touch card data. Promoted into the header. |
| Search | **Pagefind** (build-time static index) | No server, no Algolia bill; works well for a few hundred pages of cases/articles. |
| Analytics | **Plausible** or **Cloudflare Web Analytics** | Cookieless — avoids a consent-banner obligation and reduces privacy-policy surface. |
| Repo/CI | GitHub + GitHub Actions; Sanity webhook triggers rebuild | Editor hits Publish → site rebuilds in ~60s. |

**Rationale.** The current stack (WordPress + WPBakery + LayerSlider + Redux) is a high-maintenance, high-vulnerability surface that requires ongoing patching, and page-builder markup is a recurring source of WCAG failures (div soup, non-semantic headings, uncontrolled carousels). A static site has effectively no attack surface, is free to host, and passes accessibility audits by construction. For a firm that acts as counsel to public entities, "our own site is provably WCAG 2.1 AA" has reputational value.

### 3.2 Fallback: rebuild on WordPress

If the firm prefers to stay on WordPress for staff familiarity or an existing vendor relationship:

- **Custom block theme** authored from scratch (`theme.json` design tokens). **Delete WPBakery, LayerSlider, and Redux.**
- **ACF Pro** for the structured Case / Publication / Presentation / Attorney / Practice Area fields.
- Managed hosting with automatic core+plugin updates and a WAF (WP Engine / Kinsta / Pressable).
- Accept: recurring maintenance cost, slower pages, ongoing accessibility regression risk on every plugin update.

### 3.3 Decision gate — needs a client answer before Phase 2

> **Who maintains this site in 3 years, and do they know WordPress?**
> If the answer is "an outside vendor we already pay," 3.2 may win on organizational grounds even though 3.1 wins technically. Do not start CMS modeling until this is answered.

---

## 4. Information Architecture

```
Top utility bar (right-aligned):  Search · Careers* · MAKE A PAYMENT (button, brand accent)
Primary nav:                      Our Firm · What We Do ▾ · Attorneys ▾ · Training · Insights ▾ · Quick Links · Contact
```

`*` Careers appears only when at least one open position is published — a single CMS toggle, per the client's "not on a permanent basis" note.

```
/                                   Home (dynamic)
/our-firm/                          NEW — history since 1988, mission, offices, stats
/what-we-do/                        Overview grid of practice areas
  /what-we-do/zoning-planning-land-use/
  /what-we-do/local-government/
  /what-we-do/litigation-appeals/
  /what-we-do/eminent-domain/            (split out if warranted)
  /what-we-do/board-governance-public-records/  (confirm final list with TC)
/attorneys/                         Vertical list + photo grid, filter by office & practice
  /attorneys/{slug}/                Bio: practice areas, education, admissions, cases, publications, presentations, contact
/training/                          Expanded: what board training is, how engagement works, topic catalog, sample modules
/insights/                          NEW — Articles/Blog index, filter by practice area
  /insights/{slug}/
/experience/                        CONSOLIDATED — Cases · Publications · Presentations (tabbed/faceted, all linked)
/careers/                           TOGGLEABLE
  /careers/{slug}/
/quick-links/                       NEW — prospectus PDF, prospective-client questionnaire, payment, forms
/contact/                           3 offices w/ maps, form, payment CTA
/accessibility/                     NEW — accessibility statement + feedback contact
/privacy/  /disclaimer/             NEW — required legal/ethics pages
```

**Nav decisions:**
- "Attorneys" dropdown becomes a **vertical list** (explicit client request), sorted alphabetically by last name, with a "View all attorneys" link at the bottom.
- "What We Do" dropdown mirrors the practice-area pages.
- "Insights" groups Articles + (optionally) Firm News.
- **Cases / Publications / Presentations collapse into one "Experience" tab.** Final label is a client decision — candidates: *Experience*, *Our Work*, *Cases & Scholarship*.

---

## 5. Frontend Design Philosophy

### 5.1 Positioning

The firm's differentiator is *institutional authority in NC local government law* — 1988, 28 municipalities, 200+ appellate cases, attorneys who wrote the books. The design should read **civic and substantive**, not "big-firm glossy." The reference sites the client likes trend corporate; we borrow their *structure* (dynamic hero, stats, news strip) but keep a restrained, public-sector-adjacent voice.

### 5.2 Principles

1. **Substance over stock photography.** The default hero imagery should be North Carolina — town halls, courthouses, main streets, the Piedmont — not gavels, columns, or handshakes. Where possible, commission or license real NC civic photography. No gavel icons.
2. **Motion with restraint, and honest.** "Dynamic" ≠ auto-rotating carousel. Prefer a **scroll-driven layered hero** and staged section reveals over a slider that steals control from the reader. If a rotator is used, it must pause on hover/focus, expose prev/next/pause controls, and respect `prefers-reduced-motion: reduce`. All motion is decorative and removable.
3. **Content-first hierarchy.** Every template is designed from real copy, not lorem ipsum. No section exists to fill space.
4. **Typography carries the brand.** A high-contrast pairing: a transitional/old-style serif for display (Source Serif 4, Lora, or Freight-class) against a clean humanist sans for UI and body (Inter, Source Sans 3). Body copy ≥ 18px, measure 65–75ch, generous leading — these are long-form legal pages read by people over 50.
5. **The palette refreshes, it doesn't replace.** The existing `#b3b37e` sage/gold is the firm's equity. Deepen and systematize it rather than discard it (see 5.3).
6. **Accessibility is a design constraint, not a QA step.** Contrast, focus states, target sizes, and heading order are decided in Figma, not patched later.
7. **Fast by default.** No web-font FOIT, no hero video autoplay over 2MB, images as AVIF/WebP with explicit dimensions, LCP < 2.0s on 4G.
8. **Progressive enhancement.** Every page's core content and navigation works with JS disabled. Interactive islands (search, filters, mobile nav) enhance, never gate.

### 5.3 Palette direction (for the brand agent)

Keep the sage/gold as the accent; add a deep, authoritative ground so the accent can actually pass contrast on light backgrounds.

```
--ink        #1C2A25   near-black green-tinted — body text, dark sections
--forest     #2E4239   secondary dark, section grounds
--sage       #B3B37E   EXISTING BRAND — decorative, borders, dark-bg accents
--sage-deep  #7D7D4A   accessible variant for text/links on white (verify ≥4.5:1)
--parchment  #F5F3EC   warm off-white page ground
--stone      #6B6B63   muted body/meta text
--white      #FFFFFF
```

**Hard rule:** `#b3b37e` at 3.0:1 on white **fails** WCAG AA for body text. It may be used for large display type, rules, and fills — never for small text or link text on a light ground. That is what `--sage-deep` is for. The brand agent must deliver verified contrast ratios for every foreground/background pair.

### 5.4 Home page composition

Ordered top to bottom:

1. **Hero** — full-bleed NC civic imagery, layered headline stating what the firm does and for whom, two CTAs (What We Do / Contact). Subtle parallax or Ken Burns; reduced-motion safe.
2. **Positioning statement** — 40–60 words. Who the firm is.
3. **Practice areas** — 4–5 cards linking to the new dedicated pages.
4. **Proof strip** — animated counters: *Since 1988 · 11 attorneys · 28 municipalities + 1 county · 3 offices · 200+ appellate cases*. Counters must render final values without JS.
5. **Insights** — 3 most recent articles with practice-area tags. (The client's "banner where we publish articles.")
6. **Attorneys** — a preview row + "Meet the firm."
7. **Training** — a band promoting board-training services.
8. **Contact / offices** — three offices, phone, payment CTA.

### 5.5 Component inventory

Hero (with reduced-motion variant) · Utility bar · Primary nav w/ vertical mega-dropdown · Mobile drawer nav · Practice card · Attorney card · Attorney bio header · Stat counter · Article card · Article body (prose) · Case/Publication/Presentation row · Faceted filter bar · Pagination · Tab set · Accordion · Callout/pull-quote · Contact form · Office card w/ map · Careers posting card · Document/download link (with type + size) · Footer · Breadcrumbs · Skip link · Search results.

---

## 6. Content Model

Structured, not prose blobs. This is what makes the Experience consolidation and the cross-linking possible.

```
Attorney        name, slug, credentials, title, offices[], photo, bio (rich text),
                practiceAreas[], education[], barAdmissions[], courtAdmissions[],
                affiliations[], email, phone, vCard, honors[], featured

PracticeArea    title, slug, summary, body (rich text), whatWeHandle[],
                heroImage, attorneys[], relatedCases[], relatedArticles[], order

Case            styling (case name), citations[] {reporter, volume, page, year, court},
                year, court, disposition, sourceUrl (nccourts.gov), pdfUrl,
                attorneys[], practiceAreas[], summary (optional)

Publication     title, type (book|monograph|article|chapter), publisher, edition, year,
                authors[] (→ Attorney), externalUrl, doi

Presentation    title, event, organization, date, role, location, materialsUrl,
                presenters[] (→ Attorney)

Article         title, slug, publishedAt, updatedAt, authors[], practiceAreas[],
                excerpt, body (rich text), heroImage, seo{}, featured

JobPosting      title, slug, office, type, description, qualifications,
                applyEmail/applyUrl, postedAt, closesAt, isOpen

TrainingModule  title, audience, description, sampleFileUrl, topics[]

Office          name, address, phone, fax, mapUrl, isPrimary, photo

Document        title, file, kind (prospectus|questionnaire|form), description
                (drives Quick Links)

SiteSettings    careersEnabled (bool), paymentUrl, announcementBar{}, socialLinks[]
```

**Why this matters:** an attorney bio then auto-lists that attorney's cases, publications, and presentations. A practice-area page auto-lists its recent articles. Editors enter each fact once.

---

## 7. Backend & Operations

### 7.1 Runtime posture

Static-first. There is no application server to attack, patch, or pay for. Three things need a runtime:

| Need | Solution |
|---|---|
| Contact form submission | Serverless function (Cloudflare Worker / Netlify Function) → Turnstile verification → transactional email (Postmark/Resend) → firm inbox. Log nothing containing potential client confidences. |
| Content publishing | Sanity hosted Studio at `studio.broughlawfirm.com`; webhook → GitHub Actions → rebuild → deploy. |
| Payments | External LawPay hosted page. **Never** proxy or embed card fields. |

### 7.2 Environments

- `main` → production (broughlawfirm.com)
- `staging` → preview deploy, password-protected, Sanity dataset `staging`
- PR previews → automatic per-branch URLs for client review

### 7.3 CI pipeline (every PR)

1. `astro check` + TypeScript
2. ESLint + Prettier
3. **axe-core / `@axe-core/playwright` across every template — build fails on any violation**
4. Lighthouse CI budget: Perf ≥ 95, A11y = 100, SEO ≥ 95
5. Broken-link check (internal + external, incl. every nccourts.gov link)
6. Visual regression on key templates (Playwright screenshots)

### 7.4 Security & compliance

- HTTPS enforced, HSTS, CSP (no `unsafe-inline`), `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` locked down.
- No third-party trackers. Cookieless analytics → no consent banner needed.
- Contact form must display an **attorney-client relationship disclaimer** before submit ("Submitting this form does not create an attorney-client relationship; do not send confidential information"). Coordinate wording with the firm — this is an NC State Bar Rule 7.1–7.3 concern.
- Any file uploads: off. Do not accept documents through the site.
- Backups: content lives in Sanity (versioned + exportable nightly to the repo); code in Git. Nightly `sanity dataset export` artifact retained 90 days.

### 7.5 Post-launch ops

- Uptime monitoring (UptimeRobot/Cloudflare Health Check).
- Quarterly automated accessibility audit + manual screen-reader spot check.
- Dependency updates via Renovate, auto-merge on green CI for patch/minor.
- A one-page **editor handbook** (how to publish an article, add an attorney, toggle Careers, add a case with a link) plus a 30-minute recorded walkthrough for firm staff.

---

## 8. Accessibility Standard

**Target: WCAG 2.1 Level AA**, tested, documented, and stated publicly.

The client's reasoning is correct and worth stating precisely: the DOJ's April 2024 final rule under ADA Title II adopts WCAG 2.1 Level AA as the technical standard for state and local government web content. In April 2026 DOJ issued an interim final rule extending compliance dates by one year — **April 26, 2027** for entities serving ≥50,000 people, **April 26, 2028** for smaller entities and special district governments. Because the firm serves as town/county attorney to 28 municipalities and a county, holding its own site to the Title II standard is both defensible and good business.

**Non-negotiables:**

- Semantic HTML and correct heading order on every template; landmarks (`header`/`nav`/`main`/`footer`) present.
- Visible, high-contrast focus indicators — never `outline: none`.
- Full keyboard operability: nav dropdowns, mobile drawer, tabs, filters, carousel controls.
- Text contrast ≥ 4.5:1 (≥ 3:1 for large text and UI components). **This kills `#b3b37e` for body text — see 5.3.**
- Meaningful `alt` on informative images, `alt=""` on decorative.
- Form fields with real `<label>`s, `aria-describedby` help text, and error messages that are announced and tied to their field.
- `prefers-reduced-motion` honored by every animation; nothing auto-plays with sound.
- All PDFs (prospectus, questionnaire, training modules) must be **tagged and accessible**, or an accessible HTML equivalent published alongside. Untagged scanned PDFs are the single most common Title II failure — budget remediation time.
- Every video captioned; transcripts provided.
- `/accessibility/` statement page naming the conformance target and a real contact for accessibility problems.

**Testing:** axe-core in CI, plus manual passes with VoiceOver + Safari, NVDA + Firefox, keyboard-only, 200% zoom, and 400% reflow at 320px.

---

## 9. Migration, SEO & Content

### 9.1 URL preservation

Existing URLs that must 301-redirect (not 404):

```
/about-the-brough-law-firm/  →  /what-we-do/
/cases/                      →  /experience/?type=cases
/publications/               →  /experience/?type=publications
/presentations/              →  /experience/?type=presentations
/training/                   →  /training/            (preserved)
/attorneys/                  →  /attorneys/           (preserved)
/team/{slug}/                →  /attorneys/{slug}/    (all 11)
/contact/                    →  /contact/             (preserved)
/affiliations/, /bar-memberships/  →  fold into attorney bios; redirect to /attorneys/
```

The ~30 leftover theme demo pages (`home-1..6`, `law-grid-*`, `team-slider-*`, `price-table-*`, `wishlist`, `about-page-*`) should **410 Gone** or redirect to `/`, and be removed from the sitemap. They are currently crawlable and dilute the site.

Full crawl of the existing site → redirect map CSV → verified post-launch with a 404 monitor.

### 9.2 Content work (the long pole)

This is the highest-effort, highest-value workstream and it depends on the firm, not on us.

| Item | Effort | Owner |
|---|---|---|
| Practice-area copy (5 pages × ~500 words) | High | Firm (TC) drafts → content agent edits |
| Our Firm / history page | Medium | Firm |
| Training expansion + process explanation | Medium | Firm |
| Sanitized sample training modules | High | Firm (legal review required) |
| **Case citation → nccourts.gov linking (~200 cases)** | **Very high** | Automatable — see below |
| Publications/Presentations structuring | Medium | Automatable parse + human verify |
| Attorney bio refresh (11) | Medium | Each attorney |
| Photography (attorneys + NC civic) | Medium | Photographer |
| 3–5 launch articles | Medium | Firm |

**Case linking approach:** parse the existing flat list into structured `Case` records with a script (case name, reporter, volume, page, year, court are all regular). Then resolve `nccourts.gov` / NC appellate opinion URLs programmatically where the pattern permits, flag the rest for manual lookup. Expect ~70% automatable, ~30% manual. Build a small review UI or spreadsheet so a paralegal can confirm each link. **Do not hand-type 200 links.**

### 9.3 SEO

- Per-page titles/meta descriptions authored, not generated.
- `LegalService` + `Attorney` + `Article` JSON-LD structured data.
- `LocalBusiness` schema per office; Google Business Profile aligned for all three.
- XML sitemap + `robots.txt`; submit to Search Console; monitor for 4 weeks post-launch.
- Practice-area pages targeted at real NC search intent ("municipal attorney North Carolina", "NC zoning appeal lawyer", "quasi-judicial hearing land use NC").

---

## 10. Agent Workstreams

Each agent below has a defined scope, inputs, deliverables, and handoff contract. **Agents do not modify files outside their scope.** All work goes through PRs against `main`.

### A1 · Brand & Identity Agent
- **Scope:** logo refresh, palette, type system.
- **Inputs:** current `logo.jpg`, `#b3b37e` equity, client's "refresh, don't replace" instruction.
- **Deliverables:**
  - Refreshed primary logo — same identity, cleaned geometry, delivered as **SVG** (the current raster JPG is a liability).
  - Secondary marks: **"BLF" monogram** and **stylized lowercase "b"** (both explicitly requested), each in the palette colorways.
  - Full colorway sheet: full-color, one-color dark, one-color light, reversed.
  - Palette with **documented contrast ratios** for every text/background pair.
  - Type pairing with licensing confirmed and self-hosted WOFF2 subsets.
  - Favicon/app-icon set, social share image.
  - 1-page brand usage sheet (clear space, min sizes, don'ts).
- **Handoff:** `/brand/` directory + `tokens.json` consumed by the design system.
- **Gate:** client sign-off on logo direction before A2 finalizes comps.

### A2 · Design System Agent
- **Scope:** Figma library + the token layer.
- **Inputs:** A1 tokens, IA (§4), component inventory (§5.5).
- **Deliverables:** type scale, spacing scale, color roles, elevation, motion spec (durations, easings, reduced-motion variants); every component in default/hover/focus/active/disabled/error states; responsive rules at 320/768/1024/1440; annotated accessibility notes per component (roles, labels, keyboard behavior).
- **Handoff:** Figma file + `tokens.json` → Tailwind config.

### A3 · Page Design Agent
- **Scope:** high-fidelity comps for every template.
- **Deliverables:** Home (desktop + mobile), Practice Area, Practice Overview, Attorney Index, Attorney Bio, Experience (faceted), Article Index, Article Detail, Training, Our Firm, Careers Index/Detail, Quick Links, Contact, Search Results, 404.
- **Constraint:** comps use **real copy** from the content agent, never lorem ipsum.
- **Gate:** client review of Home + Practice Area before the remaining templates are built.

### A4 · Content & Copy Agent
- **Scope:** all site copy; the content migration spreadsheet.
- **Deliverables:** practice-area copy (drafted from firm input, ≥400 words each), Our Firm history, expanded Training copy, microcopy, meta titles/descriptions, alt text for every image, form disclaimers (with firm's ethics review), accessibility statement, privacy policy, legal disclaimer.
- **Note:** the agent drafts; **the firm approves every word.** Legal marketing copy carries NC State Bar Rule 7.1 constraints on claims — no superlatives or outcome promises without qualifiers.

### A5 · Data Migration Agent
- **Scope:** turning the three flat lists into structured records.
- **Deliverables:**
  - Scraper for the existing site → JSON (`cases`, `publications`, `presentations`, `team`, pages).
  - Citation parser producing structured `Case` records.
  - nccourts.gov URL resolver + confidence score per case.
  - Review spreadsheet for human verification of every resolved link.
  - Sanity import scripts (idempotent, re-runnable).
  - Redirect map CSV (§9.1).
- **Handoff:** populated `staging` dataset + a coverage report (% of cases linked).

### A6 · Frontend Build Agent
- **Scope:** the Astro application.
- **Deliverables:** all templates from A3, Sanity queries, Pagefind search, faceted Experience filtering, the Careers toggle, responsive nav (vertical attorney dropdown per client request), forms UI.
- **Constraint:** no component ships without keyboard operation and correct ARIA. No `div` where a `button` belongs.

### A7 · Backend / Infrastructure Agent
- **Scope:** CMS schemas, serverless functions, CI/CD, hosting, security headers.
- **Deliverables:** Sanity schemas per §6 with editor-friendly previews and validation; form handler + Turnstile + transactional email; GitHub Actions pipeline per §7.3; Cloudflare Pages config, DNS cutover runbook, security headers, redirect rules; nightly dataset export; monitoring.
- **Critical:** DNS cutover plan with rollback, executed in a low-traffic window, with the old WordPress instance kept warm for 30 days.

### A8 · Accessibility Agent
- **Scope:** WCAG 2.1 AA conformance across design, build, and content.
- **Deliverables:** design-phase review of A2/A3 (contrast, focus, target size, heading order); axe-core CI integration; manual screen-reader audit report (VoiceOver/NVDA); keyboard-only walkthrough; 200% zoom and 400% reflow verification; **PDF accessibility audit** of prospectus, questionnaire, and training modules with a remediation list; the published accessibility statement; VPAT-style conformance summary the firm can hand to a municipal client.
- **Authority:** this agent can block a release. Accessibility findings are not "nice to have."

### A9 · SEO & Analytics Agent
- **Scope:** discoverability and measurement.
- **Deliverables:** redirect verification, JSON-LD structured data, sitemap/robots, Search Console + analytics setup, three-office LocalBusiness/GBP alignment, pre-launch crawl baseline, 4-week post-launch monitoring report.

### A10 · QA & Release Agent
- **Scope:** cross-browser/device testing, link integrity, launch runbook.
- **Deliverables:** test matrix (Safari/Chrome/Firefox/Edge; iOS/Android; 320→2560px), broken-link report including every external case link, form end-to-end test, LawPay link verification, print-stylesheet check (attorneys print bios), launch checklist and rollback plan.

### Dependency graph

```
A1 Brand ──► A2 Design System ──► A3 Page Design ──┐
                                                    ├──► A6 Frontend ──► A10 QA ──► LAUNCH
A4 Content ────────────────────────────────────────┤        ▲
A5 Migration ──► A7 Backend/CMS ───────────────────┘        │
A8 Accessibility ── reviews A2, A3, A6, A4 (PDFs) ──────────┘
A9 SEO ── reviews A5 redirects, A6 markup ──────────────────┘
```

---

## 11. Phases

| Phase | Work | Gate |
|---|---|---|
| **0 · Discovery** | Confirm stack decision (§3.3), collect Concord + Greensboro addresses, inventory all PDFs, confirm final practice-area list and the "Experience" tab label, get vector logo source if it exists | Client answers §12 |
| **1 · Brand** | A1 delivers logo refresh, secondary marks, palette | Client signs off on logo |
| **2 · Design** | A2 system → A3 comps for Home + Practice Area | Client signs off on Home |
| **3 · Content & Data** | A4 copy drafting (firm-dependent); A5 scrape, parse, resolve case links | Case-link coverage ≥ 80% |
| **4 · Build** | A7 CMS + infra; A6 templates; A8 reviewing continuously | Zero axe violations; Lighthouse budgets met |
| **5 · Content load & review** | Editors load real content into staging; firm reviews every page | Firm approves all copy |
| **6 · Launch** | A9 redirects verified; A10 runbook; DNS cutover; old site warm 30 days | 404 monitor clean for 7 days |
| **7 · Post-launch** | Editor training + handbook; 4-week SEO monitoring; quarterly a11y audit cadence | — |

**Note on scheduling:** Phase 3 is firm-dependent and is the most likely source of slip. Start collecting practice-area copy from TC in Phase 0, in parallel with brand work — do not wait for design to finish.

---

## 12. Open Questions for the Client

1. **Who maintains the site long-term?** (Determines §3.3 — WordPress vs. static/headless.)
2. Is there a **vector source file** for the current logo, or only the 2019 JPG?
3. **Concord and Greensboro office addresses and phone numbers** — not currently on the site.
4. **Final practice-area list.** The current four-paragraph page suggests: Zoning/Planning/Land Use, Local Government, Litigation & Appeals, plus eminent domain and board governance/public records. Which become dedicated pages?
5. **Label for the consolidated tab** — "Experience," "Our Work," or something else?
6. **Do attorney headshots need reshooting?** Recommended for consistency.
7. **Prospective-client questionnaire** — does it exist as a PDF, or should it become a web form? (A web form is more accessible but raises confidentiality-intake questions the firm must decide.)
8. **Sample training modules** — who sanitizes and legally clears them?
9. **Is the LawPay link staying as-is**, or is the firm open to a different processor?
10. **Budget for photography** — real NC civic imagery vs. licensed stock materially changes how distinctive the site feels.

---

## 13. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Content drafting stalls at the firm | Schedule slip — the #1 risk | Start Phase 0 content collection immediately; provide fill-in-the-blank templates per practice area; set a named owner per page |
| nccourts.gov URLs are unstable or unresolvable for older cases | Client's headline request under-delivers | Set expectations early: link where a stable URL exists, cite cleanly where it doesn't; store `sourceUrl` as optional; add a link-health check to CI |
| Existing PDFs are untagged scans | Direct WCAG 2.1 AA failure on a site marketed on accessibility | Audit all PDFs in Phase 0; budget remediation or publish HTML equivalents |
| "Dynamic" is interpreted as a heavy carousel | Accessibility and performance regressions | Design principle §5.2.2 written into the brief; A8 has blocking authority |
| DNS cutover breaks email or search rankings | High | Runbook with pre-verified redirect map, TTL lowered 48h ahead, MX records untouched and explicitly verified, rollback documented |
| Scope creep into a client portal / document exchange | Budget and confidentiality risk | Explicitly out of scope for v1; revisit post-launch |
| Bar advertising rule violations in new marketing copy | Regulatory | Firm's ethics review of all copy before publish; no outcome claims |

---

## 14. Out of Scope for v1

Client portal · document exchange · online intake with confidential detail · e-signature · multilingual content (revisit — NC local government audiences may warrant Spanish) · CLE registration/payment · newsletter platform beyond a simple subscribe form.
