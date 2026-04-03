# Nxt_dashboards_CcaaS

Static **contact center (CCaaS) analytics dashboard** and a matching **data dictionary** so you can align metric definitions, wire real telephony data, and customize KPIs with confidence.

**Repository:** [github.com/Mr-Raju/Nxt_dashboards_CcaaS](https://github.com/Mr-Raju/Nxt_dashboards_CcaaS)

---

## What this project is

| Piece | Purpose |
|--------|--------|
| **Dashboard (HTML)** | Single-page executive-style view: KPI cards (missed calls, voicemails, IVR containment/abandon, queue abandons, service level, ASA, AHT, FCR, occupancy, adherence, callbacks, CSAT), Chart.js charts (outcome mix, hourly volume, IVR funnel, queue health), and a sample “live queue” table. |
| **Data dictionary (Markdown)** | Tabular reference: every widget and attribute, description, industry-style formulas, and why each metric exists. |
| **Data dictionary (XLSX)** | Same content in a multi-sheet workbook with headers, filters, and wrapped text for stakeholders who prefer Excel. |
| **Export script (Python)** | Regenerates the `.xlsx` from the structured definitions in the script (keep in sync when you add or rename metrics). |

The dashboard ships with **illustrative sample data**. Replace static values and chart arrays with API or warehouse queries when you connect your CCaaS platform (Genesys, Amazon Connect, Five9, Nextiva NCC, etc.).

---

## Quick start

### View the dashboard

Open the HTML file in a browser (double-click or “Open with”):

```bash
open ccaas-contact-center-dashboard.html
```

Or serve locally if you prefer:

```bash
python3 -m http.server 8080
# Visit http://localhost:8080/ccaas-contact-center-dashboard.html
```

### Read the dictionary

- **Markdown:** `ccaas-contact-center-dashboard-data-dictionary.md`
- **Excel:** `ccaas-contact-center-dashboard-data-dictionary.xlsx`

### Regenerate the Excel file

Requires Python 3 and `openpyxl`:

```bash
python3 -m venv .venv-xlsx
source .venv-xlsx/bin/activate   # Windows: .venv-xlsx\Scripts\activate
pip install openpyxl
python scripts/export-data-dictionary-xlsx.py
```

Output is written to the repo root: `ccaas-contact-center-dashboard-data-dictionary.xlsx`.

---

## Repository layout

```
Nxt_dashboards_CcaaS/
├── README.md
├── .gitignore
├── ccaas-contact-center-dashboard.html          # Main dashboard UI
├── ccaas-contact-center-dashboard-data-dictionary.md
├── ccaas-contact-center-dashboard-data-dictionary.xlsx
└── scripts/
    └── export-data-dictionary-xlsx.py             # XLSX generator
```

---

## Customization notes

- KPI elements use `data-metric` attributes (e.g. `offered`, `sl`, `abandon`) as hooks for JavaScript or future API binding—see the dictionary **“6 Metric index”** sheet in the XLSX.
- **Refresh** in the demo randomizes a subset of counts and rebuilds charts; extend this to fetch aggregates for the selected date range and queue.
- Align **denominators** (e.g. service level vs abandon rate) across the dashboard and your reporting warehouse—see the **“5 Consistency”** sheet in the XLSX.

---

## License

Add a `LICENSE` file if you want to specify terms for reuse. Until then, treat usage as defined by the repository owner.
