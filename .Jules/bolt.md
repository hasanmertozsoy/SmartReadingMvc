## 2024-05-22 - [Optimizing Procedural Backgrounds]
**Learning:** Generating procedural images via Canvas API (`createElement('canvas')`, `getContext`, `toDataURL`) for every item in a list is extremely expensive (~80ms/image) and blocks the main thread. Switching to Base64-encoded SVG strings (`data:image/svg+xml`) reduced generation time to ~0.15ms/image (500x speedup) and payload size by ~75%.
**Action:** For simple procedural graphics, always prefer SVG strings over Canvas API. Verify performance with a micro-benchmark.
