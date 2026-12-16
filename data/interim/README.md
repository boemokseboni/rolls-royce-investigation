# Intermediate files (working stages)

These are the in-between stages of notebooks 01 and 02: what the PDF parser and the OCR actually read, before the values were checked and reconciled. They are published so every number in `data/processed/` can be traced back through each step to the page it came from. Only files built from public sources are tracked here; files from Kelley Blue Book pages and the large OCR caches (`*.pkl`) stay out (see `.gitignore`).

| File | Rows | Written by | What it holds |
|---|---:|---|---|
| `rr_bmw_all_vintages.csv` | 361 | 01 | Every Rolls-Royce delivery and production figure as printed in each BMW report, with file, page and table, before reconciliation (a year appears once per report that prints it) |
| `rr_bmw_archive_model_detail.csv` | 42 | 01 | Model-level deliveries from the older (pre-2014) reports, with the model names as BMW printed them |
| `rr_bmw_final.csv` | 23 | 01 | The reconciled BMW series, 2003–2025, with the check that the models add up to the brand total |
| `rrmc_table_rows.csv` | 6,363 | 02 | Every numeric row the OCR found in the 28 scanned accounts: label, note reference, values, lowest word confidence, and whether the row was cleaned |
| `rrmc_text_amounts.csv` | 857 | 02 | Money amounts found in the narrative text (e.g. "£40 million"), with the sentence around them |
| `rrmc_notes_index.csv` | 694 | 02 | Index of every note heading in every filing (year, page, note number, heading), used to find the right page for each figure |
| `rrmc_pl_all_vintages.csv` | 586 | 02 | The profit and loss account as read from each filing, current and prior-year columns; 24 values corrected by hand, each with its reason in `fix_reason` |
| `rrmc_pl_preferred.csv` | 24 | 02 | The chosen P&L value for each year after the cross-checks |
| `rrmc_narrative_candidates.csv` | 639 | 02 | Every candidate value for 19 narrative figures (royalty, employees, wages, capital spending, ...) |
| `rrmc_narrative_series.csv` | 309 | 02 | Each narrative figure per year, compared between the year's own filing and the next year's prior-year column, with the preferred value and any review note |
| `rrmc_vehicle_revenue.csv`, `rrmc_revenue_per_car.csv` | 23 | 02 | Vehicle revenue (excluding commission income) and revenue per car produced and delivered |
| `econ_annual_fred.csv` | 80 | 03 | Annual averages of the four FRED series in `data/raw/fred/` |

Re-running the notebooks overwrites these files with the same content.
