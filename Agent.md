# Copilot Agent — Quantum Portfolio v5 Cinematic (Astro + Three.js)

## Objective
Ship a **cinematic, hero-grade** portfolio built on the existing repo, with:
- A **real 3D hero** (not a placeholder) that feels premium on mobile.
- A stable **design system** (themes fully apply, consistent typography).
- A **Playground v1.1** with quality toggles + **ms/frame budget meter**.
- Clean routing: **Blog list + Blog detail + Creative 404** with zero route collisions.
- Micro-interactions: cursor states, magnetic UI, tag shimmer.

## Hard Constraints
- Do **not** introduce a second theme system. Consolidate to **one** source of truth.
- Avoid breaking the current engine: `SceneManager`, `RendererSystem`, `PostFXPipeline`, `ThemeController`.
- No route collisions in `src/pages` (Astro will hard-error soon).
- All UI must be **mobile-first** and **fast** (frame-time budget matters more than FPS).

## Repo Reality (use these, don’t reinvent)
Key paths observed in this repo:
- Engine core:
  - `src/core/SceneManager.js` (boot + update loop + telemetry + `window.__V5__.setQuality`)
  - `src/core/RendererSystem.js` (DPR clamp)
  - `src/core/PostFXPipeline.js` (passes: chromatic/glitch/noise(grain)/crt/fxaa + flags)
  - `src/core/ThemeController.js` / `src/core/theme.client.js` (existing theme logic)
- Scenes:
  - `src/scenes/home/SceneHome.js`
  - `src/scenes/quantum/SceneQuantumCore.js`
  - `src/scenes/ring/SceneHoloRing.js`
  - `src/scenes/wire/SceneWireMesh.js`
- Pages:
  - `src/pages/index.astro`
  - `src/pages/blog/index.astro` + `src/pages/blog/[slug].astro`
  - `src/pages/playground/index.astro`
  - `src/pages/404.astro`
- Styles:
  - `src/styles/themes/*.css`, `src/styles/themes.css`, `src/styles/globals.css`, `src/styles/micro.css`, `src/styles/shell.css`
- Assets:
  - `public/assets/envmaps/*.hdr`
  - `public/assets/particles/*.png` + manifests
  - `public/assets/textures/*.png`

## Definition of Done (Acceptance Criteria)
### Routing / Pages
- `npm run dev` produces **no** router collision warnings.
- `/` loads (no console errors; canvas renders).
- `/blog` lists posts.
- `/blog/<slug>` renders a post (no `getStaticPaths` error; no SSR redirect loops).
- `/playground` loads and controls quality settings.
- `/404` is custom + themed.

### Theme System
- Theme toggle updates:
  - CSS theme tokens (background, text, accent)
  - 3D environment look (at least lighting/envmap selection or shader uniform)
- Theme persists across reloads.
- No “theme partially applied” artifacts.

### Playground v1.1
- Toggles exist:
  - PostFX master on/off
  - Pixel ratio clamp slider
  - Grain toggle
  - CRT toggle
  - Pass toggles: chromatic, glitch, fxaa
- Budget meter shows **ms/frame** and **fps** from engine telemetry in real time.
- Settings persist to localStorage and are re-applied on reload.
- Uses `window.__V5__.setQuality(q)` (already exposed in `SceneManager`).

### Hero Scene (Cinematic)
- Home scene is visually impressive:
  - Uses **existing assets** (HDR envmaps + particle textures).
  - Uses a composition that reads as “premium cinematic” on mobile:
    - A primary focal object (ring/torus or “quantum core”)
    - Secondary depth layers (soft particles / volumetric-ish planes)
    - Subtle parallax from pointer/tilt (mobile safe)
  - PostFX is disciplined (no over-glitch). Defaults should not exceed budget.

## Implementation Plan (ordered workstreams)

### 0) Repo Hygiene (must be first)
1. Ensure only one route per path:
   - If both `src/pages/X.astro` and `src/pages/X/index.astro` exist, keep `index.astro`, move the other to `src/pages/_ignored/`.
2. Move backup files out of routing:
   - `*.bak.*`, `*.legacy.*` -> `_ignored/` or keep under `.bak_*` dirs only.
3. Verify build after hygiene:
   - `npm run dev`
   - confirm no collision warnings

### 1) Theme System Consolidation
Goal: one consistent theme pipeline.
- Pick one mechanism:
  - Either `body.theme-<name>` classes OR a `data-theme="<name>"` attribute on `html`.
- Ensure all theme CSS uses the same selector, e.g.:
  - `body.theme-mythic { --bg: ... }`
- Ensure toggle writes to localStorage and applies class deterministically on first paint.
- Ensure 3D responds to theme:
  - Use `theme:change` event already emitted and apply:
    - envmap swap, or
    - light color/exposure, or
    - shader uniforms.

### 2) Cinematic Hero Scene Upgrade v1.2 (real 3D)
Implement in `src/scenes/home/SceneHome.js` and reuse:
- envmaps: `public/assets/envmaps/*.hdr`
- particle textures: `public/assets/particles/*.png`
- textures: `public/assets/textures/*.png`

Spec (minimum viable cinematic):
- Foreground: procedural torus/ring with animated shader-ish material (or standard material + subtle distortion).
- Mid-layer: instanced particles with soft sprites + depth fade.
- Background: subtle nebula plane or sky dome + envmap reflections.
- Motion:
  - Slow breathing rotation + minor noise wobble
  - Pointer parallax (desktop) + deviceorientation (mobile optional; must be throttled)
- Performance:
  - Keep draw calls low, prefer instancing.
  - Limit particle count on mobile; respect DPR clamp.

### 3) Playground v1.1 UI + Wiring
Implement:
- UI: `src/pages/playground/index.astro` + a client controller, ideally `src/core/playground_controls.client.js`.
- Wiring:
  - Use `window.__V5__.setQuality(q)` (already exists)
  - Use `window.__V5__.manager.telemetry.ms` and `.fps` for budget meter
  - Never call `post.setGrain(...)` style functions that don’t exist—use flags:
    - `postfx, chromatic, glitch, grain, crt, fxaa`
  - Pixel ratio clamp:
    - `renderer.applyPixelRatioClamp(maxDpr)`

### 4) Blog Detail Route + Creative 404
- Blog list must be canonical at `src/pages/blog/index.astro`.
- Blog detail route must be stable:
  - If using Astro content collections, ensure `getStaticPaths()` exists.
  - If using JSON (`src/content/posts.json`), generate paths from that and render.
- 404 page must be themed and include clear CTAs.

### 5) Micro-interactions Pass
Implement without breaking mobile:
- Cursor:
  - context-aware states (link/button/draggable)
  - disable or simplify on touch devices
- Magnetic buttons:
  - apply only on pointer devices; reduced motion support
- Tag hover shimmer:
  - pure CSS shimmer on `.pill` or tag elements; subtle.

## Development Commands (local / VPS)
- Dev: `npm run dev -- --host`
- Build: `npm run build`
- Preview: `npm run preview -- --host`
- Tree: `tree -a -I 'node_modules|dist|.astro|.git|.backup_*|.bak_*' -L 6`

## QA Checklist (run each milestone)
1. Route sanity:
   - visit `/`, `/playground`, `/blog`, `/blog/<slug>`, `/404`
2. Console:
   - zero 404s for scripts/styles
   - no shader import failures (`?raw` works)
3. Theme:
   - toggle theme 10 times; reload; still correct
4. Performance:
   - check `/playground` meter and ensure defaults are within target on mobile network device

## Change Control
- Before any destructive change:
  - create timestamped backup dir `.backup_<ts>/` with affected files.
- Prefer full-file rewrites over partial edits for deterministic diffs.
- Keep commits scoped:
  - `hygiene: routing + backups`
  - `theme: consolidate tokens + toggle`
  - `hero: SceneHome cinematic v1.2`
  - `playground: v1.1 toggles + ms budget`
  - `blog: list/detail + 404`

## Non-goals (do not waste cycles)
- Do not add Tailwind unless it already exists and is working.
- Do not introduce a second UI framework.
- Do not add heavy postprocessing chains that blow the frame budget by default.
EOF

# Optional: also wire into Copilot's repo-level instructions
cat > .github/copilot-instructions.md <<'EOF'
Use Copilot_Agent.md as the source of truth for the repo’s build plan, constraints, and acceptance criteria. Do not introduce a second theme system, do not create Astro route collisions, and always validate changes via npm run dev + route QA.
EOF

