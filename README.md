# EcoTrack Backend API System 🚀

EcoTrack is a data-driven, intelligent system designed to track, calculate, and analyze transportation-related carbon footprints in real-time. The backend handles high-performance machine learning inferences, user management, secure local data tracking, and dynamic API delivery to client applications.

This repository contains the core server-side architecture, physics-based multipliers, database queries, and a highly accurate Random Forest machine learning pipeline.

---

## 🏗️ Architecture Overview

The system implements a secure, modular **Three-Tier Architecture** optimized for minimal latency (<200ms processing threshold):

1. **Frontend Layer (Client)**: Developed in Flutter (8 complete mobile workflows) communicating via JSON format payloads.
2. **Backend Layer (This Service)**: Powered by Python and **FastAPI**, served via **Uvicorn**, and safely tunneled globally using **ngrok** during evaluation cycles. It embeds a standalone Random Forest regressor engine.
3. **Data Layer**: Powered by a structured **SQLite relational engine** handling normalized schemas, foreign keys, and performant indexes.

---

## 🛠️ Technology Stack & Ecosystem

| Component | Technology | Implementation Status |
| :--- | :--- | :--- |
| **Server Engine** | Python 3.9+ / FastAPI Framework | Fully Implemented & Tested |
| **Machine Learning** | Scikit-Learn (Random Forest Regressor) | Fully Implemented & Embedded |
| **Data Pipelines** | Pandas / NumPy | Fully Implemented |
| **Database Engine** | SQLite Relational Client (`ecotrack.db`) | Operational (CRUD Optimized) |
| **Mapping Services** | MapTiler API Integration | Configured (Arabic Localization Built) |
| **Validation Suite** | Postman / Automated Script Testing | 100% Success across 11 Endpoints |

---

## 🧠 Core Systems & Logic

### 1. Machine Learning Inference Engine
* **Model**: Random Forest Regressor trained on 6,071 deeply cleaned unique vehicle data vectors.
* **Accuracy Metrics**: Achieved an outstanding **$R^2$ score of 0.9834 (98.34%)** with low absolute error and root-mean-square error values.
* **Fail-safe Fallback Module**: If an ML model loading anomaly or error occurs, the pipeline automatically runs a safe, rule-based fallback estimation mapping standardized fuel factors to calculate the trip footprint securely.

### 2. Intelligent Data Aggregation
Aggregates active user tracking arrays to calculate total weekly emissions, average carbon footprint output per trip, total distance traveled, and overall journey counts.

---

## 💾 Relational Data Modeling

The relational backend uses structured database schemas across 3 localized entity tables:

* **`users` Table**: Manages secure credentials, usernames, emails, and encrypted passwords.
* **`vehicles` Table**: Ingests vehicle properties mapping parameters including make, model, vehicle class, engine size, cylinders, transmission type, fuel type, and base efficiency metrics.
* **`trips` Table**: Records distinct journey data logs including trip distance, start and end locations, selected vehicle variables, and calculated $CO_2$ volumes.

---

## 📡 API Endpoints Architecture

The backend provides
