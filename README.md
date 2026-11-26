# fefw-recomp logs — Steam Deck (RADV VANGOGH)

Two `fefw.log` files from **Fire Emblem: Fortune's Weave (recomp)** on a Steam Deck
(AMD Custom GPU 0932 / RADV VANGOGH, 16 GB), run through **GE-Proton10-28**.
No game files and no save data are included.

| File | Version | Run | Loads |
|---|---|---|---|
| `fefw-0.3.0-2026-11-26.log` | 0.3.0 (3361dd5) | 6457 s (107.6 min), quit from the F1 menu | 22 started, 21 with the 20 s census |
| `fefw-0.3.1-2026-11-26.log` | 0.3.1 (4c6b815) | 1741 s (29.0 min) | 5 |

Settings (`fefw.ini`), identical in both runs:

```
[fefw] quality = handheld
       render_ratio = 1.0
       output = 720p
       shadow_size = 1536
       fps60 = 0
[dlss] upscaler = taau
[nvn]  replay_threads = 1
```

`[gfx] residency_percent` and `residency_idle_s` are **not** set (the defaults, 80 and 60,
apply), and there is **no `[diag]` section**, so `load_census` keeps its default of 1.
Both runs used the same shader cache (the ASTC→BC7 cache and the translated SPIR-V were
reused), so the texture work in them is comparable.

md5:

```
58881f2e284227a33f8edb7dff96aa84  fefw-0.3.0-2026-11-26.log
298ae18800df3032da9a707091fa0d08  fefw-0.3.1-2026-11-26.log
```

Useful greps:

```
grep 'nvn.census'                       fefw-0.3.0-2026-11-26.log
grep 'nvn.census: loaded'               fefw-0.3.0-2026-11-26.log
grep -E 'memory: (system|footprint)'    fefw-0.3.0-2026-11-26.log
grep 'nvn.tex: residency'               fefw-0.3.0-2026-11-26.log
```
