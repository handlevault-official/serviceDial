# HandleVault · `serviceDial`

![HandleVault serviceDial Hero Banner](assets/servicedial.svg)

[![Open Live View on GitHub Pages](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-0f766e?style=for-the-badge&logo=github)](https://handlevault-official.github.io/serviceDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1d4ed8?style=for-the-badge)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-b45309?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/handlevaultofficial)

> Double-wheel pacing and workflow dial for **Hospitality, Food Service & Tourism** — plan and pace event & booking prep, mise-en-place & stock checks, live service windows, and post-event wraps from a single local-first interface.

## 🌐 Open Live View

- **Live View (`index.html`):** [https://handlevault-official.github.io/serviceDial/](https://handlevault-official.github.io/serviceDial/)
- **Icon `152x152`:** [https://handlevault-official.github.io/serviceDial/icon-152.png](https://handlevault-official.github.io/serviceDial/icon-152.png)
- **Icon `192x192`:** [https://handlevault-official.github.io/serviceDial/icon-192.png](https://handlevault-official.github.io/serviceDial/icon-192.png)
- **Icon `512x512`:** [https://handlevault-official.github.io/serviceDial/icon-512.png](https://handlevault-official.github.io/serviceDial/icon-512.png)
- **Web App Manifest (`manifest.json`):** [https://handlevault-official.github.io/serviceDial/manifest.json](https://handlevault-official.github.io/serviceDial/manifest.json)

> **GitHub Pages:** Deployed via GitHub Actions (**Static HTML** workflow in `.github/workflows/static.yml`) directly from the `main` branch with `.nojekyll` at the root.

---

## Table of Contents

- [How the Double-Wheel Dial Works](#how-the-double-wheel-dial-works)
- [Workflow Modes & Checkpoint Profiles](#workflow-modes--checkpoint-profiles)
- [Key Capabilities](#key-capabilities)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License & Support](#license--support)

---

## How the Double-Wheel Dial Works

1. **Outer Stage Dial** — Drag the outer wheel (or use arrow keys, `-1 Day` / `+1 Day` buttons, or the date input) to shift your target booking, event, or service date (`15°` per day).
2. **Inner Checkpoint & Buffer Ring** — Displays live calculated checkpoint dates around the dial and lets you drag the inner ring to flex your **Prep, Turnaround & Service Buffer** (`-7d` to `+14d`).
3. **Center Tap Hub** — Shows the active hospitality mode, anchor date, and readout; tap the hub to step forward `+1` day.
4. **Copyable Shift & Event Brief** — Formats dated checkpoints into a ready-to-paste summary for BEOs (Banquet Event Orders), kitchen prep sheets, tour rosters, or shift handovers.

---

## Workflow Modes & Checkpoint Profiles

| Mode | Pacing Focus | Computed Checkpoints |
| :--- | :--- | :--- |
| **01 Event & Booking Prep** | Guest counts, menus, itineraries & venue setup | Reservation & Guest Lock · Menu / Itinerary Finalize · Vendor & Seating Prep · Event / Arrival Target |
| **02 Mise-en-Place & Stock Check** | Par levels, ingredient prep & station readiness | Par & Inventory Count · Market / Supplier Order · Prep & Mise-en-Place · Line & Station Ready |
| **03 Service Window** | Peak service, banquet execution & guest flow | Pre-Shift Briefing · Doors / Seating Open · Peak Service Check · Last Call & Service Close |
| **04 Post-Event Wrap** | Breakdown, waste/cost log & guest follow-up | Teardown & Reset · Inventory & Waste Log · Guest Follow-Up & Notes · Post-Event Wrap Complete |

---

## Key Capabilities

- **Zero-Backend, Local-First:** All state, dial positions, buffer offsets, and preferences stay local in your browser (`localStorage`).
- **Self-Contained Static App:** `index.html` runs directly in modern browsers or over GitHub Pages with no Node.js or build step required.
- **PWA Ready:** Includes `manifest.json` and app icons (`152x152`, `192x192`, `512x512`) for home-screen installation on kitchen, front-desk, or coordinator devices.

---

## Quick Start

### Option 1: Open Live on GitHub Pages
Open [https://handlevault-official.github.io/serviceDial/](https://handlevault-official.github.io/serviceDial/) in any modern browser and optionally install it via your browser's **Install / Add to Home Screen** option.

### Option 2: Direct Local Browser Open
Clone or download this repository and open `index.html` directly in your browser.

```bash
git clone [https://github.com/handlevault-official/serviceDial.git](https://github.com/handlevault-official/serviceDial.git)
cd serviceDial

Project Structure
serviceDial/
├── .github/
│   ├── FUNDING.yml                  # Ko-fi funding configuration (handlevaultofficial)
│   └── workflows/
│       └── static.yml               # GitHub Actions Static HTML deployment workflow
├── assets/
│   └── servicedial.svg              # Hero banner graphic
├── .nojekyll                        # Serves static files on GitHub Pages without Jekyll
├── icon-152.png                     # PWA icon (152x152)
├── icon-192.png                     # PWA icon (192x192)
├── icon-512.png                     # PWA icon (512x512)
├── index.html                       # Self-contained serviceDial application
├── LICENSE                          # MIT License
├── manifest.json                    # Web App Manifest configuration
└── README.md                        # Project documentation

Troubleshooting
GitHub Pages shows 404: Confirm Settings → Pages → Build and deployment → Source is set to GitHub Actions and that the Deploy static content to Pages workflow succeeded on the main branch.
Icon or manifest not showing: Hard-refresh (Ctrl+F5 or Cmd+Shift+R) and check Application → Manifest in browser DevTools to confirm icon-152.png, icon-192.png, icon-512.png, and manifest.json return 200 OK.
License & Support
Copyright & License: © 2026 HandleVault. Released under the MIT License.
Support: Support HandleVault tools on Ko-fi (see also .github/FUNDING.yml).
