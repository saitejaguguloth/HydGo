# HydGo

### Smart Real-Time Transit Intelligence for Small Cities

HydGo is a real-time public transport tracking and transit intelligence platform designed for small cities and tier-2 towns. The system enables passengers to track buses live on a map, receive predictive ETA updates, and discover optimized routes, while drivers share live GPS data through a dedicated Driver App.

The platform combines real-time communication, geospatial databases, graph-based routing, and hybrid simulation architecture to provide a scalable and reliable public transportation solution.

---

# 🚀 Features

- Real-time GPS-based bus tracking
- Live bus movement visualization on maps
- Predictive ETA calculation engine
- Graph-based route planning using Dijkstra’s algorithm
- Hybrid simulation fallback when no drivers are active
- Real driver takeover system
- Driver approval & bus assignment workflow
- Admin monitoring dashboard
- Real-time Socket.io communication
- Redis-powered caching for low latency
- Geospatial querying with PostGIS
- Low-bandwidth optimized architecture

---

# 🏗️ System Architecture

Driver App
↓
Socket.io + Express Backend
↓
Redis Cache + PostgreSQL/PostGIS
↓
Passenger App & Admin Dashboard

---

# 📱 Applications

## Passenger App

Passengers can:
- Track buses live
- Search routes
- View ETA predictions
- Monitor nearby buses
- Start live navigation tracking

---

## Driver App

Drivers can:
- Login securely
- Go online/offline
- Share live GPS location
- Stream real-time movement

---

## Admin Dashboard

Admins can:
- Approve drivers
- Assign buses
- Monitor routes
- Manage transport system activity

---

# 🧠 Core Technologies

| Technology | Purpose |
|---|---|
| React Native + Expo | Mobile app development |
| TypeScript | Type-safe development |
| Node.js | Backend runtime |
| Express.js | REST API framework |
| Socket.io | Real-time communication |
| PostgreSQL | Primary relational database |
| PostGIS | Geospatial querying |
| Redis | Real-time caching layer |
| Prisma ORM | Database ORM |
| Mapbox | Maps & route visualization |
| Firebase Auth | Google authentication |

---

# ⚡ Real-Time Tracking Workflow

1. Driver opens Driver App and clicks GO ONLINE
2. GPS coordinates are captured every few seconds
3. Driver App emits location updates via Socket.io
4. Backend validates and processes coordinates
5. Redis stores live location cache
6. Passenger App receives instant updates
7. Bus marker moves live on the map

---

# 🔄 Hybrid Tracking System

HydGo uses a hybrid architecture:

- If a real driver is online → real GPS tracking is used
- If no driver is available → simulation fallback activates automatically

This ensures:
- Continuous bus visibility
- No empty maps
- Reliable demo and testing environment

---

# 🗺️ Graph-Based Routing Engine

HydGo includes a custom routing engine built using Dijkstra’s algorithm.

Features:
- Multi-transfer route planning
- Weighted path scoring
- ETA-aware routing
- Reliability-based suggestions
- Route caching with Redis

---

# 📊 Performance

- 500+ requests/sec benchmarked
- P95 latency under 30ms
- Real-time updates every ~3 seconds
- Redis-powered low-latency caching
- Optimized graph routing for large datasets

---

# 🔐 Authentication & Security

- JWT authentication
- Firebase Google Sign-In
- Role-based access control
- Driver approval workflow
- Socket authentication middleware

---

# 📂 Project Structure

HydGo/
│
├── backend/          # Node.js + Express backend
├── mobile/           # Passenger App (Expo)
├── driver-app/       # Driver App (Expo)
├── admin-dashboard/  # Admin Panel
│
└── shared/           # Shared types & utilities

---

# 🛠️ Installation

## Clone Repository

```bash
git clone https://github.com/your-username/hydgo.git
cd hydgo
