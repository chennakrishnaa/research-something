# Hyderabad Highrise Gated Communities — Research Dataset

**Data:** `hyderabad_highrise_gated_communities.csv`
**Dashboard:** `dashboard.html` — self-contained interactive dashboard (KPI tiles, phase
mix, top builders/localities, tallest & largest, and a searchable/sortable table). Open in
any browser; light/dark aware.
**Last updated:** 2026-07-04
**Coverage:** 237 highrise gated communities across 80 builders.

## Columns
| Column | Meaning |
|---|---|
| `community_name` | Project / community name |
| `locality` | Hyderabad locality (Kokapet, Gachibowli, Kondapur, Tellapur, etc.) |
| `builder_name` | Developer |
| `no_of_floors` | Storey count per tower (a range like `42-46` means towers of differing heights) |
| `construction_phase` | Under Construction / Ready to Move / Completed / New Launch-Pre-launch |
| `no_of_flats` | Total units in the project |
| `source` | Primary domain the data was verified against |

## Scope & method
- Researched builder-group by builder-group; each figure cross-checked against the official
  builder site plus property portals (99acres, SquareYards, Housing, NoBroker, CommonFloor).
- **Included:** highrise (roughly G+8 and taller) gated apartment communities in the Greater
  Hyderabad / HMDA area.
- **Excluded:** villa / plotted / low-rise communities, commercial (office/IT) towers, and
  same-brand projects located in other cities (Bangalore, Mumbai, Vizag, Goa, Chennai) — many
  builders reuse project names across cities.
- Where sources disagreed on unit counts, the most-cited / official figure was used; floor
  ranges denote multi-tower projects with differing heights.
- One row (`Phoenix Halcyon`) retains `NA` floors — no source published a confirmed count.

## Highlights
- **Tallest:** The Cascades Neopolis, Kokapet (G+63) · CINQ by Raghava, Financial District (G+61) ·
  SAS Crown, Kokapet (G+59) · Candeur Skyline, Puppalaguda & Brigade Gateway, Kokapet (G+58).
- **Largest:** The Prestige City, Rajendra Nagar (4,647 units) · My Home Sayuk/Akrida, Tellapur
  (~3,780 each) · My Home Udyan/Vipina, Tellapur (~3,760/3,720).
- **Hotspot localities:** Kokapet, Kukatpally, Nallagandla, Tellapur, Narsingi, Kondapur, Gachibowli.
