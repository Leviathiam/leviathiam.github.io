---
version: alpha
name: Word-Gets-Around-design-system
description: Trust-first home-service brand. Deep navy canvas moments, one gold accent used with discipline (stars, primary CTA, focus), near-white working surfaces, hairline borders, tabular prices. Plain-spoken, contractor-grade, never agency-slick. Every CTA graphic carries a QR code.
colors:
  navy: "#0a1f44"
  navy-deep: "#06142e"
  navy-ink: "#0f2242"
  gold: "#f5b301"
  gold-deep: "#c98f00"
  gold-soft: "#fff4d6"
  canvas: "#f8fafc"
  surface: "#ffffff"
  text: "#0f172a"
  muted: "#475569"
  border: "#e2e8f0"
  success: "#15803d"
  danger: "#c0392b"
typography:
  fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
  display: {fontSize: "clamp(2.1rem,4.8vw,3.2rem)", fontWeight: 800, lineHeight: 1.14, letterSpacing: "-.03em"}
  heading: {fontSize: "clamp(1.55rem,3vw,2.15rem)", fontWeight: 800, lineHeight: 1.2, letterSpacing: "-.02em"}
  body: {fontSize: "1rem", fontWeight: 400, lineHeight: 1.6}
  price: {fontSize: "2rem", fontWeight: 800, letterSpacing: "-.03em", fontFeature: "tnum"}
  eyebrow: {fontSize: ".78rem", fontWeight: 700, letterSpacing: ".08em", textTransform: uppercase}
rounded: {sm: 8px, md: 12px, lg: 14px, pill: 999px}
spacing: {container: 1080px, section: 68px, card: "28px 24px"}
---

# Word Gets Around — DESIGN.md

Drop this file in a project root and tell the agent: "build it like this."
Patterns adapted in our own words from studying VoltAgent/awesome-design-md
(MIT, 134 systems) — chiefly Stripe (navy ink, trust, tabular money),
Linear (single-accent discipline, hairlines), and commerce systems
(Shopify/Square/Airbnb: one obvious CTA, plain prices). No third-party
brand assets, fonts, or copy are used.

## Identity
- Name: **Word Gets Around**. Tagline, gold on navy: *Every review answered. Every customer asked.*
- Phone (309) 270-6150 · wordgetsaroundreviews.com · free audit at /free-audit.html
- Never: home address/town in marketing copy, phone-only/little-guy framing,
  invented proof/reviews/clients, ranking promises, the monthly price named cold.

## Color rules
- Navy `#0a1f44` is the brand field: hero, offer bands, print cards, decks.
- Gold `#f5b301` is the ONE accent, 60-30-10 (Dec 21 blur test): near-white
  neutral ~60, navy ~30, gold ~10 and gold is the tap target — primary CTA
  fill (navy text on gold), stars ★★★★★, sticky-bar Free Audit, focus ring,
  pen-underline on the star phrase. Max ~3 gold elements per screen; eyebrow
  pills, trust checks, card borders/badges, and section rules are navy/light,
  never gold decoration. Never decorative gold body text on white (contrast),
  never a second accent color.
- Working surfaces stay near-white `#f8fafc`/`#ffffff` with hairline
  `#e2e8f0` borders. Green only for success/sent states. Red only for gaps/errors.

## Type & layout
- System sans only (fast, phone-first). Display 800 weight, tight tracking.
- Prices tabular (`font-variant-numeric: tabular-nums`), always exact, always
  with term ("one-time", "per location"). No estimate language.
- Container 1080px, 20px gutters; sections 68px; cards radius 12–14px,
  featured card = 2px navy border + soft navy shadow + navy badge (white text);
  its button is the one gold element on the card.
- Hero: navy gradient (`#0a1f44` → `#06142e`), white headline, light eyebrow
  pill, light sub-copy `#dbe4f5`, gold primary + transparent/white-outline
  secondary, trust strip in light text with light checks. Nav CTA is navy;
  the hero primary and sticky Free Audit are the gold tap targets.

## Components
- Primary button: gold fill, navy 700 text, radius 8px, padding 15px 28px,
  arrow-relay hover, press scale .98, focus-visible 3px gold outline offset 2px.
- Secondary: transparent on navy / white on light, 1px border.
- Inputs: white, 1px `#cbd5e1`, radius 8px; focus = navy border + gold ring.
- Offer band: navy field, gold heading accent, white body.
- Micro-interactions (Dec 21, keep): gold pen-underline sweep on key phrase,
  arrow relay on CTAs, button-to-Sent flip. Always `prefers-reduced-motion`.

## QR rule (hard)
Every CTA graphic/post/deck/ad/print piece carries a scannable QR to the
matching live link. Default print destination:
`https://wordgetsaroundreviews.com/free-audit.html?src=card`
Never write "link in bio/on screen" unless the link is actually there.
Verify the QR decodes before anything ships.

## Imagery
- Garry headshot: approved photo only, small. Never AI likeness, never wig photo.
- Stars are gold ★ glyphs, not stock photos. Real shop photos beat stock.

## Verification
- Render at phone width (~360px) before calling anything done; Garry's phone
  is final proof. Check contrast on navy/gold pairs, no horizontal overflow,
  form capture still records, checkout amount read on the pay screen.
