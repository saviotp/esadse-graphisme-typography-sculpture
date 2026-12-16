# Cut files

Which file to send to the laser. One folder per run of `generator/cut.py`; the config that produced it is named below.

## current/ — use these

| Folder | What | Material | Config |
| --- | --- | --- | --- |
| `current/teste-2026-12-17-v2/` | **Test sheet for 2026-12-17.** Layers 1–3 + hole coupon (2.8 · 3.0 · 3.2 mm), within ~180 × 40 mm from the origin corner. Engraving as a fast cut: **red** 0.001 pt single lines; cut in **black** 0.001 pt. Engraving comes first. `.ai` and `.svg`. | whatever is at hand, < 3 mm | `cut_config_teste_2026-12-17-v2.json` (needs the `engrave_as_cut` option, not yet in `cut.py`) |
| `current/2mm-1x2-laser/` | **Main cut of the 1:2 model.** Layers 1–237, 324 parts on 3 sheets of 65 × 50 cm. Fablab guide format: black 0.001 pt cut, black filled engraving. | grey cardboard 2 mm | `cut_config_2mm_guide.json` |

## archive/ — kept for the record, do not cut

| Folder | Why it left |
| --- | --- |
| `archive/5mm/` | Bookshop boxes, 5 mm on A3: above the laser's 3 mm limit (2026-11-03). |
| `archive/3mm-1x2/` | 1:2 model on 3 mm board: the board bought was 2 mm (2026-11-10). |
| `archive/3mm-1x2-essai/` | Test sheet for the 3 mm board, old colour format (red/blue/green). |
| `archive/essai-laser/` | Test (layers 1–10, from the 3 mm model) in the guide format; the 2026-11-10 run never started. |
| `archive/teste-minimo/` | 30 × 30 mm square + one engraved digit, to tell a file problem from a machine problem (2026-11-10). |
| `archive/teste-2026-12-17/` | Test v1 with filled engraving; replaced the same day by v2 after the laser training (2026-12-16). |
