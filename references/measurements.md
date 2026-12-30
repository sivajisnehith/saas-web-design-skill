# Measured reference values (live sites, 1440px viewport, captured 2026-12-06)

Captured with Playwright + `getComputedStyle`. Treat these as calibration, not something to copy. Sites change.

| Site | Canvas | Font | H1 | H2 | Body/lead | Primary CTA | Borders | Radii |
|---|---|---|---|---|---|---|---|---|
| Linear | #08090A (dark) | Inter Variable | 64px / 510 / lh 1.0 / −1.41px (−0.022em) | 48px / 510 / lh 1.0 / −1.06px; two-tone (grey continuation) | 15px / lh 24px / −0.165px, #8A8F98 | pill, 32px tall, 13px | 1px rgba(255,255,255,0.08) (most common), 0.12, 0.05 | 9999px pills, 8px, 12px, 4px |
| Vercel | #FAFAFA | Geist | 64px / 400 / lh 1.0 / −3.84px (−0.06em) | 56px / 450 / lh 1.0 / −3.36px | 24px / 450 / lh 32px / −0.96px, #4D4D4D | 32px tall, radius 6px, 14px/500, ink fill | 1px rgba(0,0,0,0.08) | 6px (dominant), 8px, 20px |
| Stripe | white + coloured hero | Söhne var | 48px / 300 / lh 1.15 / −0.96px | 32–56px / 300 / lh 1.03–1.1 / −0.02em | 32px statement copy in grey #64748D | — | — | — |
| Attio | white | Inter-like | ~56px / ~500, centered, tight | two-tone H2: ink first clause + grey continuation | 15–16px grey, centered max ~460px | ink-filled "Start for free" + hairline "Talk to sales", ~32px tall, radius 8px | hairline cell grid framing every section, visible vertical rails | small (6–8px) |
| Resend | near-black | serif display (editorial) | ~80px serif, tight | — | 16px grey | dark pill with hairline border | subtle | pills |

## Patterns observed

- **No colourful primary buttons.** All five use ink (or white on dark) for the main CTA, and buttons are small (32–40px).
- **Headline weight is 300–510**, never 700. Hierarchy comes from size and tight tracking.
- **Section padding of 128px** (Linear) and very generous vertical space everywhere.
- **The product UI shows up within the first 900px** on Linear and Attio: a large app frame directly under the hero text.
- **Attio's structure:** hairline rails at the container edges for the whole page, logo strip in bordered cells, features as 2-column cells sharing borders, each cell = short two-tone heading + one UI fragment. Very little colour: only small status dots and tags.
- **Vercel:** light grey canvas (#FAFAFA), one big monochrome graphic, massive negative tracking, a 3-line mono "For coding agents / To ship apps…" list as a secondary hero element.
- **Linear:** near-black canvas, white text at 0.97, grey at #8A8F98, borders at 8% white, two-tone H2s, small text everywhere except headlines.

## Sources read (articles)

- https://superdesign.dev/blog/fix-generic-ai-landing-page (six AI tells, constraint prompts)
- https://www.mindstudio.ai/blog/avoid-vibecoded-landing-pages
- https://studiomaydit.com/blog/linear-vercel-raycast-aesthetic ("crowding is the amateur tell"; a light theme with restraint beats a crowded dark one)
- https://mantlr.com/blog/stripe-linear-vercel-premium-ui (4–6 type sizes, hairlines at 0.5–1px low alpha, six interaction states)
- https://viktorshmatko.com/blog/why-linears-website-works-so-well (blur test, 10-second test, conversion sequence)
- https://dev.to/samareshdas/why-most-ai-generated-websites-still-feel-generic-and-what-actually-makes-a-product-feel-premium-33p2
