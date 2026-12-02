# SuperKnurl

**SuperKnurl** is a browser-based 3D parametric knurling utility built with Three.js and OpenCascade WebAssembly. It runs on desktop browsers and iPadOS (with touch and Apple Pencil support) and installs as an offline-capable Progressive Web App (PWA).

## Features
- **Parametric Cylinder Builder:** Generate cylinders with live diameter and height adjustments via sliders, numeric inputs, or direct face-drag handles.
- **Metric & Imperial Units:** Switch between millimeters (`mm`) and inches (`in`) on the fly.
- **3D Knurl Patterns:**
  - **Diamond Knurl:** Intersecting left- and right-handed helical ridges.
  - **Straight Knurl:** Vertical ridges around the outer diameter.
  - **Helical / Diagonal Knurl:** Angled spiral ridges with adjustable pitch angle, tooth count, and depth.
- **CAD Import & Export:**
  - Import `.step` / `.stp`, `.stl`, and `.obj` files.
  - Export `.stl` (including knurled mesh geometry) and `.step` solids for round-trip editing in Shapr3D, Fusion 360, or SolidCraft.
- **Viewport Controls:** Interactive 3D ViewCube (with double-tap aerial reset) and Snap-to-Floor face alignment.

## Project Structure
```text
├── index.html      # Single-file 3D CAD & knurling application
├── manifest.json   # PWA metadata and home-screen icon configuration
├── sw.js           # Service worker for offline caching
└── README.md       # Project documentation
