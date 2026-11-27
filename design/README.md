# Design & Game Architecture Specifications

This directory contains the core game design documentation and asset manifestation schemas for **India Atlas: Minimalist Cartography & Distance Guessing Game**.

---

## Files Overview

### 1. `game_design_document.json`
The authoritative Game Design Document (GDD) adhering to interactive trivia and cartographic simulation standards:
- **Game Title**: India Atlas
- **Genre**: Trivia / Educational Geography / Distance Cartography
- **Player Mode**: Single Player
- **Art Style**: `modern-vector` with a strict 3-color minimalist palette:
  - Base Alabaster (`#F6F4EF`)
  - Deep Charcoal Slate Ink (`#1E293B`)
  - Mineral Teal Accent (`#1E7F74`)
- **Supported Orientations**: Landscape & Portrait (responsive viewport)
- **Input Methods**:
  - Touch Drag / Mouse Drag across a continuous 0–6000 km slidebar
  - Synchronized numeric input field for direct typing
  - Keyboard Arrow controls (`←` / `→` for 10 km steps, `Shift + Arrow` for 100 km steps)
  - `Enter` confirmation for estimate submission and progression
  - Dedicated virtual step buttons for touch / mobile viewports
- **Winning / Scoring Mechanics**:
  - 5 to 10 dynamically generated unique city pairs per quiz round.
  - Haversine geodesic distance calculation between real geographic coordinates.
  - 1000-point rating scale per question, with a 90% accuracy threshold awarding maximum precision points and celebratory particle bursts.

---

### 2. `asset_manifest.json`
Catalogues all audio and graphical asset specifications, prompts, chroma-key flags, and aspect ratios:
- **`city_pin_marker`**: High-contrast mineral teal teardrop location pin with ivory center core.
- **`bgm_cartography`**: 86 BPM instrumental theme featuring wooden marimba arpeggios, felt piano, and ambient pads.
- **`atlas_backdrop`**: Low-contrast midnight-slate cartographic chart with subtle bathymetric contours.
- **`compass_rose_icon`**: Geometric 4-point directional compass HUD rose.
