---
name: saas-web-design
description: Design standard for premium B2B SaaS / product marketing websites that do not look AI-generated. Use EVERY time you design, build, restyle or review a marketing site, landing page, product page, hero, pricing page or section for a software company, in any framework. Covers the AI-design tells to avoid, measured type/spacing/color values from Linear, Vercel, Stripe, Attio and Resend, composition patterns, responsive web design (mobile-first, fluid clamp() type, overflow-proof grids, RWD test sweep), smoothness (inertial scroll, view transitions, crossfades), product-visual rules, motion, interaction states, and a visual review loop with screenshots.
---

# Premium SaaS website design

Goal: a site a design-literate buyer reads as *considered*, not generated. Premium comes from **typography, restraint, real product visuals, precise details and complete interaction states**, not from effects. "Clean is necessary, not sufficient."

Measured reference values: `references/measurements.md` (computed styles captured from live sites, Dec 2026). Read it before choosing type or spacing values.

## 1. Kill the AI tells first

Before you write any CSS, check the plan against this list. Every item here makes a page read as generated within seconds.

| Tell | Do instead |
|---|---|
| Purple/indigo gradients, glow blobs or radial "aurora" behind the hero | Flat, near-monochrome surfaces. If you need depth, use the product UI, a hairline grid or one real photo |
| Centered H1 + softer-restated subhead + two buttons + blob | Left-aligned hero, or centered with a full-width product frame directly under it. The subhead adds *who it's for* + *one reason to believe* |
| Rows of identical cards (icon tile + 2-word title + one sentence), usually 3 or 4 | Vary the section shapes: a big feature with real UI, a 2-column split, a bordered "cell grid", a list, a table. Never more than one uniform card grid per page |
| Icon tiles (coloured rounded squares with line icons) on every card | Icons are rare and small (16–20px, inline with text) or absent. Show a UI fragment instead |
| Bright brand-blue primary buttons everywhere | Primary CTA = ink on light (#0B0B0F-ish) or white on dark. Brand colour is an accent, used in ≤ 3 places per screen |
| Every heading bold (600–700) | Display weight 400–510. Hierarchy comes from size + tight tracking + colour, not weight |
| Default letter-spacing on big type | Tighten: −0.02em at 40px, −0.03 to −0.045em at 56–72px (Vercel goes to −0.06em) |
| Generous rounded corners everywhere (16–24px) | Small radii: 6–8px buttons/inputs, 10–12px cards and UI frames, pills only for tags |
| Solid grey borders (#E5E7EB) | Hairlines at low alpha: `rgb(0 0 0 / 0.08)` on light, `rgb(255 255 255 / 0.08)` on dark |
| Dark band with a decorative grid texture, glassmorphism, "glow" shadows | Dark sections only when they serve the content (product UI, code). No textures for decoration |
| Stock section order (hero → logos → 3 features → testimonial → pricing → CTA) | Order follows the argument: promise → context → mechanism → proof → details → objections → action |
| Mad-lib copy ("The AI-powered X for modern Y", "Save time. Work smarter.") | The buyer's outcome in their words. Specific nouns, named workflows, real examples |
| Emoji, sparkles ✨, "magic" wand icons for AI | Describe what the AI does in plain words, and show it |
| Fake logos, stats, testimonials | Leave them out. Honest specifics beat invented proof |
| Every element at the same visual weight | Pass the blur test (§8) |

## 2. Typography (the single biggest lever)

- **One family** (plus a mono for data, IDs, code), **4–6 sizes maximum**, a modular scale. Good free choices: Inter Variable, Geist. Use variable fonts with intermediate weights (450, 510, 550).
- **Display:** 56–72px desktop / 36–44px mobile, weight 400–510, line-height 1.0–1.08, tracking −0.03 to −0.045em. Max ~12 words; break the line by hand (`<br>` hidden on mobile or `text-wrap: balance`).
- **H2:** 40–56px desktop / 30–34px mobile, weight 450–510, line-height 1.05–1.1, tracking −0.025 to −0.035em.
- **Two-tone headings** (Attio, Linear): first clause in ink, continuation in muted grey in the *same* element, e.g. `Answers from your documents. <span class="muted">With the source attached, and an honest "I don't know".</span>`. This replaces the heading + restated subhead pair.
- **Body:** 15–17px, line-height 1.5–1.6, muted colour (`#5F6368`-ish on light, `#8A8F98` on dark), max 60–68ch. Lead paragraphs 18–20px.
- **Eyebrows/labels:** 12–13px, weight 500, either uppercase +0.06em in mono, or sentence case with a small colour dot. Use sparingly.
- Turn on `font-feature-settings: "ss01", "cv11"` (Inter) or the family's stylistic sets; use `font-variant-numeric: tabular-nums` for figures.
- Headings: `text-wrap: balance`. Body: `text-wrap: pretty`.

## 3. Colour

- Start from a **near-monochrome base**: one canvas (#FFFFFF or warm/cool off-white like #FAFAFA / #F7F7F5), one ink (#0B0B0F–#171717), 2–3 greys for secondary text and hairlines.
- **One brand accent**, used for meaning: links, the active state, one highlight in a product visual, a status dot. Product sub-brands may each have one accent, but they appear inside their product's visuals and tags, not on page chrome.
- Define semantics before values: primary action, link, success, danger, focus.
- Tinted backgrounds: at most one alternate surface tone. Separate sections with hairlines and whitespace, not colour blocks.
- Dark theme is optional. A light page with strong type and real restraint reads as more premium than a crowded dark one. If you use dark, use near-black (#08090A), white text at 0.96, secondary at ~0.55–0.6, borders at 0.08.
- Always check contrast (≥ 4.5:1 body, ≥ 3:1 large text/UI).

## 4. Layout and composition

- Container 1120–1240px; side padding 24/32/40px. Section padding **120–160px desktop**, 80–96 tablet, 64–72 mobile. Generous whitespace is the luxury signal.
- **Hairline frame system** (Attio/Vercel): a centered container with 1px vertical rails on its left/right edges running the full page, with horizontal hairlines between sections and cells. Feature grids become *cells sharing borders* (`gap: 0`, borders on cells), not floating cards with shadows.
- **One idea per section.** Each section gets a short two-tone heading, at most one short paragraph, and one visual. Cut anything that only fills space.
- **Vary the section shapes.** Pick from: full-width product frame · 2-up split (text 5 cols / visual 7) · 2×2 or 3×2 cell grid with UI fragments · sticky-left text with scrolling right visuals · table · numbered steps on a line · quote/statement band. Don't use the same shape twice in a row.
- **Asymmetry** beats symmetric 50/50 splits: 5/7, 4/8, text offset with a large visual bleeding off the container edge.
- Mobile is designed, not squeezed: re-order so the visual follows its heading, swap tables for stacked cards, and keep tap targets ≥ 44px.

## 4b. Responsive Web Design (RWD): required, not a final pass

Design mobile-first and make every layout fluid. A page isn't done until it passes the RWD sweep in §8.

- **Viewport and base:** `<meta name="viewport" content="width=device-width, initial-scale=1">`, `box-sizing: border-box` everywhere, `img, svg, video { max-width: 100% }`. Never disable zoom.
- **Mobile-first CSS:** base styles for 320–767px, then `min-width` media queries going up. Breakpoints come from the content, but these are useful defaults: 480 / 768 / 1024 / 1280.
- **Fluid type and spacing with `clamp()`, not jumps at breakpoints.** Display `clamp(40px, 3.26vw + 28px, 72px)`, H2 `clamp(30px, 1.96vw + 23px, 48px)`, lead `clamp(17px, 0.22vw + 16px, 19px)`, section padding `clamp(72px, 7vw + 46px, 136px)`. Formula: `slope = (max − min) / (1280 − 360)`, `intercept = min − slope × 360`. Body text stays ≥ 16px and labels ≥ 12px.
- **Grids never overflow:** use `grid-template-columns: minmax(0, 1fr)` (not bare `1fr` or the implicit `auto` column, which grow to their content's width). Give flex/grid children `min-width: 0` when they contain long text, `white-space: nowrap` items or scroll strips. Long words and URLs get `overflow-wrap: anywhere`.
- **Re-compose, don't shrink:** on phones, sidebars become horizontal scroll strips, tables become stacked label/value rows, splits stack with the heading first, overlapping or floating decorations are removed, and button rows stack full-width.
- **Touch:** targets ≥ 44×44px (use padding or a `::after` hit area when the visual is smaller), no hover-only information, `:hover` effects are also reachable by `:focus-visible`.
- **Containers:** max width 1120–1240px plus fluid gutters (20 / 32 / 40px). Nested scroll areas use `overscroll-behavior: contain`, and are focusable (`tabindex="0"` plus a label) so keyboard users can scroll them.
- **Images:** set `width`/`height` or `aspect-ratio` (no layout shift), `srcset`/`sizes` for raster images, `loading="lazy"` below the fold, and SVG for logos and icons.
- **Test widths:** 320, 360, 390, 430 (phones) · 768, 820 (tablets) · 1024, 1280, 1440, 1920 (laptop/desktop), in portrait and on a real phone when possible.

## 4c. Smoothness (how the site feels)

- **Scrolling:** inertial wheel scrolling (Lenis, `lerp ≈ 0.1`, `autoRaf`, `allowNestedScroll`), turned off under `prefers-reduced-motion`; touch devices keep native scrolling. Mark inner scroll areas and modal sheets with `data-lenis-prevent`, and stop the scroller while a menu locks scrolling. Anchors use CSS `scroll-padding-top` for the sticky header (Lenis honours it, so don't add a second offset).
- **Page changes:** `@view-transition { navigation: auto; }` with a short fade (out ~180ms, in ~320ms). Disable it under reduced motion.
- **State changes:** switching tabs, panels or list items crossfades (≈ 350ms, opacity + 4px rise) instead of snapping.
- **Easing:** a single ease-out-expo curve (`cubic-bezier(0.16, 1, 0.3, 1)`) for entrances, and 180–260ms for hover/UI. Scroll reveals use 800–900ms, 16px rise and a 90ms stagger, and elements already in view on load play the same entrance.
- Animate only `transform` and `opacity`. Add `will-change` only while animating. Never block or hijack native scrolling on touch.

## 5. Product visuals (the hero imagery)

- **The product is the hero.** Show a large, crisp, realistic UI frame, full container width or bleeding right, directly under or beside the headline. Use real screenshots when they exist; otherwise high-fidelity HTML/CSS mocks that look like a real app (real-looking names, timestamps, counts) and are labelled "Example".
- UI frame: radius 10–12px, 1px hairline border, a soft large shadow (`0 1px 1px rgb(0 0 0/.04), 0 24px 64px -16px rgb(0 0 0/.18)`), minimal or no window chrome. Product UI uses 12–14px type; don't scale marketing type into it.
- Crop with intent: show the one area that proves the claim (the cited answer, the outcome column), and let the rest fade or crop out.
- **UI fragments** in feature cells: small, focused slices of the interface (a chip, a list row, a reply bubble, a status timeline) rather than icons.
- No stock photos of people at laptops, no headsets, no robots, no AI-generated people, no 3D blobs.

## 6. Components and details

- **Buttons:** height 36–40px visual (keep ≥ 44px hit area with padding or a pseudo-element on touch), radius 6–8px (or full pill, chosen once for the whole site), 14–15px label at weight 500. Primary = ink fill / white text; secondary = white fill + hairline border. Add an arrow → only on text links.
- **Every interactive element has every state:** default, hover, focus-visible (designed 2px ring with offset), active, disabled, loading. If one is missing, the element isn't done.
- **Hairlines** 1px at 0.06–0.1 alpha. Never a default `<hr>`.
- **Shadows** only on floating things (product frames, menus, popovers). Cards in a grid have none.
- **Tags/badges:** 12px, weight 500, 2–4px vertical padding, subtle tinted background, plus an optional 6px dot.
- **Navigation:** 56–64px tall, 13–14px links in a muted colour (ink on hover), the logo at 20–24px. Header gets a hairline + background only after scrolling. On scroll, blur the background with `backdrop-filter`.
- **Tables:** hairline row dividers, no zebra stripes, left-aligned text, tabular numbers, a header in a muted 13px label style.
- **Footer:** light, quiet, hairline top border. Never a heavy dark block by default.

## 7. Motion

- Fewer, better animations. Motion only guides attention or explains a mechanism (a streamed answer, a status changing, a list being worked through).
- Durations: 150ms hover, 200–250ms UI, 400–600ms reveals. Easing `cubic-bezier(0.2, 0.7, 0.2, 1)` or a gentle spring. Reveal distance 8–16px, once.
- Animate transform/opacity only. Respect `prefers-reduced-motion` (static, all content visible). Nothing that loops forever outside a product mock, and loops pause when off-screen.
- Content must be fully visible without JS. Never hide content until a script runs.

## 8. Review loop (mandatory, with real screenshots)

Build → screenshot → critique → fix, one section at a time. Don't regenerate the whole page.

1. Take full-page screenshots at 1440 and 390 (Playwright works with the installed Edge/Chrome: `chromium.launch({ channel: "msedge" })`).
2. Put them next to a reference (a fold screenshot of Linear/Vercel/Attio/Stripe/Resend) and ask: would this page sit comfortably beside the reference?
3. **Blur test:** squint or blur the screenshot. Can you read the order first → second → third? If everything weighs the same, the design is undecided.
4. **10-second test:** from the hero alone, can a qualified buyer say what it is, who it's for and what to do next?
5. **Tell scan:** go through the §1 table item by item, then measure with `getComputedStyle`: h1/h2 weight, letter-spacing, line-height, border colours, radii, button height.
6. **State scan:** hover, keyboard focus, active, disabled, loading, error, empty, mobile menu.
7. Check performance (LCP ≤ 2.5s, CLS ≤ 0.1) and accessibility (axe: 0 serious issues; keyboard-only walkthrough).
8. **RWD sweep (scripted):** load the page at every test width in §4b and assert `document.documentElement.scrollWidth <= clientWidth`. Also list any element whose rect leaves the viewport without a clipping ancestor, and any `a`/`button` shorter than 24px. Take full-page screenshots at 320, 768 and 1920 and look at them. Zero horizontal overflow is a hard requirement.
9. **Smoothness check:** a wheel scroll keeps gliding after the input; in-page anchors land exactly below the sticky header; a nested scroll area scrolls itself without moving the page; with reduced motion, nothing glides or animates.

## 9. Copy rules that affect design

- The headline is the outcome the buyer wants, in their words. No category-plus-adjective formulas.
- Short headings make short, strong type possible. If a heading needs 3 lines at display size, rewrite it.
- Specific beats general: name the workflow, the file, the call outcome. Specific UI text inside mocks ("Refund policy.pdf · section 3") does more for trust than any adjective.
- Only real numbers, logos and quotes. Label fictional mock data "Example".
