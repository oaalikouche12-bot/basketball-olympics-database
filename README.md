# 🏀 Basketball Olympics Database (2004–2016)

A complete relational data model (conceptual, logical & physical) for Basketball events in the Olympic Games across 2004–2016.  
Includes **ERD diagrams**, **SQL DDL**, and optional **synthetic data generation** using Python.

---

## 📌 Overview

This project designs a structured, normalized database for analyzing Olympic basketball competitions.  
It captures:

- Olympic editions  
- Modalities (Men / Women)  
- Tournaments  
- Delegations (countries / NOCs)  
- Teams  
- Players  
- Coaches  
- Referees  
- Rounds  
- Games and play-by-play / summary information  
- Prizes / medals  

The model follows a **3-layer design**:

1. **Conceptual model**  
2. **Logical model (ERD)**  
3. **Physical model (SQL DDL + constraints)**  

---

## 📎 Objectives

- Design a **conceptual model** covering tournaments, delegations, teams, players, referees, coaches, rounds, and matches.  
- Build a **logical model / ERD** with relationships, primary keys, and foreign keys.  
- Generate a **normalized physical model** in SQL (DDL).  
- Provide optional **synthetic data generation** using Python + Faker.  
- Create a base structure suitable for:
  - BI dashboards  
  - Analytical queries  
  - Predictive modelling pipelines  
  - Sports analytics projects  

---

## 🧱 Data Model Overview

The schema contains the following main entities:

- **Edición (Olympic edition)**  
- **Modalidad (Men/Women)**  
- **Torneo (Tournament per edition)**  
- **Delegación (Country/NOC)**  
- **Equipo (Team)**  
- **Jugador (Player)**  
- **Entrenador (Coach)**  
- **Árbitro (Referee)**  
- **Ronda (Stage: group, quarterfinal, semifinal, final...)**  
- **Partido (Match)**  
- **Juego (Play-by-play stats or game result summary)**  
- **Premio (Medal results)**  

The model is **fully normalized**, enforcing referential integrity across all entities.

---

## 🧾 ERD — Logical Model

Below is the entity–relationship diagram (ERD) representing the database’s logical structure.

> Once you upload your ERD image to the `/erd` folder, replace the path below with the real filename and remove the comment markers:

<!-- ![ERD Diagram](erd/erd_basketball_jjoo.png) -->

---

## 📂 Repository Structure

```text
/notebooks
    └── basketball_jjoo_model.ipynb

/erd
    └── erd_basketball_jjoo.png

/sql
    ├── create_tables.sql
    ├── insert_data.sql
    └── constraints.sql

README.md

The ERD is available in the `/erd` folder.

