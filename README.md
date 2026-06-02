# Jarvis
Travel Optimization System that combines Live bus and train data to generate the fastest and most efficient routes.

🤖 Jarvis — Personal Travel Optimizer
> *"This is a Representation of my Internal Brain Processes in the form of Algos and Code"*
> 
>I have this compulsive urge toward over-optimization. Although Actively trying to improve this , it seeps into my most basic chores even travelling. The more parameters I included , the more I fry up my neurological Circuits. I almost avoid making travel arrangements cuz when i do , it exhausts me. I just cannot bring myself to selecting any random bus or train that i see infront of me. this eats up a lot of my cognitive bandwidth. Hence I built Jarvis , to whom i delegated this habit of over optimization (atleast in travel).
> 
> Jarvis is a personal travel optimization system built for a single problem , faced by me — figuring out the fastest or most comfortable way to get home from college using Mumbai's buses and Western Railway trains.
Every day the same questions come up:
*Do I take the bus to Malad or Borivali?
*Should I wait for a specific train or just take whatever comes first?
*If I take this bus, which trains can I still catch?
*Is it worth leaving early to get a seat, or is the faster train worth standing?
> 
> Jarvis answers all of this instantly. I tap a button, it thinks, I go.

---
**🎯 What It Does**

When I open Jarvis on my phone, pick a mode, and tap Go.

Within seconds it shows you the top 2 routes — complete with which bus to take, which station to head to, which train to board, which platform, and your estimated arrival time at home.

Following are the Two Modes

⚡ Fastest	---> Gets you home in the least time. May involve standing or a crowded train.

🛋️ Comfort	---> Prioritizes a seat and a less crowded journey. Might take 10–20 minutes longer.

---
**🗺️ The Route Problem It Solves**
```
🏫 College Gate
      │
      ├──── 🚌 Bus → Malad Station
      │              ├── Virar Slow
      │              ├── BHY Fast
      │              ├── Vasai Road
      │              ├── Borivali (Platform 2)
      │              └── Borivali (Platform 3)
      │
      └──── 🚌 Bus → Borivali Station
                     ├── Virar Slow
                     ├── Virar Fast
                     ├── BHY
                     ├── Vasai Road
                     └── Double Fast Dahanu
```
At intermediate stations like BHY, Vasai, or Borivali — Jarvis also figures out the next best. connecting train to get you home.

---
🧠 How the Algorithm Works

Think of it like this — Jarvis maps your entire commute as a graph (like a metro map), where every bus and every train is an edge with a weight. The weight is either time (Fastest mode) or a combination of time + crowd + sitting probability (Comfort mode).

Then it runs a shortest path algorithm across all possible combinations of bus + train and picks the best two.

It also applies smart rules your brain already uses:

✅ "Don't take a bus that gets me to the station with less than 8 minutes before the train"

✅ "If a specific train is worth waiting for, skip the earlier bus"

✅ "Check which platform the train departs from before committing"

This is called Dijkstra's Algorithm with a lookahead constraint — but really it's just your commute logic, written in code.

---
**🏗️ System Architecture**
```
┌─────────────────────────────────────────┐
│              DATA LAYER                 │
│  🚌 Bus Provider  +  🚆 Train Provider  │
│  (live + scheduled feeds)               │
│  📡 GTFS public feeds as fallback       │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│             NORMALIZER                  │
│  Converts all data into one clean       │
│  unified format the engine understands  │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│           DECISION ENGINE               │
│  🗺️  Route graph (nodes + edges)        │
│  🧠  Optimizer (scores every combo)     │
│  🎚️  Mode selector (Fastest/Comfort)    │
│  📋  Rules (buffer time, platform, etc) │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│             API SERVER                  │
│  FastAPI · Runs on Oracle Cloud (24/7)  │
│  POST /optimize → returns top 2 routes  │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│            OUTPUT LAYER                 │
│  📱 Mobile Web App (React PWA)          │
│  🤖 Telegram Bot (/now command)         │
└─────────────────────────────────────────┘
```
See `jarvis-architecture.html` for the full interactive visual diagram.
---
🔐 A Note on Data Sources
Jarvis uses two types of data sources:

Primary sources — live bus and train data 

Fallback sources — public GTFS feeds from BEST and Western Railway.

The engine layer never cares which source is active — swapping is a one-line config change.

---
🛠️ Tech Stack           ------>                   What	Tool

Backend language	------>                         Python 3

API framework	   ------>                          FastAPI

Frontend	------>                                 React + Vite (PWA)

Algorithm	   ------>                              Custom graph logic + Dijkstra

Database	    ------>                             SQLite (schedule cache)

Deployment	      ------>                          Oracle Cloud Free Tier VPS

Telegram Bot 	        ------>                      Python Telegram Bot

Public fallback	            ------>                GTFS (BEST + WR)

---
**📁 Project Structure**
```
jarvis/
│
├── config/
│   ├── route_graph.json       # Your commute map (nodes + edges)
│   └── heuristics.json        # Crowd scores, timing buffers
│
├── backend/
│   ├── data/
│   │   ├── base_client.py     # Abstract interface all providers follow
│   │   ├── bus_client.py      # Bus data provider 
│   │   ├── train_client.py    # Train data provider 
│   │   ├── gtfs_client.py     # Public GTFS fallback
│   │   └── normalizer.py      # Unifies all data into one schema
│   │
│   ├── engine/
│   │   ├── graph.py           # Route graph builder
│   │   ├── optimizer.py       # Core algorithm
│   │   ├── modes.py           # Fastest vs Comfort weight functions
│   │   └── rules.py           # Buffer time, skip-bus, platform logic
│   │
│   ├── api/
│   │   └── routes.py          # POST /optimize endpoint
│   │
│   └── main.py                # FastAPI entry point
│
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── ModeToggle.jsx      # Fastest / Comfort switch
│       │   ├── RouteCard.jsx       # Displays one route
│       │   └── LiveCountdown.jsx   # "Leaves in 4 min"
│       └── App.jsx
│
├── .env.example               # Template 
├── .gitignore                 # ignored
├── jarvis-architecture.html   # Visual system diagram
└── README.md





📌 Prototype Scope (v0.1)
This first version is intentionally limited:
✅ Fixed origin: College Gate
✅ Fixed destination: Home (Virar area)
✅ Two modes: Fastest and Comfort
✅ Mobile web app UI
⬜ History / past routes
⬜ Notifications ("your bus leaves in 3 min")
⬜ Multiple origin/destination support
---
💡 Philosophy
> Jarvis is a blueprint of my own brain.
> The algorithm doesn't do anything I don't already do —
> it just does it faster, every time, without cognitive load.---
📄 License
MIT License — see `LICENSE` for details.
---
Built for personal use. With Love , Signing Off , Siddhi.
