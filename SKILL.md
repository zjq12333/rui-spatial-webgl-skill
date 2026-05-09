---
name: rui-spatial-webgl
description: "Build Chinese-first Rui-style spatial WebGL information interfaces with React Three Fiber, d3-force-3d, damped camera motion, glassmorphism cards, category focus layers, bloom, and performance-safe interaction patterns. Use for immersive knowledge maps, data universes, 3D node browsers, learning maps, and vibecoding visual demos inspired by Rui-style spatial UI."
---

# Rui Spatial WebGL

Use this skill when creating or upgrading a Chinese-first immersive 3D knowledge interface: nebula maps, graph browsers, learning universes, research dashboards, spatial archives, or Rui-style visual experiments.

## Product Shape

- Start with the information architecture, not the shader. Define Chinese-first categories, node titles, short descriptions, and the learning or exploration path.
- Treat categories as visible spatial layers. A selected category should move forward, increase clarity, and become easier to study while unrelated nodes recede.
- Keep the first screen as the actual usable spatial interface. Avoid landing-page framing unless the user explicitly asks for it.
- Favor dense but readable Chinese UI copy: short labels, clear category names, and concise academic or domain cards.

## Stack Defaults

- Use React with React Three Fiber and Drei for scene composition.
- Use `d3-force-3d` to compute node positions, then animate rendered objects toward those positions.
- Use `maath/easing` or Drei damping helpers for camera and object movement. Avoid instant jumps and basic linear interpolation for primary motion.
- Use Framer Motion for DOM overlays, glass cards, category chips, and panel entrance/exit states.
- Use KaTeX or an equivalent math renderer when formulas must look academic instead of plain text.
- Use postprocessing sparingly: Bloom for luminous nodes, plus subtle Noise and Vignette for texture.

## Scene Pattern

1. Create structured data:
   - `nodes`: id, Chinese title, category, formula, description, color, importance.
   - `links`: source, target, strength or relation.
   - `categories`: id, Chinese label, color, summary.
2. Run `d3-force-3d` once during setup or on deliberate data changes. Use forces for charge, link distance, collision, and a soft radial or center pull.
3. Store stable target coordinates on nodes after simulation. In the frame loop, damp rendered positions toward the active target rather than rerunning physics continuously.
4. For category focus mode:
   - focused nodes move closer to the camera and spread laterally for study;
   - unrelated nodes shift backward, dim, and reduce interaction priority;
   - links involving focused nodes become clearer while background links fade.
5. Keep the graph readable from both global view and close-up view. The user should understand where they are without a tutorial block.

## Visual System

- Background: very dark, low-detail, slightly atmospheric. Do not let decorative effects compete with the graph.
- Nodes: glowing spheres or compact 3D marks with category color, small brightness breathing, and hover/select emphasis.
- Links: thin translucent electric blue or category-tinted lines. They should support structure, not become a wireframe wall.
- UI: glassmorphism panels with `backdrop-filter`, translucent borders, soft inner highlights, and restrained blur.
- Bloom: selective when available; otherwise keep global bloom intensity low enough that text and node boundaries remain legible.
- Avoid one-note palettes. Cyber cyan can be a signature accent, but categories need distinct colors.

## Interaction Contract

- Left click a node: select it, damp the camera toward a close inspection position, and open the glass content card.
- Click empty background: close the card and damp camera back to the global view.
- Mouse wheel: zoom in and out with clamped distance limits.
- Right-button drag: orbit or pan the camera while held. Disable the browser context menu on the canvas region.
- Category click: bring that category forward, push other nodes back, and keep focused nodes clickable.
- Hover: use subtle scale, glow, label, or cursor feedback so users know a node is interactive.

## Motion Rules

- Camera movement should feel inertial: use `easing.damp3`, `easing.damp`, or an equivalent spring/damping pattern in `useFrame`.
- Keep separate targets for camera position, camera look-at, zoom distance, group rotation, and focused category offsets.
- Add breathing by modulating emissive intensity or material opacity with a low-frequency sine wave plus a per-node phase.
- The whole nebula may slowly rotate or float, but stop or reduce drift during close inspection so reading feels stable.

## Content Cards

- Cards are DOM overlays when readability matters. Use Framer Motion for opacity, y/scale, and exit transitions.
- Render math with KaTeX for formulas such as `\nabla \cdot \mathbf{E} = \frac{\rho}{\epsilon_0}`.
- Chinese text comes first: title, category, explanation, formula caption, and action labels.
- Keep cards compact enough for mobile. Do not place oversized hero typography inside tool panels.

## Performance Guardrails

- Cap device pixel ratio, commonly `[1, 1.35]` for heavy bloom scenes.
- Keep particle counts modest until profiling proves there is room.
- Avoid allocating new `Vector3`, arrays, geometries, or materials inside every frame.
- Update line geometry buffers in place when links move.
- Reuse materials by category when possible.
- Tune postprocessing before adding more effects; bloom radius and resolution can dominate memory.
- Prefer precomputed layout plus damped rendering over continuously running force simulation.

## Verification

- Run a syntax/build check appropriate to the project, for example `node --check`, `npm run build`, or the repo's test command.
- Open the local app in the browser and verify:
  - global view renders nonblank on desktop and mobile widths;
  - left click selects several different nodes and opens Chinese cards;
  - formulas render as math, not raw text;
  - category focus brings selected groups forward and leaves their nodes clickable;
  - wheel zoom and right-button drag feel smooth and clamped;
  - background click returns to the global view;
  - no fatal console errors appear after repeated interactions.
- If the app slows down over time, inspect frame allocations, postprocessing cost, and geometry/material churn before adding more visual effects.
