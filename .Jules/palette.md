
## 2024-05-18 - Spatial Interface Accessibility
**Learning:** Icon-only overlay controls on top of 3D globes/spatial maps (like Cesium.js) often lack accessible names, making them invisible to screen readers, and require explicit `focus-visible` styling because default browser focus rings can get lost against busy map backgrounds.
**Action:** Always provide explicit `aria-label`s on map controls, hide inner `<svg>` elements with `aria-hidden="true"`, and use high-contrast focus rings (e.g., `focus-visible:ring-2 focus-visible:outline-none`) on all interactive overlays.
