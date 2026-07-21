---
provenance: observed
class: profile
subject: guitar-rig
domain: music-gear
make: (system — see member gear)
model: 6505 MH rig
serial: n/a
acquired: 2026-05
status: in-use
location: shed
applies_to: [guitar-rig, peavey-6505-mh, laney-irt212, epiphone-sg-standard, boss-wl-50, korg-pitchblack, mxr-noise-clamp, ibanez-ts-mini, ibanez-be-10, boss-ce-2b, ehx-s8]
---

# Guitar rig — 6505 MH

## Summary

Bryan's active guitar rig, built around a Peavey 6505 MH head into a Laney IRT212 cab, with an Epiphone SG Standard and a pedalboard wired 4-cable through an MXR Noise Clamp. Full rig verified working as of May 2026. Source of record: `6505 MH Tone Reference v2.8` (June 2026), processed into this subject and the member-gear subjects below.

## Member gear

| Subject | Role |
|---|---|
| [peavey-6505-mh](../peavey-6505-mh/profile.md) | Amp head — 20W, Rhythm/Lead channels |
| [laney-irt212](../laney-irt212/profile.md) | 2×12 cab, V30s, 16Ω |
| [epiphone-sg-standard](../epiphone-sg-standard/profile.md) | Guitar — TV Yellow, Guyker-modded |
| [boss-wl-50](../boss-wl-50/profile.md) | Wireless system |
| [korg-pitchblack](../korg-pitchblack/profile.md) | Tuner |
| [mxr-noise-clamp](../mxr-noise-clamp/profile.md) | Noise gate — 4-cable method |
| [ibanez-ts-mini](../ibanez-ts-mini/profile.md) | Clean boost / tightener (front) |
| [ibanez-be-10](../ibanez-be-10/profile.md) | 7-band bass EQ (FX loop) |
| [boss-ce-2b](../boss-ce-2b/profile.md) | Chorus, Blackhawk modded (FX loop) |
| [ehx-s8](../ehx-s8/profile.md) | Pedalboard power supply |

## Configuration — full signal chain (4-cable method, verified working)

The Noise Clamp uses the clean guitar signal at INPUT for trigger detection, then gates the post-preamp signal in the FX loop side. Gates significantly more noise from the 6505's high-gain Lead channel than a front-only setup.

```
FRONT-OF-AMP SIDE:
Guitar (Epiphone SG)
  → Boss WL-50 transmitter (worn)
  → Boss WL-50 receiver (on board)
  → Korg Pitchblack tuner
  → MXR Noise Clamp INPUT
  → MXR Noise Clamp SEND
  → Ibanez TS Mini
  → 6505 MH INPUT (front)

FX LOOP SIDE:
6505 MH FX SEND
  → Boss CE-2B (Blackhawk modded) INPUT
  → CE-2B OUTPUT
  → Ibanez BE-10 INPUT
  → BE-10 OUTPUT
  → MXR Noise Clamp RETURN
  → MXR Noise Clamp OUTPUT
  → 6505 MH FX RETURN

SPEAKER:
6505 MH SPEAKER OUT (16Ω) → Laney IRT212 INPUT (16Ω)

(optional) 6505 MH MSDI XLR OUT → PA / mixer for DI
```

**Critical settings:**

- 6505 MH Speaker Defeat: **OFF** (cab connected)
- 6505 MH impedance: **16Ω** (cab rewired to 16Ω — sharpie on rear label confirms)
- Cab impedance: 16Ω (2× 8Ω V30s wired in series)
- Speaker cable: 1/4" speaker cable (NOT instrument cable), amp 16Ω jack → cab INPUT (not Link)

**CE-2B placement:** documented order is CE-2B → BE-10 in the loop. If chorus feels muddy or buries harmonic content, swap to BE-10 → CE-2B; A/B pending (see Open items).

Tone presets and the issue-based tweaking guide are authored-work: [design/presets.md](design/presets.md). Rig-wide reference material (filter/modulation glossary, DeoxIT procedure, source-doc history): [design/reference.md](design/reference.md).

## History

- **2026-05** — Rig assembled: 6505 MH + Laney IRT212 (acquired used, $250), 4-cable Noise Clamp wiring debugged (first attempt had reversed direction, caused feedback — fixed), TS Mini and CE-2B added.
- **2026-05/06** — Tone reference doc iterated v1.0 → v2.8 with repeated primary-source fact-check passes.
- **DigiTech Whammy DT** — tried and rejected ("RATM" character), returned. Its planned role (drop tuning) is reassigned to a future Boss XS-1.

## Open items (from source doc TODO, June 2026)

- Order Boss XS-1 Poly Shifter (~$199) for clean drop tuning; test power draw on EHX S8 (may need wall wart or dedicated supply).
- A/B CE-2B placement (before vs after BE-10).
- Build custom mini footswitch (see [peavey-6505-mh](../peavey-6505-mh/profile.md) footswitch spec).
- Test 5W vs 1W vs 20W per preset on the real cab; dial in final BE-10 curve after band rehearsal.
- Pickup + harness install on the SG — plan is authored-work at [epiphone-sg-standard/design/pickup-harness-upgrade.md](../epiphone-sg-standard/design/pickup-harness-upgrade.md).
- Sonuus Wahoo deep-dive deferred until after bass-project work and the SG pickup install.

## Confidence notes

- All member-gear specs were fact-checked against primary sources in the source doc's v2.5–v2.8 passes; per-item caveats live in each member profile.
- Playing tunings referenced throughout: Eb standard / Drop Db (occasional Drop C for Pike-style material).
