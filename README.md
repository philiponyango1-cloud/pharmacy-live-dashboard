# Town Pharmacy Network — Live 3-Branch POS & Drug Dispatch Dashboard

A real-time pharmacy operations, Point of Sales (POS), and inventory dispatch dashboard monitoring **CBD**, **Westgate**, and **Kilimani** branches in **Kshs**. Designed with a single-screen (`100dvh`) responsive layout that fits cleanly on mobile phones (`9:16` portrait) and desktop monitors without scrolling.

🔗 **Live Demo:** https://github.io

---

## Key Features
- **1-Second Live POS Telemetry:** Real-time combined revenue (`Kshs`), till receipt counts, and branch-by-branch sales performance across **CBD**, **Westgate**, and **Kilimani** (M-Pesa, Cash, Insurance, and Card).
- **10-Pack Reorder Threshold Line:** Interactive Chart.js bar visualization with a horizontal dashed red threshold line (`10 packs`) and cell-level threshold progress meters that automatically turn red when stock runs low.
- **Explicit Drug Restock & Dispatch Alerts:** A live top banner and collapsible **Restock ▾** dropdown naming the exact low-stock drugs (e.g., *Amoxicillin 500mg*, *Artemether/Lumefantrine*), target branch, and remaining pack count.
- **1-Click Inter-Branch Dispatch & Supplier Restock:**
  - **`Dispatch 15 ➔`**: Transfers 15 packs from a surplus sister branch in town, immediately restoring stock above the 10-pack threshold and logging a live rider dispatch (`IN TRANSIT` ➔ `DELIVERED`).
  - **`Restock 30 ➔`**: Logs an immediate 30-pack distributor replenishment when town-wide stock is low.
- **1-Click CSV Export (`⬇ Export CSV`):** Generates a timestamped procurement and dispatch spreadsheet (`pharmacy_restock_YYYY-MM-DD.csv`) ready for Excel or supplier ordering.

---

## Architecture: Demo Mode vs. Production Mode
- **GitHub Pages Demo Mode:** Runs a 1-second client-side JavaScript POS simulation engine (`setInterval(..., 1000)`) so stakeholders and recruiters can test real-time inventory depletion, threshold alerts, and inter-branch dispatching with zero backend latency.
- **Production Multi-Branch Upgrade Path:** Each branch's local POS database (SQL Server, MySQL, or SQLite) runs a lightweight Python sync worker that strips patient-identifying details (PII) and pushes anonymized sales, batch expiry dates, and stock counts to a central cloud hub (e.g., Firebase Realtime Database or Google Sheets API).

---

## Repository Structure
```text
pharmacy-live-dashboard/
├── index.html   # Single-file 9:16 mobile & desktop live dashboard + Chart.js
└── README.md    # Project overview, features & production architecture
```

---

## Tech Stack
- **Frontend:** HTML5, CSS Grid / Flexbox (`100dvh` single-screen fit), Vanilla JavaScript, Chart.js
- **Hosting:** GitHub Pages

