## 2026-02-05 - Canvas vs SVG Performance
**Learning:** `canvas.toDataURL()` is synchronous and extremely expensive (~65ms for 800x1600). Generating an equivalent SVG string and base64 encoding it is orders of magnitude faster (~0.05ms) and non-blocking.
**Action:** Always prefer SVG data URIs over Canvas for procedural background generation when shapes are simple.
