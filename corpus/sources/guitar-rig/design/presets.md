---
provenance: authored-work
class: design
subject: guitar-rig
domain: music-gear
title: Rig presets and tone tweaking guide
source_version: "6505 MH Tone Reference v2.8 (June 2026)"
applies_to: [guitar-rig, peavey-6505-mh, ibanez-be-10, ibanez-ts-mini, boss-ce-2b, epiphone-sg-standard]
---

# Rig presets and tone tweaking guide

Bryan's authored tone recipes for the 6505 MH rig. Canon — these are the current dialed-in starting points, versioned by git from here on. Amp knob names refer to the [peavey-6505-mh](../../peavey-6505-mh/profile.md); EQ curves are set on the [ibanez-be-10](../../ibanez-be-10/profile.md).

## BE-10 smiley curve (FX loop, default starting point)

Ibanez recommends subtractive EQ on the BE10 (cuts work better than boosts with high-output sources); the deepest moves here are cuts.

```
63 Hz    +5 dB
125 Hz   +2 dB
250 Hz   -3 dB
500 Hz   -6 dB   ← deepest scoop
1 kHz    -4 dB
2.2 kHz  +2 dB
5 kHz    +5 dB   ← top-end bite
LEVEL    0 dB    (unity)
```

Tweaks: too honky/boxy → drop 500 Hz further · too thin → raise 500 Hz to -4 · not enough attack → push 5 kHz · too harsh/icy → drop 5 kHz to +3.

## TS Mini standing setting

Clean boost / tightener, NOT an overdrive: Drive 0, Tone noon, Level 2–3 o'clock. Tightens the low end into the 6505's preamp, adds upper-mid focus, reduces palm-mute fizz.

## Noise Clamp standing setting

Trigger 9–10 o'clock to start; increase until noise drops cleanly between notes, back off if sustain chokes. LED flickers green when playing, dark when stopped.

## CE-2B standing setting (leads only)

Rate 9–10 o'clock (slow shimmer), Depth ~noon, E.Level high but not maxed — backing off the blend keeps Eb/Drop Db low end punchy under harmonized lines. Engage for solos/harmonized leads/melodic passages; **disengage for rhythm** (chorus + heavy palm mutes = mud). Character target: shimmer, not seasick.

---

## Preset 1 — Brutal Metal (Lead channel)

For: Decapitated, Converge, modern DDD, Behemoth, Meshuggah-adjacent.

Channel Lead · Bright OFF · Wattage 5W/1W for cranked tube feel, 20W for clean power amp · TS Mini ON · CE-2B OFF · Pickup: bridge.

| Knob | Setting |
|---|---|
| Lead Pre-Gain | 7 |
| Low | 6 |
| Mid | 4 |
| High | 5 |
| Lead Post-Gain | 5 |
| Reverb | 1 |
| Resonance | 5 |
| Presence | 5 |

With real V30s in the room, Resonance/Presence stay moderate — BE-10 + TS Mini + V30s already provide the high-end aggression; more invites ice-pick.

## Preset 2 — Punk / Garage (Rhythm channel + Crunch)

For: Misfits, early Green Day, Ramones.

Channel Rhythm · Crunch ON · Bright ON · 5W sweet spot · TS Mini OFF (or low push) · CE-2B OFF · BE-10 modified or bypassed (mid scoop kills punk energy) · Pickup: bridge — or neck once the Phat Cat Silencer Neck is installed (canonical punk P90 crunch).

| Knob | Setting |
|---|---|
| Rhythm Pre-Gain | 5–6 |
| Low | 5 |
| Mid | 6 (Marshall-y push) |
| High | 6 |
| Rhythm Post-Gain | 5 |
| Reverb | 2–3 |
| Resonance | 4 |
| Presence | 5 |

BE-10 for punk: 500 Hz and 1 kHz up to -2 dB (less smiley, more flat).

## Preset 3 — Power Metal / Avantasia (Lead channel, less gain)

For: power metal rhythms, melodic leads, Maiden-style harmonies.

Channel Lead · Bright OFF · 5W or 20W · TS Mini ON · CE-2B ON for lead/solo sections only · Pickup: bridge rhythm, neck leads.

| Knob | Setting |
|---|---|
| Lead Pre-Gain | 5–6 |
| Low | 5 |
| Mid | 5 (not scooped — vocal melodies need mids) |
| High | 6 |
| Lead Post-Gain | 5 |
| Reverb | 3–4 |
| Resonance | 5 |
| Presence | 6 |

BE-10: 500 Hz → -3, 1 kHz → -2 (less aggressive scoop).

## Preset 4 — Clean / Verse (Rhythm channel, Crunch off)

Channel Rhythm · Crunch OFF · Bright ON · 20W (max clean headroom) · TS Mini OFF · CE-2B optional shimmer · BE-10 bypass or flat · Pickup: neck or middle for warmer cleans.

| Knob | Setting |
|---|---|
| Rhythm Pre-Gain | 2–3 |
| Low | 5 |
| Mid | 5 |
| High | 5 |
| Rhythm Post-Gain | 5 |
| Reverb | 3–4 |
| Resonance | 4 |
| Presence | 5 |

## Preset 5 — Kvelertak (Lead channel, pushed crunch with chorus)

Style context: Norwegian black-rock. Maciek Ofstad's leads = pushed Orange Rockerverb 100, mid-forward British crunch, NOT scooped; Vidar Landa rhythm on a Nik Huber Krautster (P90-style). Chorus is the signature on harmonized leads. Target: singing British crunch with bloom on pick attack — Thin Lizzy meets black metal.

Channel Lead · Bright OFF · 5W or 20W · TS Mini ON (the Ofstad push) · CE-2B ON for lead/harmony sections · BE-10 bypass or near-flat (the smiley fights this tone) · Pickup: bridge leads, neck rhythm.

**This is NOT a metal setting — gain way back, mids PUSHED:**

| Knob | Setting | Why |
|---|---|---|
| Lead Pre-Gain | **4** (10–11 o'clock) | Pushed crunch; pick attack must bloom |
| Low | 5 | Tight |
| Mid | **8** (1–2 o'clock) | The whole character — do NOT scoop |
| High | 6 | V30 sparkle |
| Lead Post-Gain | 5 | To taste |
| Reverb | 3 | Subtle |
| Resonance | 4 | Moderate |
| Presence | 6 | Articulation |

BE-10 if shaping at all: 500 Hz 0, 1 kHz +1/+2 (push mids UP), rest ~0. CE-2B: Rate 9–10 o'clock, Depth noon, E.Level 2 o'clock (dry signal present so harmonized intervals stay distinct).

Performance pattern: verse riffs CE-2B OFF, mids cranked; lead/harmony sections → neck pickup + CE-2B ON. Kvelertak ran a Boss CE-2 on Nattesferd — the modded CE-2B is in the exact lineage.

## Preset 6 — High on Fire / Snakes for the Divine (mid-forward doom)

Style context: Matt Pike's Snakes-era sound. Verified rig: Soldano SLO-100 + Marshall Kerry King JCM800 simultaneously, First Act 9-string, C standard, Emperor 4×12s, pedals just Carbon Copy + tuner. Pike: "there is no clean tone whatsoever in that amp." Target: full-saturation mid-forward doom — the opposite of the smiley scoop.

Channel Lead · Bright OFF · 20W (Pike runs full power) · TS Mini ON pushed harder · CE-2B OFF · Pickup: bridge (leads too — Pike rarely switches).

**Higher gain than Brutal, mids pushed:**

| Knob | Setting | Why |
|---|---|---|
| Lead Pre-Gain | **8–9** | Full saturation always |
| Low | 7 | Doom heft |
| Mid | **6** | Mid-forward, not scooped |
| High | 5 | Don't push top |
| Lead Post-Gain | 5 | To taste |
| Reverb | 2 | Subtle |
| Resonance | 7 | Chest punch / sub thump |
| Presence | 5 | Thick, not ice-picky |

TS Mini for this preset: Level **3–4 o'clock** (harder than Brutal's 2–3) — approximates Pike's dual-amp gain stacking.

BE-10 "frown" curve: 63 Hz +4 · 125 Hz +3 · 250 Hz 0/+1 · 500 Hz 0 (no scoop) · 1 kHz +1/+2 (mids UP) · 2.2 kHz +1 · 5 kHz +2 · Level 0.

Tuning gap: Pike is C standard; rig runs Eb/Drop Db (~3 semitones higher). Options: Drop C for Pike material, future XS-1 pitch shift, or chase the spirit. Reality check: captures ~75% of the vibe — dual-amp layering, C tuning, and the 9-string doubling are out of reach; the mid-forward no-scoop character, saturation philosophy, and doom weight are in. The V30 cab is closer to Pike's Emperor voicing than a modern scooped-metal cab would be.

Test songs: "Snakes for the Divine" (the Priest-style riff), "Frost Hammer" (chug), "Bastard Samurai" (dynamics), "How Dark We Pray" (sustain/singing leads).

---

## Tone tweaking guide — issue-based adjustments

Free adjustments; try these in order before considering hardware changes.

**Need more chug / low-end body:** BE-10 63 Hz +5→+6 · 125 Hz +2→+3/+4 · 250 Hz -3→-2 · Amp Resonance 5→6/7 · Low 6→7 · TS Drive stays 0 · bridge pickup.

**Too much pick scrape / harsh top:** BE-10 5 kHz +5→+3 · 2.2 kHz +2→0 · Amp Presence 5→3/4 (biggest impact) · High 5→4 · TS Tone noon→10–11 o'clock · TS Level → 1–2 o'clock · try middle pickup position.

**Solos thin / no singing quality:** neck pickup · Reverb 1→3/4 · High 5→6 · engage CE-2B (Kvelertak settings).

**Not enough cut / lost in mix:** BE-10 2.2 kHz +2→+4 · 5 kHz +5→+6 · Amp Mid 4→5 (less scoop = more cut).
