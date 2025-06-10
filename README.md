# 🌦️ Real-Time Weather & Air Quality Dashboard using Azure and Power BI

A complete data pipeline to stream real-time weather and air quality data from [WeatherAPI](https://www.weatherapi.com/) into Microsoft Fabric and visualize insights live in Power BI.

---

## 🚀 Architecture Overview--

1. **WeatherAPI Key** securely stored in **Azure Key Vault**
2. Data fetched using **Python (Databricks)** or **Azure Function** (Managed Identity)
3. Streamed into **Azure Event Hub**
4. **Microsoft Fabric Live Stream Pipeline** pulls data into **KQL database**
5. **Power BI Live Dashboard** displays real-time weather, air quality index, and alerts

![Live Stream Pipeline](images/stream_pipeline_fabric.png)
![Power BI Dashboard](powerbi/dashboard.png)

---

## ⚙️ Tech Stack

- 🔐 Azure Key Vault
- 🧠 Azure Managed Identity
- 🐍 Python (Databricks & Azure Functions)
- 💨 Azure Event Hub
- 🔷 Microsoft Fabric (KQL DB, Real-time Pipeline)
- 📊 Power BI (Live Report & DAX)

---

## 📂 Project Structure

```bash
weather-live-dashboard/
│
├── azure-function/               # Function code for automated ingestion
├── azure-databricks/   # Python notebooks or scripts
├── powerbi/                      #dashboard
├── images/                      # Pipeline and dashboard screenshots
├── sample-data/                 # Sample Weather API payloads
└── README.md


📌 How It Works
🔹 Azure Key Vault
Stores the WeatherAPI key securely. Accessed via:

Azure Databricks (via secret scope or Key Vault-backed scope)

Azure Function (via Managed Identity)

🔹 Data Collection
🔁 Method 1: Databricks Python Script
Fetches live weather, air quality, and alerts data every second; transforms and sends to Event Hub.

🔁 Method 2: Azure Function
Triggered every 30 seconds to pull data and push to Event Hub via EventHubProducerClient.

🔹 Real-Time Data Ingestion
Used Live Stream Pipeline in Fabric to capture Event Hub data and push into KQL Database.

🔹 Power BI Dashboard
Pulled data from KQL DB, transformed using Power Query + DAX, and built visuals like:

Live Temperature

Air Quality (DEFRA Index)

Alerts (if any)

Forecast (next 3 days)

📥 Files to Explore
File	Description
powerbi/live_weather.pbix	Main dashboard
images/weather_streaming_pipeline.png	Fabric live stream pipeline
powerbi/live_weather.pbix	Final Power BI dashboard
azure-function/__init__.py	Azure Function to fetch/send data
azure databricks/weather streaming notebook.ipynb	Python script for Databricks ingestion

🧪 Sample Data
You can find sample event structure here: sample-data/sample data.txt
