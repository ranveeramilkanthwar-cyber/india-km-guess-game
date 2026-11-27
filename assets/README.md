# Assets Directory

This directory stores all production audio tracks and vector graphics utilized by **India Atlas**.

---

## Directory Structure

```
assets/
├── audio/
│   └── bgm_cartography.mp3      # Continuous ambient cartography discovery theme
└── images/
    ├── atlas_backdrop.png       # 16:9 cartographic texture backdrop
    ├── city_pin_marker.png      # Vector location pin for target cities
    └── compass_rose_icon.png    # Minimalist 4-point directional compass rose
```

---

## Asset Details

### Audio (`assets/audio/`)
- **`bgm_cartography.mp3`**
  - **Type**: Instrumental ambient theme (86 BPM, C Major)
  - **Instrumentation**: Felt piano chords, warm synth pads, marimba arpeggios, subtle brushed shaker.
  - **Engine Integration**: Processed by `utils/BackgroundMusic.tsx` using the Web Audio API. Leading MP3 encoder priming delays and trailing dead air are automatically trimmed, with an equal-power crossfade applied for seamless, gap-free looping.

### Images (`assets/images/`)
- **`atlas_backdrop.png`** (1376 × 768 px, 16:9)
  - Subtle bathymetric contour textures and nautical grid markings.
- **`city_pin_marker.png`** (394 × 618 px)
  - High-precision cartographic teardrop pin for highlighting City A and City B.
- **`compass_rose_icon.png`** (588 × 588 px, 1:1)
  - Symmetrical geometric directional indicator displayed in the map HUD.
