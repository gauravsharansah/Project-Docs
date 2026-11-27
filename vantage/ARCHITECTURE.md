[Overview](README.md) · **Architecture**

# Vantage: Architecture

## System overview

The calculations need no application server. Heavy data processing happens once, offline, and the browser works from compact precomputed files.

```mermaid
flowchart TB
    subgraph OFF["Offline pipeline"]
        N["NASA data<br/>SPICE kernels, LOLA terrain, LROC imagery"]
        PY["Python and Node.js tools"]
        N --> PY
    end

    subgraph DATA["Static data"]
        E["Sun and Earth positions"]
        S["Sites and skyline tables"]
        T["Terrain packs and imagery tiles"]
    end

    subgraph BR["Visitor's browser"]
        UI["Pages: Explore, Site analysis,<br/>Plan, Compare, Learn"]
        EN["Calculation engine"]
        D3["three.js 3D scene"]
        UI --> EN
        UI --> D3
    end

    L["AryaBot service<br/>AWS Lambda"]

    PY --> E & S & T
    E --> EN
    S --> EN
    T --> D3
    UI <--> L
```

Data is served with the site from Vercel. A data-source layer can read it from a CloudFront CDN first and fall back to the bundled copy file by file.

## Calculation pipeline

```mermaid
flowchart LR
    I["Site, date window,<br/>panel height, battery"] --> P["Sun and Earth<br/>positions"]
    I --> H["Local skyline"]
    P --> V["Visibility at<br/>each time step"]
    H --> V
    V --> W["Panel power and<br/>battery state"]
    W --> R["Ranking and<br/>best start date"]
```

| Step | Method |
|---|---|
| Positions | SPICE DE440s and lunar orientation kernels, corrected for light time and stellar aberration; stored every 2 hours for 2024 to 2040 |
| Skyline | 720 directions, 0.5° apart, ray-marched over a spherical Moon out to 250 km |
| Visibility | The Sun counts when any part of its disc clears the skyline; Earth counts when the centre of its disc does |
| Time step | Adapts to the length of the window, from 1 minute for short windows to 2 hours for long ones |
| Power | Solar irradiance at the actual Sun distance, panel angle and temperature, battery charge and discharge; four lander states |
| Ranking | Share of the window the lander can work, then the longest unbroken stretch, then the share with the Sun up |

## Data sources

| Data | Source | Resolution |
|---|---|---|
| Sun and Earth positions | NASA/JPL NAIF SPICE | 2-hour samples |
| South pole terrain | LRO LOLA | 20 m |
| Terrain elsewhere (prepared sites) | LRO LOLA | about 30 m |
| Close-up terrain at selected sites | LROC stereo models | 2 m |
| Imagery | LROC photographs and mosaics | 0.5 m to about 100 m |
| Lander and battery assumptions | Manufacturer datasheets and a NASA Glenn study | Reference small lander |

Custom coordinates use coarser terrain: 160 m near the poles and about 1.9 km elsewhere.

## Verification

| Check | Result |
|---|---|
| Skyline code against an independent great-circle march at Shackleton | 0.00° difference in every direction tested |
| Stored skyline table against direct calculation between stored directions | Mean difference 0.001° to 0.003°, worst 0.08° |
| Newer LOLA map as a replacement source at four tested sites | Sunlight moved by at most 0.25 percentage points |
| Explore page citations | An automated tool checked that 48 of 48 cited pages contain the claim's key words; it tests wording, not meaning |

Figures are from the team's project report of 15 November 2026.

## AryaBot

By default, the latest code runs a **guide mode** that uses no language model: it points the visitor to the right page or lesson and offers a button that opens it with the site and mission length filled in.

The code also keeps a **full answer mode** that is designed to show only supported statements:

```mermaid
flowchart LR
    Q["Question"] --> G["Scope gate"]
    G --> M["Planner"]
    M --> EV["Evidence: engine results,<br/>curated facts, document passages"]
    EV --> W["Writer model<br/>uses only the evidence"]
    W --> VA["Validator<br/>checks citations and numbers"]
    VA --> OUT["Answer with sources"]
    W -.->|failure| FB["Curated answer"]
    FB --> OUT
```

In full mode, numbers come from deterministic code, including the website's own engine, so the language model does no arithmetic.

## Source layout

```text
vantage/
├── web/                  Website
│   ├── src/core/         Calculation engine, search, state, site facts
│   ├── src/pages/        Per-page entry points
│   ├── src/ui/           3D Moon, lander scene, charts, pickers
│   └── public/           Precomputed data, terrain packs, imagery
├── chatbot/              AryaBot: guide mode, full answer pipeline, tests
├── tools/                Offline data processing and verification scripts
├── infra/                Cloud jobs for mirroring NASA terrain data
├── docs/                 Method notes and verification reports
└── presentation/         Challenge slide deck
```

## Security and performance

- No account is needed, and site analysis is computed on the visitor's device
- Language model keys stay on the server side; the chat endpoint limits request size and rate
- Static assets are cached, and terrain loads per site
