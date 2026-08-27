# higgsfield-luxury-prompts

**Most AI content looks like AI content.**

The soft edges. The generic composition. The colours that are technically fine but feel like nothing. You've seen ten thousand of them. You scrolled past all of them.

This repository documents the specific decisions — lighting direction, surface material, model-specific behaviour, composition ratios — that separate content that stops people from content that doesn't.

It was built during production of **ICARE**, a fisetin supplement brand launching in France in October 2026. Every prompt here was tested against a real brief, with real production constraints, for a real regulatory environment.

---

## What this is

A production system. Not templates to copy-paste — a methodology to understand, so you can generate results for any brief, any aesthetic, any subject.

Three layers:

**`SYSTEM.md`** — Why luxury AI content fails, and the exact decisions that fix it. Read this first.

**Prompt library** — `editorial/`, `reels/`, `supplements/` — tested prompts with production notes on what they actually achieve and where they fail.

**`case-studies/icare/`** — A live brand production, fully documented. Brief → visual identity → content pipeline. All decisions visible.

---

## Model reference

| Model | What it actually does well | Known failure modes |
|---|---|---|
| **FLUX.2 Pro** | Editorial stills · raking light · surface texture · negative space | Extreme macro depth of field · synthetic materials |
| **Recraft V4.1** | Typography · flat lay · brand marks · clean vector aesthetic | Organic textures (botanical fiber, skin) · dramatic lighting |
| **Seedance 2.5** | Cinematic reveals · product in motion · volumetric atmosphere | Micro-motion at very slow speeds · >180° rotation artifacts |

All prompts in this library note which model they were tested on and where cross-model adaptation is possible.

---

## Structure

```
higgsfield-luxury-prompts/
├── SYSTEM.md               ← start here
├── BENCHMARK.md            ← real model comparison with outputs
├── editorial/
│   ├── hero-shots.md       ← still life · Wallpaper* · Kinfolk register
│   ├── product-reveal.md   ← dark void · Maison Margiela codes
│   └── minimalist-still-life.md  ← linen · travertine · apothecary
├── reels/
│   ├── dark-void-reveal.md ← 8–12s reveal sequence
│   └── cinematic-ingredient.md   ← macro to wide · ingredient story
├── supplements/
│   ├── botanical-stills.md ← raw ingredient photography codes
│   └── apothecary-codes.md ← dark glass · amber light · parchment
└── case-studies/
    └── icare/              ← live brand production case study
```

---

## Core principle

> Name the reference. Never describe the quality.

`"Wallpaper* magazine editorial"` → model understands the complete register.  
`"beautiful luxury product photo"` → model generates what the internet thinks that means.

The difference is everything. All prompts in this library apply this rule.

---

## Status

`active` — updated as Higgsfield models drop.  
Next update: Seedance 2.5 motion parameter documentation (September 2026).

---

<div align="center">

built by [@proalexians](https://github.com/proalexians) · instagram [@alexianiulian](https://instagram.com/alexianiulian)

</div>
