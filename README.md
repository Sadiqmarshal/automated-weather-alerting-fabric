# 🌧️ Automated Weather Alerting System (Microsoft Fabric)

An end-to-end cloud data pipeline built in Microsoft Fabric that monitors weather forecasts, processes medallion-layer data, and triggers dynamic pre-rain alerts.

## 🏗️ Architecture & Tech Stack
- **Orchestration:** Microsoft Fabric Pipelines
- **Data Storage:** Lakehouse (Bronze / Silver / Gold Medallion Architecture)
- **Transformations:** PySpark / Delta Lake
- **Semantic Model & Reporting:** Direct Lake, Power BI, DAX
- **Alerting Automation:** Microsoft Fabric Data Activator (Reflex)

## ⚙️ How It Works
1. **Ingestion (Bronze):** Fetches hourly precipitation and probability data via Weather API.
2. **Standardization (Silver):** Cleans and flattens hourly forecast arrays.
3. **Business Logic (Gold):** Aggregates first rain hour and computes `alert_trigger_time` based on user-defined `lead_hours` in `dim_locations`.
4. **Trigger (Data Activator):** When `NOW() >= alert_trigger_time`, a personalized notification is dispatched with umbrella reminders.
