# Fog & Cloud Forecast Bulletins

A static, front-end tool for preparing daily forecast bulletins for India. It contains two linked pages that share the same look and navigation bar:

- **Fog Bulletin** (`index.html`) – a table-based bulletin with a fog classification table and a Day 1 / Day 2 forecast table.
- **Cloud Bulletin** (`cloud/index.html`) – a cloud-cover bulletin with the same tables plus two India maps (Day 1 and Day 2) coloured from the selections.

There is no backend and no build step. Everything runs in the browser.

## Features

- Forecast date is filled in automatically (IST).
- Day 1 / Day 2 dropdowns for every sub-division. The whole cell takes the colour of the selected category.
- Colour-coded classification table (fog by visibility, cloud by % sky cover).
- Cloud bulletin: maps recolour instantly when a dropdown changes, with a legend for each day.
- Notes box that is included in the exported bulletin.
- Export to PDF:
  - Fog: **Download / Print PDF** uses the browser's print dialog (choose "Save as PDF").
  - Cloud: **Download PDF** generates `Cloud_Forecast_Bulletin.pdf` directly using html2pdf.

## Project structure

```
fog_bulletin_version_2/
├── index.html                 Fog bulletin page
├── app.js                     Fog page logic (tables, colours, notes)
├── data.js                    Fog data: sub-divisions, categories, colours, date helpers
├── style.css                  Shared styles (fog)
├── indian_met_zones.geojson   Map boundaries (not used by the fog page yet)
└── cloud/
    ├── index.html             Cloud bulletin page (includes the PDF export code)
    ├── app.js                 Table building, map drawing (D3), colouring
    ├── data.js                Cloud data: 19 sub-divisions, categories, colours, date
    ├── script.js              Older PDF helper (the page uses the code in index.html)
    ├── style.css              Cloud styles, including PDF-mode rules
    └── indian_met_zones.geojson
```

## Running locally

The fog page works by opening `index.html` in a browser.

The cloud page loads the GeoJSON file with `fetch`, which browsers block on `file://` URLs. Serve the folder instead:

```bash
cd fog_bulletin_version_2
python3 -m http.server 8000
```

Then open `http://localhost:8000/` (fog) or `http://localhost:8000/cloud/` (cloud).

It can also be hosted as-is on GitHub Pages or any static host.

## How to use

1. Open the page. The forecast date is already set to today (IST).
2. Choose a condition for each row under **Day 1** and **Day 2**.
3. (Cloud page) check that both maps show the expected colours.
4. Add anything needed in **Dialog / Notes**.
5. Download or print the PDF.

## Customising

All content lives in each page's `data.js`.

| To change | Edit |
|---|---|
| Rows in the forecast table | `subdivisions` (each entry is `{ state, name }`; rows with the same state are merged into one cell) |
| Categories and colours | `forecastColors` (and `cloudRowColors` so the classification table matches) |
| Classification table text | `cloudBuckets` / `cloudRows` |

Current rows:

- **Fog:** Punjab; Rajasthan (West, East); Gujarat (Saurashtra & Kachh, Gujarat region); Uttar Pradesh (West, East); Madhya Pradesh (West, East).
- **Cloud:** 19 meteorological sub-divisions. Names must match the `ST_NM` values in the GeoJSON for the map colouring to work.

Dropdown text size and cell colouring are set in `style.css` (`select` rules) and in `colorizeSelect()` in `app.js`.

## Dependencies (loaded from CDNs)

- [D3 v7](https://d3js.org/) and TopoJSON client – maps
- [html2pdf.js 0.10.1](https://github.com/eKoopmans/html2pdf.js) – cloud PDF export

An internet connection is needed the first time these load.

## Known notes

- The PDF export captures the page as an image, so text in the PDF is not selectable.
- `indian_met_zones.geojson` (~10 MB) is duplicated in both folders; the cloud page could use a single copy.
- `indexV23` and the file named `cloud /txt` look like leftovers and can probably be deleted.
- The fog page's `app.js` contains filter code for an element (`#fog-filter`) that is not in `index.html`, so it currently does nothing.
- The cloud page also tries to load the GeoJSON from a GitHub URL if the local copy is missing.
