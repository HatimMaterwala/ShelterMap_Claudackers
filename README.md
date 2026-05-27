# ShelterMap — Toronto Climate Vulnerability Dashboard

**Seneca Energy Hackathon 2026 | Theme 3: Community Energy, Equity & Sustainability | Problem Statement 2**

ShelterMap is an interactive web dashboard that maps climate vulnerability across Toronto neighbourhoods and identifies where vulnerable populations lack access to warming/cooling centres during extreme weather events.

## The problem

Climate impacts like heatwaves and flooding disproportionately affect vulnerable populations — low-income households, seniors, and communities with aging housing. Many rely on public facilities as warming or cooling spaces during extreme weather, but these shelters are not evenly distributed. Utilities and municipalities need a simple way to see where climate risk and limited shelter access overlap.

## Our solution

ShelterMap computes a **Climate Vulnerability Index (CVI)** for each neighbourhood by combining five normalised indicators:

| Factor | Default weight | Data source |
|--------|---------------|-------------|
| Heat vulnerability | 30% | Toronto Heat Vulnerability Index (open.toronto.ca) |
| Flood risk | 20% | NRCan Flood Hazard Maps (open.canada.ca) |
| Low-income % | 20% | Statistics Canada / Toronto Neighbourhood Profiles |
| Seniors 65+ % | 15% | Statistics Canada Census |
| Cooling-centre distance gap | 15% | Computed from cooling centre locations vs. neighbourhood centroids |

**CVI = Σ (factor_score × weight) / Σ weights**

All weights are **adjustable in real time** — users can explore how different policy priorities shift the ranking. This makes the tool useful for both emergency planning (weight heat and flood higher) and equity planning (weight income and seniors higher).

## Features

- **Interactive Leaflet map** with neighbourhood vulnerability bubbles (sized and coloured by CVI score) and cooling centre pins
- **Adjustable index weights** — drag sliders to re-prioritise factors and watch the map and ranking update live
- **Ranked neighbourhood list** — click any neighbourhood to fly to it on the map
- **Tier classification** — Severe (≥70), High (58–69), Moderate (46–57), Lower (<46)
- **Responsive design** — works on desktop and mobile
- **Zero dependencies beyond Leaflet** — single HTML file, no build step

## Risk tiers

| Tier | CVI range | Meaning |
|------|-----------|---------|
| 🔴 Severe | 70–100 | Immediate priority — high climate exposure + vulnerable demographics + poor shelter access |
| 🟠 High | 58–69 | Elevated risk — multiple vulnerability factors present |
| 🔵 Moderate | 46–57 | Some risk factors — monitor and plan |
| 🟢 Lower | <46 | Relatively lower combined risk |

## How to run

No build step required. Just open `index.html` in a browser.

```bash
git clone https://github.com/YOUR_USERNAME/sheltermap.git
cd sheltermap
open index.html
```

Or use a local server:
```bash
npx serve .
```

## Tech stack

- **Leaflet.js** — interactive mapping with CartoDB Light basemap
- **Vanilla JavaScript** — CVI computation, dynamic ranking, weight adjustments
- **HTML/CSS** — responsive dashboard layout, no framework needed
- **Data sources** — Toronto Open Data, Statistics Canada, NRCan, City of Toronto cooling centre locations

## Datasets used

| Dataset | Source | URL |
|---------|--------|-----|
| Toronto Heat Vulnerability Index | City of Toronto Open Data | https://open.toronto.ca/ |
| NRCan Flood & Heat Hazard Maps | Natural Resources Canada | https://open.canada.ca |
| Toronto Neighbourhood Profiles | City of Toronto Open Data | https://open.toronto.ca/ |
| Statistics Canada Demographics | Statistics Canada | https://www150.statcan.gc.ca/n1/en/type/data |
| Cooling centre locations | City of Toronto | https://open.toronto.ca/ |
| Canadian Index of Social Vulnerability | Statistics Canada | https://www150.statcan.gc.ca/n1/en/catalogue/45200001 |

## Project structure

```
sheltermap/
├── index.html          # Complete application (single file)
├── README.md           # This file
├── VIDEO_SCRIPT.md     # 5-minute demo video script
└── LICENSE             # MIT License
```

## Team

| Name | Role |
|------|------|
| [Team Member 1] | Project Lead / Presenter |
| [Team Member 2] | Data & Research |
| [Team Member 3] | Development |
| [Team Member 4] | Video Production |

## Future enhancements

With more time, ShelterMap could be extended with:
- Real-time weather alerts integration (Environment Canada API)
- Actual Toronto boundary GeoJSON for choropleth polygons
- Historical outage overlay from utility data
- Resident-facing mobile app for finding the nearest cooling/warming centre
- Integration with ArcGIS Online for richer spatial analysis

## License

MIT License — see [LICENSE](LICENSE)

---

Built for the Seneca Energy Hackathon 2026 🌿
