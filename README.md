# 🚑 Ambulance Routing System

A traffic-aware ambulance routing system that models a city road network 
as a weighted graph and computes optimal emergency vehicle routes in real time.

Built as part of CS-250: Data Structures & Algorithms at NUST.

## Features
- Dijkstra's shortest path algorithm with min-heap priority queue
- Dynamic traffic and roadblock integration — edge weights update in real time
- Nearest node detection from GPS coordinates
- Automated test suite (4 test cases, all passing)
- React/Next.js frontend with Leaflet.js map visualization

## Tech Stack
**Backend:** Python, FastAPI, PostgreSQL, SQLAlchemy  
**Frontend:** React.js, Next.js, Leaflet.js  
**Algorithms:** Dijkstra's (O(E log V)), adjacency list graph, min-heap, hash maps

## My Contribution
Designed the backend core — weighted graph schema, adjacency list construction, 
ambulance assignment via minimum-ETA selection, and dynamic edge updates for 
traffic and roadblocks.

## Performance
| Graph Size | Avg. Runtime |
|------------|-------------|
| 1,000 nodes | 0.0008s |
| 10,000 nodes | 0.011s |
| 100,000 nodes | 0.199s |

## Team
Aiman Ahmad · Hiba Rafique · Zaina Zia 
