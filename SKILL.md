# Designing with the Kino's Coffee design system

You're producing design work for **Kino's Coffee** — a two-location specialty cafe in Cissna Park and Paxton, Illinois. The tone is warm, small-town and hand-crafted, with a quiet faith undertone (Joshua 1:9 — *"Be strong and courageous"*). Visually the brand is **clean and open: a white ground, Kinos Orange for action, slate blue for structure.** The warmth lives in the coffee and the copy — not in a brown UI.

## Always start here

Link the tokens stylesheet from any new HTML file:

```html
<link rel="stylesheet" href="colors_and_type.css">
```

It declares CSS custom properties for colors, type, radii, shadows, spacing, and a small set of button + background primitives.

## The system at a glance

**White is the default surface.** Everything sits on `#FFFFFF` / `--surface`, with `--surface-2` (cool white) for section washes. This matches every real asset — the logo, the desert mark, the app.

**Two brand colors, each with a job:**
- `--kinos-orange` (#F9AC3A) — the ONE hero/action color. Buttons, the sun, highlights. Keep it special: roughly one orange "tap here" per screen.
- `--kinos-slate` (#39566F) — the true partner to orange. Structure, nav, tickers, footers, info chips, links, dark sections. Promote it freely.
- `--kinos-slate-dark` (#2C4257) — pressed slate, footers.
- `--ink` (#1D2A35) — near-black text (cool, not brown).

**Reserved warmth — packaging & story only, never the everyday backdrop:**
- `--kinos-cream` (#FBF4E7) — coffee bags, postcards, the one deliberate story block.
- Don't use cream as a general page or app background.

**Type — three faces, three lanes:**
- `--font-sans` — **Figtree**, the workhorse. All app/UI, body, and most headings (h1–h5 default to Figtree, sentence case). Friendly and legible.
- `--font-display` — **Barlow Condensed 900 italic, uppercase**. The bold sign-painted voice. **Impact only** — marketing heroes, signage, packaging, big numbers. Opt in with `.display` / `.hero-title`; don't put it on friendly app screens.
- `--font-script` — **Pacifico**, orange. Short flourishes only — logo lockups, a verse fragment, one word. Never a paragraph.
- `--font-mono` — JetBrains Mono, receipts, timestamps, labels.

**Radii.** `--radius-md` (10px) cards/inputs, `--radius-lg` (14px) feature cards, `--radius-xl` (20px) hero imagery, `--radius-pill` CTAs.

**Shadows.** Cool, low-contrast (`rgba(29,42,53, …)`). Use `--shadow-sm/md/lg`; `--shadow-orange` for a glowing orange CTA.

## Composition rules

1. **Start on white.** Product, app, web — white or cool-white. Reach for slate or cream only on purpose.
2. **Orange is the accent, not the field.** One clear orange action per view; let slate and white do the structural work.
3. **Marketing can shout; UI stays friendly.** Big Barlow display headlines (80–120px) belong on marketing/signage. In-app headings use Figtree.
4. **One verse, one place per surface.** A small Pacifico line near a footer or CTA — not on every section.
5. **Real photos beat stock.** Use `assets/photo-*.jpeg`. If a photo doesn't fit, a white or slate block with a script word beats a generic graphic.
6. **Avoid emoji and decorative icons** unless they appear in the existing preview set.

## Logos

- `assets/kinos-script-logo.png` — the **primary** orange script wordmark (transparent), on white. The face of the brand — lead with this.
- `assets/kinos-script-white.png` — white script, for slate/dark and photo surfaces.
- `assets/kinos-script-black.png` — black script, for single-color / print.
- `assets/kinos-desert.png` — the desert mark (orange sun + slate cacti) for emblem/badge moments.

Always place logos on a clean ground — white for the orange/black marks, slate or photography for the white mark.

## Voice

Sentences are short and grounded. "We open at six." "Same hello at the door." Skip marketing puffery. The faith reference is a quiet detail, not a headline.

## Building new screens

1. Skim `preview/` for the tokens you'll need before designing.
2. Reference `ui_kits/marketing/index.html` for composition patterns: white hero, slate ticker, menu cards, one cream story block, orange CTA band, slate footer.
3. Stick to the token names; don't hardcode hex values.
