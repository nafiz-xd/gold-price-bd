# Gold Price BD

Bangladesh gold price calculator — karat rates per bhori and per gram, a bhori / ana / ratti / gram converter, making charge + VAT breakdown, and a BAJUS price-history chart.

## What it does

- **Karat selector** — 22K, 21K, 18K and Traditional, with live per-bhori and per-gram rates.
- **Weight converter** — type in bhori, ana, ratti or grams; the other three convert live (1 bhori = 16 ana = 96 ratti = 11.664 g). Quick presets: 1 ana, 2 ana, 1 bhori, 2 bhori.
- **Full price breakdown** — gold value + making charge (default 6%, editable) + VAT 5% on the making charge only (the real Bangladesh rule), with a grand total.
- **Price-history chart** — canvas chart seeded with real BAJUS 22K prices (19–25 Nov 2026); hover/tap a point to see its value.
- **Update today's rate** — enter a new 22K bhori price; other karats scale by fixed ratios (21K ×0.955, 18K ×0.820, Traditional ×0.669) and a dated snapshot is appended to the history, so the chart grows honestly from real entries.

## How to use

Open `index.html` in any browser — no server, no build step. Everything is stored in your browser's localStorage, so your updated rates and history survive reloads on the same device/browser.

## Data sources

- Rates: **BAJUS** (Bangladesh Jewellers Association) via news reports, 25 November 2026 — 22K ৳1,96,830/bhori (৳16,875/g), 21K ≈ ৳1,87,978, 18K ≈ ৳1,61,472, Traditional ≈ ৳1,31,588.
- Price history (22K/bhori): 19 Nov ৳2,13,924; 20 Nov ৳2,01,146; 22 Nov ৳1,94,964; 23 Nov ৳1,98,113; 24 Nov ৳1,99,688; 25 Nov ৳1,96,830.

Rates change daily — verify at the shop.

Built by Nafiz Bin Azad.
