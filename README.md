# Web to PDF Batch

Save a whole list of web pages as PDF files. Give it a CSV or Excel file with links, and it renders several pages at once with Playwright and Chromium.

## Features

- Renders 5 pages at a time (configurable)
- Reads CSV (comma, semicolon, tab or pipe) and Excel files
- Supports UTF-8, UTF-16 and Windows-1256 (Persian/Arabic) text
- Skips PDFs that already exist, so you can stop and run it again
- Retries failed pages and restarts the browser if it closes
- Never changes your input file

## Install

Requires Python 3.9 or newer.

```bash
pip install -r requirements.txt
playwright install chromium
```

## Usage

```bash
python save_as_pdf.py example.csv -o pdfs
```

Without arguments, it reads `input.csv` and writes to `pdfs/`.

## Input format

```csv
url,license
https://example.com,1001
https://www.python.org,1002
```

- The link column can be named `url`, `link`, `website` or `page`.
- The optional `license` (or `id`, `permit`) column is used as the file name.
- Rows without a name are saved as `row_N.pdf`. Repeated names get `_2`, `_3`.

## Settings

Edit these at the top of `save_as_pdf.py`:

| Setting | Default | Meaning |
|---|---|---|
| `CONCURRENCY` | 5 | Pages rendered at once |
| `DELAY_BEFORE_PDF` | 15 | Seconds to wait before saving |
| `MAX_RETRIES` | 3 | Attempts per link |
| `HEADFUL_MODE` | True | Show the browser window |
| `PDF_OPTIONS` | A3 landscape | Paper size and margins |

## Tests

```bash
pip install pytest
pytest
```

## Responsible use

Only save pages you have permission to copy, and respect each website's terms and rate limits.

## License

MIT
