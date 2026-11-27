**Overview** · [Architecture](ARCHITECTURE.md)

# Vantage: Lunar Landing Site Navigator

A mission-planning and educational web platform that helps the public, educators and mission planners compare landing sites and start dates on the Moon, using public NASA data. The analysis runs in the visitor's browser, with no account or installation.

**Live:** [lunarsitenavigator.vercel.app](https://lunarsitenavigator.vercel.app)<br>
**Source:** private<br>
**Event:** NASA Space Apps Challenge 2026<br>
**Team:** Cosmic Error 404<br>
**Slides:** [View presentation (PDF)](Vantage-Presentation.pdf)

![Vantage demo: a 3D replay of a lunar lander over several days](assets/demo.gif)

## The challenge

Missions to the Moon's south pole face extreme lighting and communication limits. Tools that give Sun and Earth positions exist, but their interfaces make candidate sites and dates hard to compare. The challenge asked for an intuitive tool that shows both relative to the local horizon, to assess solar power and direct-to-Earth communication.

Vantage answers: **where** to land, **how well** a lander would survive there, **which** site and date are best, and **what it looks like**.

## Features

| Feature | Description |
|---|---|
| Explore | 24 landing sites with photographs, mission histories and cited facts, plus a clickable 3D Moon |
| Site analysis | Sunlight, Earth visibility, power and battery results for a site and date window, with the best start day |
| Mission planner | Ranks the sites for a mission length and date range |
| Compare | Two sites for the same dates, or one site in two time frames |
| 3D visualizer | Replays a lander's days on NASA terrain, for sites with prepared 3D scenes |
| Custom coordinates | Analyses any point on the Moon, using coarser terrain |
| Learn | Beginner, intermediate and research levels with interactive figures and glossaries |
| AryaBot | A guide to the website and lessons, with a retrieval-based cited-answer mode in the code |

## Screenshots

| Home | Mission planner |
|---|---|
| ![Home page](assets/home.png) | ![Mission planner results](assets/mission-planner.png) |
| **Site analysis** | **Compare** |
| ![Site analysis](assets/site-analysis.png) | ![Comparison of two sites](assets/compare.png) |
| **3D replay** | **Replay setup** |
| ![3D lander replay](assets/3d-replay.png) | ![Replay settings with calendar](assets/visualize-setup.png) |
| **Explore** | **Learn** |
| ![3D Moon picker](assets/explore.png) | ![Learning module](assets/learn.png) |

## Technology

| Area | Components |
|---|---|
| Web | Vite 5, plain JavaScript modules, three.js 0.170 (WebGL) |
| Science data | NASA/JPL NAIF SPICE (DE440s), LRO LOLA terrain, LROC imagery |
| Offline pipeline | Python and Node.js scripts |
| Assistant | Node.js service on AWS Lambda |
| Hosting | Vercel; optional AWS S3 and CloudFront for data |

## My contribution

My role was **computation and data engine**:

- Built the computation engine using NASA SPICE ephemeris data for Sun and Earth positions and lunar libration, with LOLA terrain horizons and shadows
- Optimized LRO imagery for fast visualization in the browser

## Team

| Member | Role |
|---|---|
| Manusharan Kumar | Team leader; 3D visualization and interface |
| **Gaurav Sharan Kumar** | **Computation and data engine** |
| Dilasha Adhikari | UI/UX design |
| Rohit Singh | Spatial analysis |
| Sneha Adhikari | Quality assurance |

## Limitations

Vantage is a planning and learning aid, not a flight-certified or operations tool.

- Terrain is smoother than the real surface; slopes and boulder hazards are not assessed
- Lunar eclipses are not modelled
- Sun and Earth positions are precomputed through 2040 (UTC)
- Power results use a reference small lander, not a specific vehicle
- 3D replay needs WebGL and is available only for sites with prepared terrain
