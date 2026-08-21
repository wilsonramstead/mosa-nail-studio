# Mosa Nail Studio — demo site

Single-page demo site built by Wilson Innovations for **Mosa Nail Studio**, a nail
studio in Davenport, FL.

- **Live demo:** https://wilsoninnovations.net/mosa-nail-studio/
- **Repo:** https://github.com/wilsonramstead/mosa-nail-studio
- **Status:** demo / pitch build — `<meta name="robots" content="noindex">` is in
  place and must be removed if the business takes the site live.

## Provenance

- **Wave:** 66 (entry index 3)
- **Built:** 2026-08-21
- **Business data source:** Google Business Profile, supplied via
  `wave66_manifest.json` — business name, category, phone, address, hours,
  rating, review count and review text all come from that manifest. Nothing on
  the page is invented.
- **Owner / artist:** Julia — evidenced as the sole artist in four of the five
  pulled reviews. "Mosa" is not evidenced as a person's name and is not expanded
  anywhere on the page.
- **Phone:** (262) 327-2339, exactly as listed on the GBP, `tel:` linked.
- **Address:** 3212 Nadine Rd, Suite 26, Davenport, FL 33837.
- **Hours:** Mon–Fri 9:30 AM – 7:00 PM, Sat 9:00 AM – 3:00 PM, Sun closed.
- **Rating:** 5.0 from 30 Google reviews (used in the hero chip, the proof strip
  and the aggregate stat cards; aggregates are never styled as quotes).
- **Reviews:** quoted verbatim, attributed first name + last initial, no dates.

## Build notes — T2 LIGHT GLOW

This is a **Tier-2 showpiece** and the third **LIGHT GLOW** build (the first in
nails): the living-glow design system executed on a light canvas rather than a
dark one. All four signatures are present and visible:

1. **Aurora blob backdrop** — four drifting radial blobs, `mix-blend-mode:
   multiply` so lilac and champagne stay saturated against the pearl ground
   instead of washing out the way screen-blending does on white.
2. **Film grain** — fixed SVG turbulence overlay, also multiply-blended.
3. **Glass cards** — translucent white panels with `backdrop-filter` blur, inner
   highlight and soft lilac glow on hover.
4. **Gradient text fills** — violet-to-champagne gradient on headline accents,
   stat figures and the pull-quote mark, all at AA contrast on the pearl canvas.

Plus glow CTAs with an animated sheen + shine sweep, and JS-gated scroll reveals.

**Palette — "pearl glow":** pearl-white canvas `#FCFAFD`, soft pastel lilac
`#A88FD4` / `#6E52A8` / `#4E3A7D`, light champagne `#E3CDB4` / `#8A6B48`, violet
ink `#221C2B`. Deliberately distinct from the other light-glow builds
(salon-on-the-park's porcelain/green/gold, custom-by-alvarez's marble/gold) and
from every nail sibling.

**Fonts:** Belleza (display) + Figtree (body/UI).

**Accessibility / mobile:** mobile-first, H1 is 2 lines at 390px, no horizontal
scroll at 390px or 1280px, tap targets ≥44px, reveals are JS-gated so the page is
fully legible with JavaScript disabled, and all motion is gated behind
`prefers-reduced-motion`. There is no bottom call bar.

**Meta:** noindex, title/description, Open Graph + Twitter card, and
`NailSalon` JSON-LD with address, telephone, opening hours and aggregate rating.

## Images

Hotlinked from Unsplash (no self-hosted assets). Checked against every image ID
already used across `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html` immediately before download and again immediately before
commit — zero overlap. Also perceptual-hash checked against the self-hosted image
folders whose IDs are unknown (`woods-fencing`, `da-costa-construction`,
`coastal-irrigation`, `out-fox-welding`, `marquez-pavers`); closest match was 19
bits of Hamming distance, i.e. no collision. Every image was viewed at size before
selection.

| ID | Use |
| --- | --- |
| `photo-1607779097040-26e80aa78e66` | Hero + OG image — lilac, white and silver-glitter set on cream knit |
| `photo-1632345031435-8727f6897d53` | The detail — artist working on a client's nails with a fine brush |
| `photo-1602585578130-c9076e09330d` | Products & wear — polish bottles in mauve, nude and rose |
| `photo-1688583417770-ff6cc18071dc` | The ask — short square nails in pastel lilac, cream and butter |
| `photo-1610992015836-7c249d75782d` | Visit — soft nude almond nails on a white fur throw |

## Credit

Exactly one footer credit: **Website by Wilson Innovations** →
https://wilsoninnovations.net
