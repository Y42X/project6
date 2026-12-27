<div align="center">

# EnergyHive Research Studio

**A research-grade simulation studio for solar-powered building clusters, coordinated by multi-agent AI.**

[![React](https://img.shields.io/badge/React-18-0d1117?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-0d1117?style=flat-square&logo=typescript&logoColor=3178C6)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-5-0d1117?style=flat-square&logo=vite&logoColor=646CFF)](https://vitejs.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres-0d1117?style=flat-square&logo=supabase&logoColor=3ECF8E)](https://supabase.com)
[![License](https://img.shields.io/badge/License-MIT-0d1117?style=flat-square)](LICENSE)

[Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Screenshots](#screenshots) · [Troubleshooting](#troubleshooting)

</div>

---

EnergyHive simulates a campus-scale microgrid in which every building (offices, libraries, laboratories, hostels) is an **autonomous agent** with its own solar array and battery. Agents decide in real time whether to consume solar, charge or discharge their battery, trade energy with neighbours, or draw from the grid, while a coordination layer learns to minimize cost, maximize renewable utilization, and flatten peak demand.

Built as an open research instrument for **SDG 7: Affordable and Clean Energy**. Every decision every agent makes is explainable, inspectable, and exportable.

---

> **New to the project?** Read the [Complete Project Guide](#complete-project-guide--how-everything-works) below — it explains how the entire system works, every module, and defines all the terms in plain language. A polished copy also ships as a PDF: [`EnergyHive-Project-Guide.pdf`](EnergyHive-Project-Guide.pdf).

---

# Complete Project Guide — How Everything Works

## Contents

1. [What Is EnergyHive?](#1-what-is-energyhive)
2. [The Big Picture](#2-the-big-picture-how-everything-fits-together)
3. [How a Simulation Works](#3-how-a-simulation-works)
4. [The Three Control Styles](#4-the-three-control-styles-baseline-marl-mpc)
5. [Where the Data Comes From](#5-where-the-data-comes-from)
6. [Every Screen Explained](#6-every-screen-explained-all-15-pages)
7. [Behind the Scenes](#7-behind-the-scenes-modules-you-dont-see)
8. [The Database](#8-the-database-what-gets-saved)
9. [Training Your Own AI Model](#9-training-your-own-ai-model)
10. [Terms and Meanings (Glossary)](#10-terms-and-meanings-glossary)

---

## 1. What Is EnergyHive?

**EnergyHive** is a computer simulator for a **microgrid** — a small group of buildings (offices, libraries, laboratories, hostels, and more) that make their own electricity from rooftop **solar panels**, store extra energy in **batteries**, and trade leftover energy with each other instead of always buying from the main **power grid**.

Every building in the simulation is an **"agent"** — a little decision-maker with its own brain. At every moment each building decides:

- **Consume** — use solar energy it just generated
- **Store** — charge its battery for later
- **Share** — send spare energy to a neighbouring building
- **Buy** — draw power from the main grid (which costs money and creates CO2)

The goal of the whole system is to keep the campus comfortable while spending as little money as possible, wasting as little solar energy as possible, and keeping the **peak demand** (the highest single moment of grid usage) as low as possible — because utilities charge extra for high peaks.

> **Why this matters (SDG 7).** The project is an open research instrument for the United Nations Sustainable Development Goal 7: Affordable and Clean Energy. It lets researchers test energy-management strategies safely in software before trying them on real buildings — every decision is explainable, inspectable, and exportable.

### What you can do with it

- **Run a live simulation** of a full 24-hour day and watch every building in real time
- **Compare three control styles** (simple rules, AI, and mathematical optimisation) on the exact same day
- **Change the world** — number of buildings, demand curves, battery sizes, electricity prices, weather city
- **Train and publish AI models** and keep a version history you can revert to
- **Save every result** to a database and reopen or export it later

## 2. The Big Picture: How Everything Fits Together

The project has four layers, stacked like this:

| Layer | What it is | What it does |
|---|---|---|
| **Screens** (the part you see) | A React web app with 15 dashboard pages | Shows live charts, maps, tables, and buttons. You interact only with this layer. |
| **Simulation engine** (the calculator) | TypeScript code running inside your browser | Steps time forward in 15-minute chunks and computes solar output, building demand, battery behaviour, grid flows, costs, and CO2. |
| **Control policies** (the brains) | Baseline rules, the MARL AI, and the MPC optimiser | Each style decides, for every building at every moment, what to do with energy. |
| **Database** (the memory) | Supabase — a cloud PostgreSQL database | Stores saved runs, saved comparisons, and published AI model versions. |

Everything runs in your browser — the simulation itself does not need the internet. The database is only touched when you save or load results. Real weather is the one exception: it is fetched live from a free weather service (Open-Meteo) when you pick a city.

### The folders at a glance

| Folder | Purpose |
|---|---|
| `src/pages` | The 15 dashboard screens |
| `src/simulation` | The engine: physics, weather, forecasting, anomalies, marketplace, scenarios |
| `src/agents` | The three control policies (baseline rules, MARL model, MPC optimiser) |
| `src/components` | Reusable screen pieces: charts, sliders, editors, maps, notifications |
| `src/hooks` | useSimulation — the single hub connecting all screens to one shared simulation |
| `src/lib` | Database connection, saving/loading helpers, export utilities |
| `notebooks` | The Google Colab notebook used to train AI models offline |
| `scripts` | Self-check programs that verify the engine behaves correctly |
| `supabase/migrations` | The six ordered database setup files |

## 3. How a Simulation Works

### Time moves in 15-minute steps

A simulated day is divided into 96 steps of 15 minutes each. At every step the engine:

1. **Generates solar power** — from each building's panel size, orientation, degradation, the sun position for the hour, and cloud cover (real or simulated).
2. **Calculates demand** — how much electricity each building needs right now, from its 24-hour consumption curve (real-world shaped, weekday vs weekend).
3. **Lets the control policy decide** — Baseline rules, the MARL AI, or the MPC optimiser chooses battery charge/discharge and energy sharing for each building.
4. **Balances the books** — solar used directly is free; excess can charge batteries or be shared; any shortfall is bought from the grid; leftover solar that cannot be stored or shared is "curtailed" (wasted).
5. **Scores the moment** — cost (using time-of-use tariffs), CO2, peak grid demand, and a reward number the AI tries to maximise.
6. **Detects anomalies** — sudden demand spikes, solar drops, abnormal battery drain, or grid-overload risk raise alerts on the Anomaly Detection page.

### Speed and control

You can pause, reset, and change simulation speed (0.5x to 10x) at any time from the top bar, and switch the control style mid-run to compare behaviour instantly.

### The 24-Hour Demonstration

One button runs the full sequence for you: it plays the same day under all three policies back to back, then opens the Comparison page with the results side by side. This is the quickest way to see what the AI actually improves.

> **Deterministic, repeatable days.** The engine uses seeded randomness: the same day seed always produces the same weather and demand variations. That is what makes fair comparisons possible — all three policies face identical conditions.

## 4. The Three Control Styles (Baseline, MARL, MPC)

All three face the same day, the same buildings, and the same weather. They differ only in how they make decisions.

### Baseline — simple fixed rules

A traditional, hand-written schedule: charge batteries from mid-morning solar, hold through the afternoon, discharge during the evening peak. It is the "how things are usually done" reference. It is safe and predictable but never adapts to prices or surprises.

### MARL — the multi-agent AI

**MARL** stands for **Multi-Agent Reinforcement Learning**. Each building type (office, hostel, data center, ...) has its own small neural network — a **"policy"** — trained by trial and error: the AI plays thousands of simulated days, and every time a decision saves money or solar energy it gets a positive **reward**; wasteful decisions get a penalty. Over time the networks learn strategies no human wrote down. In the app, the trained model runs live and every decision shows its reasoning.

### MPC — the mathematical optimiser

**MPC** stands for **Model-Predictive Control**. Every 15 minutes it solves a small mathematical optimisation problem: *"given my forecast of the next few hours, what is the mathematically cheapest schedule for my battery right now?"* It uses a real linear-programming solver (HiGHS) running inside your browser. It is powerful but needs good forecasts — and each planning round takes a moment to compute.

### How they compare

| Style | How it decides | Strength | Weakness |
|---|---|---|---|
| **Baseline** | Fixed hand-written rules | Simple, instant, predictable | Cannot adapt to prices or weather |
| **MARL (AI)** | Trained neural networks per building type | Adapts, learns offline, explains itself, lowest cost in tests | Needs training before it is smart |
| **MPC** | Rolling mathematical optimisation | Near-optimal when forecasts are good | Slower per step; only as good as its forecast |

From the built-in verification: the MARL policy saves about **3.3% on cost** versus the Baseline while curtailing less solar (18 kWh vs 40 kWh in the standard test day) — and unlike the other two, its behaviour changes as it is retrained and improved.

## 5. Where the Data Comes From

The simulation runs on **real-world data by default**, and every saved run records exactly which sources produced it (its **"data provenance"**).

| Data | Source | What it is used for |
|---|---|---|
| Building electricity demand | UCI ElectricityLoadDiagrams20112014 — real 15-minute meter readings from 370 clients, 2011–2014 | The 24-hour weekday and weekend consumption curves for each of the 11 building types |
| Solar irradiance | ERA5 climate archive (via Open-Meteo) — a full typical year, at 112 locations including all major Indian cities | The shape of the daily solar curve and how it changes month by month, matched to your selected city |
| Live weather | Open-Meteo — real-time cloud cover and temperature for any city you search | Modulating today's solar curve in real time; falls back to simulated weather when offline |

### How real meter data becomes a building curve

Real 15-minute client profiles from the UCI dataset are averaged into 24-hour weekday and weekend curves, then scaled so each building type keeps its configured peak power. Representative clients are chosen by how similar their daily shape is to each building type's typical usage pattern. The pipeline that regenerates these files lives in the scripts folder; the results are two JSON files shipped with the app (demand profiles and solar profiles).

### The 11 building types

Commercial Office, Academic Building, Library, Residential/Hostel, Research Laboratory, Data Center, Gymnasium, Cafeteria, Workshop, Parking Garage, and Mixed Use — each with its own realistic demand curve, editable per building in Settings.

## 6. Every Screen Explained (All 15 Pages)

After you press **"Launch Simulation"**, a sidebar on the left gives access to every module.

- **Overview Dashboard** — The home screen. Shows the headline numbers of the current run (total cost, solar utilisation, peak demand, CO2) and a mini chart of the day so far. The "Run 24-Hour Demonstration" button lives here.
- **Live Energy Simulation** — The control room. Watches the day unfold in real time: per-building solar output, battery charge bars, grid import/export, and a live cost ticker, updating every 15-minute step at your chosen speed.
- **AI Agents (Building Agents)** — One card per building showing what its agent decided and why: charging because solar is abundant, discharging because the tariff is at peak, sharing a neighbour, and so on. This is the "explainable" face of the AI.
- **Energy Flow Map** — Two live views of who is sending energy to whom: a schematic diagram and an orbital network animation. Arrows thicken with the amount of energy flowing between buildings, the grid, and the sun.
- **Model Training (MPC Optimizer / MARL Training)** — The AI model manager. Upload a model file produced by the Colab training notebook, publish it as a new numbered version, see its evaluation summary, activate it for live runs, or revert to any earlier version. The version history shows every published model with its base style ("price-aware" or "legacy") and training steps.
- **Baseline vs MARL (Comparison)** — The scoreboard. After a demo run it lines up all three policies on identical conditions: total cost, peak grid demand, solar utilisation, energy shared, CO2 — with percentage savings. This is where you look to answer "is the AI actually better?"
- **Analytics** — Deep-dive charts on every metric over the whole run: costs over time, battery state of charge, solar generation vs consumption, grid flows, and more. Everything on this page can be exported.
- **Energy Forecasting** — Predictions for the coming hours: per-building solar generation, demand, and grid price, with price tiers (off-peak / normal / peak) shown as bands. Forecasts are what MPC uses for its planning.
- **Weather Impact** — Shows the live weather for your chosen city (cloud cover, temperature) and how it changes the solar curve — today and across the seasons. You can also manually override cloud cover to test cloudy scenarios.
- **Carbon Intelligence** — The environmental ledger: cumulative CO2 emissions from grid electricity, emissions avoided by using solar, net carbon balance, and renewable share — all adjustable via the grid emission factor in Settings.
- **Anomaly Detection** — A streaming watchdog. Flags demand spikes, sudden solar drops, abnormal battery drain, and grid-overload risk as they happen, each with severity and how far reality deviated from expectation.
- **What-If Scenario Lab** — Replays the same day under parallel hypothetical scenarios — tripled cloud cover, a 50% demand surge, doubled electricity prices — and compares the outcomes side by side. A sandbox for stress-testing strategies.
- **Energy Marketplace** — The peer-to-peer trading floor. Logs every energy transfer between buildings: who sold, who bought, how much, and the shared-energy limit that keeps trading fair.
- **Agent Leaderboard** — Ranks every building agent on reward earned, solar utilisation, sharing contribution, and cost — turning the simulation into a friendly competition and highlighting the best-behaved agents.
- **Settings** — The configuration hub, in four parts: cluster configuration (building count and types), per-building editing (demand curves, solar, battery limits), tariffs and variability (prices, battery parameters, randomness), and reward weights plus the CO2 factor. Your saved runs and comparisons are managed here too, along with the real-weather city picker.

## 7. Behind the Scenes: Modules You Don't See

### useSimulation — the conductor

A single piece of code that owns the one shared simulation for the whole app. Every screen reads from it, and all buttons (start, pause, speed, mode, demo, save) act through it. That is why switching pages never loses your place in time.

### The explainability layer

Every AI and MPC decision is accompanied by a human-readable reason ("discharging: tariff at peak, battery above 40%"). This is a deliberate design rule of the project: no unexplainable black boxes.

### Verification and acceptance scripts

Self-check programs that run the engine headlessly and print sanity results: that the three policies produce sensible numbers, that the MARL model file format parses, that MPC's plan beats the champion reference, and that the engine matches the training notebook's environment. They are how you trust the simulator after changes.

### The data pipeline

A script that regenerates the demand and solar profile files from the raw public datasets. Run it only if you want to refresh the data or add new solar locations.

### The training notebook

A Google Colab notebook that trains new MARL models outside the app (training needs thousands of simulated days, which is slow to do live). It uses the exact same real demand and solar profiles the app ships with, so models train in the same world they run in. The produced model file is uploaded on the Model Training page.

> **The same environment, everywhere.** A key design rule: the notebook trains on the app's own profile files, and the app's acceptance harness pins the engine to the same curves the notebook used. That is what makes "trained performance" and "live performance" directly comparable.

## 8. The Database: What Gets Saved

The app connects to a Supabase cloud database (PostgreSQL). There is no sign-in by design — this is a shared research tool, so everything saved is visible to everyone using the app. Three tables hold all persistence:

| Table | Stores |
|---|---|
| `simulation_runs` | Every saved run: name, policy used, full configuration, headline metrics, and an hour-by-hour summary for re-plotting. Can be reopened, deleted, or re-exported later. |
| `saved_comparisons` | Full three-way comparison results (Baseline vs MARL vs MPC) with the configuration used. Lets you track how improvements change results over time. |
| `marl_models` | The AI model registry: numbered versions, the model weights file, evaluation summary, training steps, which version is active. Publishing a new version automatically deactivates the previous one; you can revert at any time. |

### Safety rules (row-level security)

Every table has **"row-level security"** enabled — a database feature that controls who can read or write each row. Because the app has no accounts, the rules allow everyone (the anonymous visitor role and any signed-in role) to read and write, which is intentional for a shared single-team tool. Every saved run and comparison also records its data provenance — which demand and solar sources produced it.

### Export options

Beyond the database, any run can be exported from the Analytics page as CSV (spreadsheet), JSON (raw data), or a formatted report document.

## 9. Training Your Own AI Model

The built-in MARL model is good, but the project is designed for you to train better ones. The workflow has three steps:

1. **Train in the notebook** — open the Colab notebook (in the notebooks folder), upload the two profile JSON files when asked, and run the training cells. The notebook plays thousands of simulated days and produces a model file (format "marl-energy-v2" or newer).
2. **Upload and publish** — on the Model Training page, upload the file. The app validates the format, shows its evaluation summary (reward versus baseline, training steps), and publishes it as the next version number.
3. **Activate or revert** — the newest version becomes active automatically. Any earlier version can be re-activated from the version history at any time, with nothing deleted.

> **What the app checks before accepting a model.** The loader rejects files in any format other than the current one, so old incompatible models cannot crash live runs — they stay in the history marked inactive instead. The model's displayed performance numbers are always read from the evaluation block inside the file itself; nothing is hardcoded.

## 10. Terms and Meanings (Glossary)

Every term used in the app and this guide, in plain language. Terms are grouped by theme.

### Energy basics

| Term | Meaning |
|---|---|
| **Demand (load)** | How much electricity a building needs right now, measured in kilowatts (kW). A building "drawing 40 kW" is using 40 kilowatts at that moment. |
| **Solar generation** | Electricity produced by a building's rooftop panels. Depends on panel size, sun position, orientation, and cloud cover. |
| **Solar utilisation** | The share of generated solar energy that was actually used (consumed, stored, or shared) instead of wasted. Higher is better. |
| **Solar curtailment** | Solar energy that had to be thrown away because batteries were full and nobody could use it. Lower is better. In the standard test day: Baseline wastes 40 kWh, the AI wastes 18 kWh. |
| **Grid import** | Buying electricity from the main power grid — needed when solar and batteries cannot cover demand. Costs money and creates CO2. |
| **Grid export** | Selling surplus electricity back to the grid. Happens when solar production exceeds everything that can absorb it. |
| **Peak grid demand** | The single highest moment of grid usage in the day. Utilities charge extra for high peaks, so flattening the peak saves real money. |
| **Battery SOC (State of Charge)** | How full the battery is, as a percentage. 100% = full, 0% = empty. SOC stands for "State of Charge". |
| **Shared energy (P2P transfer)** | Electricity sent directly from one building to another inside the campus, instead of both using the grid. "P2P" means peer-to-peer. |
| **Tariff** | The electricity price at a given time, measured per kilowatt-hour (kWh). Time-of-use tariffs mean peak hours cost more than off-peak hours. |
| **Off-peak / Normal / Peak (price tiers)** | The three price bands of the day. Off-peak is cheapest (usually night), peak is the most expensive (usually evening). The AI charges batteries off-peak and discharges at peak. |
| **kW vs kWh** | kW (kilowatt) is a rate — how fast energy flows. kWh (kilowatt-hour) is an amount — energy consumed over time. A 4 kW device running for 2 hours uses 8 kWh. |

### AI and control

| Term | Meaning |
|---|---|
| **Agent** | A decision-maker. Each building is an agent that decides what to do with its own energy. |
| **Control policy** | The strategy an agent follows to make decisions. This app compares three: Baseline, MARL, and MPC. |
| **Baseline** | The reference policy: fixed, hand-written rules ("charge in the morning, discharge at evening peak"). It never adapts. |
| **MARL** | Multi-Agent Reinforcement Learning — AI where many agents (one per building type) each learn their own strategy through trial and error. |
| **Reinforcement learning** | Training an AI by reward and penalty instead of instructions: good decisions earn reward, bad ones lose it, and the AI gradually learns what works. |
| **Policy network** | The small neural network that embodies one agent's learned strategy. "Weights" are its learned numbers — what gets saved in a model file. |
| **MPC** | Model-Predictive Control — a method that re-plans every 15 minutes: forecast the near future, compute the mathematically best action now, repeat. |
| **Linear programming / optimisation** | Mathematics for finding the best choice when everything is expressed as straight-line relationships. The MPC policy uses the HiGHS solver for this. |
| **Reward function** | The formula that scores a decision (cost saved, solar used, peak avoided). Its weights are adjustable in Settings — change them and the AI optimises for different priorities. |
| **Training steps** | How many simulated moments the AI experienced during training, in the millions. More steps usually means a smarter model. |
| **Model version** | One published AI model in the registry (version 1, 2, 3...). Publishing a new one deactivates the old; you can revert any time. |
| **Base rules (price-aware vs legacy)** | The rule foundation a model was trained on. "Price-aware" rules charge off-peak and discharge at peak; "legacy" is the older champion style. |

### Simulation and analysis

| Term | Meaning |
|---|---|
| **Simulation step / timestep** | One 15-minute slice of the simulated day. A full day is 96 steps. |
| **Scenario** | A hypothetical variation of the same day (storm clouds, demand surge, doubled prices) run in the What-If Lab for comparison. |
| **Anomaly** | A surprising event the app flags: a demand spike, a sudden solar drop, abnormal battery drain, or grid-overload risk. |
| **Forecast** | A prediction of the near future (solar, demand, price). Forecasts feed the MPC optimiser and the Forecasting page. |
| **CO2 / emission factor** | Kilograms of CO2 produced per kWh of grid electricity. Configurable in Settings; used by the Carbon Intelligence page. |
| **Renewable share** | The percentage of total consumption covered by renewable (solar) energy rather than the grid. |
| **Microgrid** | A local group of buildings with their own generation and storage that can operate semi-independently from the main grid. |
| **Data provenance** | A record of which data sources produced a result — which demand curves and solar data. Saved with every run so results stay traceable. |

### Technology terms

| Term | Meaning |
|---|---|
| **React** | The framework the screens are built with. It redraws the page efficiently as numbers change. |
| **TypeScript** | The programming language of the engine and app — JavaScript with strict typing to prevent mistakes. |
| **Vite** | The tool that runs the app during development and bundles it for release. |
| **Supabase** | The cloud database service (built on PostgreSQL) that stores saved runs, comparisons, and model versions. |
| **PostgreSQL** | The database engine itself — a widely used open-source relational database. |
| **Row-Level Security (RLS)** | A database feature controlling who can read or write each row. All three tables have it, with open rules matching the no-sign-in design. |
| **Migration** | A numbered setup file that creates or changes part of the database. This project has six, run in order. |
| **JSON** | A universal text format for structured data. Profiles, metrics, and model files are all JSON. |
| **WASM (WebAssembly)** | A way to run fast compiled code in the browser. The HiGHS optimiser and the data pipeline use it. |
| **Colab** | Google's free cloud notebook service, used to train MARL models on stronger computers than a browser can offer. |
| **Seeded randomness** | Randomness controlled by a seed number, so the same seed always gives the same "random" events. This is what makes comparisons fair. |
| **SDG 7** | United Nations Sustainable Development Goal 7: "Affordable and Clean Energy" — the research cause this project supports. |

---

## Features

### Simulation Core

| | |
|---|---|
| **Live Energy Simulation** | Real-time simulation stepping in 15-minute intervals across a 24-hour cycle at 0.5x to 10x speed. Watch every building's solar output, battery state of charge, and grid interaction update live. |
| **Three Control Policies** | Compare **Baseline** (rule-based scheduling), **MARL** (multi-agent reinforcement learning with a per-building-type policy network), and **MPC** (model-predictive control solving a rolling optimization) head-to-head on identical conditions. Switch policy at any time from the top bar. |
| **11 Building Types** | Commercial Office, Academic Building, Library, Residential/Hostel, Research Laboratory, Data Center, Gymnasium, Cafeteria, Workshop, Parking Garage, and Mixed Use, each with realistic demand curves. |
| **Per-Building Configuration** | Edit any building's 24-hour demand schedule (weekday and weekend profiles), solar orientation and degradation, and battery charge/discharge limits. |
| **24-Hour Demonstration** | One click runs a full-day, three-policy comparison and routes you to the results. |

### Intelligence Layer

| | |
|---|---|
| **Energy Forecasting** | Per-building hourly forecasts of solar generation, demand, and grid price with tier bands (off-peak, normal, peak). |
| **Weather Impact** | Select a real-world city and pull live conditions and a 24-hour forecast from Open-Meteo. Cloud cover and temperature feed directly into the solar model, with automatic fallback to simulated weather when offline. |
| **Anomaly Detection** | Streaming detection of demand spikes, solar drops, abnormal battery drain, and grid-overload risk, with severity and expected-vs-actual deltas. |
| **Carbon Intelligence** | Tracks cumulative CO2 emissions, avoided emissions, net carbon balance, and renewable share against a configurable grid emission factor. |
| **What-If Scenario Lab** | Replay the same day under parallel scenarios (3x cloud cover, 50% demand surge, doubled tariffs) and compare outcomes side by side. |

### Insights and Market

| | |
|---|---|
| **Agent Leaderboard** | Ranks every building agent on reward, solar utilization, sharing contribution, and cost. |
| **P2P Energy Marketplace** | Peer-to-peer energy transfers between buildings with a shared-energy limit and transaction log. |
| **Energy Flow Map** | Two live views of who is sending energy to whom: a schematic map and an orbital network. |
| **Analytics and Export** | Deep-dive charts on every metric, plus CSV, JSON, and report export of run data. |
| **Saved Runs and Comparisons** | Persist any run or three-way comparison to the database and reopen it later. |

---

## Architecture

```text
┌───────────────────────────────────────────────────────────────────┐
│                        BROWSER (React SPA)                        │
│                                                                   │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │
│  │  Dashboard  │ │     Live    │ │    Agent    │ │  Scenario & │  │
│  │ & Analytics │ │  Simulation │ │    Pages    │ │ Market Pages│  │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘  │
│         ▲               ▲               ▲               ▲         │
│         │               │               │               │         │
│  ┌──────┴───────────────┴───────────────┴───────────────┴──────┐  │
│  │                SIMULATION ENGINE (TypeScript)               │  │
│  │  - 15-min timesteps, physics-informed solar and demand      │  │
│  │  - Baseline rules | MARL policy nets | MPC optimizer        │  │
│  │  - Anomaly detection | forecasting | reward engine          │  │
│  └──────────────────────────────┬──────────────────────────────┘  │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │  Supabase JS client (anon key)
┌─────────────────────────────────┴─────────────────────────────────┐
│                     SUPABASE (Postgres + RLS)                     │
│                                                                   │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐   │
│  │ simulation_runs  │ │saved_comparisons │ │   marl_models    │   │
│  │  runs + metrics  │ │baseline/MARL/MPC │ │    versioned     │   │
│  │ + hourly summary │ │three-way results │ │   model files    │   │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘   │
└───────────────────────────────────────────────────────────────────┘
```

| Layer | Technology | Responsibility |
|---|---|---|
| UI | React 18 + Tailwind CSS | 15 dashboard pages, dark research-studio aesthetic, animated charts (Recharts) |
| Logic | TypeScript | Deterministic simulation engine, three control policies, forecasting, anomaly detection |
| Optimization | HiGHS (WASM) | Linear programming for the model-predictive control policy, running fully in the browser |
| Weather | Open-Meteo | Real cloud cover and temperature for any city, with offline fallback |
| Persistence | Supabase (Postgres) | Saved runs, saved comparisons, and versioned MARL model registry, with row-level security |

---

## Data Sources

The simulation runs on **real-world data by default**, and every saved run records which data sources produced it.

| Data | Source | Used for | License / Citation |
|---|---|---|---|
| Building demand | [UCI ElectricityLoadDiagrams20112014](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014) — 370 clients, 15-minute kW readings, 2011–2014 | 24-hour weekday/weekend demand curves per building type (default for all buildings) | Trindade, A. (2015). *ElectricityLoadDiagrams20112014* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C58C86 |
| Solar irradiance | [ERA5 archive](https://cds.climate.copernicus.eu) via Open-Meteo — hourly global horizontal irradiance for a full year, at 112 locations (all major Indian cities plus global hubs) | Typical daily solar curve and month-by-month seasonal shape, matched to the selected location | CC BY 4.0 — Hersbach et al. (2023), ERA5, ECMWF |
| Live weather | [Open-Meteo](https://open-meteo.com) — real-time cloud cover, temperature, radiation | Real-time modulation of the solar curve for the selected city | CC BY 4.0 |

**Methodology.** Real 15-minute client load profiles from the UCI dataset are averaged into 24-hour weekday and weekend curves, then normalized to each building type's configured peak so capacities remain comparable. Representative clients are selected by cosine similarity between their normalized daily shape and each building type's canonical usage pattern (office, hostel, data center, and so on). The solar curve is the ERA5 typical-year irradiance for the selected location, normalized to a 0–1 factor and modulated by live measured cloud cover. MARL agents are trained by reinforcement learning on episodes of this environment — no dataset is used for training; the real profiles shape the environment the agents learn in. Built-in mathematical curves remain available as a fallback and can be selected per building in the demand editor.

**Regenerating profiles.** The pipeline lives in [`scripts/data-pipeline/generate-profiles.ts`](scripts/data-pipeline/generate-profiles.ts) and writes the JSON files in [`src/simulation/data/`](src/simulation/data). Run it to refresh data or add locations.

### Training data scope

The [Colab training notebook](notebooks/marl_training_colab.ipynb) uses the **same real profiles the app runs on**, with a defined scope that should be kept in mind when comparing results:

- **Solar:** the notebook reads the **first location in `solar-profiles.json` (Chennai)** and its `typicalDay` curve — the year-average irradiance shape. The app's live simulation uses the same ERA5 location data but selects the **month-by-month** seasonal curve for the current month, so trained-policy and champion numbers are directly comparable through the acceptance harness (which pins the engine to the typical-day curve), while a live run in a different month or city will drift by design.
- **Demand:** the notebook trains on the **weekday curves only** — matching the app's default, where weekend simulation is off.
- **Upload requirement:** before running the notebook in Colab, upload **both `demand-profiles.json` and `solar-profiles.json`** (from `src/simulation/data/`) next to the notebook — the training environment loads them and stops with an error if they are missing.

The optional final notebook cell exports the **"rules + net, λ=1.0"** candidate by default (`PICK_LAM = 1.0`, `PICK_KIND = 'net'`); the automatic safe pick (best reward at no extra grid cost) remains the default export in the main export cell. Performance numbers are always read from the exported model file's own `eval` block — nothing is hardcoded in the app.

---

## Getting Started

### Prerequisites

- **Node.js 18+**: [download the LTS build](https://nodejs.org) (check with `node -v`)
- A free [Supabase](https://supabase.com) account, used for the database

### 1. Install dependencies

```bash
git clone <your-repo-url>
cd <project-folder>
npm install
```

### 2. Create your Supabase database

1. Sign in at [supabase.com](https://supabase.com) and click **New project** (the free tier is plenty).
2. When the project is ready, open **Project Settings > API** and copy two values:
   - **Project URL**, which looks like `https://abcd1234.supabase.co`
   - **anon public key**, the long key labelled `anon`
3. In the project root, create a file named exactly **`.env`** and paste:

   ```env
   VITE_SUPABASE_URL=https://abcd1234.supabase.co
   VITE_SUPABASE_ANON_KEY=your-long-anon-key-here
   ```

### 3. Create the tables

The schema lives in five ordered SQL files under [`supabase/migrations`](supabase/migrations).

1. Open your Supabase dashboard and go to **SQL Editor**.
2. For each file, in filename order (the leading timestamp defines the order), copy the full contents, paste into the editor, and click **Run**.
3. When finished, **Table Editor** should show three tables: `simulation_runs`, `saved_comparisons`, `marl_models`.

### 4. Run the app

```bash
npm run dev
```

Open the printed URL (typically `http://localhost:5173`) and press **Launch Simulation**. Saved runs, comparisons, and published model versions persist to your Supabase project.

### 5. Production build (optional)

```bash
npm run build     # outputs an optimized bundle to dist/
npm run preview   # serves the built bundle locally
```

---

## Screenshots

### Overview

**Landing Page**

<img width="100%" alt="Landing Page" src="https://github.com/user-attachments/assets/04eaa1cd-62d9-4a2a-bb31-5458b9a9d2b9" />

**Overview Dashboard**

<img width="100%" alt="Overview Dashboard" src="https://github.com/user-attachments/assets/1f6c4675-6c34-460a-80f1-080c9f8805ea" />

### Energy Flow

**Schematic View**

<img width="100%" alt="Schematic View" src="https://github.com/user-attachments/assets/3e745f56-0157-4928-bdee-3473eef08c26" />

**Orbital Network View**

<img width="100%" alt="Orbital Network View" src="https://github.com/user-attachments/assets/4ae964c5-273b-472c-b850-0cc95493cd68" />

### Agents and Optimization

**AI Agents**

<img width="100%" alt="AI Agents" src="https://github.com/user-attachments/assets/13c92763-6fcc-43a6-a64d-ae1623f86593" />

**Baseline vs MARL vs MPC**

<img width="100%" alt="Baseline vs MARL vs MPC" src="https://github.com/user-attachments/assets/948b2ac0-fe7a-4148-b83e-2f88484d6e54" />

**Carbon Intelligence**

<img width="100%" alt="Carbon Intelligence" src="https://github.com/user-attachments/assets/7ea224b9-76da-4a3c-bf56-9c63db07594c" />

### Prediction

**Energy Forecasting**

<img width="100%" alt="Energy Forecasting" src="https://github.com/user-attachments/assets/fc064929-bd1d-474c-b9a7-b5a11f0a3391" />

**Weather Impact**

<img width="100%" alt="Weather Impact" src="https://github.com/user-attachments/assets/a14b05ca-8973-4621-a76d-0d25ae192da2" />

### Settings

**Simulation Configuration**

<img width="100%" alt="Simulation Configuration" src="https://github.com/user-attachments/assets/bc8c1fa4-999b-4147-9f20-862df838e17d" />

**Battery, Tariff and Variability Parameters**

<img width="100%" alt="Battery, Tariff and Variability Parameters" src="https://github.com/user-attachments/assets/48a6955d-60f1-4cce-ab39-eda29ff4f328" />

**CO2 Factor and Reward Function Weights**

<img width="100%" alt="CO2 Factor and Reward Function Weights" src="https://github.com/user-attachments/assets/ba942fd9-86cb-461e-983a-1c2cc7978714" />

**Building Configuration**

<img width="100%" alt="Building Configuration" src="https://github.com/user-attachments/assets/d051c352-14ac-428e-aa19-a2d520652c6f" />

---

## Project Structure

```text
├── src/
│   ├── agents/            # Control policies: MARL model, MPC optimizer, baseline rules
│   ├── components/        # Reusable UI: charts, editors, map, toasts, sliders
│   ├── hooks/             # useSimulation: app-wide simulation state
│   ├── lib/               # Supabase client, persistence helpers, export utilities
│   ├── pages/             # The 15 dashboard pages
│   ├── simulation/        # Engine, weather, forecasting, anomalies, marketplace, scenarios
│   ├── types/             # Shared domain types
│   └── App.tsx            # Layout, routing, simulation lifecycle
├── notebooks/             # Colab notebook + source for offline MARL training
├── scripts/               # Verification and diagnostic scripts
└── supabase/migrations/   # Ordered database schema files (run in Supabase SQL editor)
```

---

## Usage Tips

- **First visit:** press *Launch Simulation*, then use **Run 24-Hour Demonstration** on the dashboard. It plays a full day under all three policies and opens the comparison page.
- **Switch policies live:** use the Baseline / MARL / MPC toggle and the 0.5x to 10x speed control in the top bar at any time.
- **Change the world:** open **Settings** to edit building count, demand curves, tariffs, battery limits, and the reward weights the agents optimize for.
- **Train and publish models:** the **MARL Training** page accepts model files produced by the notebook in [`notebooks/`](notebooks) and publishes them as new versions in the model registry. You can revert to any previous version at any time.
- **Real weather:** in **Settings > Real Weather Location**, search any city to pull live Open-Meteo conditions into the simulation, then review their effect on the **Weather Impact** page.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Blank page after `npm run dev` | Dependencies not installed, or Node below v18 | Re-run `npm install`; verify `node -v` is 18+ |
| "Failed to save run" / data doesn't persist | Missing or wrong `.env` values | Re-check `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, then restart the dev server |
| Tables don't exist error | Migration files not yet run | Complete step 3 above, in order |
| `permission denied` in the app | RLS grants missing | Re-run the migration files exactly as provided; each includes its grants |
| Saved run list is empty | Connected to a different Supabase project than before | Data lives per project; verify the URL in `.env` |
| Weather shows simulated data | Offline, or Open-Meteo unreachable | Check your connection; the app falls back to simulated weather automatically |

---

<div align="center">

**Built for SDG 7 research: affordable and clean energy for all.**

</div>
