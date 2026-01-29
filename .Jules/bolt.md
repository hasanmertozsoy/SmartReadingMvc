## 2026-01-29 - Canvas to SVG Optimization
**Learning:** Generating background patterns using the Canvas API (create element, get context, draw, toDataURL) is significantly slower (~460x) than constructing a Base64-encoded SVG string on the main thread, especially when done in a loop.
**Action:** For procedural background generation, prefer constructing SVG strings over using the Canvas API to avoid context overhead and rasterization costs.
