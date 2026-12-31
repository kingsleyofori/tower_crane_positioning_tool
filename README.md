# Tower Crane Positioning Tool

An interactive 3D simulator for planning tower crane positions on dense urban construction sites. Built as a single self-contained HTML file — no install, no server, no API key.

**Live demo:** https://kingsleyofori.github.io/tower_crane_positioning_tool/

**Article** https://arxiv.org/pdf/2612.48267

---

## Background

A contractor is undertaking a high-rise development in the Johannesburg CBD, surrounded by existing commercial buildings, narrow streets, and neighbouring construction activity. Before structural construction begins, the contractor must decide where to place two tower cranes — each with a different lifting radius, height restriction, and operating capacity.

The available space is constrained by neighbouring buildings, overhead infrastructure, public roads, and the proposed material storage areas. The project manager needs to know whether both cranes can operate simultaneously without creating lifting conflicts or unnecessarily restricting site access.

This tool was built to answer that question. It places the proposed building, a virtual CBD of surrounding structures, the cranes, their lifting radii, and the collision zones in a single 3D environment. Users can reposition cranes, change their operating radii, and watch overlapping lifting zones appear — then read a live verdict on whether the layout is workable.

The study examines how crane positioning influences lifting accessibility, operational interference, and site logistics in dense urban construction environments.

---

## What it does

- **3D virtual Johannesburg CBD** — a procedurally generated city with skyscrapers, offices, residential blocks, houses, industrial sheds, a stadium, a water tower, and a parking structure, all placed around the proposed site
- **1–4 adjustable tower cranes** — each with its own jib radius, mast height, X/Z position, jib angle, and lifting capacity
- **Proposed tower** — adjustable height and footprint, with a gold "under construction" band at the top
- **Live interference analysis** — overlap area (m²), minimum clearance (m), site coverage (%), and an `OK / TIGHT / CONFLICT` verdict, updated instantly as you move cranes
- **Collision lens** — a red translucent region drawn wherever two lifting discs overlap
- **Manual control only** — cranes stay frozen until you press **▶ Simulate** or drag a jib-angle slider; the camera never auto-rotates
- **Dark / light theme** — full re-theme of background, panels, ground, and lighting
- **New city** — regenerates the entire urban context with a fresh random layout, so you can test crane placements against different urban densities

---

## How to run

**Online:** open https://kingsleyofori.github.io/tower_crane_positioning_tool/ in any modern browser.

**Locally:** download `index.html` and double-click it. It opens in your browser and runs immediately.

That's it. No install, no build step, no server, no API key.

---

## Controls

| Action | Control |
|---|---|
| Orbit the 3D camera | Click and drag anywhere on the scene |
| Zoom the camera | Scroll wheel |
| Move a crane (X position) | "Position X" slider in that crane's card |
| Move a crane (Z position) | "Position Z" slider in that crane's card |
| Change jib length | "Jib radius" slider in that crane's card |
| Change mast height | "Mast height" slider in that crane's card |
| Point the jib manually | "Jib angle" slider in that crane's card (automatically stops simulation) |
| Change lifting capacity | "Capacity" slider in that crane's card |
| Start / stop crane movement | **▶ Simulate** / **⏸ Stop** button in the top bar |
| Change crane count | **1 / 2 / 3 / 4** buttons in the top bar |
| Change proposed building height | "Height" slider in the Proposed building section |
| Change proposed building footprint | "Footprint" slider in the Proposed building section |
| Show / hide lifting discs | "Show lifting zones" checkbox |
| Show / hide collision lens | "Show collision" checkbox |
| Switch dark / light theme | **☀ Light** / **🌙 Dark** button in the top bar |
| Regenerate the virtual city | **🎲 New city** button in the top bar |
| Reset everything to defaults | **⟲ Reset** button in the top bar |

---

## The analysis

For every pair of cranes, the simulator computes three quantities in real time:

- **Overlap area** — the lens-shaped intersection of the two lifting discs, sampled at 1 m resolution and reported in m²
- **Minimum clearance** — the shortest crane-to-crane distance, reported in metres
- **Site coverage** — the percentage of the proposed tower footprint that falls inside at least one crane's lifting radius

The layout is then classified into one of three verdicts:

| Verdict | Condition |
|---|---|
| **OK** | Overlap ≤ 50 m² and clearance ≥ 12 m |
| **TIGHT** | Overlap ≤ 200 m² or clearance ≥ 5 m |
| **CONFLICT** | Overlap > 200 m² or clearance < 5 m |

The four status cards at the bottom-left of the screen show these values live. They are colour-coded: green when good, amber when tight, red when in conflict.

The collision lens itself is drawn in the 3D scene as a red translucent polygon with a red outline — you can see it grow, shrink, and change shape as you move the cranes or change their radii.

---

## Research context

This tool was developed for an investigation into **tower crane positioning and operational interference in the Johannesburg CBD**. The scenario that motivated the study: a contractor building a high-rise surrounded by existing commercial buildings, narrow streets, and neighbouring construction activity, who must decide where to place two cranes with different radii, heights, and capacities — without creating lifting conflicts or blocking site access.

The simulation lets a project manager explore how crane placement affects:

- **Lifting accessibility** — does at least one crane cover the proposed building and the material storage areas?
- **Operational interference** — do the lifting discs overlap, and by how much? A large overlap zone means the two cranes cannot operate independently and one must be scheduled around the other.
- **Site logistics** — is there enough clearance between the cranes, between cranes and neighbouring buildings, and between cranes and the site boundary?

The tool is not a substitute for a lift plan or a qualified engineer's assessment. It is a rapid exploration environment — a way to see how a layout behaves before committing to a detailed study.

---

## Technical details

- **Rendering:** Three.js (`three@0.160.0`, loaded from jsDelivr)
- **No build step** — no npm, no bundler, no transpiler. Everything is HTML, CSS, and JavaScript in a single `index.html` file.
- **No map, no tiles, no API keys** — the virtual city is generated procedurally in JavaScript using a seeded PRNG (`mulberry32`), so the same seed always produces the same city.
- **Scene contents:**
  - Procedurally generated city on a 20 × 20 grid (≈ 25 m cells), with buildings classified into 12 categories (skyscraper, office, commercial, residential, apartments, industrial, warehouse, house, retail, hotel, civic, hospital) — each with its own colour, height range, and footprint range
  - Three hand-placed special structures: a stadium (torus ring + field), a water tower (cylinder + sphere), and a parking structure (four stacked decks on columns)
  - Cross roads (N–S and E–W) through the site
  - The proposed tower — a grey box with a gold "under construction" band, height and footprint adjustable
  - 1–4 cranes, each built from a lattice mast, slewing unit, jib, counter-jib, counterweight, hoist cable, hook, lifting disc, and outline
  - Collision lens, computed numerically by sampling the intersection of every pair of lifting discs
- **Analysis:**
  - Overlap area — numeric cell sampling at 1 m resolution
  - Clearance — Euclidean distance between crane masts
  - Coverage — 2 m resolution sampling of the proposed tower footprint against every crane's lifting radius
- **Camera:** hand-written orbit controls — drag to rotate, scroll to zoom. The camera never moves on its own.
- **Crane motion:** only runs when `state.simulating` is `true`, which is toggled by the **▶ Simulate** button or automatically disabled when a jib-angle slider is moved.
- **Theme:** CSS variables for the whole UI, plus scene background, fog, ground, grid, and light intensities for the 3D scene.

---

## Licence

MIT — see [LICENSE](LICENSE).
