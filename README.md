# LabelPrinter Pro

A 100% client-side web app for designing, previewing, and generating print-ready Avery label PDFs from CSV or spreadsheet (TSV) data. No backend is required—all parsing, filtering, and PDF generation run directly in the browser.

## Features

- Paste CSV or tab-separated data directly from Excel / Google Sheets
- Filter records by any column before printing
- Customizable label templates with `<Column>` placeholders and USA / Europe / Canada presets
- Supports Avery 5160, 5161, 5162, 5163, and 5164 label sheets
- Real-time print preview with font size and alignment controls
- Client-side PDF export via `jsPDF`

## Local Development

**Prerequisites:** Node.js 22+

```bash
npm install
npm run dev
```

To build and preview the static production bundle locally:

```bash
npm run build
npm run preview
```

## Deploying to GitHub Pages

This repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that builds the static site and deploys `dist/` to GitHub Pages on every push to `main`.

To enable it on GitHub:
1. Open your repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to `main` (or trigger the workflow manually from the **Actions** tab).
