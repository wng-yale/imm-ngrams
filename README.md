# IMM Ngram Viewer

An interactive tool for exploring word frequency trends in the **Investor's Monthly Manual** (1864–1930), the leading Victorian-era British financial publication.

## [**Launch the Viewer →**](https://wgoetzmann.github.io/imm-ngrams/)

## About the Corpus

The Investor's Monthly Manual was published monthly from 1864 to 1930, providing comprehensive coverage of securities traded on the London Stock Exchange. It included:

- Monthly price tables for stocks, bonds, and railway shares
- Market commentary and editorial content
- Reports on company failures, defaults, and new issues
- Coverage of sovereign debt, colonial securities, and foreign markets

### Corpus Statistics

| Metric | Value |
|--------|-------|
| **Total words** | 88,965,481 |
| **Pages** | 46,953 |
| **Monthly issues** | 781 |
| **Years covered** | 1864–1930 |
| **Indexed vocabulary** | 118,057 unique words |
| **Indexed bigrams** | 170,821 phrases |

## Features

- **Frequency charts**: Plot word frequency as percentage of total text, raw count, or average per page
- **Multi-term comparison**: Separate terms with commas to compare on one chart
- **Phrase search**: Use quotes for two-word phrases (e.g., "sovereign debt")
- **Smoothing**: 3-year or 5-year moving average
- **Year range filter**: Focus on specific periods
- **Shareable URLs**: Every search generates a shareable link
- **Summary statistics**: Total occurrences, peak year, and coverage for each term

## Data Sources

- **1869–1929**: Digitized from the Yale International Center for Finance collection. OCR via Tesseract/ocrmypdf.
- **1865, 1867, 1868, 1930**: Digitized from HathiTrust (Cornell University originals). OCR via Tesseract/ocrmypdf.

## How It Works

This is a purely static site — no server required. Word frequencies are pre-computed and stored as compressed JSON files (~10 MB total). The JavaScript frontend fetches only the data it needs and renders charts client-side using [Chart.js](https://www.chartjs.org/).

## Citation

If you use this tool in your research, please cite:

> Goetzmann, W.N. "IMM Ngram Viewer: Word Frequency Trends in the Investor's Monthly Manual, 1864–1930." Yale School of Management, 2026.

## Author

**William N. Goetzmann**
Edwin J. Beinecke Professor of Finance and Management Studies
Yale School of Management
