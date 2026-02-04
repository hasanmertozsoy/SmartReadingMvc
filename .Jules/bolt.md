## 2024-05-23 - Canvas vs SVG for Procedural Backgrounds
**Learning:** Using `canvas.toDataURL` for generating procedural background images is synchronously blocking and extremely slow (~20ms per image), causing UI freezes when generating lists. SVG string generation + Base64 encoding is orders of magnitude faster (~0.05ms) and non-blocking.
**Action:** Prefer Base64 SVG strings for simple procedural graphics over Canvas.
