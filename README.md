# MK30 drone noise simulator: Amazon BDL3, North Haven CT

**Live:** https://samburger.github.io/az-drone-noise/

Amazon has applied to fly up to 1,000 Prime Air MK30 deliveries a day from its North Haven fulfillment center, between 06:00 and 22:30, within 7.5 miles. This page plays back a sped-up, simulated day of those flights and estimates the noise on the ground. Click anywhere on the map to see how many flights pass overhead in a randomly simulated day, and how loud they would be.

- The **noise model** is calibrated against the FAA's measurements of the MK30 (Technical Noise Report, Appendix E, 2025).
- **Destinations** are OpenStreetMap homes weighted by 2020 Census population.
- **Routes and launch times are schematic**: Amazon's real routes are not public.

See [Methodology & sources](https://samburger.github.io/az-drone-noise/methodology.html) for assumptions and limits.

My hope for this tool is that it can help our community quantify and understand the impact of Amazon's plans in drone delivery.

## Running locally

No build step and no server: open `index.html` in a browser (it works from `file://`).

| Command | What it does |
|---|---|
| `node scripts/validate.js` | Checks the model against the FAA measurements |
| `uv run scripts/bake_homes.py` | Regenerates `data/homes.js` and `data/addresses.js` from the Geofabrik Connecticut extract and Census 2020 blocks |

## Data and credits

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The derived files in `data/` are under the ODbL; see [`data/LICENSE.md`](data/LICENSE.md).
- Population: US Census Bureau 2020 (public domain).
- Basemap tiles: HOT style, hosted by OSM France.

Found a problem? [Open an issue](https://github.com/samburger/az-drone-noise/issues).
