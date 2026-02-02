## 2024-05-22 - [Canvas vs SVG Performance]
**Learning:** Switching from `canvas.toDataURL()` to Base64-encoded SVG strings for procedural pattern generation resulted in a massive ~425x speedup (69ms -> 0.16ms per image). Canvas operations, especially `toDataURL`, are synchronous and can severely block the main thread.
**Action:** For simple procedural graphics that don't require pixel manipulation, always prefer constructing SVG strings and base64 encoding them over using the Canvas API.
