# Water and Gas Breakthrough Analysis: Equinor Volve Producers

**Status:** Completed analysis in two notebooks (cleaning and audit, then breakthrough screening). Run in order; each notebook checks its own inputs and stops with a clear message if something is missing.

Do the Volve oil producers show **water breakthrough**, **gas breakthrough**, both or neither, when did it start, and how sure can we be? The project first audits and cleans the raw daily production sheet, then screens the producers using water cut and gas-oil ratio (GOR), separates gradual reservoir trends from operating events, and tests whether the gas data can be trusted.

## Engineering problem

Breakthrough shows up as a steady rise in water cut (water) or GOR (gas). Operating events such as shut-ins and restarts can mimic or hide it, and allocated well-level volumes can hide what each well is really doing. The analysis therefore reports every onset date **with the window of dates it could have been**, checks it against operating events, and assigns a written confidence tier.

## Data

- Equinor **Volve** field, daily production sheet (2007 to 2016): 15,634 rows, 7 wellbores, covering producers and water injectors.
- After cleaning: 8,752 daily production records for 6 producing wells. Five are assessed for breakthrough (F-1 C, F-11, F-12, F-14, F-15 D). F-5 is a converted injector with only 128 usable producing days (the minimum is 300), so it is shown but not assessed.
- The raw file is **not included**. See [`data/README.md`](data/README.md) for the source, the expected file name and where to place it.

## Method

**Notebook 1: [`01_volve_data_cleaning_and_audit.ipynb`](notebooks/01_volve_data_cleaning_and_audit.ipynb)**

1. Inventory the wells and their roles (producer, injector, or converted).
2. Audit the raw records with nine checks (duplicates, negative water, hours above 24 and above the local day length, zero oil with hours, oil with zero hours, zero gauge pressure, injector-labelled production, missing dates). The audit only looks and never changes data.
3. Clean with five written rules: production records only; trim to each well's first and last day with positive volume; repair impossible water values (remove part-day negatives, zero tiny negatives, interpolate the rest); treat a downhole pressure of exactly 0 as missing; flag odd but plausible records instead of deleting them. Every change is written to a cleaning log.
4. Validate: ten PASS/FAIL checks, and the notebook stops if any fails.
5. Export the cleaned production table and the water injection table to `data/processed/`.

**Notebook 2: [`02_volve_water_gas_breakthrough_analysis.ipynb`](notebooks/02_volve_water_gas_breakthrough_analysis.ipynb)**

1. Use usable days only (oil above zero and at least 12 hours on stream). Compute water cut and GOR, smoothed with a 30-day centred rolling median (at least 10 producing days in the window).
2. **Onset rule:** breakthrough starts when the smoothed water cut reaches 0.10 and stays at or above it for 90 producing days. The same rule is repeated on a 3 x 3 sensitivity grid (thresholds 0.05, 0.10, 0.20; persistence 30, 90, 180 days), and the window of dates across the grid is reported with the base-case date.
3. **Operating-event screening:** find every shut-in of 10 days or more, compare water cut over 14 producing days before and after the restart (a step is a change of 0.10 or more), and check whether other wells were idle at the same time (field-wide) or not. An onset within 45 days of a stepped restart is marked event-linked.
4. **Gas:** test whether per-well GORs are independent measurements (two wells agree on a day if their GOR differs by less than 0.01), then use the field total for the gas question, with a 20 % rise as the warning level.
5. **Injection context** (surface volumes only) and water cut against cumulative oil.
6. **Confidence tiers** from written rules: Low if the onset is event-linked or the sensitivity window is wider than 240 days; Medium if the window is wider than 120 days or the onset comes within half a year of first production; High otherwise.

## Key results

| Well | Breakthrough onset (base case) | Years after first production | Window across 9 settings | Confidence |
|---|---|---|---|---|
| F-14 | 26 Jul 2009 | 1.0 | 6 Jun to 15 Oct 2009 (131 days) | Medium |
| F-12 | 18 Dec 2009 | 1.8 | 16 Oct 2009 to 19 Jan 2010 (95 days) | High |
| F-11 | 20 Mar 2014 | 0.7 | 22 Aug 2013 to 18 Sep 2014 (392 days) | Low |
| F-1 C | 13 Jun 2014 | 0.1 | 23 May to 7 Jul 2014 (45 days) | Medium |
| F-15 D | 16 Aug 2015 | 1.6 | 5 Feb to 16 Aug 2015 (192 days) | Low (event-linked) |

![Breakthrough onset and sensitivity window](figures/02_onset_sensitivity.png)

- **All five assessed wells show a sustained water-cut rise.** Water cut over each well's last 30 producing days is 97 % (F-14), 88 % (F-12), 85 % (F-11), 77 % (F-1 C) and 61 % (F-15 D).
- **Only F-12 has an onset date that survives every check.** The others are better stated as a window or with a caveat: F-11's date moves by more than a year with the definition, F-14's window is wider than 120 days, F-1 C starts producing water almost immediately (0.1 years), and F-15 D's onset sits on a restart.

![Water cut by well](figures/02_water_cut_overview.png)

- **Operating events matter.** 33 shut-ins of 10 days or more were found across 4 wells, and 9 are followed by a water-cut step of 0.10 or more. F-1 C accounts for 6 of them, and 5 of those are rises, so its water cut ratchets upward in stages.
- **F-12, 30 Nov 2014 to 1 Jan 2015 (33-day, field-wide shut-in):** water cut fell from 96 % to 24 % and oil rose from 181 to 828 Sm3/day, while the choke went from 94 % to 28 % and liquid rate fell from 4,730 to 1,087 Sm3/day. Six months later water cut was back to 63 %. This is plausibly a rate effect, not water leaving the reservoir, and it must be kept separate from the breakthrough trend.
- **F-15 D, 19 Jul to 15 Aug 2015 (28 days, this well only):** water cut averaged 8 % before and 34 % after the restart, on the first full day back. Its onset is rated Low for that reason.

![F-12 event window](figures/02_event_f12_2014.png)

- **No gas breakthrough was detected.** Field GOR stays between 140 and 157 Sm3/Sm3 over the full years 2009 to 2015. The largest rise from the lowest full year (2009) is +12 %, below the 20 % warning level. This is weaker evidence than it sounds, because the field ratio also moves with the mix of producing wells and there is no pressure or fluid data.
- **Well-level GOR cannot be trusted as independent evidence.** Across 14 well pairs the median agreement is 99 % and 11 pairs agree on at least 95 % of days, which points to allocated gas. The weakest pair, F-12 and F-14, agrees on 66 % of 2,517 common days, and that relationship switches between regimes (at least 95 % of days in 2008, 2010, 2015 and 2016; at most 5 % in 2012 and 2013).

![Field water cut and GOR](figures/02_field_water_cut_and_gor.png)

- **Injection timing is consistent with injected water, but does not prove it.** Injection began in April 2008 (F-4; F-5 followed in August 2008). F-12 and F-14 reach base-case breakthrough 20 and 15 months later. Annual injected volume is 1.10 to 1.51 times produced liquid in the full years (surface volumes, not voidage replacement).

## Data quality

15,634 raw rows reduce to 8,752 cleaned rows (56 %), almost entirely injection records and leading or trailing zero rows. Only 3 individual values were repaired and 2 part-day rows with negative water were removed. Total produced water changes by +0.0029 %. 175 missing calendar dates are reported but never filled (85 each in F-12 and F-14). Flagged records are kept, not deleted; see the data dictionary at the end of Notebook 1.

![Record coverage by well](figures/01_record_coverage.png)

## Limitations

- All findings come from allocated daily production volumes. There are no well tests, PVT data, reservoir pressures, saturations or tracer data.
- Units are not stored in the sheet. Volumes are taken as Sm3/day and pressures as bar, following the Volve documentation.
- The thresholds (0.10 water cut, 90 days, 12 hours on stream, 10-day shut-ins, 0.10 step, 20 % gas rise) are choices. The sensitivity window shows how much the dates move, and other values would shift them.
- Confidence tiers are screening labels set by written rules, not statistical confidence intervals.
- Whether a step after a restart is reservoir water or an operating or allocation effect cannot be decided from this file, and neither can whether the water came from injection or an aquifer.
- The injection comparison uses surface volumes only, and 2.9 % of injection readings are missing and counted as zero.
- F-5 has too few producing days to be assessed.

## Repository structure

```
volve-water-gas-breakthrough-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── VOLVE_DATA_LICENCE.txt        # licence of the Equinor Volve data
├── data/
│   ├── README.md                 # where to get the data file and what it contains
│   ├── raw/                      # place the downloaded Excel file here (not tracked)
│   └── processed/                # written by Notebook 1 (not tracked)
├── notebooks/
│   ├── 01_volve_data_cleaning_and_audit.ipynb
│   └── 02_volve_water_gas_breakthrough_analysis.ipynb
├── figures/                      # 01_* from Notebook 1, 02_* from Notebook 2
└── results/                      # CSV tables written by the notebooks
    ├── 01_audit_summary.csv
    ├── 01_cleaning_log.csv
    ├── 02_breakthrough_scorecard.csv
    ├── 02_onset_sensitivity.csv
    ├── 02_shut_in_events.csv
    ├── 02_gor_agreement.csv
    └── 02_field_annual_summary.csv
```

## How to reproduce

```bash
git clone https://github.com/568kenneth/volve-water-gas-breakthrough-analysis.git
cd volve-water-gas-breakthrough-analysis
python -m venv .venv
# Windows: .venv\Scripts\activate     Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
# download the data file and place it in data/raw/ (see data/README.md)
jupyter lab
```

Run `notebooks/01_volve_data_cleaning_and_audit.ipynb` first (Run All), then `notebooks/02_volve_water_gas_breakthrough_analysis.ipynb`. Notebook 2 reads the files Notebook 1 writes to `data/processed/`. No random numbers are used, so results are identical on every run. Figures are saved to `figures/` and tables to `results/`. The saved notebook outputs were produced with Python 3.12.3, pandas 3.0.6 and NumPy 2.5.4.

## Tools

Python, pandas, NumPy, Matplotlib, Jupyter.

## Data acknowledgement

Production data: Equinor Volve dataset. Data publisher: Equinor ASA. Data owners: Equinor (operator), ExxonMobil (partner), Bayerngas (partner) and the Norwegian Petroleum Directorate (NPD). The data is published under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 licence (https://creativecommons.org/licenses/by-nc-sa/4.0/); see [`VOLVE_DATA_LICENCE.txt`](VOLVE_DATA_LICENCE.txt). The data is provided "as is". The raw data file, and the cleaned tables derived from it, are not redistributed in this repository.

## Author

Eburison Kenneth, BSc Petroleum Engineering, KNUST.
