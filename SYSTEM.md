# SYSTEM — The Philosophy Behind This Library

## Why luxury AI content fails

There are three failure modes. They appear in almost every AI-generated image or video that looks like AI.

---

### 1. Described quality instead of named reference

The model has been trained on billions of images labelled by millions of people with varying taste. When you write `"beautiful"`, it averages their idea of beautiful. When you write `"luxury"`, it averages their idea of luxury — which tends to mean gold, marble, and dramatic lighting that doesn't belong anywhere in particular.

The fix: name the exact reference the model should target.

| Don't write | Write instead |
|---|---|
| beautiful product photo | Wallpaper* magazine editorial |
| luxury supplement | Aesop visual language |
| premium feel | Kinfolk magazine aesthetic |
| cinematic | shot on ARRI ALEXA, editorial documentary |
| high quality | tack sharp, shot on Phase One 100MP |

The model doesn't experience beauty. It pattern-matches language to visual distributions. Name the distribution you want.

---

### 2. Missing the surface

Luxury editorial photography is 80% the relationship between the subject and the surface it sits on or against. The surface controls: how light behaves, what the colour story is, what the tactile signal is, what era and register the image belongs to.

Surface taxonomy for supplement and wellness products:

| Surface | Register | Light behaviour |
|---|---|---|
| Aged travertine | French apothecary · Provence · slow | Raking light reads grain · warms to amber |
| Black obsidian | Contemporary · premium · architectural | Perfect reflection · doubles the subject |
| Raw linen | Organic · human · handmade | Diffuses light · kills reflections · warmth |
| Dark walnut | Northern European · masculine · precision | Mid-absorption · subtle grain · serious |
| Frosted glass | Clinical · purity · Scandinavian | Light transmission · edge glow · clean |
| Alabaster | Ancient · Mediterranean · ceremonial | Internal glow · no hard shadow possible |

Pick the surface before you write the prompt. The rest follows from it.

---

### 3. Wrong lighting model

Light in luxury editorial photography is almost always:
- Single-source (one light, not fill)
- Directional (raking, overhead, or 45° front — not ambient)
- Warm (3200K range, not daylight)
- Soft only when explicitly needed (for linen/organic surfaces), not as a default

The model's default when you don't specify is: soft, ambient, three-point, neutral. Which is correct for corporate photography. Wrong for editorial.

Specific lighting terms that work:

- `raking light from left` — low-angle side light that reveals texture
- `single overhead spot` — creates a halo, isolates subject, contemporary
- `45° front key, no fill` — classic editorial, reveals form without shadow drama
- `contre-jour / backlit` — separates subject from background, creates halo on translucent subjects (perfect for botanical extracts)
- `window light, single source, right to left, morning` — the Kinfolk register

---

## The prompt architecture

Every prompt in this library follows the same structure:

```
[SUBJECT + QUANTITY + STATE] on/against [SURFACE],
[LIGHTING DIRECTION] light, [COMPOSITION],
[PUBLICATION REFERENCE] aesthetic,
[TECHNICAL SPECS],
[EXCLUSIONS]
```

Example:

```
Three saffron stigmas scattered on aged travertine,
raking light from left, extreme close-up with negative space right,
Wallpaper* magazine editorial aesthetic,
ultra high resolution, shot on Phase One, tack sharp,
no text, no people, no reflections
```

The exclusions matter as much as the inclusions. Models have strong priors toward adding text overlays, human presence, and lens flare. State what you don't want.

---

## On video — Seedance 2.5

Video adds one dimension the still prompts don't have: time and motion velocity.

The most common mistake in AI product video: too fast, too much. The luxury signal in motion is restraint.

Rules for Seedance 2.5 reveals:

- **Duration**: 8–12 seconds is the sweet spot. Under 8s feels abrupt. Over 15s loses tension.
- **Velocity**: Motion should accelerate from almost imperceptible to readable, not start at full speed. Think: very slow for the first 40% of the clip, full speed by the end.
- **Camera**: micro-movements only — the camera never moves more than the subject implies.
- **Atmosphere**: mist, dust motes, and breath-like haze are Seedance 2.5 strengths. `subtle atmospheric haze`, `slow-moving dust particles` — one phrase adds production value with zero cost.

---

## Why supplement brands specifically

The supplement category sits at an unusual intersection: it must signal clinical precision AND sensory pleasure simultaneously. Too clinical: you're a pharmacy. Too sensory: you're aromatherapy.

The visual solution: **botanical honesty**. Show the ingredient in its raw form — not pills, not powder — before any transformation. Saffron stigmas. Fisetin molecular structure. Raw botanical scatters. This signals: we know what's in this, and we're proud of it.

Then: the product in a register that says it belongs on a shelf with Aesop, not with paracetamol.

This combination — ingredient truth + editorial restraint — is what the ICARE production system is built on.

---

*Developed during production of ICARE, 2026. Updated as models improve and production continues.*
