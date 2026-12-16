# EcoDrop-reverse-vending-machine

Smart campus recycling station and anonymous rewards ecosystem built by **Team Fast & Curious** (placed **3rd** at Startup Pitch / **4th** at Problem Hunt Entrepreneurship Idea).

## Overview
EcoDrop encourages students to recycle plastic bottles and aluminium cans at the point of disposal without requiring accounts or collecting personal data. Sorted recyclables are sold in bulk to scrap aggregators to fund a canteen voucher reimbursement pool.

- **Points & Rewards:** 5 points per plastic bottle, 10 points per aluminium can; **50 points = Rs. 50 canteen discount voucher**
- **Privacy First:** Zero sign-up and no personal data collected (uses a random browser `localStorage` ID)
- **Hardware Cost:** Rs. 8,700 estimated BoM (Rs. 6,600 if an ESP32 DevKit is already on hand)

## What's Included
- **Web Prototype (`web-prototype/`):** `kiosk.html`, `wallet.html`, and `cashier.html`
- **Hardware & Costing (`hardware/`):** Wiring schematic and component breakdown
- **Proposal (`docs/`):** Final pitch proposal (`Fast & Curious Proposal_2.pdf`)

## Roadmap
- Complete physical enclosure assembly and run a single-canteen campus pilot
- Validate wholesale scrap weights and buyer rates to measure real-world break-even
- Add future enhancements such as load cells, bin-fill alerts, and AI camera identification
