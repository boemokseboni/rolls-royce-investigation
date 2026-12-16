# Raw sources

The notebooks expect the raw files in this layout. The public ones are in the repository (Companies House accounts and FRED series); the BMW reports and Kelley Blue Book pages are not, for the reasons below.

```
data/raw/
  bmw/
    BMW Group download center.html                       saved copy of the BMW Group download-centre page
    BMW Group Corporate Reports & Quarterly Figures.html saved copy of the reports page
    pdf/    22 BMW Group annual and quarterly reports (2006-2025), downloaded from bmwgroup.com
    xlsx/   13 BMW key-figure and ten-year-comparison spreadsheets
  companies_house/
    rrmc_filings.csv     filing list from the Companies House API (written by notebook 02)          [included]
    accounts/            RRMC_accounts_1998.pdf ... RRMC_accounts_2025.pdf, 28 scanned filings    [included]
  kbb/
    research_pages/      74 Kelley Blue Book research pages, saved by hand from a browser
    listings/            84 Kelley Blue Book search-results pages + 1 listing page, saved by hand on 4 Nov 2026
  fred/                  4 FRED series CSVs (downloaded by notebook 03)                         [included]
```

- **BMW:** save the download-centre pages from your browser ("Webpage, HTML only"); notebook 01 lists every report link in them. Download the reports into `bmw/pdf/` and the spreadsheets into `bmw/xlsx/`.
- **Companies House:** the 28 filings are included (UK public record, company number 03522604). To download them again, set `CH_API_KEY` (free key from developer.company-information.service.gov.uk) and run notebook 02.
- **Kelley Blue Book:** KBB blocks automated requests and does not allow scraping. Pages were opened and saved by hand; the notebooks list the links to save.
- **FRED:** the four series are included as downloaded; notebook 03 uses them unless `REFRESH = True` (no key needed).
