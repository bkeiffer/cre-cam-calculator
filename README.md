# CRE CAM Reconciliation & Tenant Statement Calculator

**Live demo:** [maplineops-cam-calc.pages.dev](https://maplineops-cam-calc.pages.dev) (Cloudflare Pages)

A free, browser-local **commercial real estate (CRE) CAM reconciliation calculator** for small commercial landlords, family CRE portfolios, and independent property accountants preparing annual common area maintenance (CAM) reconciliations, typically in Q1 (January–March). Enter the building, the operating-expense pool, and the rent roll; the calculator grosses up variable expenses, applies each lease's pro-rata share, base-year stop, and controllable-expense cap, and shows every tenant's balance due or credit against the estimates they paid. Print one tenant's CAM reconciliation statement or every occupied tenant's statement, one per page.

No sign-up and no backend. Your expense pools, rent rolls, and tenant details are saved only in your browser's local storage.

> **Calculation aid — not legal or accounting advice.** CAM charges follow each lease. Mapline Ops is not affiliated with Yardi Systems, MRI Software, STRATAFOLIO, BOMA International, or any property-management software provider.

![CRE CAM Reconciliation Calculator](docs/desktop.png)

## Features

- **Building, occupancy & gross-up:** property and landlord details, reconciliation year, statement date, building GLA, gross-up target occupancy (default 95%), optional occupied-sq-ft override, and prior-year controllable expenses for caps. Occupancy KPIs, gross-up factor, and an occupancy bar with the gross-up target marked.
- **Categorized CAM expense pool:** GL account, category, Controllable vs. Non-controllable classification, gross-up (variable) flag, actual and adjusted amounts. Add or remove lines.
- **GL CSV import:** comma, semicolon, tab, or pipe delimited exports with BOM, preamble rows, quoted fields, currency symbols, and parentheses negatives. Column mapping is auto-detected and editable; duplicate category lines are combined; total rows are skipped.
- **Multi-tenant rent roll:** suite, tenant, occupied/billed flag, leased sq ft, optional pro-rata share override, base-year stop, controllable cap %, cap start year, prior controllable override, monthly estimate, months billed, and estimates-paid override.
- **True-up summary:** per tenant: pro-rata share, controllable after cap, non-controllable, recoverable pool, amount over stop, tenant share, estimates paid, balance, and status (Balance due / Credit / Settled / Not billed), plus building summary and review notes.
- **Printable tenant statement:** statement preview for any tenant, print one statement or all occupied tenants' statements (Letter, one tenant per page).
- **Export & backup:** reconciliation CSV, expense pool CSV, and JSON backup/restore, behind a non-legal/non-accounting-advice review confirmation. CSV exports neutralize spreadsheet formula injection.
- **Sample data:** the fictional five-tenant Saguaro Junction Retail Center (CAM year 2026), plus a downloadable sample GL CSV.
- **Accessible and responsive:** WCAG 2.1 AA contrast, keyboard navigation, visible focus, skip link, and card layouts on small screens.

## Method

- **Gross-up:** actual occupancy = occupied sq ft ÷ GLA. When it is below the gross-up target, each variable expense is multiplied by target ÷ actual occupancy.
- **Pro-rata share:** leased sq ft ÷ building GLA, unless a share override is entered.
- **Controllable cap:** ceiling = prior-year controllable × (1 + cap%) ^ years since the prior year; controllable after cap = min(adjusted controllable, ceiling). Skipped before the cap start year.
- **Base-year stop:** amount over stop = max(0, recoverable pool − stop), applied after the cap.
- **True-up:** balance = tenant share − estimates paid. Money is kept in integer cents and rounded half-up.

## Statement preview

![Tenant CAM reconciliation statement preview](docs/statement-preview.png)

## Mobile

<img src="docs/mobile.png" alt="CRE CAM Reconciliation Calculator on a mobile phone" width="320">

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Files

```
.
├── index.html    # App markup, styles, and logic (single file, no build step)
├── robots.txt
├── guides/      # Guides hub and 2 SEO guides
├── sitemap.xml
├── docs/         # Screenshots used in this README
├── LICENSE
└── README.md
```

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
