# 🗺️ India Atlas — Distance Estimation & KM Guessing Game

[![Deploy to GitHub Pages](https://github.com/ranveeramilkanthwar-cyber/india-km-guess-game/actions/workflows/deploy.yml/badge.svg)](https://github.com/ranveeramilkanthwar-cyber/india-km-guess-game/actions/workflows/deploy.yml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Play%20Online-1E7F74?style=flat&logo=google-chrome)](https://ranveeramilkanthwar-cyber.github.io/india-km-guess-game/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=flat&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> An interactive, minimalist cartographic trivia game where players explore high-precision vector maps of India, estimating straight-line geodesic distances between cities across a 0–6000 km tactile slider.

---

## 🎮 Play Live
👉 **[Launch India Atlas on GitHub Pages](https://ranveeramilkanthwar-cyber.github.io/india-km-guess-game/)**

---

## 📸 Overview & Gameplay

```
+-----------------------------------------------------------------------------------+
|  [Q 1/7]  City A: Mumbai (MH)  <---- ? km ---->  City B: Kolkata (WB)   [Menu]    |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|                   /\                                                              |
|                  /  \   [New Delhi]                                               |
|                 /    \                                                            |
|               /        \               /\ [Guwahati]                              |
|             /            \            /  \                                        |
|      (A) [Mumbai]          \         /    \                                       |
|             \               (B) [Kolkata]                                         |
|              \              /                                                     |
|               \            /                                                      |
|                \          /                                                       |
|                 \  [BLR] /                                                        |
|                  \  \/  /                                                         |
|                   \    /                                                          |
|                    \  /                                                           |
|                     \/                                                            |
|                                                                                   |
+-----------------------------------------------------------------------------------+
|  [ -100 ] [ -10 ]  ===|============== [ 1,650 km ] ==============  [ +10 ] [ +100 ]|
|                    [ Submit Estimate / Confirm (Enter) ]                          |
+-----------------------------------------------------------------------------------+
```

---

## ✨ Key Features

- **Precision Cartography Engine**:
  - Full-resolution vector polygons for Indian sovereign borders, mainland coastline, and island archipelagos (Andaman & Nicobar, Lakshadweep).
  - Single-pass 1px hairline state and Union Territory borders with authentic regional boundaries.
  - Neighboring sovereign nations (Pakistan, Nepal, Bhutan, Bangladesh, Myanmar, Sri Lanka, China) rendered with differentiation.
  - Cartographic graticule overlay with 5° latitude and longitude grid lines.
- **Geodesic Distance Computation**:
  - Uses the **Haversine formula** to calculate exact great-circle distances in kilometers between real geographic coordinates:
    $$d = 2R \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta \lambda}{2}\right)}\right)$$
- **Scoring & Rating Mechanics**:
  - **1000-Point Rating**: Every question awards up to 1,000 points based on estimation accuracy.
  - **90% Precision Band**: Estimates with ≥90% accuracy award the maximum 1,000 precision rating, triggering celebratory multi-particle bursts around the target cities.
  - **Animated Sweep Reveal**: Upon submission, a straight-line animated beam sweeps across the map between City A and City B with geodesic readout badges.
- **Minimalist Tri-Color Cartographic Palette**:
  - **Alabaster Base** (`#F6F4EF`)
  - **Mineral Teal Accent** (`#1E7F74`)
  - **Deep Charcoal Slate Ink** (`#1E293B`)
- **Seamless Web Audio Engine**:
  - Custom audio manager (`BackgroundMusic.tsx`) utilizing native **Web Audio API**.
  - Trims MP3 encoder priming silence and trailing padding, aligning cuts to zero-crossings to eliminate DC offset click transients.
  - Equal-power sinusoidal crossfade (`sin²(x) + cos²(x) = 1.0`) for gapless, drift-free ambient music loops.
  - Real-time procedural audio synthesis for sound effects (clicks, confirmation chimes, victory fanfare, error buzzes).
- **Responsive Multi-Input Control**:
  - Mouse drag & touch drag across 0–6000 km scale.
  - Synchronized numeric input field.
  - Keyboard arrow navigation (`←`/`→` for 10 km, `Shift + Arrow` for 100 km).
  - Mobile virtual step buttons (`-100`, `-10`, `+10`, `+100`).
  - `Enter` key shortcut to submit estimates and advance rounds.

---

## 🕹️ Controls Guide

| Input Method | Action |
| :--- | :--- |
| **Mouse / Touch Drag** | Drag slider arrow across 0–6,000 km track |
| **Numeric Input Box** | Type distance directly in kilometers |
| **`←` / `→` Arrow Keys** | Step distance by **±10 km** |
| **`Shift` + `←` / `→`** | Step distance by **±100 km** |
| **`Enter` Key / Submit Button** | Submit estimate & reveal true distance |
| **`Escape` Key** | Open / close Game Menu & How-to-Play overlay |
| **Virtual Step Buttons** | Quick-step on mobile and touchscreens |

---

## 🏗️ Project Architecture

```
km-guess-game/
├── .github/
│   └── workflows/
│       └── deploy.yml              # CI/CD GitHub Pages deployment workflow
├── assets/                         # Production audio & graphical assets
│   ├── audio/
│   │   └── bgm_cartography.mp3     # Ambient cartographic discovery theme
│   ├── images/
│   │   ├── atlas_backdrop.png      # Cartographic chart backdrop
│   │   ├── city_pin_marker.png     # Vector location pin
│   │   └── compass_rose_icon.png   # Directional compass rose
│   └── README.md                   # Asset specifications & details
├── design/                         # Game design specifications
│   ├── asset_manifest.json         # Asset metadata, prompts, and aspect ratios
│   ├── game_design_document.json   # Authoritative Game Design Document (GDD)
│   └── README.md                   # Design documentation & mechanics overview
├── utils/                          # Core engine utilities & helpers
│   ├── BackgroundMusic.tsx         # Web Audio API seamless looping player
│   ├── helper.tsx                  # Canvas 2D math, procedural SFX & overlays
│   ├── playground-fake.ts          # Standalone environment emulator
│   ├── usePlayground.ts            # Host lifecycle RPC integration
│   ├── index.ts                    # Utility barrel exports
│   └── README.md                   # Utilities documentation
├── 8266512714147911952/            # Candidate asset generation source artifacts
├── App.tsx                         # Core React game loop, state machine & HUD
├── constants.ts                    # Color palettes, canvas dimensions & config
├── index.html                      # HTML5 entry point & Google Fonts loader
├── index.css                       # Tailwind CSS root stylesheet
├── index.tsx                       # React DOM mount point
├── indiaGeoData.ts                 # Vector coordinates for Indian states, borders & cities
├── tv.tsx                          # TV remote and D-pad spatial focus navigation
├── utils.ts                        # Barrel re-export and seeded PRNG math
├── tsconfig.json                   # TypeScript compiler configuration
├── vite.config.ts                  # Vite production bundler configuration
├── tailwind.config.js              # Tailwind styling configuration
├── postcss.config.js               # PostCSS build pipeline
├── package.json                    # Project dependencies & scripts
└── README.md                       # Main repository documentation
```

---

## 🚀 Local Development Setup

### Prerequisites
- **Node.js** (v18.0.0 or higher recommended)
- **npm** (v9.0.0 or higher)

### Installation
```bash
# Clone repository
git clone https://github.com/ranveeramilkanthwar-cyber/india-km-guess-game.git

# Navigate into project directory
cd india-km-guess-game

# Install dependencies
npm install
```

### Running Locally
```bash
# Start Vite development server
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

### Production Build
```bash
# Type-check and build production bundle
npm run build

# Preview production build locally
npm run preview
```

---

## 🚢 GitHub Pages Automated Deployment

This repository includes a production-grade GitHub Actions CI/CD workflow (`.github/workflows/deploy.yml`):
1. **Trigger**: Automatically builds on every push to the `main` branch.
2. **Build**: Compiles TypeScript, runs Tailwind CSS processing, bundles via Vite with relative assets (`./`), and generates static output in `dist/`.
3. **Deploy**: Uses `actions/deploy-pages@v4` to publish directly to GitHub Pages.

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).
Third-party font and asset notices are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
