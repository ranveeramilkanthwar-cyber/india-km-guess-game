# Utilities & Shared Helpers

This directory contains utility modules, Web Audio synthesis engines, canvas helpers, and platform integrations for **India Atlas**.

---

## Modules

### 1. `BackgroundMusic.tsx`
Production-grade background music playback engine built with the **Web Audio API**:
- **Automatic Silence Trimming**: Scans audio buffers for encoder priming silence and trailing padding, aligning cuts to zero-crossings to eliminate DC offset click transients.
- **Sample-Accurate Looping**: Synthesizes an equal-power sinusoidal crossfade (`sin²(x) + cos²(x) = 1.0`) directly into an `AudioBufferSourceNode.loop` buffer, preventing timer drift or audible seams.
- **De-zippering Volume Filter**: Applies exponential gain smoothing (`setTargetAtTime` with a 15ms time constant) to prevent audio artifacts during slider interactions.
- **Browser Autoplay Compliance**: Intercepts first user interactions (`pointerdown`, `keydown`, `touchstart`) to kickstart suspended audio contexts with silent buffer playback on mobile and iOS Safari.
- **HTML5 `<audio>` Fallback**: Gracefully degrades to native `<audio>` if Web Audio or CORS fetch is restricted.

### 2. `helper.tsx`
Comprehensive 2D canvas, sound effects, and UI helper suite:
- **Sound Effects Synthesizer (`gameAudio`)**: Real-time Web Audio sound synthesis for clicks, confirmation chimes, coin pickups, error buzzes, and fanfare without requiring external SFX audio files.
- **Fixed Stepper (`createFixedStepper`)**: Deterministic fixed-timestep game accumulator for 60 FPS animation.
- **Asset Loader (`useAssets`)**: Asynchronous multi-asset image preloader with error recovery.
- **Input Rover & Overlays**: Focus navigation and accessible modals for menus, pause, how-to-play, and game-over screens.

### 3. `usePlayground.ts` & `playground-fake.ts`
Integration layer for Google Play / host game lifecycle RPCs:
- Buffers game lifecycle events (`startGame`, `scoreUpdated`, `levelComplete`, `gameOver`).
- Local fake SDK emulation for standalone browser runs.

### 4. `index.ts`
Barrel export providing clean access to all utilities and types.
