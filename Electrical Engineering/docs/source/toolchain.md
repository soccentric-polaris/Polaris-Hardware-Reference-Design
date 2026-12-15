# Polaris rev-A — Toolchain

Pinned Docker build image `polaris-build:kicad10.0.8-freecad26.3`:

| Tool | Version | Use |
|---|---|---|
| KiCad | 10.0.8 (kicad/kicad:10.0.8-full) | ERC, DRC, schematic/PCB generation, gerbers, drill, IPC, STEP, PDFs |
| KiCad Python (pcbnew) | 10.0.8 | footprint/PCB generation, routing, zone fill |
| FreeCAD | 26.3.0 | enclosure model, STEP/STL export, fit checks, drawings |
| Freerouting | v2.1.0 (jar, optional) | optional routing fallback |
| Python | 3.x + numpy, pyyaml, pillow | generators and verification scripts |

`make setup` prints:
```
10.0.8
pcbnew 10.0.8
FreeCAD 26.3.0
```
No host KiCad/FreeCAD is used for generation. `make build`, `make check` and
`make release` run entirely inside the pinned container.
