## 📌 Problem Statement
Most weather applications rely on passive dashboards that demand manual checking, frequently causing people to be caught off guard by sudden rain during daily commutes. When automated alerts do exist, they are typically generic and lack actionable context or personalized lead times tailored to distinct routines (e.g., varying departure buffers between **Home** and **Work**).

---

## 🎯 Project Objective
Design and implement an end-to-end, event-driven weather intelligence pipeline in **Microsoft Fabric** that:
* **Ingests & Refines:** Processes raw weather forecasts through an automated Medallion architecture (Bronze $\rightarrow$ Silver $\rightarrow$ Gold).
* **Personalizes Lead Times:** Incorporates custom buffer configurations (`lead_hours`) stored in dimensional metadata.
* **Calculates Dynamic Triggers:** Programmatically computes exact pre-rain alert timestamps for multiple tracking locations.
* **Automates Proactive Delivery:** Leverages **Data Activator (Reflex)** to dispatch personalized email notifications and umbrella reminders before precipitation begins.

---

## 🚀 Solution Architecture & Implementation

### 1. Data Engineering & Transformation (Lakehouse & PySpark)
* **Bronze Layer:** Ingests raw hourly forecast JSON payloads from external Weather APIs directly into Lakehouse Delta tables.
* **Silver Layer:** Flattens nested response arrays, enforces schemas, and standardizes hourly metrics (`precip_probability`, `precip_mm`).
* **Gold Layer:** Implements business logic to identify the earliest rain threshold (`first_rain_hour`) and executes interval math against `dim_locations` metadata to generate exact trigger timestamps:
  $$\text{alert\_trigger\_time} = \text{timestamp}(\text{forecast\_date}) + \text{make\_interval}(\text{hours} = \text{first\_rain\_hour} - \text{lead\_hours})$$

### 2. Semantic Modeling & Business Logic (Direct Lake & DAX)
* Established relationships between hourly detail tables and aggregated daily alert entities in a Direct Lake semantic model.
* Authored real-time DAX evaluation measures (e.g., `ReminderDue`) comparing live timestamps against computed trigger thresholds:
  ```dax
  ReminderDue = 
  VAR TriggerTime = SELECTEDVALUE(gold_daily_rain_alert[alert_trigger_time])
  RETURN
      IF(NOW() >= TriggerTime, 1, 0)
