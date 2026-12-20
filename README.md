# Kakuremino — Narrative Observatory v0

Interactive spatial view of the state ledger for long-horizon generative AI film production testing.

**Test Beat 1: "The Threshold"**  
A view of the master state ledger (source of truth lives in the Kakuremino Drive folder).

Created by Stonekaiju & Luma, with assistance from ChatGPT.

## Overview

This single-file HTML application visualizes the narrative state machine for a key sequence in the Kakuremino project. It maps:

- Physical zones (wet storm path, sill, dry hall, sanctum, etc.)
- Actors (deserter at the threshold, blind tengu on the roof beam)
- Armour pieces and their positions
- Light and shadow geometry
- Acoustic events (masked steps vs. the decisive clank)
- Belief states and audience understanding
- Claim tracking with classes (C computed, K constrained, I interpreted) and status (A agreed, P proposed)

Navigate the 9 beats (T0–T8) with the slider, buttons, or arrow keys. Toggle layers for sound, light & shadow, and different belief perspectives. Switch the light source to observe shadow direction diagnostics.

## Usage

1. Open `index.html` in any modern browser.
2. Use the controls at the bottom to step through beats.
3. Toggle layers and the light source to explore different aspects of the state.
4. The side panel shows the current beat’s render requirements, audience understanding goals, and which claims are active/changing.

This is a pure client-side view. No build step or dependencies required.

## Purpose

Supports testing of long-horizon consistency in generative AI filmmaking by making the abstract state ledger concrete, spatial, and inspectable. Particularly useful for verifying:

- Geometry and lighting constraints
- Acoustic masking and misdirection
- Concealment / visibility per observer
- Belief divergence between characters and audience

## Next steps (v1 ideas)

- External JSON loading for the ledger
- Smooth transitions between beats
- More data-driven rendering for additional sequences
- Export of current state snapshot

---

*This page is a view; the master ledger lives in the Kakuremino Drive folder.*
