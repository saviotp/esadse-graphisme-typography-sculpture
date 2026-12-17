# Cut files

Which file to send to the laser. One folder per run of `generator/cut.py`; the config that produced it is named below.

## current/ — use these

| Folder | What | Material | Config |
| --- | --- | --- | --- |
| `current/teste-2026-12-17-v2/` | **Test sheet for 2026-12-17.** Layers 1–3 + hole coupon (2.8 · 3.0 · 3.2 mm), within ~180 × 40 mm from the origin corner. Engraving as a fast cut: **red** 0.001 pt single lines; cut in **black** 0.001 pt. Engraving comes first. `.ai` and `.svg`. | whatever is at hand, < 3 mm | `cut_config_teste_2026-12-17-v2.json`  |
| `current/3mm-1x2-sobras/` | **Main cut of the 1:2 model, in the school's MDF offcuts.** Layers 1–158, 217 parts on 8 offcuts, one SVG per offcut (`sheet-NN.svg`, see `preview-NN.png`; `scraps-numbered.png` maps offcut numbers to the photo). Outlines from a floor photo rectified on the 42 × 79 cm offcut, rescaled to ruler measurements; 4 mm keep-out around holes, edges and old cut lines. Lay the offcut face up as in the preview, green-dot corner on the laser origin, and trace the job frame with the red pointer before cutting. Engraving as a fast cut: **red** 0.001 pt; cut in **black** 0.001 pt. | MDF 3 mm offcuts | `cut_config_3mm_sobras.json` (masks in `data/sobras/`) |

## archive/ — kept for the record, do not cut

| Folder | Why it left |
| --- | --- |
| `archive/5mm/` | Bookshop boxes, 5 mm on A3: above the laser's 3 mm limit (2026-11-03). |
| `archive/3mm-1x2/` | 1:2 model on 3 mm board: the board bought was 2 mm (2026-11-10). |
| `archive/3mm-1x2-essai/` | Test sheet for the 3 mm board, old colour format (red/blue/green). |
| `archive/essai-laser/` | Test (layers 1–10, from the 3 mm model) in the guide format; the 2026-11-10 run never started. |
| `archive/teste-minimo/` | 30 × 30 mm square + one engraved digit, to tell a file problem from a machine problem (2026-11-10). |
| `archive/2mm-1x2-laser/` | 1:2 model on 2 mm grey board (3 sheets 65 × 50, layers 1–237): no grey board to be had; the model is cut in 3 mm MDF offcuts instead (2026-12-17). Regenerated with the engraving fix (digits under 4 mm² were dropped). |
| `archive/teste-2026-12-17/` | Test v1 with filled engraving; replaced the same day by v2 after the laser training (2026-12-16). |
