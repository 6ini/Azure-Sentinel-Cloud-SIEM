# Azure Sentinel (SIEM) — Cloud Security Detection Lab

## Project Overview
This lab builds a cloud-native SIEM detection pipeline using **Microsoft Sentinel**. The primary objective is to detect and investigate unauthorized resource deployments (specifically Azure Key Vaults) within a cloud environment by ingesting Azure Activity Logs, authoring custom **KQL (Kusto Query Language)** analytics rules, and simulating an unauthorized deployment to validate end-to-end alerting and incident triage.

### Technologies Used
- **Microsoft Sentinel** (Cloud SIEM/SOAR)
- **Azure Monitor** (Activity Log Ingestion)
- **KQL** (Kusto Query Language)
- **Azure Key Vault** (Monitored Target Resource)
- **Microsoft Defender for Cloud** (Incident Triage)

---

## Project Steps & Evidence

### 1. Log Analysis (Blue Team)
Verified the simulated unauthorized deployment by querying raw Azure Activity Logs, confirming the action was captured with status `Success`.

![Evidence Log](All%20types%20of%20logs.png)

### 2. Custom Analytics Rule & Alerting
The custom KQL analytics rule triggered a **High-Severity Incident** upon detecting the unauthorized Key Vault creation.

![Detection Alert](Incident%20for%20key%20vault.png)

### 3. Incident Response & Triage
Triaged the alert in Microsoft Defender, assigned the incident, classified it as a **True Positive**, and documented case resolution.

![Incident Resolution](Ticketing%20Incident%20.png)

---

## Future Improvements
- Integrate **Azure Logic Apps (SOAR)** to automatically revoke access or isolate unauthorized Key Vault deployments upon detection.
- Expand the KQL rule to flag Key Vault creations outside approved Azure regions (e.g., outside `East US`).
