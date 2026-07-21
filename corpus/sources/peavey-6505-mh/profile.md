---
provenance: observed
class: profile
subject: peavey-6505-mh
domain: music-gear
make: Peavey
model: 6505 MH (Mini Head, 20W)
serial: (private)
acquired: TBD
status: in-use
location: shed
applies_to: [peavey-6505-mh, guitar-rig]
---

# Peavey 6505 MH

## Summary

20-watt mini head at the center of the [guitar-rig](../guitar-rig/profile.md). Two channels (Rhythm with Crunch switch, Lead), EL84 power section with a 1W/5W/20W wattage switch, FX loop (used 4-cable with the Noise Clamp), and MSDI XLR direct out. Preset knob settings are authored-work in [guitar-rig/design/presets.md](../guitar-rig/design/presets.md).

## Specs / behavior reference

**Wattage switch is a tone tool, not a volume switch** — it sets how hard the EL84s saturate; character changes audibly through the cab AND the MSDI:

- **20W:** clean power amp; preamp does all saturation; max clean headroom.
- **5W:** power tubes start coloring — sweet spot for tube feel at shed volume.
- **1W:** max power-tube saturation; "cranked amp" feel quietly; great for recording.

Volume is the master Post-Gain, not the wattage switch.

**Channel / Crunch behavior:**

- Rhythm + Crunch OFF + low Pre-Gain = clean
- Rhythm + Crunch OFF + mid Pre-Gain = edge of breakup
- Rhythm + Crunch ON + mid Pre-Gain = rock crunch
- Rhythm + Crunch ON + high Pre-Gain = heavy rhythm, approaching Lead saturation
- Lead = full saturation, separate Pre-Gain

Pre-Gain knobs are physical — the footswitch can't change them mid-set; pick a Rhythm Pre-Gain that serves both clean and crunch needs.

**Footswitch jacks (TRS):** CHNL/CRUNCH — tip = channel toggle, ring = Crunch toggle. RVRB/LOOP — tip = reverb, ring = FX loop bypass (kills BE-10 + CE-2B + the Clamp's loop side at once).

## Configuration (current, verified)

- Impedance: **16Ω** out → Laney IRT212 (rewired to 16Ω)
- Speaker Defeat: **OFF** (cab connected); ON only if running MSDI with no cab
- Speaker cable (not instrument cable) to cab INPUT jack
- MSDI to PA: ground lift if hum; mixer phantom +48V OFF on that channel; mixer gain low then to taste; mixer EQ flat — amp/BE-10 do the shaping

## History

- Planned: custom mini footswitch — rehouse a 2-button latching switch's internals into a smaller enclosure (spec: 2-button latching, single 1/4" TRS, tip=channel ring=crunch). Cosmetic wishlist: Peavey chicken-head knobs (~$45), vintage 5150 oval logo (~$25).

## Confidence notes

- Serial and acquisition date not recorded in the source doc — TBD.
- Full electrical spec sheet not transcribed; behavior notes above are from the source doc's verified passes and hands-on use.
