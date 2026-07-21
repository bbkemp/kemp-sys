---
provenance: observed
class: profile
subject: ehx-s8
domain: music-gear
make: Electro-Harmonix
model: S8 Multi-Output Power Supply
serial: (private)
acquired: TBD
status: in-use
location: shed
applies_to: [ehx-s8, guitar-rig]
---

# EHX S8 power supply

## Summary

Pedalboard power for the [guitar-rig](../guitar-rig/profile.md). 8 outputs, fed by a 12V wall adapter.

## Specs (verified)

- 7× 9V DC outputs, **250 mA max each**
- 1× 18V DC output, 150 mA max
- ⚠️ Outputs **share a common ground — NOT truly isolated** (re-confirmed in the source doc's v2.6 fact-check; an earlier body text said "individually isolated" — the fact-check correction wins)

## Configuration — current allocation

| Output | Pedal | Draw |
|---|---|---|
| 9V #1 | Boss WL-50 | ~200 mA (close to the 250 mA limit) |
| 9V #2 | Korg Pitchblack | ~30 mA |
| 9V #3 | MXR Noise Clamp | ~5–10 mA |
| 9V #4 | Ibanez BE-10 | ~10 mA |
| 9V #5 | Ibanez TS Mini | ~10 mA |
| 9V #6 | Boss CE-2B (PSA-modded) | ~10–20 mA |
| 9V #7 | free | — |
| 18V | empty | — |

⚠️ **Never plug a 9V pedal into the 18V output — instant damage.**

**Future digital pedal note:** digital pedals wanting ~250–300 mA sit at/above the per-output limit. (The planned Boss XS-1's draw was re-verified at 120 mA in the v2.6 pass — likely fine — but test on the S8 and watch for glitches.) Fallbacks: the pedal's wall wart direct to an outlet, or a Voodoo Lab 1-Spot Pro CS6 (~$30, 1700 mA at 9V).

## Confidence notes

- Serial/acquisition not recorded — TBD.
- The isolation claim conflict (body vs v2.6 fact-check) is resolved in favor of the fact-check here; worth re-verifying against EHX's current published spec if isolation ever matters for a noise hunt.
