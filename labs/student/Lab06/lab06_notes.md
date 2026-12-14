# Lab 06 notes

Name: Karol Straczynski

## Class

Command used to execute the script:
`python scene_report.py`

Two report rows I checked against the rules:
- `A,ELIGIBLE` (first record) — checked in `data/scenes.csv` against the rules (`0 <= cloud_percent <= 100`, `size_mb > 0`, and `cloud_percent <= 20`).
- `B,CLOUDY` (second record) — checked in `data/scenes.csv` against the cloud threshold (`cloud_percent > 20` gives `CLOUDY` when `cloud_percent` is within `0..100` and `size_mb > 0`).

Observed counts at a limit of 20:
- `ELIGIBLE`: 5, `CLOUDY`: 1, `INVALID`: 2 (8 report rows from 8 input records).

My explanation of one loop, return, or repeated record decision:
`return results` is placed after the `for` loop so every record in `records` is assessed and appended before returning the full list. Both records labeled `A` are kept in the output because each record is evaluated independently in input order and repeated `scene_id` labels are preserved rather than deduplicated.

Agreed stopping point, if setup or time prevented completion:
Completed in class / at home without setup blockers.

## At home

Predicted selected labels and sizes at an individual limit of 250 MB, before running:
Expected `ELIGIBLE` scenes from `data/home_scenes.csv` with `size_mb <= 250` (and preserving repeated `H1` labels): `H1` (250 MB), `H3` (150 MB), and `H1` (100 MB).

Observed saved rows, and any explanation of a mismatch:
`results/home_selection.csv` saved 3 rows: `H1` (250), `H3` (150), and `H1` (100). This matched the prediction, including `H1` at `250` MB (allowed by `<= 250`) and both `H1` records.

Prediction and observed result at 100 MB:
- Prediction at `MAX_SIZE_MB = 100`: Only `ELIGIBLE` scenes with `size_mb <= 100` qualify, so `H1` (250 MB) and `H3` (150 MB) drop out while `H1` (100 MB) remains selected.
- Observed at `MAX_SIZE_MB = 100`: [paste the printed output from running with MAX_SIZE_MB = 100, and note one included/excluded record—e.g. `H3` (150 MB) excluded because 150 > 100, or `H1` (100 MB) included because 100 <= 100—then restore MAX_SIZE_MB = 250 and rerun].

One suggestion I accepted or changed and the example that checked it, or my own check if I used no LLM:
Kept the condition `scene["size_mb"] <= max_size_mb and scene_status == "ELIGIBLE"` inside `choose_scenes` to enforce the per-scene size limit independently without subtracting from a shared budget, and verified it on `data/home_scenes.csv` (8 input records -> 3 selected records: `H1` 250, `H3` 150, `H1` 100).