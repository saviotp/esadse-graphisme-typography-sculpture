# Typography sculpture — ESADSE, Atelier Graphisme

A topographic relief of the history of Latin typography, built as a 1:1 cardboard prototype (95 × 50 × 30 cm) for the Atelier Graphisme at the École supérieure d'art et design de Saint-Étienne.

- **Height = time.** Five equal discs of 19 cm: Antiquity, early Common Era, Middle Ages, early modern, contemporary.
- **Width × depth = a faithful world map** (Miller projection, west–east on 50 cm), used as a *vector*, not a mould: each period is a metaball lobe placed at the centre of its territory, sized by its area, that travels from its parent period when it is born. Each layer is the sinuous level curve of the summed field, in the spirit of Tony Cragg's stacked sculptures.
- **Two renderings:** *Couches* (the cardboard layers as cut) and *Lisse* (the continuous surface, as the piece looks once sanded). `out/sculpture-1-1.stl` is that surface at 1:1, in mm.
- **Critique built into the form.** The whole European story, from Gutenberg to the Bauhaus, fits in about 6 × 4 cm of the map; most of the world receives no layer because the source book (*Typo*, Friedl, Ott & Stein) does not mention it.

**Viewer:** https://saviotp.github.io/esadse-graphisme-typography-sculpture/

## How it is built

The data (periods and places) lives in a note of the author's Obsidian vault, not here. `generator/build.py` reads that note, projects Natural Earth borders (public domain), slices the tower into cardboard layers (2, 3 or 5 mm; the viewer opens on 2 mm, the cardboard of the 1:2 model) and writes:

| Output | What |
| --- | --- |
| `data/territoires.csv` | the table read from the note (derived, never edited by hand) |
| `docs/` | the interactive 3D viewer (three.js) and its layer data |
| `out/plates/` | 1:1 technical sheets: plan of each disc, front and right elevations, layer table |

```sh
python3 -m venv .venv && .venv/bin/pip install shapely contourpy scikit-image
mkdir -p data/cache
curl -L -o data/cache/countries.geojson https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson
curl -L -o data/cache/land.geojson https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_land.geojson
.venv/bin/python generator/build.py "<path to the vault note>.md"
```

## Laser cut files

`generator/cut.py` reads `docs/layers-<t>.json`, takes each layer's true outline, adds alignment holes on a global grid (a wire or skewer goes through the stack wherever consecutive layers share a grid point), engraves the layer number and a north arrow in single-stroke digits, and nests the parts on the cardboard panels listed in `generator/cut_config.json`.

Output in `out/cut/<output>/` (the config's `output` key): files in use under `out/cut/current/`, superseded ones under `out/cut/archive/`; see [`out/cut/README.md`](out/cut/README.md) for which to cut. Each folder holds one `sheet-NN.svg` per panel (red = cut, blue = engrave, green dashed = panel outline, **do not cut**), `montage.csv` (part → layer, disc, sheet) and `summary.json` (unplaced parts, fragile necks under 4 mm, parts too small to engrave).

**Laser-ready variant (2026-11-10).** With `"guide_laser": true` in the config, `cut.py` follows the fablab guide (p. 11): cut = outline of 0.001 pt (0.00035 mm), engraving = black *filled* shapes (digits 0.4 mm wide), no green reference rectangle, no overlapping paths. `"reserved_first_panel": [x0, y0, x1, y1]` keeps a strip of the first panel free (already cut in the test run). Configs: `cut_config_essai_guide.json` (10 test layers + hole coupon, from the 3 mm model), `cut_config_2mm_guide.json` (whole 1:2 model, layers 1–237, on 2 mm grey cardboard, `docs/layers-2.json`: 324 parts on 3 panels of 65 × 50, no reserved strip since no panel has been cut yet). Output: `out/cut/archive/essai-laser/`, `out/cut/current/2mm-1x2-laser/`; `out/cut/archive/teste-minimo/` is a hand-made 30 × 30 mm square with a 3 mm hole and an engraved digit, to tell a file problem from a machine problem. The 2 mm thickness is confirmed (2026-12-07). With `"smooth_necks_mm": 4`, any part whose neck is narrower than 4 mm (a 4 mm disc cannot pass from one side to the other) gets a tangent arc at that neck, so it survives handling; in the 2 mm model this touches layers 58 and 59 only, and 58 stays wider than 59. In this variant colour plays no role: cut and engraving are both black, told apart by hairline stroke vs. fill, and the `colors` key is ignored.

**The current config is provisional** (2026-11-01): panel sizes, thickness, gap and hole diameter still have to be measured on the actual boxes and confirmed with the fablab.
