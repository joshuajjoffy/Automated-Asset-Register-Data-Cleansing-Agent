# SAP AI Hub: Automated Asset Register & Self-Healing Data Agent

## 📌 Project Overview

In the 2GW HVDC portfolio, maintaining a "Single Source of Truth" for asset registers is a multi-million dollar challenge. This project leverages **SAP AI Hub Orchestration** to transform "Trash Data"—messy, inconsistent, and multi-lingual supplier exports—into a verified, database-ready Asset Register.

The agent does not just "clean" text; it applies **Engineering Intelligence** to correct physical impossibilities and flag high-risk outliers.

## 🚀 Key Features

* **Semantic Data Normalization:** Automatically maps inconsistent naming (e.g., *Trafo, TR, Konverter*) to standardized English equipment categories (*Transformer*).
* **Unit Conversion Engine:** Normalizes chaotic voltage inputs (V, MV, German decimal formats) into a uniform floating-point **kV** standard.
* **Engineering Constraint Hierarchy (Self-Healing):** A core governance layer that overrides incorrect human input. If a *Smoothing Reactor* is incorrectly tagged in a *Valve Hall*, the agent re-assigns it to the *DC Yard* based on physical grid constraints.
* **Outlier Detection:** Automatically flags any component exceeding HVDC physical limits (e.g., > 800kV) as "High Risk," preventing dangerous data corruption.
* **Executive Dashboard Summary:** Generates a real-time data quality report showing "Correction_Applied" and "Outlier_Count" metrics for project managers.

## 🏗 Technical Architecture

The solution is built using the **SAP AI Core Orchestration Service**, utilizing a multi-stage reasoning chain:

1. **Ingestion:** Bulk processing of unstructured JSON/CSV asset lists.
2. **Harmonization:** Applying semantic mapping and mathematical unit conversions.
3. **Validation:** Cross-referencing equipment types against a **Physical Constraint Matrix**.
4. **Audit:** Appending a "Reasoning" field to every entry to provide a clear audit trail for compliance.

## 📊 Data Transformation Performance

| Metric | Before (Trash Data) | After (AI Governance) |
| --- | --- | --- |
| **Naming Consistency** | 5+ variants per asset | 100% Unified Standard |
| **Unit Accuracy** | Mixed (V, kV, MV, string) | Unified Float (kV) |
| **Location Integrity** | Unchecked / User-dependent | **Self-Corrected** via Physics Logic |
| **Processing Speed** | Hours/Days of manual audit | **Seconds** per 100+ rows |

## 📝 Sample "Self-Healing" Output

The agent detects that a Transformer cannot be in a Valve Hall and corrects the record:

```json
{
  "Asset_ID": "GE-098",
  "Standard_Name": "Transformer",
  "Voltage_kV": 400.0,
  "Project_Location": "Transformer Area",
  "Data_Quality_Flag": "Correction_Applied",
  "Reasoning": "Voltage converted from V to kV. Location corrected: Transformer moved from Valve Hall to Transformer Area."
}

```

## 📉 Impact for GE Vernova HVDC

* **Data Integrity:** Ensures the Digital Twin matches the physical site reality.
* **Risk Reduction:** Early identification of impossible voltage ratings avoids procurement errors.
* **Urgency & Delivery:** Accelerates the handover from supplier data to the SAP S/4HANA production environment.

---
