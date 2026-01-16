# UBC — 2026 General Election Broadcast Analysis System

> **Note:** The full source code is private and not publicly hosted here. However, I'm happy to walk through the codebase privately on demand for technical interviews or educational purposes.

## Overview
A next-generation real-time election broadcast and studio graphics system built for the **Uganda Broadcasting Corporation (UBC)** covering the **January 15, 2026 Uganda General Election**, spotlighting the headline presidential contest between **Yoweri Kaguta Museveni (NRM)** and **Robert Kyagulanyi Ssentamu / Bobi Wine (NUP)** alongside key parliamentary races nationwide.

Delivered through an intensive **one-week newsroom sprint in January 2026** working directly alongside UBC presenters, news editors, and studio directors, this release represents a major architectural and visual leap beyond the earlier **2016** and **2024** versions—introducing custom **on-screen broadcast overlays**, deeper **pre-election intelligence**, and multi-layered **district and government priority area** analytics.

## Studio & On-Air Screenshots

| ![UBC 2026 Election System — Live On-Screen Overlays](screenshots/ubc_2026_1.png) | ![UBC 2026 Election System — District & Pre-Election Analytics](screenshots/ubc_2026_2.png) | ![UBC 2026 Election System — Key Races & Newsroom Desk](screenshots/ubc_2026_3.png) |
|---|---|---|
| **Live On-Screen Overlays:** Broadcast-ready lower-thirds and split-screen graphics engineered specifically for UBC's 2026 live transmission—visually distinct from the 2016 and 2024 editions. | **Pre-Election & District Intelligence:** Interactive district breakdowns pairing incoming returns with historical baselines and government priority area indicators. | **Key Races & Studio Desk:** Real-time presidential head-to-head tracking (Museveni vs. Kyagulanyi) and high-profile constituency watchlists for presenters and editors. |

## What's New vs. 2016 & 2024 Editions
* **Dedicated On-Screen Overlays:** Clean, transparent browser-source overlay layers tailored for UBC's broadcast switcher—allowing live tickers, head-to-head bars, and breaking race calls to sit seamlessly over live studio video.
* **Advanced Pre-Election Data Layer:** Pre-loaded voter registration baselines, historical swing contexts, and demographic summaries ready before the first polling station closed.
* **Districts & Government Priority Areas:** Tagging and filtering across all districts and government priority zones so anchors could connect live voting patterns to regional development narratives on air.
* **Key Races Watchlist:** Curated dashboards highlighting closely watched parliamentary and presidential battlegrounds for rapid editorial turnarounds.

## Core Features
* **Head-to-Head Presidential Tracking:** Live vote share comparisons between **Yoweri Kaguta Museveni (NRM)**, **Robert Kyagulanyi Ssentamu (NUP)**, and other nominated contenders.
* **Presenter & Editor Workflow:** Fast editorial control panel built during live rehearsals with UBC presenters and news editors to queue talking points, lock verified district calls, and push overlays on demand.
* **Failover & Caching:** Local JSON snapshot caching and rapid poll cycles to keep studio graphics smooth under peak election-night load.

## Tech Stack
* **Backend & APIs:** PHP, MySQL (PDO) — high-speed ingestion, verification queues, and JSON feed generation.
* **Frontend & Overlays:** JavaScript (AJAX), HTML5, CSS3, Highcharts — responsive studio displays and transparent on-screen overlay views.
* **Data Layer:** Structured pre-election datasets, district/priority-area lookup tables, and live tally snapshots.

## Documentation
* [System Architecture](docs/architecture.md)
* [Overlay & Editorial Workflow](docs/overlays-and-workflow.md)
* [January 2026 Broadcast Sprint Log](docs/milestones/changelog.md)
