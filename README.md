# 🕳 3D Supermassive Black Hole Simulator (WebGL2)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0A84FF?style=flat-square&logo=github)](https://kenzohikari.github.io/3d-black-hole-simulator/) ![Three.js](https://img.shields.io/badge/Three.js-v0.187.0-111827?style=flat-square&logo=threedotjs&logoColor=white) ![WebGL2](https://img.shields.io/badge/WebGL2-GLSL%20ES%203.00%20%2B%20RGSS-0284C7?style=flat-square&logo=webgl&logoColor=white) ![Zero Build](https://img.shields.io/badge/Zero--Build-Single%20HTML-6366F1?style=flat-square&logo=html5&logoColor=white) ![UI](https://img.shields.io/badge/UI-Tailwind%20Glass%20HUD-0EA5E9?style=flat-square&logo=tailwindcss&logoColor=white) ![Language](https://img.shields.io/badge/Language-EN%20%2F%20ID-10B981?style=flat-square)

![Sagittarius A* 3D Relativistic Simulation Preview](assets/sgr_a.png)

A zero-build single-file HTML/WebGL2 simulator for exploring rotating Kerr supermassive black holes in real time. The engine pairs a real-time spin-coupled GLSL ES 3.00 geodesic raymarcher with exact analytical Kerr metric telemetry, 3D spacetime geometry overlays, and eight presets (seven observationally grounded astrophysical SMBHs plus the cinematic Gargantua profile).

> 🌐 **Live Demo (GitHub Pages):**
>
> 🚀 **[Launch Simulator Live](https://kenzohikari.github.io/3d-black-hole-simulator/)** *(runs directly in any WebGL2-capable browser with no installation required)*
>
> 🪞 **Mirror (Vercel):** [3d-black-hole-simulator.vercel.app](https://3d-black-hole-simulator.vercel.app)

---

## 🌌 Astrophysical & Cinematic Presets

| Key | Object | Mass (`M☉`) | Default Spin (`a*`) | Accretion Regime / Profile | Distance |
| --- | --- | --- | --- | --- | --- |
| `1` | **Sagittarius A*** | `4.30 × 10⁶` (`log10 = 6.633`) | `+0.80` | RIAF / ADAF (`230 GHz`) | `27,000 ly` |
| `2` | **Centaurus A** | `5.5 × 10⁷` (`log10 = 7.740`) | `+0.80` | RIAF + Limb-Brightened Jet | `12.4 Mly` |
| `3` | **M87* (Pōwehi)** | `6.5 × 10⁹` (`log10 = 9.813`) | `+0.80` | RIAF / MAD + Jet | `54.8 Mly` |
| `4` | **TON 618** | `4.07 × 10¹⁰` (`log10 = 10.610`) | `+0.80` | Quasar Thin Disk (Blue-White UV/Optical) | `10.4 Gly (z=2.22)` |
| `5` | **Phoenix A*** | `2.0 × 10¹⁰` (`log10 = 10.301`) | `+0.80` | UMBH / RIAF + Jet | `5.8 Gly (z=0.60)` |
| `6` | **Andromeda (`M31*`)** | `1.4 × 10⁸` (`log10 = 8.146`) | `+0.80` | Quiescent RIAF / ADAF | `2.54 Mly` |
| `7` | **OJ 287** *(Primary)* | `1.83 × 10¹⁰` (`log10 = 10.262`) | `+0.80` | Active Blazar / Optical-UV Bump (Single-Kerr View) | `3.5 Gly (z=0.31)` |
| `8` | **Gargantua** *(Interstellar)* | `1.0 × 10⁸` (`log10 = 8.000`) | `+0.55` | Fictional DNGR Cinematic (`22°` Tilt) | `~10 Gly (Fictional)` |

*Note: Polar relativistic jets default to `OFF` across all eight presets so the lensed accretion flow and photon ring remain unobstructed on first load. Default `a*` values (`+0.80` for real SMBHs; `+0.55` for Gargantua matching the film's moderate-spin visual render with a visible photon ring) represent illustrative model parameters, and OJ 287 renders only the primary Kerr black hole without a secondary companion. The Phoenix A* and OJ 287 primary masses are model-dependent estimates that remain debated in the literature, so treat those two presets as order-of-magnitude profiles rather than settled measurements. Switching presets updates physical parameters while preserving your current camera angle and display toggles; press `Reset` to restore the preset's full defaults, including framing, tilt, and every display toggle, so a reset always lands on the same known state.*

---

## ✨ Key Features

### 📐 Signed Kerr Metric & Live Telemetry

- **Exact CODATA & IAU 2015 Constants:** Uses `GM☉ = 1.3271244 × 10²⁰ m³ s⁻²` and `c = 299,792,458 m s⁻¹` across a continuous signed Kerr spin range from `-0.998` (retrograde) to `+0.998` (prograde). The disk axis and orbit direction stay fixed: a negative `a*` means the black hole spins retrograde relative to the disk, not that the disk flips direction.

- **Real-Time Metric Readouts:** Computes the Schwarzschild radius (`R_s = 2r_g`), Kerr outer event horizon (`r_+`), equatorial photon orbit (`r_ph`, spanning `1.0` to `4.0 r_g`), Bardeen-Press-Teukolsky ISCO (`r_ISCO`), and Novikov-Thorne radiative efficiency (`eta_NT`). HUD labels keep the model honest: efficiency is tagged as the NT model, and the temperature readout uses `T_e` for RIAF presets and `T_eff` for thin-disk presets.

### 🔦 Custom GLSL ES 3.00 Relativistic Raymarching

- **Spin-Coupled Verlet Geodesic Integrator:** Traces photon paths with an effective-potential approximation and moderate Kerr D-shape shadow coupling (`0.30 * uSpin * spinAlign`) aligned consistently with the 3D jet axis and metric contours, complementing the exact analytical Kerr metric readouts.

- **Winding-Free Accretion Disk & Photon Sub-Ring:** Resolves equatorial `y = 0` disk intersections with a C1-continuous Verlet sub-step and interpolated ray velocity (`diskVel`) to eliminate step-boundary creases, using winding-free dual-band orbital filaments (staying clean and crisp even at `2.0×-3.0×` simulation speed), smooth outer radial tapering, and a softened inner photon sub-ring (`rCrit * 1.008`) properly occluded by the foreground disk.

- **Doppler Beaming & Polar Jets:** Switch between **Cinematic (DNGR)** (mild Doppler attenuation matching *Interstellar*) and **Relativistic `g³·⁵`** Doppler brightness profiles, and toggle optional collimated polar relativistic jets with an adjustable power fader.

- **Cube-Face UV Lensed Starfield:** Renders a three-layer pinpoint starfield and galactic dust band using cube-face UV coordinates to eliminate voxel artifacts.

### 🧭 3D Metric Overlays, Ergosphere & Relativistic Experiments

- **Horizon & Critical Orbit Contours:** Toggleable 3D line overlays showing the event horizon, photon sphere, and ISCO boundaries directly around the raymarched shadow, with a legend that follows the active EN/ID language.

- **3D Kerr Ergosphere & Frame-Dragging:** Toggleable Boyer-Lindquist static-limit wireframe (`r_ergo(theta)`) paired with an inner `r_+` reference sphere and 52 instanced Lense-Thirring plasma flow particles driven by signed Kerr spin `a*`.

- **3D Geodesic Photon Rays (`G`):** Toggleable 3D trajectory visualizer plotting 6 reference photon paths plus 1 interactive ray with a moving photon pulse, `Impact Parameter (b)` slider (`1.0-11.0 r_g`), and fate readout (`Captured`, `Photon Ring`, or `Deflected`), using the same spin-coupled effective-potential approximation as the GPU raymarcher.

- **Interactive Test Star / Probe (`P`):** Launches an infalling test star showing gravitational redshift, coordinate time dilation (proper time `tau` halts when frozen at the horizon), dynamic Hills Limit behavior (`TDE Spaghettification` on smaller SMBHs vs `Direct Capture` above the Hills limit), and a floating telemetry card.

- **Orbiting Clumps & Plasma Knots:** Instanced plasma clumps and orbiting test matter scaled to local gravitational radii (`r_g`).

- **Flamm's Paraboloid:** Toggleable 3D wireframe overlay illustrating the static Schwarzschild equatorial spatial curvature slice (`a* = 0`, `r >= R_s`) at constant coordinate time.

### ⚡ WebGL2 Pipeline, EHT Mode, Anti-Aliasing & Power Management

- **EHT `230 GHz` Observation Mode (`E`):** Toggleable 2-pass separable 13-tap Gaussian beam convolution (`ShaderPass`) with an `afmhot` false-color colormap (off by default, captured by the built-in screenshot and video recorder). Illustrates beam-convolved resolution relative to shadow scale rather than full Fourier `u-v` interferometric reconstruction.

- **Photon-Shell-Aware 5-Sample RGSS:** Runs a single call-site 5-sample rotated-grid supersampling loop with Karis perceptual tone-space averaging triggered adaptively along shadow edges, photon rings (`-0.998` through `+0.998`), and steep brightness gradients, keeping thin inner rings smooth on both desktop and mobile screens.

- **Adaptive AA & Pixel Budgets:** The AA badge always reports the mode that is actually active (`RGSS`, `SMAA`, `MSAA`, or `SSAA 2x`). Desktop Chromium and Safari use MSAA up to `4x` without stacking SMAA on top; `SSAA 2x` is restricted to true desktop Chromium and guarded on the click, badge, pipeline rebuild, and init paths. Firefox and mobile desktop-site viewports use `SMAAPass`, while true mobile relies on the shader RGSS pass. Pixel budgets cap the raymarch load at about 3.7 million pixels on desktop, 1.15 million on mobile, and 900 thousand in mobile desktop-site viewports.

- **Mobile Dynamic Resolution:** On mobile devices, render scale adapts between `0.6` and `1.0` of the pixel budget, stepping down under sustained load and back up when there is headroom. Scale changes are applied before rendering, and toggling the FPS cap resets the frame-time judgement, so neither path presents a blank flicker frame.

- **Per-Preset Bloom Exposure:** Each preset carries its own `UnrealBloomPass` strength/radius/threshold profile (strength `0.070-0.125`, threshold `1.60-1.90`), so the quiescent M31* stays restrained, TON 618 glows tighter and hotter, and Gargantua keeps the widest cinematic halo. This maps a compressed relative-luminosity scale for display; it is an exposure model, not measured flux.

- **Frame Pacing, Perf Pill & Idle Sleep:** The `60 FPS` power-saver cap uses a deadline accumulator, so 90Hz and 120Hz displays average exactly 60 FPS instead of dropping to half their refresh rate. A perf pill shows live FPS, frame interval in ms, and a `CAP` marker on mobile, desktop-site, and narrow desktop windows. Shaders compile asynchronously via `renderer.compileAsync` behind a startup loader overlay, and the loop drops to `0 FPS` idle sleep whenever the simulation is paused or the browser tab is hidden.

### 🎛 Camera Controls, Auto-Tour, Audio, Screenshot, Video Recorder & HUD

- **Camera Dock, 3-Way Tilt (`T`) & Auto-Tour (`A`):** Includes four quick elevation angles (**Equator 3.8°**, **Elevation 17°**, **Oblique 45°**, **Polar 85°**), hold-to-zoom **Zoom In / Zoom Out** buttons, spring-bounce recentering (`R`), a 3-state **22° Camera Tilt** cycle (`0°` / `+22°` Right / `-22°` Left), a 4-mode **Cinematic Auto-Tour** (`Sweep`, `Dive`, `Ring`, and Ranger-style `Assist` slingshot with spherical interpolation and auto-yield on manual input), an expandable mobile Speed Dial FAB, and responsive portrait FOV scaling. The 17° preset is camera elevation above the disk plane, kept distinct from the observed jet-axis angles quoted for M87* and Sagittarius A*.

- **Web Audio Spacetime Sonification (`M`):** Procedural Web Audio API synthesis (muted by default, zero external audio assets) mapping black hole mass, spin, disk/jet activity, and camera proximity into a subtle sub-bass drone and filtered plasma shimmer, fading out automatically on pause or tab hide (audio is not muxed into `REC` video exports). A saved audio preference is honored, but the `AudioContext` is only created after the first user gesture so browsers do not block it.

- **Built-In PNG Screenshot (`S`):** The **Foto** button (or `S` key) exports the full WebGL canvas as a PNG without the HTML HUD, including current post-processing and EHT mode, with a `smbh-<preset>-<width>x<height>-<YYYYMMDD-HHMMSS>.png` filename. Capture happens inside the render loop right after compositing, so it stays reliable with `preserveDrawingBuffer` off. Export resolution follows the live canvas size and pixel-ratio budget, which makes it handy for clean wallpapers.

- **Built-In Canvas Video Recorder (`REC`):** Uses hardware-friendly WebCodecs (`VideoEncoder` + `VideoFrame`) with lazy-loaded `mp4-muxer` (`fastStart: 'in-memory'`) and automatic `MediaRecorder` fallback to export standard MP4 recordings (or WebM via fallback when MP4 encoding is unavailable) in **Full Screen**, **16:9 (`1920×1080`)**, or **9:16 (`1080×1920`)** at `30` or `60 FPS`, complete with local `YYYYMMDD-HHMMSS` timestamped filenames and live crop guides. Starting and error states clean up centrally, so a failed encode cannot leave the recorder stuck.

- **Clear Obsidian Crystal Glass UI & Ergonomic Sliders:** Uses pitch-black clear obsidian glass (`backdrop-filter: blur(18px) saturate(185%)`) with pure frosted crystal-white active highlights, spring-animated modals and popovers, custom SVG header emblems tailored to each SMBH preset, a collapsible inspector panel that adapts into a mobile bottom sheet below `1024 px`, distraction-free Zen Mode (`H`), magnetic snap detents (`0.000` Spin and `1.0×` rates), `−` / `+` fine-step buttons, clickable spin ticks, and double-tap/double-click single-slider reset. On true mobile, the top navigation row spreads edge to edge in line with the title pill, with a compact shrink step so it still fits 320px-wide screens.

- **Bilingual Support & Local Persistence:** Instant **EN / ID** language switching stored synchronously in `localStorage`, paired with automatic simulation state persistence in IndexedDB (`SMBH_RelativisticLab_DB`). Saved state is validated and clamped before use, interaction before loading finishes wins over stale state, and a blocked or locked database falls back to defaults instead of hanging startup.

---

## ⌨ Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / Pause simulation (enters `0 FPS` idle sleep when paused) |
| `F` | Toggle Fullscreen viewport |
| `C` | Toggle Simulation Controls panel |
| `H` | Toggle Zen Mode (hide / show HUD overlays) |
| `T` | Cycle cinematic camera tilt (`0°` / `+22°` Right / `-22°` Left) |
| `R` | Recenter camera with spring-bounce animation |
| `+` / `-` | Zoom In / Zoom Out |
| `J` | Toggle Polar Relativistic Jet |
| `E` | Toggle EHT `230 GHz` Observation Mode |
| `P` | Drop Test Star / Probe (TDE / Redshift) |
| `G` | Toggle 3D Geodesic Photon Rays |
| `M` | Toggle Web Audio Spacetime Sonification |
| `A` | Toggle Cinematic Camera Auto-Tour |
| `S` | Save PNG screenshot (full canvas, no HUD) |
| `1` - `8` | Switch SMBH preset (`Sgr A*`, `Cen A`, `M87*`, `TON 618`, `Phoenix A*`, `M31*`, `OJ 287`, `Gargantua`) |

*Holding a key does not strobe toggles (zoom keys may repeat), and `Space` / `Enter` on a focused button, checkbox, or select keeps its native action.*

---

## 🚀 Running Locally

Because the app loads **Three.js `0.187.0`** via ES Module `importmap` (`esm.sh`) and Tailwind CSS via CDN, no build step or package installation is needed:

1. Download or clone this repository.

2. Serve the directory over HTTP (required for ES Modules and IndexedDB):

   ```
   npx serve .

   # or

   python -m http.server 8000
   ```

3. Open `http://localhost:8000/index.html` in any WebGL2-capable browser (Chrome, Edge, Firefox, or Safari).

---

## Support

If you enjoy this simulator and want to support future improvements, you can buy me a coffee here:

- **Saweria (Indonesia, QRIS / e-Wallet):** https://saweria.co/ghifadhil
- **Ko-fi (Global, Card / PayPal):** https://ko-fi.com/ghifadhil

---

## 🛠 Tech Stack & References

- **Rendering & Video:** WebGL2, Three.js (`v0.187.0`), `EffectComposer`, `RenderPass`, `SSAARenderPass`, `SMAAPass`, `UnrealBloomPass`, `OutputPass`, `ShaderPass`, custom GLSL ES 3.00 shaders, Web Audio API, WebCodecs (`VideoEncoder`), and `mp4-muxer` (`v5.1.3`).

- **UI & Storage:** Tailwind CSS CDN, clear obsidian crystal glass styling with frosted-white accents, `localStorage` (`smbh_lang`), and IndexedDB (`SMBH_RelativisticLab_DB`).

- **Scientific References:**

  - Bardeen, J. M., Press, W. H., & Teukolsky, S. A. (1972): Kerr ISCO & circular orbit equations.

  - Novikov, I. D., & Thorne, K. S. (1973): Radiative accretion efficiency `eta(a*)`.

  - James, O., von Tunzelmann, E., Franklin, P., & Thorne, K. S. (2015): Double Negative Gravitational Renderer (DNGR) for *Interstellar*'s Gargantua.

  - Event Horizon Telescope Collaboration (2019, 2021, 2022, 2024): `M87*`, `Centaurus A`, and `Sagittarius A*` observational parameters.

  - GRAVITY Collaboration (2023): `Sagittarius A*` mass (`4.297 × 10⁶ M☉`).

  - Ge, X. et al. (2019), Brockamp, M. et al. (2016), & King, A. (2016): `TON 618` and `Phoenix A*` mass estimates and thin-disk fragmentation limits.

  - Bender, R. et al. (2005), Valtonen, M. J. et al. (2016), & Komossa, S. et al. (2023): `M31*` mass and `OJ 287` primary mass models.
