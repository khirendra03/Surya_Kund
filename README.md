# Surya Kund v2.0 — Architectural Solar & Water Pavilion

An interactive **Three.js (r186)** 3D architectural stepwell and solar pavilion featuring custom GLSL shaders, planar water reflections, ripple-coupled underwater caustics, mandala gobo sun shafts, eye-level `WASD` walkthrough navigation, and procedural Web Audio chimes.

---

## What's New in v2.0

- **Planar Water Reflections & Depth Absorption**: A half-resolution mirrored scene pass renders live reflections of the travertine columns, corner *chhatris*, and glowing shrine lamps across the rippled basin, while depth-modulated water opacity reveals the submerged sandstone steps.
- **Mandala Gobo Sun Shafts & Surface Clipping**: The volumetric light shafts project the 8-spoke, 2-ring oculus mandala pattern onto the sun-perpendicular beam cross-section and clip cleanly at the water plane and pavilion floor.
- **Ripple-Coupled Underwater Caustics**: Click/tap water ripples propagate into the sandstone material shader (`onBeforeCompile`), dynamically lensing caustic light rings on the submerged steps directly beneath each expanding wave.
- **Procedural Cirrus Clouds & Twilight Stars**: The sky dome renders sunlit FBM cirrus wisps across the upper hemisphere and fades in zenith stars as the solar arc drops toward `6°` Amber Dawn/Twilight.
- **Expanded Stepwell & Sanctuary Architecture**: Adds twin lateral zig-zag stepwell stairways (`InstancedMesh`), pierced diamond *jali* balustrades along the west causeway bridge, eight carved basalt-and-travertine shrine niches with flickering brass *diya* oil lamps, a surrounding courtyard colonnade, and distant desert mesa ridges—with static stonework batched via `BufferGeometryUtils.mergeGeometries` and repeated elements instanced.
- **Guided Tour & Eye-Level Walkthrough Mode (`T` / `F` / `WASD`)**: Launch the 5-stop auto-advancing **Tour** (`T`) to glide through the courtyard, causeway, oculus, astrolabe, and stepwell terraces, or drop onto the west causeway promenade at eye height (`1.68m`) with collision constraints against columns, shrines, *chhatris*, and parapets.
- **3D Architectural Hotspot Pins & Web Audio Soundscape**: Interactive 3D-projected pins frame architectural landmarks with editorial notes, paired with optional synthesized water ambience and pentatonic bronze chimes.
- **Accurate Linear HDR Pipeline & WebGL Fallback**: Custom sky, water, shaft, and dust shaders output linear HDR cleanly into `EffectComposer` + `OutputPass`, with a graceful error state if WebGL cannot initialize.

---

## Controls & Shortcuts

| Input | Action |
| :--- | :--- |
| **Left-Drag / One-Finger Drag** | Orbit camera (or look around in Walk mode) |
| **Right-Drag / Two-Finger Drag** | Pan camera target |
| **Scroll / Pinch** | Zoom in and out (`3.8m` – `42m`) |
| **Click / Tap Water** | Spawn concentric physical water ripples + bronze harmonic chime |
| **Solar Elevation Slider + Play** | Scrub sun altitude (`6°` – `78°`) or toggle automatic time-lapse |
| **`1` – `4` Keys** | Switch camera presets (*Overview*, *Stepwell Basin*, *Oculus Shafts*, *Astrolabe*) |
| **`T` Key** | Start / stop the 5-stop Guided Tour |
| **`F` Key** | Toggle eye-level Walkthrough Mode (`W/A/S/D` or Arrow keys to move) |
| **`R` Key** | Reset camera to the Overview viewpoint |
| **`H` Key** | Toggle Cinema Mode (hide/show HUD overlay) |

---

## Quick Start

Serve the directory over any local HTTP server so the browser resolves the native ES Module import map (`three@0.186.0`):

```bash
# Option 1: Python built-in HTTP server
python3 -m http.server 8080

# Option 2: Node / npx serve
npx serve .
```

Open `http://localhost:8080` in any WebGL 2-capable desktop or mobile browser.

---

## Deploying to GitHub Pages

1. Push all repository files (`index.html`, `README.md`, `package.json`, `LICENSE`, `.gitignore`) to your GitHub repository.
2. Open **Settings → Pages** in your repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Your live v2.0 scene will be served at `https://<username>.github.io/<repo-name>/`.

---

## Project Structure

```text
surya-kund-pavilion/
├── index.html      # Self-contained Three.js r186 v2.0 scene, GLSL shaders, audio & HUD
├── README.md       # Feature guide, keyboard shortcuts, and GitHub Pages deployment
├── package.json    # Local development & preview scripts
├── LICENSE         # MIT License
└── .gitignore      # Standard OS, editor, and Node ignore rules
```

---

## License

MIT © 2026 Khirendra Patel
