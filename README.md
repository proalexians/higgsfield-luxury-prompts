# higgsfield-luxury-prompts

<div align="center">
<img src="generated/saffron.png" width="60%" alt="Saffron stigmas on aged travertine — Wallpaper* editorial register">
<br/><sub><code>soul_2</code> &nbsp;·&nbsp; saffron stigmas on aged travertine &nbsp;·&nbsp; raking light 15°, Phase One 100MP &nbsp;·&nbsp; 1536×2048</sub>
</div>

<br/>

**Most AI content looks like AI content.**

The soft edges. The generic composition. The colours that are technically fine but feel like nothing. You've seen ten thousand of them. You scrolled past all of them.

This repository documents the specific decisions — lighting direction, surface material, model-specific behaviour, composition ratios — that separate content that stops people from content that doesn't.

---

## What this is

A production methodology. Not templates to copy-paste — a system to understand, so you can generate results for any brief, any aesthetic, any subject.

Two layers:

**`SYSTEM.md`** — Why luxury AI content fails, and the exact decisions that fix it. Read this first.

**Prompt library** — `editorial/`, `reels/`, `supplements/` — tested prompts with production notes on what they achieve and where they fail.

---

## Model reference

| Model | What it actually does well | Known failure modes |
|---|---|---|
| **FLUX.2 Pro** | Editorial stills · raking light · surface texture · negative space | Extreme macro depth of field · synthetic materials |
| **Recraft V4.1** | Typography · flat lay · brand marks · clean vector aesthetic | Organic textures (botanical fiber, skin) · dramatic lighting |
| **soul_2** | Photorealistic interiors · product in context · morning/ambient light | Hard specular highlights · text on labels |
| **Seedance 2.5** | Cinematic reveals · product in motion · volumetric atmosphere | Micro-motion at very slow speeds · >180° rotation artifacts |

---

## Prompt anatomy

Every prompt in this library follows this structure. Deviation usually degrades output.

```
[SUBJECT + QUANTITY + STATE] on/against [SURFACE],
[LIGHTING DIRECTION + QUALITY], [COMPOSITION],
[PUBLICATION OR BRAND REFERENCE] aesthetic,
[CAMERA + TECHNICAL SPECS],
[EXCLUSIONS]
```

**Why this order matters:**

The model reads left to right and weights earlier tokens more heavily. Subject and surface first means the model establishes the core image before layering light and style. Reference last means it adjusts the established scene to the aesthetic, rather than forcing the aesthetic onto an undefined scene.

---

## Register: Wallpaper* editorial still life

**The brief:** one ingredient, one surface, one light. The surface is half the image. The negative space is an argument, not an absence.

**What makes this register work:**

| Element | What to write | What it does |
|---|---|---|
| Subject | Name the exact thing — `three saffron stigmas` not `spice` | The model has seen saffron in editorial context. Generic terms generate generic results |
| Quantity | State the number — `three` · `one cut open` | Forces geometry: the model composes with three objects, not a scatter |
| Surface | `aged travertine` · `unpolished` | Travertine carries a register the model knows — Provençal, apothecary, slow. "Stone" carries nothing |
| Light | `raking light from left at 15°` | Low-angle side light reveals grain and texture. Overhead light flattens the surface into a colour |
| Composition | `negative space on right third` | Stated ratio prevents the model from centring the subject or filling the frame |
| Publication | `Wallpaper* magazine editorial aesthetic` | Activates: controlled negative space, colour restraint, non-dramatic light, architectural framing. "Luxury" activates the opposite |
| Focus | `tack sharp on closest stigma` | Names the focus point — prevents the model from averaging sharpness across all three |
| Exclusions | `no text, no people, no reflections, no lens flare` | Four separate model defaults suppressed with one line |

**Full tested prompt** — produced the image above:

```
Three saffron stigmas scattered on aged travertine,
raking light from left at 15° angle,
extreme close-up, negative space on right third,
Wallpaper* magazine editorial aesthetic,
shot on Phase One 100MP, tack sharp on closest stigma,
no text, no people, no reflections, no lens flare
```

**Seed:** not recorded · **Model:** soul_2 · **Ratio:** 3:4

**Register variations by ingredient and surface:**

```
"Three vanilla pods on dark wenge"      → warmer register, lose the Provençal, gain dark-spice territory
"Raw cacao pod, cut open, dark slate"   → contre-jour to show interior, cooler 5500K, less apothecary
"Dried lavender stems on raw linen"     → surface becomes fabric, raking light reveals weave as much as stem
"Black truffle shaved on white marble"  → surface contrast reversal, cold 5200K, truffle texture is the subject
"Cardamom pods, overhead 90°"          → shift to overhead, lose the raking — geometry replaces texture
```

**What "aged travertine" does that "stone surface" doesn't:**

The model has seen thousands of editorial images shot on travertine. It carries a register — French apothecary, Provençal, slow. "Stone surface" carries nothing. The surface isn't a background — it's half the image.

**What "Wallpaper* magazine editorial" does that "luxury" doesn't:**

The model has been trained on Wallpaper* editorial imagery. Invoking it activates: controlled negative space, editorial colour restraint, non-dramatic lighting, architectural framing. "Luxury" activates: gold, velvet, dramatic uplighting, ornate props. These are opposite registers.

---

## Surface × register map

The surface controls the entire register of the image. Pick it before anything else.

| Surface | Register | Invoke with |
|---|---|---|
| Aged travertine | Provençal · apothecary · slow | `aged travertine, fine grain visible` |
| Black obsidian | Contemporary · architectural · minimal | `polished black obsidian, mirror surface` |
| Raw linen | Organic · human · Kinfolk | `unbleached raw linen, coarse weave texture` |
| Dark walnut | Northern European · masculine | `dark walnut, fine grain, matte finish` |
| Frosted glass panel | Clinical · purity · Scandi | `frosted glass, edge transmission, no reflection` |
| Alabaster slab | Mediterranean · ceremonial · ancient | `white alabaster, internal translucency` |
| White marble | Classic · editorial · cold | `white Carrara marble, thin veining` |
| Concrete | Industrial · raw · contemporary | `poured concrete, aggregate visible, matte` |

---

## Lighting reference

The model's default — when you specify nothing — is three-point ambient lighting at ~5500K. Correct for corporate photography. Wrong for editorial.

**Specify direction, not just quality:**

| Term | What it does | When to use |
|---|---|---|
| `raking light from left at 15°` | Low-angle side light that reveals surface texture | Travertine, linen, walnut — any textured surface |
| `single overhead spot, no fill` | Isolates subject, creates contemporary halo | Black obsidian, minimal compositions |
| `45° front key, no fill` | Classic editorial — reveals form without shadow drama | Most product stills |
| `contre-jour, backlit at 5°` | Separates subject, edge glow on translucent material | Botanicals, glass, liquid |
| `window light, single source, morning` | Kinfolk / Replica register, soft diffused warmth | Interior lifestyle, fabric |
| `candlelight equivalent, 2800K, 30cm source` | Tom Ford / Serge Lutens dark register | Amber, resin, dark glass products |

---

## Core principle

> Name the reference. Never describe the quality.

`"Wallpaper* magazine editorial"` → model understands the complete register.  
`"beautiful luxury product photo"` → model generates what the internet thinks that means.

The difference is everything. All prompts in this library apply this rule.

---

## Structure

```
higgsfield-luxury-prompts/
├── SYSTEM.md               ← philosophy and methodology
├── editorial/
│   ├── hero-shots.md       ← still life · Wallpaper* · Kinfolk register
│   ├── product-reveal.md   ← dark void · Maison Margiela codes
│   └── minimalist-still-life.md  ← linen · travertine · apothecary
├── reels/
│   ├── dark-void-reveal.md ← 8–12s reveal sequence
│   └── cinematic-ingredient.md   ← macro to wide · ingredient story
└── supplements/
    ├── botanical-stills.md ← raw ingredient photography codes
    └── apothecary-codes.md ← dark glass · amber light · parchment
```

---

## Status

`active` — updated as Higgsfield models drop.

---

<div align="center">

built by [@AlexianIulian](https://github.com/AlexianIulian)

</div>
