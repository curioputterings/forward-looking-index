# Four-Pillar Foresight Index — Interactive Explorer

**▶ Live demo: https://curioputterings.github.io/forward-looking-index/**

An interactive, re-weightable dashboard for comparing 64 countries across four foresight pillars:

1. **Forward-looking-ness** — R&D, government effectiveness, government debt, foresight institutions
2. **Climate readiness** — ND-GAIN, renewables share, CO₂ per capita
3. **Age-readiness** — Mercer pension index, 65+ share
4. **Investment in the future** — education spend, PISA, under-5 mortality, Human Capital Index

## Run it

The page is hosted at **https://curioputterings.github.io/forward-looking-index/** — or run it locally.

It's a single, dependency-free file. Just open it:

```bash
open index.html
```

(or double-click `index.html`).

## What it does

- **Drag the pillar weights** to re-rank countries live — the core thesis is that a composite is *a conversation tool, not a verdict*.
- **Toggle indicators on/off**, including the contested *context* indicators (CO₂ per capita, 65+ share, government debt) that are off or flagged by default.
- **Min-max normalisation** (0–100) with optional 5th/95th-percentile **winsorising**, and automatic direction inversion for lower-is-better series.
- **No imputation.** Missing data is shown as missing. A pillar below 50% indicator coverage is excluded from that country's composite, with weights renormalised over the pillars it does have.
- **Presets** (Foresight / Climate / Ageing / Children focus) and per-country drill-down with per-indicator raw values and normalised bars.

## Data

All values are transcribed from `index_dataset.md` (sources: World Bank, IMF, UN/WHO/UNESCO, OECD, Notre Dame ND-GAIN, Our World in Data / Ember, Mercer/CFA). Vintages vary by series; see the caveats in the page footer and in `index_dataset.md`.

The conceptual framing lives in `forward_looking_index`.

## Caveats (read these)

- CO₂ per capita and 65+ share are **context**, not virtue, indicators.
- Government debt direction is genuinely contested (high debt can be structural, e.g. Japan, Singapore).
- The Mercer pension index covers only 48 systems; PISA has many non-participants. These gaps are explicit.
- Treat any single ranking as fragile — change the weights and watch it move.

## Support

If you find this useful, you can support the work:

<a href="https://www.buymeacoffee.com/curioputterings"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-curioputterings-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee — curioputterings" /></a>

☕ **https://www.buymeacoffee.com/curioputterings**
