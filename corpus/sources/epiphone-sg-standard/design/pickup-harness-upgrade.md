---
provenance: authored-work
class: design
subject: epiphone-sg-standard
domain: music-gear
title: Pickup + harness upgrade plan — single-install strategic build
source_version: "6505 MH Tone Reference v2.8 (June 2026)"
status: committed — parts partially in hand, install pending
applies_to: [epiphone-sg-standard, guitar-rig]
---

# Pickup + harness upgrade plan

Replace both stock pickups AND the entire wiring harness in one pass. One open, one setup — combining saves ~$60–90 in labor versus separate visits.

## What gets installed

**Bridge → Seymour Duncan SH-4 JB** (✅ in hand, with nickel cover). Mid-forward hot-rodded humbucker, Alnico 5, ~16.6 kΩ (current SD spec). Covers Painkiller Priest, Avantasia, Decapitated/Converge, modern DDD. Mid push offsets the BE-10 smiley scoop.

**Neck → Seymour Duncan Phat Cat Silencer Neck** (✅ in hand). Humbucker-sized P90, ceramic, ~9.74 kΩ, **noiseless** (Silencer tech — the regular Phat Cat hums in the high-gain shed environment). Drops into humbucker routing, no body mod. Ceramic = tighter low end at gain; higher output than regular Phat Cat = better balance against the JB. Covers Kvelertak/Landa P90 rhythm, Misfits/Green Day crunch, glassy Avantasia cleans, vocal melodic leads.

**Harness → DIY build, modern wiring + Kinman series treble bleed:**

- 4× Bourns Model 95 Premium 500K audio pots — ⚠️ **BLOCKING: measure stock pot shaft first** (import Epi SG typically needs SHORT 3/8" shaft, ~10 mm threaded section; ~19 mm = long)
- 2× Orange Drop 0.022 µF tone caps (Sprague/Vishay 715P/716P)
- 2× Kinman series treble bleeds: 0.001 µF + 150 KΩ **in series**, across each volume pot's input and wiper lugs
- 1× Pure Tone Multi-Contact 1/4" jack, **LONG THREAD** (PTT1L) for the SG cavity — beryllium copper, dual grounds + dual tips
- Keep stock 3-way toggle; hookup wire + solder

Modern wiring (tone cap to volume input lug) + series bleeds on both volumes = closest to "volume is just volume" — most transparent roll-back.

**Why DIY over pre-made Emerson:** ~$50–70 in parts vs $130–160; every component deliberate; repairable/modifiable later.

## Install sequence

Training pass first: install JB + Phat Cat into the **existing stock harness** (stock ProBuckers unplug via QuickConnect — no desoldering). Build the DIY harness as a separate follow-up project.

Key install facts:

- **JB 4-conductor (SD colors):** black = hot → volume input lug; green + bare = ground → pot back; **red + white = series link — twist together AND tape** (internal, not unused).
- **Phat Cat:** 2-conductor shielded — black hot, bare ground.
- **JB cover:** must be soldered to the baseplate at two side points AND wax-potted (or slug-taped) against microphonic squeal. This one came factory-sealed/potted (v2.8 photo confirmation) — tap-test at high gain before install anyway as a sanity check.
- Full setup after: intonation, action, pickup heights, verify all three toggle positions and all four pots.

## Costs (DIY route)

Pickups in hand. Remaining parts: pots $40–50 (pending shaft measurement) + caps $4–6 + bleed parts $2–4 + jack $12–15 + wire/solder $5–10 ≈ **$60–90**. Tech install fallback if not DIYing the harness: $100–150.

## Band-list mapping

| Material | Position | Why |
|---|---|---|
| Decapitated, Converge, DDD heavy, Painkiller Priest, Avantasia rhythm | Bridge (JB) | Hot-rodded mid-forward |
| Misfits/Green Day, Kvelertak rhythm | Neck (Phat Cat) | P90 territory, noiseless at gain |
| Avantasia cleans, melodic leads | Neck (Phat Cat) | Glassy, vocal |
| Hybrid | Middle | JB punch + P90 sparkle — a distinct third voice |

## Trade-offs accepted

1. **Output mismatch** (16.6 vs 9.74 kΩ): managed via independent volumes, pickup heights (Phat Cat higher, JB lower), and the treble bleeds preserving tone while balancing.
2. **Middle position is a wildcard** — humbucker + HB-sized P90 blend is a unique voice, treated as a feature.
3. **Assumes active toggle use** mid-song — confirmed part of the performance workflow.

## What NOT to do

- ❌ Pickups and harness in separate visits (double labor)
- ❌ Transplant ProBucker covers onto the JB (risky, kills stock-pickup resale)
- ❌ Regular non-Silencer Phat Cat (hum at high gain is real)
- ❌ EMG ALX (complex active install, Bodom-specific voicing)
- ❌ Brass pickup covers (eddy currents dampen tone)

## Phase 3+ parking lot — one mod at a time, after the simple build settles

Philosophy: build the simple harness, play for weeks, then pick ONE. Each is a 1–2 hour focused project. Suggested order: 3 → 1 → 2 → 4/5.

1. **Series middle with tame circuit ("Pike doom mode") ⭐⭐** — middle position hardwired to series-wired pickups through a tame circuit (2× 470K divider + 0.0047 µF high-cut, ~$2): toggle to middle = instant mid-forward doom voicing, BE-10 off. Recommended approach: always-tamed series via the toggle's extra pole. Trade-offs: loses standard parallel middle; interaction with the Silencer's hum-cancelling unverified until built; verify polarity at install; socket the tame components to tune values.
2. **Out-of-phase middle, bass-preserved (modified Peter Green)** — OOP with a ~0.001 µF cap keeping low end intact: cocked-wah mids/highs, normal bass. Push-pull on neck tone, ~$15–16. Specialty cut-through voice ("Greeny" / Brian May lineage).
3. **Coil-split the JB** — push-pull on JB volume (~$15); split mode ≈10–12 kΩ effective, brighter/Tele-ish, better middle-position balance with the Phat Cat. Trade-offs: thinner than a true single coil, hum when split. **Most useful first mod.**
4. **Per-pickup pot values** — e.g. Phat Cat volume 550K–1M to open it up, or JB 470K to tame; subtle, commit-at-build.
5. **Treble-bleed value tuning** — Phase 1 locks Kinman 0.001 µF + 150K series; alternatives (560 pF + 150K tighter; 0.0022 µF + 220K gentler) are $1–2 swaps if roll-back proves too bright/dark.
6. **Series/parallel switch for the JB alone** — subtler than a split, stays humbucker-voiced, no added hum. Verdict: split (mod 3) fits the band list better.

**Rejected (documented so they don't get re-litigated):** untamed series middle (loud/harsh novelty) · resistor-only tame (needless darkening) · basic OOP (thin/nasal) · multi-pole switch routing (overkill, hard to debug) · greasebucket on middle (marginal) · volume-controlled phase shift (unpredictable) · EMG ALX.

## Alternative bridge-only options (reference, if the plan ever scales back)

Black Winter (modern metal, tight) · Nazgûl (tighter still, low tunings) · EMG 81 (compressed active classic) · EMG Richie Faulkner Falcons (Painkiller-specific, $$) · Dimebucker (scooped Dime) · Hades Gates (hot vintage rock).
