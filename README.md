<img src="assets/branding/logo.svg" width="180" alt="Project Nova">

# Project Nova — Supply Chain & Production Intelligence

**An interactive portfolio project for apparel production planning.** It brings three planning inputs into one browser workspace so planners can prioritize late orders, explain changes between WIP snapshots, and trace merchandise exceptions to individual purchase orders.

[Launch the live demo](https://m0hamed-atif.github.io/project-nova-supply-chain-intelligence/) · [Read the case study (PDF)](docs/case-study.pdf) · [Download the project](https://github.com/m0hamed-atif/project-nova-supply-chain-intelligence/releases/latest)

![Order and Planning overview with production workload, delivery months, and warehouse stock](docs/screenshots/order-planning.png)

## What to explore

| Business question | Where to look |
| --- | --- |
| Which orders or stages need follow-up? | **Production Stage** and **Action Center** show workload and delivery urgency, with drill-through to PO details. |
| What moved since the last planning snapshot? | **WIP History** compares quantities, stages, delivery dates, months, and assignments. The comparison loads automatically in Demo Mode. |
| Why do the system and WIP files disagree? | **System vs WIP** matches merchandise keys, flags unmatched and conflicting rows, and reconciles quantities. |
| What should management see? | **Executive Presentation** generates a dated, printable report from the current dashboard and filters. |

[WIP comparison](docs/screenshots/wip-changes.png) · [Reconciliation view](docs/screenshots/system-reconciliation.png) · [Executive report](docs/screenshots/executive-report.png)

## How it works

Current WIP, historical WIP, and the system extract feed a browser-based application built with **JavaScript, SheetJS, and IndexedDB**. The current and historical inputs are compared by merchandise key. System reconciliation uses a distinct set of valid WIP keys so multiple purchase orders for the same key do not multiply system quantities.

[Architecture](assets/diagrams/system-architecture.svg) · [Data flow](assets/diagrams/data-flow.svg) · [WIP comparison logic](assets/diagrams/wip-comparison-flow.svg) · [Reconciliation logic](assets/diagrams/reconciliation-flow.svg)

The demo uses **246 synthetic current WIP records** and opens directly in the browser. User Data Mode starts empty. For a local preview, extract the release ZIP, run **python -m http.server 8000** in the extracted Project-Nova folder, and open **http://localhost:8000/**. [User guide](docs/user-guide.html) · [Sample CSVs](data/sample-data.zip)

## Developer

**Mohamed Atif** · Data Engineering · Analytics Engineering · Business Intelligence

[LinkedIn](https://www.linkedin.com/in/m0hamed-atif/) · [GitHub profile](https://github.com/m0hamed-atif)

Third-party notices: [SheetJS](vendor/LICENSE) · [Inter](vendor/Inter-OFL.txt).
