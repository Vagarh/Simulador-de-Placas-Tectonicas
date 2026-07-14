
## 2023-10-27 - [A11y Pattern] Accessible spatial interface buttons
**Learning:** Icon-only buttons used in the 3D globe spatial interfaces (like those hovering over Cesium) lacked essential screen-reader cues and visual focus states.
**Action:** Always provide explicit, localized `aria-label` attributes on icon-only interactive elements, explicitly hide inner `<svg>` elements with `aria-hidden="true"`, and use `focus-visible` utility classes (e.g., `focus-visible:ring-2 focus-visible:outline-none`) to ensure a clear keyboard navigation experience.
