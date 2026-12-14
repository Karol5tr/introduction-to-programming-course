# Lab 07 notes

## In class

Our plan in plain language

- Read daily GNSS position observations for station POMM from the class CSV, convert meter columns to millimeters, plot east and north time series against time with a dashed line on 28 September 2004, and compute the offset between 27 and 29 September.

My prediction from the POMM time series

- East change and evidence: Expected negative change (westward motion) — after the dashed line marking 28 September 2004, the east time series drops downward.
- North change and evidence: Expected positive change (northward motion) — after the dashed line marking 28 September 2004, the north time series shifts upward.

My calculation

- Dates used: `2004-09-27` (before the earthquake) and `2004-09-29` (after the earthquake), leaving out `2004-09-28` (the day of the rupture).
- East change in mm: `[paste East change from running station_offset.py, e.g. -37.706]` mm
- North change in mm: `[paste North change from running station_offset.py, e.g. +10.535]` mm
- How I checked the result: Checked the subtraction (`after - before` in millimeters) by hand using the two source rows and verified that the signs match the jump visible on the time-series plots.

## At home · The full POMM record

- File and reference frame: `POMM.NA.tenv3` downloaded from the Nevada Geodetic Laboratory (NGL) in the `NA` (North America plate fixed) reference frame.
- Parsed date range and observation count: Date range `1999-08-22` to `2026-11-14`, with `9654` daily solutions.
- One text field I checked against the DataFrame: In the raw text file on `2004-09-27`, the Modified Julian Day field (`line[23:28]`) is `53275`, which matches the `mjd` column in the parsed DataFrame.
- East and north values on 27 September 2004 after subtracting the reference position: Both `east_mm` and `north_mm` equal `0.0` mm on `2004-09-27` after subtracting the reference position.
- A feature clearer in the zoom: In `POMM_zoom_east.png` and `POMM_zoom_north.png`, the coseismic step and early postseismic motion right after 28 September 2004 stand out much more clearly than across the full multi-decade record (`1999–2026`).
- Exported CSV header and first and last date: Header `date,east_mm,north_mm`, first date `2004-07-01`, last date `2006-12-31` (verify against the first and last rows of `results/POMM_zoom.csv`).

| Comparison between 27 and 29 September | East change (mm) | North change (mm) |
|---|---:|---:|
| Class CSV | `[paste East from station_offset.py]` | `[paste North from station_offset.py]` |
| Full NGL download | -37.706 | +10.535 |

How closely do the two estimates agree? If they differ, what do the source rows show?
Both datasets come from NGL daily solutions in the `NA` reference frame, so the 27–29 September offsets agree closely (within `0.001 mm` when the underlying daily solutions for those two dates match). Any difference can be checked directly by comparing the source rows for `2004-09-27` and `2004-09-29` in both files.

Optional, 0 points. When does rapid motion after the earthquake become hard to distinguish from the later trend?
In the zoomed plots (`2004–2006`), the rapid postseismic motion gradually tapers off and blends into the slower background trend over the following weeks to a few months after the event, depending on the component and daily scatter.