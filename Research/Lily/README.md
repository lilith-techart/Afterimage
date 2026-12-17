# Lily — Pixel Normal Mapping Study

Phase A / Godot Forward+ / 320×180 / nearest filtering.

Controlled comparison: identical sprite, light and framing; only normal-map response and material lighting mode change. Procedural pixel assets, not downscaled AI images.

| Metric | v1 | v2 |
|---|---:|---:|
| Changed pixels | 2052 / 57600 (3.56%) | 3796 / 57600 (6.59%) |
| Background changed pixels | 0 | 0 |
| Maximum channel delta | 113 | 106 |
| Flat palette colors | 131 | 7 |
| Lit palette colors | 295 | 168 |

Recorded GPU: RTX 4070, Vulkan Forward+. The second silhouette iteration uses overlapping 3+3 tepals, asymmetric stamens and a visible stem. Normal mapping preserves the pixel grid but increases palette complexity. Palette quantization remains future work.

Status: technical pass with constraints; human visual review pending. These measurements are from the existing Phase A experiment record, not a new benchmark run. L2–L5 and final game integration were not completed in this experiment.
