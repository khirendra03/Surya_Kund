# Surya Kund — Architectural Solar & Water Pavilion

An interactive **Three.js (r186)** 3D architectural stepwell and solar pavilion experience featuring custom GLSL shaders, procedural PBR stonework, interactive raycast water ripples, volumetric oculus sun shafts, and an editorial glassmorphic HUD driven by Physical spring motion choreography.

---

## Highlights

- **Zero-Asset Procedural Architecture**: Stepped ashlar sandstone basin (*kund*), four corner *chhatris*, descending ritual stairways, west causeway bridge, fluted travertine colonnade, perforated bronze solar oculus canopy, and a gimbal-mounted brass astrolabe.
- **Custom GLSL Shader Suite**:
  - **Atmospheric Sky Dome**: Rayleigh/Mie solar scattering, dynamic horizon glow, and solar disc calibrated to live solar elevation.
  - **Interactive Water Basin**: Multi-wave analytical surface normals, Schlick Fresnel reflections, crisp solar specular glints, and an 8-slot ring buffer for click/tap raycast ripples.
  - **Volumetric Oculus Shafts & Dust Motes**: Additive-blended light beams aligned dynamically with the sun vector, paired with 340 floating dust particles.
  - **Submerged Sandstone Caustics (`onBeforeCompile`)**: Extends `MeshStandardMaterial` with a capillary wet shoreline darkening band and animated underwater caustic interference patterns.
- **Post-Processing Pipeline**: MSAA `EffectComposer` with `RenderPass`, toggleable `UnrealBloomPass`, `OutputPass`, `ACESFilmicToneMapping`, and `PCFShadowMap`.
- **Editorial HUD & Motion Choreography**: Built with a locked 3-curve Physical spring palette (`--spring-snappy`, `--spring-smooth`, `--ease-snap`), `prefers-reduced-motion` support, live telemetry readout, and Cinema Mode.

---

## Controls & Shortcuts

| Input | Action |
| :--- | :--- |
| **Left-Drag / One-Finger Drag** | Orbit camera around the stepwell |
| **Right-Drag / Two-Finger Drag** | Pan camera target |
| **Scroll / Pinch** | Zoom in and out (`4.2m` – `36m`) |
| **Click / Tap Water** | Spawn concentric physical water ripples |
| **Solar Elevation Slider** | Scrub sun altitude (`6°` Amber Dawn to `78°` Zenith Noon) |
| **`1` – `4` Keys** | Switch camera presets (*Overview*, *Stepwell Basin*, *Oculus Shafts*, *Astrolabe*) |
| **`H` Key** | Toggle Cinema Mode (hide/show HUD overlay) |

---

## Quick Start

Because `index.html` loads Three.js r186 via native ES Module import maps (`cdn.jsdelivr.net`), serve the folder over any local HTTP server:

```bash
# Option 1: Python built-in server
python3 -m http.server 8080

# Option 2: Node / npx serve
npx serve .
```

Then open `http://localhost:8080` in any WebGL 2-capable browser.

---

## Deploying to GitHub Pages

1. Push all files (`index.html`, `README.md`, `package.json`, `LICENSE`, `.gitignore`) to your GitHub repository.
2. Open **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your live 3D pavilion will be published at `https://<username>.github.io/<repo-name>/`.

---

## Project Structure

```text
surya-kund-pavilion/
├── index.html      # Self-contained Three.js r186 scene, GLSL shaders, and HUD
├── README.md       # Documentation, controls, and GitHub Pages guide
├── package.json    # Optional local dev/preview scripts
├── LICENSE         # MIT License
└── .gitignore      # Standard OS, editor, and Node ignore rules
```

---

## License

MIT © 2026 Khirendra Patel
