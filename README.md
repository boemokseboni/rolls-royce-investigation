# Rolls-Royce OSINT Investigation

How many cars does Rolls-Royce build, what does the factory charge for them, and what do they cost in the US? Rolls-Royce Motor Cars publishes almost nothing itself, so this project rebuilds the picture from open sources: BMW Group annual reports, the Goodwood factory company's scanned accounts at Companies House, manufacturer US list prices, and a one-day snapshot of every Rolls-Royce for sale in the US.

The focus is **data collection and verification**: finding the sources, getting numbers out of PDFs, scanned images and web pages, and proving each number is right. The analysis of the collected data has not been run yet and is planned as a next step.

**Project page:** [boemokseboni.github.io/projects/rolls-royce-osint](https://boemokseboni.github.io/projects/rolls-royce-osint/), with an interactive trail from a scanned filing to the final dataset.

![Rolls-Royce deliveries and factory revenue per car, 2003-2025](figures/rolls_royce_volumes_and_revenue_per_car.png)

## What is in this repository

| Notebook | What it does | Main techniques |
|---|---|---|
| [01 · BMW Group reports](notebooks/01_bmw_annual_reports.ipynb) | Extracts every Rolls-Royce delivery and production figure from 22 BMW reports (2006–2025) into one series for 2003–2025 | PDF text extraction (pdfplumber, PyMuPDF), table parsing with regular expressions, cross-report reconciliation |
| [02 · Companies House accounts](notebooks/02_companies_house_accounts.ipynb) | Downloads 28 scanned annual accounts through the Companies House API, OCRs 855 pages and rebuilds the P&L, revenue split and 19 narrative figures | REST API, Tesseract OCR with word positions, rule-based OCR correction, accounting-identity checks |
| [03 · US list prices](notebooks/03_us_list_prices_kbb.ipynb) | Rebuilds the US list price of every trim and model year (2005–2027) from Kelley Blue Book research pages and lines it up with model generations and inflation | Next.js / Apollo state parsing, link discovery, FRED economic data |
| [04 · US cars for sale](notebooks/04_us_listings_kbb.ipynb) | A snapshot of the 1,040 Rolls-Royce listings on Kelley Blue Book on 4 November 2026, cleaned and flagged | Next.js stream decoding, pagination-cap workaround, de-duplication, privacy scrubbing |
| [05 · Published datasets](notebooks/05_build_published_datasets.ipynb) | Builds the final datasets, data dictionary and Excel workbook below | pandas, openpyxl |

```mermaid
flowchart LR
    A[BMW Group reports<br/>22 PDFs] -->|01 PDF parsing| D[(Annual dataset<br/>2003-2025)]
    B[Companies House<br/>28 scanned accounts] -->|02 API + OCR| D
    C[Kelley Blue Book<br/>74 research pages] -->|03| E[(US list prices<br/>by trim and year)]
    F[Kelley Blue Book<br/>84 results pages] -->|04| G[(US listings<br/>summaries)]
    H[FRED] --> E
    D --> I[05 · CSV + Excel]
    E --> I
    G --> I
```

## The datasets

All in [`data/processed/`](data/processed), as CSV files and as one formatted workbook, [`Rolls-Royce_OSINT_dataset.xlsx`](data/processed/Rolls-Royce_OSINT_dataset.xlsx) (About sheet, data dictionary, one filterable table per dataset). Every column is defined in [`data_dictionary.csv`](data/processed/data_dictionary.csv).

| File | Contents |
|---|---|
| `rolls_royce_annual_2003_2025.csv` | One row per year: deliveries and production (total and by model), the full profit and loss account, vehicle and commission revenue, revenue per car, brand royalty, employees, wages, capital spending, dividends and more |
| `rolls_royce_source_values.csv` | 1,513 values, each with the document and page it was read from, whether it is the preferred value, and any correction note |
| `us_list_prices_by_trim.csv` | 148 trims, model years 2005–2027: US list price, generation, series, body, edition and main specifications |
| `us_base_list_price.csv` | Base-model US list price for each model and model year, also in constant 2025 dollars |
| `us_listings_summary_*.csv`, `us_listings_retained_value.csv`, `us_listings_colours.csv` | Summaries of the cars for sale on 4 November 2026: by model, model year, trim, state; asking price as a share of the original list price by age; colours |

## Sources and working files

Everything that comes from a public source is in the repository, so each step can be checked, not just the result:

| Folder | What is in it |
|---|---|
| [`data/raw/companies_house/accounts/`](data/raw/companies_house/accounts) | The 28 scanned annual accounts of Rolls-Royce Motor Cars Limited (1998–2025), as filed at Companies House |
| [`data/raw/fred/`](data/raw/fred) | The four FRED series used for inflation and the exchange rate |
| [`data/interim/`](data/interim) | The working stages: every figure as printed in each BMW report, every numeric row and money amount the OCR read from the accounts, the index of note headings, the P&L from every filing with the 24 hand corrections and their reasons, and the narrative figures compared between filings ([details](data/interim/README.md)) |

Kept out on purpose: the BMW reports (copyrighted; links in [`data/raw/README.md`](data/raw/README.md)), the saved Kelley Blue Book pages and the individual listings (KBB's terms), and the large OCR caches.

## How the numbers were checked

- **BMW volumes:** every model table adds up to its printed total; the parser for older reports had to reproduce the newer reports' values exactly before it was used; every value was compared by eye with the report page. Differences between reports are explained (BMW's 2019 revision of 2015–2018 deliveries after a US SEC investigation).
- **Factory accounts:** all 28 filings are scanned images. OCR errors are found without looking at the pages, using accounting identities (revenue + cost of sales = gross profit, and so on) and by comparing each year's figures with the prior-year column of the next report. 24 P&L values and 8 narrative values were corrected by hand, each with its reason, and every P&L value was then checked against the scanned page.
- **US list prices:** the list of pages to collect came from Kelley Blue Book's own links and catalogue, so no model year was missed; price jumps were checked against model changes in both KBB's text and the factory accounts, and against a Rolls-Royce dealer's price list.
- **US listings:** Kelley Blue Book serves at most 300 cars per search, so searches were split by model, trim, condition and model year until every split was complete, then de-duplicated by listing ID and VIN.

## Findings so far

- Deliveries grew from 300 cars in 2003 to a peak of 6,032 in 2023; the Cullinan SUV has been the best-selling model since 2019.
- The factory's revenue is a sale to the BMW group's sales company, booked when cars leave Goodwood, so revenue per car is a transfer price, not a retail price. It fell to about £92k–£112k per car in 2010–2016 as the cheaper Ghost took over, and has risen to £168k (2025).
- From 2018 the factory also earns a brand royalty from the sales company (£99m in 2025; about £15k–£19k per car delivered since 2018).
- US list prices have mostly tracked US inflation. Rolls-Royce held them almost flat through the 2022 inflation spike and caught up afterwards; when the pound fell in 2016–17, US prices did not, so the same US price was worth 10–16% more in pounds.
- No public financial data exists between the factory and the dealers: the sales company (Rolls-Royce Motor Cars GmbH, Munich) is exempt from publishing accounts, and BMW reports Rolls-Royce only inside its automotive segment.

## Data use, privacy and limitations

- **Kelley Blue Book** blocks automated access and its terms do not allow scraping or redistribution. Pages were opened and saved by hand in a browser, and **no row-level KBB data is published**: no saved pages, no individual listings, no KBB valuations. The listing tables are aggregates of at least three cars, without minimum or maximum prices. List prices (MSRP) are the manufacturer's published prices.
- **BMW Group reports** are copyrighted and are not included; download them from the [BMW Group download centre](https://www.bmwgroup.com/en/investor-relations/company-reports.html). The figures extracted from them are published with page references.
- **Companies House** filings are UK public records; all 28 are included, and notebook 02 can download them again with a free API key.
- **Privacy:** saved web pages record the visitor's location. The notebooks drop every location, session and IP field and remove the town and ZIP code from file names, links and text.
- **Coverage gaps:** the US listing snapshot covers 1,036 of the 1,074 cars KBB reported (about 40 classics under "Other Rolls-Royce models" were not collected); Phantom 2017 has no published US price and is imputed; model-level deliveries for 2015–2017 exist only on BMW's original (pre-revision) basis.

## Reproducing the work

```bash
pip install -r requirements.txt     # plus Tesseract OCR for notebook 02
```

The Companies House accounts and FRED series are already in `data/raw/`; add the BMW reports and Kelley Blue Book pages as described in [`data/raw/README.md`](data/raw/README.md), then run the notebooks in order from the `notebooks/` folder. Working files go to `data/interim/` (the public-source ones are tracked, the rest are ignored); final datasets to `data/processed/`. Notebook 02 needs a Companies House API key in the `CH_API_KEY` environment variable only to download the filings again; the first OCR run takes about 25 minutes, and its results are cached after that.

## Next steps

- Model-mix regression: estimate the factory price of each model from revenue and model volumes, using the US list-price paths from notebook 03.
- Depreciation and pricing analysis of the US listings.
- UK MOT (roadworthiness test) records for the secondary market.
