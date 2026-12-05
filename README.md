# Project Nova — Supply Chain & Production Intelligence

A browser-based portfolio project for apparel production planning, WIP change tracking, merchandise reconciliation, and executive reporting.

![Project Nova planning dashboard running on synthetic data](docs/screenshots/order-planning.png)

[Interactive demo](https://m0hamed-atif.github.io/project-nova-portfolio/) · [Case study PDF](docs/case-study.pdf) · [User guide](docs/user-guide.html) · [Sample data](data/sample-data.zip)

## What you can do

| Workflow | What it shows |
| --- | --- |
| Order and production planning | Workload by planner, factory, and stage, with drill-through to purchase orders |
| Production Action Center | Upcoming and overdue items based on stage and planned delivery date |
| System vs WIP | Matched, unmatched, invalid, and conflicting merchandise records |
| WIP History | Changes in quantities, stages, delivery dates, months, and ownership between snapshots |
| Executive Presentation | Print-ready management report from the current dashboard context |

## How it works

![Logical system architecture](assets/diagrams/system-architecture.svg)

The app uses HTML, CSS, JavaScript, SheetJS, and IndexedDB. The demo loads fictional planning and system data, then runs the historical comparison through the same application logic. User Data Mode starts without a sample dataset and uses separate browser storage. For local use, serve this folder over HTTP with **python -m http.server 8000** and open **http://localhost:8000/**.

Action Center uses your device’s current date. Sample snapshots represent 23 and 30 November 2026. Reporting is generated on demand. This edition demonstrates workflows with synthetic records and illustrative screenshots.

## Developer

**Mohamed Atif** · Data Analytics · Business Intelligence · Supply Chain Analytics · AI Automation

[LinkedIn](https://www.linkedin.com/in/m0hamed-atif/) · [GitHub](https://github.com/m0hamed-atif)

Third-party terms: [SheetJS](vendor/LICENSE) · [Inter](vendor/Inter-OFL.txt).
