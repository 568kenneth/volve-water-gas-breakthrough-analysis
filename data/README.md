# Data

The raw data file is **not stored in this repository**. Download it from the original source and place it in the `raw/` subfolder (create it if it does not exist).

## Source

Equinor **Volve** field dataset (North Sea, Norway), published by Equinor for research and education.
Licence: CC BY-NC-SA 4.0. The data must be attributed to its owners, used non-commercially and not resold. Full text in `VOLVE_DATA_LICENCE.txt` at the top of this repository.

## Folder layout

| Path | Contents | Tracked by git |
|---|---|---|
| `data/raw/Volve production data.xlsx` | The file you download | No |
| `data/processed/volve_cleaned_daily_production.csv` | Cleaned production table, written by Notebook 1 | No |
| `data/processed/volve_water_injection_daily.csv` | Water injection records, written by Notebook 1 | No |

Both `raw/` and `processed/` are listed in `.gitignore`, because the processed files are derived directly from the licensed data. Notebook 2 needs the processed files, so run Notebook 1 first.

## What Notebook 1 expects

- File name: `Volve production data.xlsx` (with spaces, placed in `data/raw/`)
- Sheet used: `Daily Production Data`
- The workbook also has a `Monthly Production Data` sheet, which this project does not use.

## Columns used (daily sheet)

| Original column | Short name in the notebooks |
|---|---|
| `DATEPRD` | `date` |
| `NPD_WELL_BORE_NAME` | `well` |
| `FLOW_KIND` | `flow_kind` |
| `WELL_TYPE` | `well_type` |
| `ON_STREAM_HRS` | `on_stream_hours` |
| `BORE_OIL_VOL` | `oil` |
| `BORE_GAS_VOL` | `gas` |
| `BORE_WAT_VOL` | `water` |
| `BORE_WI_VOL` | `water_injected` |
| `AVG_DOWNHOLE_PRESSURE` | `downhole_pressure` |
| `AVG_WHP_P` | `wellhead_pressure` |
| `AVG_CHOKE_SIZE_P` | `choke_size` |

Notebook 1 stops with an error naming any column that is missing from the sheet.

## Units

Units are not stored in the sheet. The notebooks take volumes in Sm3/day, pressures in bar and choke opening in %, which matches the Volve documentation.

## Cleaned table

The columns, units and quality flags of `volve_cleaned_daily_production.csv` are described in the data dictionary at the end of `notebooks/01_volve_data_cleaning_and_audit.ipynb`.
