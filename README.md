# Kakuremino — Narrative Observatory

Interactive spatial view of the state ledger for long-horizon generative AI film production testing.

**Current ledger: v0.6** (Test Beat 1: "The Threshold" + whole-film route)

A pure view — story state lives in `ledger.json` (master also in Drive). The page loads `ledger.json` and falls back to an embedded copy.

## Views

- **`index.html`** — original 2D SVG top-down observatory (Threshold detail + whole-film route trails).
- **`index3d.html`** — minimal 3D prototype (Three.js + OrbitControls). Same ledger, free camera for motion reference, sight lines, trails, and the same side-panel state.

## Features

- Ledger-driven geometry, actors, claims, light zones, storm/thunder timing
- Whole-film route positions (B1–B15) with trails
- Flash / shadow, belief overlays, sound paths (2D)
- 3D: orbit / zoom / pan camera, sight lines from deserter to targets + tengu, live camera position readout
- Mobile-friendly stacked layout
- Version display in header

## Usage

Open `index.html` or `index3d.html` (or the GitHub Pages / htmlpreview link).  

**3D controls:** drag to orbit, scroll to zoom, right-drag to pan, Reset camera button. Slider / arrows / prev-next for beats. Toggles for sight lines and trails.

Created by Stonekaiju & Luma.
