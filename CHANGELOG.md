# Changelog

## v2.41.1-theme-1 (2026-12-16)

### Compatibility & Stability
- **Antigravity 2.41.1 installer support** (`install.ps1`, `uninstall.ps1`, `patch/pixelTheme.js`):
  - Supported modern `titleBarOverlay: false` alongside legacy `titleBarOverlay: isMacOS()` in `dist/utils.js`.
  - Used `npx.cmd` fallback for `@electron/asar` extract/pack to avoid Windows PowerShell `ExecutionPolicy` blocks on `npx.ps1`.
  - Guarded `WINDOW_CONTROLS_JS` against duplicate caption buttons when `window.electronNative.customWindowControls` is enabled, and forwarded `options` to stock `loadingOverlay` fallback.

### Visual Fixes & Cleanups
- **Markdown Table Containment** (`kanagawa-theme/kanagawa.css`):
  - Eliminated horizontal breakout overflow on wide markdown tables inside response cards, added compact wrapping, sticky `thead` headers, smooth horizontal/vertical scrolling, theme-aware Dark/Light striping, and horizontal overflow containment for wide `.katex-display` math blocks.
- **Avatar Cleanup** (`kanagawa-theme/kanagawa.config.json`, `kanagawa-theme/profiles/*.json`):
  - Thoroughly removed default cat user/agent avatar assets and references across configs and profiles.

### New Features & Performance Optimizations
- **3-State GPU-Composited Composer Aura Rim** (`kanagawa-theme/kanagawa.css`, `kanagawa-theme/theme-builder.js`, `kanagawa-theme/studio.js`):
  - Added Idle (soft slow glide), Typing (smooth keystroke opacity pulse), and Working (vivid rotating aurora rim) states using compositor-only `transform` and `opacity`, auto-paused when hidden/blurred or under `prefers-reduced-motion`.
  - Added Studio toggle, spin speed (`0.4x–2.5x`), and separate Idle/Working brightness sliders.
- **Chat Reading Width Control** (`kanagawa-theme/theme-builder.js`, `kanagawa-theme/kanagawa.css`, `kanagawa-theme/studio.js`):
  - Added `surfaces.chatMaxWidth` with quick width presets (`Default`, `920px`, `1140px`, `Full`) and fine pixel slider (`560–1500px`).
- **Wallpaper Compression & Auto WebP** (`kanagawa-theme/assets/wallpapers/`, `kanagawa-theme/studio.js`):
  - Compressed bundled wallpapers from 17.60 MB down to 3.86 MB (-78.1%) in WebP and updated all config/profile references.
  - Added zero-dependency automatic Canvas/OffscreenCanvas WebP compression for dropped/pasted uploads in Theme Studio.
- **Smart Auto-Palette & Adaptive Bright-Wallpaper Glass** (`kanagawa-theme/theme-builder.js`, `kanagawa-theme/studio.js`):
  - Added `studio.autoPalette` and `studio.autoGlass` (both enabled by default) to automatically harmonize Dark, Light, and Composer palettes and dynamically darken/frost glass & scrim whenever a bright or vivid wallpaper is added or selected.
