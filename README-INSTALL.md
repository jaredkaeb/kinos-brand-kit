# Kino's Brand Kit — White-First Update

Drop these files into the **Kino's brand kit** project, keeping this exact folder
structure (overwrite when prompted). That makes the corrected, white-first
direction the default for every project that attaches the kit.

## What to copy where

```
colors_and_type.css              → replace the existing one at the project root
SKILL.md                         → replace the existing one at the project root
ui_kits/marketing/index.html     → replace the existing marketing page
assets/kinos-script-logo.png     → NEW — primary orange script logo (transparent)
assets/kinos-script-white.png    → NEW — white script logo (for slate/photo)
assets/kinos-script-black.png    → NEW — black script logo (single-color/print)
assets/kinos-desert.png          → NEW — desert emblem (orange sun + slate cacti)
```

Everything else in the kit (other photos, favicon, preview cards) stays as-is —
these files reference them by their existing names.

## What changed

- **White is now the default surface.** Cool-white/slate neutrals replace the warm
  brown ones. Every token NAME is unchanged, so nothing that uses the kit breaks.
- **Slate blue (#39566F) promoted** to co-star with orange — structure, nav, footers.
- **Cream + bean reserved** for packaging/story only, not everyday backgrounds.
- **Headings default to Figtree** (friendly, sentence case). The bold Barlow
  Condensed voice is opt-in via `.display` / `.hero-title` for marketing/signage.
- **Primary logo is the orange script** (`kinos-script-logo.png`).

## Optional next passes (not included)

- Refresh the token preview cards in `preview/*.html` to the new palette.
- Update any app mockups to white-first surfaces.
