---
provenance: authored-work
class: design
subject: guitar-rig
domain: music-gear
title: Rig reference — glossary, maintenance, source-doc history
source_version: "6505 MH Tone Reference v2.8 (June 2026)"
applies_to: [guitar-rig]
---

# Rig reference

## Synth / filter / modulation glossary

Reference for filter and modulation terms — applies to the CE-2B, BE-10, EQ work, the Sonuus Wahoo, and future synth purchases.

### Filter types

| Term | One-line definition |
|---|---|
| Filter | Removes some frequencies from a sound |
| **Low-pass (LPF)** | Keeps lows, cuts highs above cutoff. Like rolling off the guitar tone knob. Closed = warm/dark. |
| **High-pass (HPF)** | Keeps highs, cuts lows below cutoff. Thin/tinny — cuts the body out. |
| **Band-pass (BPF)** | Keeps a narrow band, cuts everything else. Classic wah territory; "talking"/vocal-like. |
| **Cutoff** | Frequency where the filter starts cutting; moving it = sweeping the filter. |
| **Resonance / Q** | Boost peak at the cutoff. Low Q smooth; high Q honking/vowel-like; very high self-oscillates. |
| **Sweep** | Moving the cutoff over time — what makes a wah "wah." |

**Analog filter** = physical components, smooth/organic (the Wahoo's are analog). **Digital filter** = computed, precise but sometimes cold.

### Control signals

| Term | One-line definition |
|---|---|
| **LFO** | Auto-moving control signal modulating the filter; you set the rate; not heard directly. |
| **Envelope follower** | Reacts to playing dynamics — pick hard, filter opens. Bootsy auto-wah territory. |
| **Pitch tracking** | Filter follows the note played — Sonuus's signature feature. |
| **Pitch-track mode (trA)** | Cutoff follows note pitch — walk up the neck, filter opens. |
| **Pitch-bend mode (bnd)** | Filter sweeps only on bends — hands-free expressive wah via vibrato. |

### LFO waveforms

Sine (smooth, breathing — classic chorus) · Triangle (linear up/down — tremolo) · Square (hard on/off — helicopter chop) · Sawtooth (ramp + snap — rhythmic, dramatic) · Trapezoid (square with adjustable ramps) · Random (glitchy) · Stepped (holds then jumps — arpeggiator-like).

**Dual-filter** = two independently configurable filters at once (the Wahoo has this).

### How this maps to the rig

- **BE-10:** static filters — each slider a fixed-band boost/cut.
- **CE-2B:** LFO + sine + slight pitch modulation. Rate = LFO speed, Depth = LFO amplitude.
- **TS Mini:** static mid-emphasis filter in the drive circuit — the "Tube Screamer hump" ≈ fixed band-pass boost around 700–800 Hz.
- **Wah pedal:** band-pass filter where your foot is the control signal.

## DeoxIT cleaning procedure

For pedal/jack maintenance. **D5 for jacks, F5 for pots/sliders — don't mix them up.**

Universal rules: power off and unplug everything · quick burst, never flood · work the control 10–15 times after spraying · dry 1–2 minutes before power-up.

Order: (1) jacks first — D5 on a cotton swab inside the jack, then insert/withdraw a clean cable 10–15 times; (2) pots/sliders — F5 direct burst into the housing; (3) dry, reassemble, test.

## Source document history

This subject was processed from `6505 MH Tone Reference v2.8` (original retained in `uploads/artifacts/`, local-only). The doc went through repeated primary-source fact-check passes; the receipts matter because they underpin the `observed` confidence of the member-gear profiles:

- **v2.8 (Jun 2026)** — BE-10 identity confirmed by photo (Ibanez BE10 Graphic Bass EQ, Power Series, 1985–1996 Japan); pickup naming corrected to "Phat Cat Silencer Neck"; JB cover confirmed factory wax-potted (sealed SD blister pack).
- **v2.7 (Jun 2026)** — third fact-check pass. Locked: JB + Phat Cat in hand, modern wiring + Kinman series treble bleed, Pure Tone long-thread jack. Corrections: JB DCR 16.6 kΩ (current SD spec); JB red+white = series link (twist + tape); covered pickups need potting, not just solder; stock ProBuckers unplug via QuickConnect. Blocking flag: measure stock pot shaft length before ordering Bourns pots.
- **v2.6 (Jun 2026)** — second pass. JB DCR 16.4→16.6 kΩ; BE-10 identity flagged unverified (resolved v2.8); **EHX S8 outputs re-confirmed as sharing common ground (NOT truly isolated)**; XS-1 draw re-confirmed 120 mA (not 300).
- **v2.5** — Guyker TP6 confirmed as a Gibson TP-6 fine-tuner clone (photo-verified), reversing v2.4's "standard stopbar" reading.
- **v2.4** — exact Guyker model specs verified from product pages.
- **v2.3** — SG factory specs documented from Gibson.com.
- **v2.2** — Phase 3+ mods parking lot added (now in [epiphone-sg-standard/design/pickup-harness-upgrade.md](../../epiphone-sg-standard/design/pickup-harness-upgrade.md)).
- **v2.0–v2.1** — Whammy DT rejected and removed; High on Fire preset added with Pike's verified rig.
- **v1.0–v1.9** — initial build-out: 4-cable method debugged (v1.1 wiring direction error → fixed v1.3), Laney cab acquired (v1.2), presets and pickup strategy iterated.
