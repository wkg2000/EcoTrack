# EcoTrack Backend API System 🚀

[cite_start]EcoTrack is a data-driven, intelligent system designed to track, calculate, and analyze transportation-related carbon footprints in real-time[cite: 1750, 2052, 2099]. [cite_start]The backend handles high-performance machine learning inferences, user management, secure local data tracking, and dynamic API delivery to client applications[cite: 1700, 1701, 1702].

[cite_start]This repository contains the core server-side architecture, physics-based multipliers, database queries, and a highly accurate Random Forest machine learning pipeline[cite: 1700, 1702, 1754].

---

## 🏗️ Architecture Overview

[cite_start]The system implements a secure, modular **Three-Tier Architecture** optimized for minimal latency (<200ms processing threshold)[cite: 1700, 2024, 2062]:

1. [cite_start]**Frontend Layer (Client)**: Developed in Flutter (8 complete mobile workflows) communicating via JSON format payloads[cite: 1700, 1701].
2. [cite_start]**Backend Layer (This Service)**: Powered by Python and **FastAPI**, served via **Uvicorn**, and safely tunneled globally using **ngrok** during evaluation cycles[cite: 1700, 1718]. [cite_start]It embeds a standalone Random Forest regressor engine[cite: 1702, 1754].
3. [cite_start]**Data Layer**: Powered by a structured **SQLite relational engine** handling normalized schemas, foreign keys, and performant indexes[cite: 1700, 1877, 1879].

---

## 🛠️ Technology Stack & Ecosystem

| Component | Technology | Implementation Status |
| :--- | :--- | :--- |
| **Server Engine** | [cite_start]Python 3.9+ / FastAPI Framework [cite: 1700] | [cite_start]Fully Implemented & Tested [cite: 1717] |
| **Machine Learning** | [cite_start]Scikit-Learn (Random Forest Regressor) [cite: 1754] | [cite_start]Fully Implemented & Embedded [cite: 1702] |
| **Data Pipelines** | Pandas / NumPy | Fully Implemented |
| **Database Engine** | [cite_start]SQLite Relational Client (`ecotrack.db`) [cite: 1700] | [cite_start]Operational (CRUD Optimized) [cite: 2061] |
| **Mapping Services** | [cite_start]MapTiler API Integration [cite: 1703] | [cite_start]Configured (Arabic Localization Built) [cite: 1703, 1747] |
| **Validation Suite** | [cite_start]Postman / Automated Script Testing [cite: 2020] | [cite_start]100% Success across 11 Endpoints [cite: 1700, 1717] |

---

## 🧠 Core Systems & Logic

### 1. Machine Learning Inference Engine
* [cite_start]**Model**: Random Forest Regressor trained on 6,071 deeply cleaned unique vehicle data vectors[cite: 2003].
* [cite_start]**Accuracy Metrics**: Achieved an outstanding **$R^2$ score of 0.9834 (98.34%)** with low absolute error and root-mean-square error values[cite: 2003, 2025].
* [cite_start]**Fail-safe Fallback Module**: If an ML model loading anomaly or error occurs, the pipeline automatically runs a safe, rule-based fallback estimation mapping standardized fuel factors to calculate the trip footprint securely[cite: 1970, 1996].

### 2. Intelligent Data Aggregation
[cite_start]Aggregates active user tracking arrays to calculate total weekly emissions, average carbon footprint output per trip, total distance traveled, and overall journey counts[cite: 1741, 1743].

---

## 💾 Relational Data Modeling

[cite_start]The relational backend uses structured database schemas across 3 localized entity tables[cite: 1700]:

* [cite_start]**`users` Table**: Manages secure credentials, usernames, emails, and encrypted passwords[cite: 1741].
* [cite_start]**`vehicles` Table**: Ingests vehicle properties mapping parameters including make, model, vehicle class, engine size, cylinders, transmission type, fuel type, and base efficiency metrics[cite: 1739].
* [cite_start]**`trips` Table**: Records distinct journey data logs including trip distance, start and end locations, selected vehicle variables, and calculated $CO_2$ volumes[cite: 1740].

---

## 📡 API Endpoints Architecture

[cite_start]The backend provides 11 cohesive RESTful API paths categorized under three dedicated service endpoint groups[cite: 1700, 1702]:

### 🔓 Authentication Endpoints (`/auth`)
* [cite_start]`POST /auth/register` — Validates payload schemas and provisions new user entries[cite: 1702].
* [cite_start]`POST /auth/login` — Verifies user credentials and handles secure access login workflows[cite: 1702].
* [cite_start]`POST /auth/change-password` — Updates security credentials securely in the user database[cite: 1723].

### 🚗 Vehicle Management Endpoints (`/vehicles`)
* [cite_start]`GET /vehicles/` — Retrieves all user-assigned registered vehicle units with full feature specifications[cite: 1702, 1717].
* [cite_start]`POST /vehicles/` — Adds new custom user vehicle assets to the relational structure[cite: 1728].
* [cite_start]`PUT /vehicles/{vehicle_id}` — Updates parameters or modifies descriptors for registered vehicle objects[cite: 1730].
* [cite_start]`DELETE /vehicles/{vehicle_id}` — Drops specified vehicle database records safely[cite: 1731].

### 🗺️ Trip Analytics Endpoints (`/trips`)
* [cite_start]`GET /trips/` — Returns user journey history records sorted sequentially[cite: 1717].
* `POST /trips/` — Main compute handler. [cite_start]Validates vehicle identity status, runs the machine learning engine, stores trip metrics in the database, and returns real-time feedback[cite: 1702, 1719].
* [cite_start]`PUT /trips/{trip_id}` — Modifies historical log attributes securely[cite: 1734].
* [cite_start]`DELETE /trips/{trip_id}` — Deletes targeted trip log rows safely[cite: 1735].

---

## ⚡ Setup & Deployment Guide

### Prerequisites
* Python 3.9+ environment installed
* Virtual environment support configured

### Installation & Initialization
1. Clone the repository code to your machine:
   ```bash
   git clone <your-repository-url>
   cd ecotrack-backend
