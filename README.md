# higgsfield-luxury-prompts

> Production-grade prompts for luxury editorial AI content on Higgsfield.  
> Tested on Higgsfield Ultra — Seedance 2.5, Recraft V4.1, FLUX.2 Pro.

Not a prompt dump. A system.

Each prompt here has been engineered for a specific result — product reveals that feel like Maison Margiela campaigns, editorial stills that pass as Wallpaper* shoots, cinematic reels that hold attention in the first 2 seconds.

---

## Why this exists

Most AI content looks like AI content. Soft edges, generic composition, mid-century neutral.  
Luxury brands can't afford that. Neither can serious creators.

This repository is the result of months of prompt engineering across Higgsfield's model stack — understanding exactly which parameters, which compositions, which lighting references produce indiscernible-from-studio results.

---

## Structure

```
higgsfield-luxury-prompts/
├── editorial/          # Still life · hero shots · Wallpaper* / Monocle aesthetic
├── reels/              # Cinematic reveals · product in motion · dark-void sequences
├── supplements/        # Botanical stills · ingredient macro · apothecary codes
└── examples/           # Generated outputs — judge for yourself
```

---

## Model reference

| Model | Best for | Credits |
|---|---|---|
| **FLUX.2 Pro** | Editorial stills · hero shots | 1 cr/image |
| **Recraft V4.1** | Typography · brand assets · flat lay | 2 cr/image |
| **Seedance 2.5** | Cinematic reveals · product in motion | 8–15 cr/video |

All prompts include the model they were tested on. Cross-model adaptation notes included where relevant.

---

## Editorial

### `editorial/hero-shots.md`
Still life compositions — saffron, botanical extracts, raw materials. Wallpaper* / Kinfolk register.

### `editorial/product-reveal.md`
Dark void, negative space, dramatic side lighting. Maison Margiela / Aesop codes.

### `editorial/minimalist-still-life.md`
Linen, travertine, morning light. French apothecary aesthetic.

---

## Reels

### `reels/dark-void-reveal.md`
8–12s product reveal sequence. Black void, volumetric light, slow rotation with subtle mist.

### `reels/cinematic-ingredient.md`
Macro to wide — saffron threads, extract droplets, botanical close-up morphing to hero shot.

---

## Supplements

### `supplements/botanical-stills.md`
Raw ingredient photography aesthetic — stigmas on marble, extract on glass, powder forms.

### `supplements/apothecary-codes.md`
Dark glass bottles, amber light, aged parchment adjacency. Premium supplement brand register.

---

## Usage

These are not copy-paste prompts. They're structured templates — fill in `[INGREDIENT]`, `[FORMAT]`, `[COLOR_PALETTE]`.

```
FLUX.2 Pro · editorial still life

"[INGREDIENT] on [SURFACE], [LIGHTING] light, [COMPOSITION] composition,
editorial photography, Wallpaper* magazine aesthetic, shallow depth of field,
muted [COLOR_PALETTE] palette, [TEXTURE] texture, ultra high resolution,
no people, product as protagonist"
```

---

## Examples

Generated outputs in `/examples/` — all produced on Higgsfield Ultra with these exact prompts.

---

## Status

`active` — updated as new Higgsfield models drop.  
Next: Seedance 2.5 video prompt library (September 2026).

---

<div align="center">

built by [@proalexians](https://github.com/proalexians) &nbsp;·&nbsp; instagram [@alexianiulian](https://instagram.com/alexianiulian)

</div>
