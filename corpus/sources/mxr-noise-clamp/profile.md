---
provenance: observed
class: profile
subject: mxr-noise-clamp
domain: music-gear
make: MXR
model: M195 Noise Clamp
serial: (private)
acquired: TBD
status: in-use
location: shed
applies_to: [mxr-noise-clamp, guitar-rig]
---

# MXR Noise Clamp

## Summary

Noise gate for the [guitar-rig](../guitar-rig/profile.md), wired **4-cable**: the clean guitar signal at INPUT drives trigger detection while the gate acts on the post-preamp FX-loop signal. Gates significantly more of the 6505 Lead channel's noise than a front-only gate. All four jacks in use.

## Configuration

- Routing: INPUT ← tuner out · SEND → TS Mini → amp front · RETURN ← BE-10 out · OUTPUT → amp FX RETURN (full chain in the [rig profile](../guitar-rig/profile.md))
- Trigger: start 9–10 o'clock; raise until noise drops cleanly between notes, back off if sustain chokes
- LED: flickers green while playing, dark when stopped = working correctly
- Power: ~5–10 mA, EHX S8 output #3

## History

- First 4-cable attempt had the wiring direction reversed (caused feedback) — corrected May 2026; verified working since.

## Confidence notes

- Model number M195 is the standard Noise Clamp designation; source doc says only "MXR Noise Clamp". Serial/acquisition TBD.
