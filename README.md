# Water and Gas Breakthrough Analysis: Equinor Volve Producers

**Status:** Completed analysis (notebook runs end to end and reproduces the results below).

Do the Volve oil producers show **water breakthrough**, **gas breakthrough**, both or neither, and when did it start? The notebook screens five producers using water cut and gas-oil ratio (GOR), separates gradual reservoir trends from operating events, and checks whether the gas data can be trusted.

## Engineering problem

Breakthrough shows up as a steady rise in water cut (water) or GOR (gas). Operating events such as shut-ins and interventions can mimic or hide it, so the analysis separates the two.

## Data

- Equinor **Volve** field, daily production sheet (producers, 2008 to 2016).
- Five oil producers analysed (F-1 C, F-11, F-12, F-14, F-15 D); F-12 and F-14 in detail. F-5 is excluded because it has too few producing days.
- The raw file is **not included**. See [`data/README.md`](data/README.md) for the source and how to place it.

## Method

1. Keep producing days only (oil above zero and at least 12 hours on stream). Negative water volumes are treated as metering errors.
2. Compute water cut and GOR, smoothed with a 30-day rolling median.
3. **Onset rule:** breakthrough starts when the smoothed water cut reaches 0.10 and stays there for 90 producing days.
4. Examine every shut-in of 10 days or more (14 producing days before and after).
5. Classify each calendar year per well using start-versus-end changes (water cut rise of 0.10 or more, GOR change of 20 % or more).
6. Check the gas data for allocation, then use field totals for the gas question.

## Key results

| Well | Breakthrough onset | Years after first oil | Water cut one year later |
|---|---|---|---|
| F-14 | 10 Aug 2009 | 1.1 | 0.57 |
| F-12 | 2 Jan 2010 | 1.9 | 0.72 |
| F-11 | 4 Apr 2014 | 0.7 | 0.31 |
| F-1 C | 28 Jun 2014 | 0.2 | 0.75 |
| F-15 D | 25 Aug 2015 | 1.6 | n/a (data ends first) |

![Water cut and onset](figures/02_water_cut_and_onset.png)

- **Water breakthrough is clear in all five producers.** Water cut rises steeply after onset and reaches about 0.9 or more in the older wells.
- **No gas breakthrough was detected.** Field GOR rises only about 10 % (145.7 to 159.8 Sm3/Sm3) over eight years, and no yearly window reaches the 20 % limit.
- **Well-level GOR cannot be trusted:** F-12 and F-14 report the same GOR (within 0.01) on 66 % of the days when both produce, which points to allocated gas. Gas conclusions therefore rest on the field total.
- **An operating event matters:** after a 33-day shut-in (30 Nov 2014 to 1 Jan 2015), F-12 restarted with water cut down from about 0.96 to 0.24 and oil up from about 180 to about 830 Sm3/day. That is not gradual reservoir behaviour and must be kept separate from the breakthrough trend. The water cut then climbed back to about 0.77 by the end of 2015.

![F-12 event window](figures/05_event_window_F12.png)

## Limitations

- Units are assumed (Sm3/day, bar) because the sheet does not state them.
- The thresholds (0.10, 90 days, 20 %, 10-day shut-ins) are choices; other values would shift the dates.
- The cause of the 2014 to 2015 change in F-12, and whether the water came from injection or an aquifer, cannot be determined from this file.
- Yearly start-versus-end windows can miss changes within a year.

## Repository structure

```
volve-water-gas-breakthrough-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── VOLVE_DATA_LICENCE.txt   # licence of the Equinor Volve data
├── data/
│   └── README.md            # where to get the data file
├── notebooks/
│   └── Volve_Water_Gas_Breakthrough_Analysis.ipynb
├── figures/                 # charts produced by the notebook
└── results/                 # CSV tables produced by the notebook
```

## How to reproduce

```bash
git clone https://github.com/568kenneth/volve-water-gas-breakthrough-analysis.git
cd volve-water-gas-breakthrough-analysis
python -m venv .venv
# Windows: .venv\Scripts\activate     Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
# download the data file and place it in data/ (see data/README.md)
jupyter lab notebooks/Volve_Water_Gas_Breakthrough_Analysis.ipynb
```

Run all cells (about 10 seconds). No random numbers are used, so results are identical on every run. Charts are saved to `figures/` and tables to `results/`.

## Tools

Python, pandas, NumPy, Matplotlib, Jupyter.

## Data acknowledgement

Production data: Equinor Volve dataset. Data publisher: Equinor ASA. Data owners: Equinor (operator), ExxonMobil (partner), Bayerngas (partner) and the Norwegian Petroleum Directorate (NPD). The data is published under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 licence (https://creativecommons.org/licenses/by-nc-sa/4.0/); see [`VOLVE_DATA_LICENCE.txt`](VOLVE_DATA_LICENCE.txt). The data is provided "as is". The raw data file is not redistributed in this repository.

## Licence

Source code: MIT Licence (see `LICENSE`), limited to the code only.

Volve data and everything derived from it (`results/`, `figures/`, notebook outputs): CC BY-NC-SA 4.0, credit Equinor, non-commercial use, no resale (see `VOLVE_DATA_LICENCE.txt`).

## Author

Eburison Kenneth, BSc Petroleum Engineering, KNUST.
