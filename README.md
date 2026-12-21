 <div align="center">

# Analyze Supplied Network Logs

A practical cybersecurity lab project focused on network log analysis, alert classification, asset-based grouping, and false-positive identification. Includes structured CSV data analysis, alert investigation, validation testing, and documented evidence using Linux command-line tools.

<p align="center">
  <img src="https://img.shields.io/badge/Project-Network%20Log%20Analysis-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Role-Cybersecurity%20Intern-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Environment-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Tools-Linux%20CLI-404040?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Data%20Format-CSV-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Alert%20Classification-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-False%20Positive%20Identification-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Platform-GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Organization-SWYNEX%20Technologies-404040?style=flat-square&labelColor=C00000" />
</p>

</div>

## 🛡️ Project Overview

This project focuses on analyzing supplied network logs through structured data analysis, alert classification, and validation.

It involves examining supplied CSV datasets, interpreting network event fields, grouping sample alerts by asset, and identifying potential false positives.

The implementation uses Python-based data analysis within a Kali Linux environment, emphasizing accurate log interpretation, alert classification, data validation, and reproducibility.

## 🎯 Project Objectives

The primary objectives of this project are to:

- Inspect and understand the supplied network log datasets.
- Examine the data dictionary and interpret available fields.
- Group sample network alerts by asset.
- Analyze event types and severity classifications.
- Identify and document potential false positives.
- Evaluate normal, empty or missing, and invalid-input scenarios.
- Validate analysis results against documented constraints.
- Preserve original datasets and document processing changes.
- Maintain technical documentation and validation evidence.

## 🛡️ Project Purpose and Scope

This project provides practical experience in network log analysis and security alert investigation within a simulated authorized cybersecurity audit environment.

The scope includes:

- Network log dataset inspection and analysis.
- Event field interpretation and verification.
- Asset-based alert grouping.
- Security alert classification.
- False-positive identification.
- Data quality assessment and validation.
- Documentation of assumptions and analysis decisions.
- Validation evidence and reproducible reporting.

## 📂 Step 1: Input Datasets and Workflow

The project uses three supplied CSV files, each supporting a specific stage of the network log analysis and validation process.

| Dataset | Role | Purpose / Workflow |
|---|---|---|
| `practice-data.csv` | Primary input | Provides 24 practice records containing network events for alert analysis and classification. |
| `data-dictionary.csv` | Reference | Defines the six input fields and guides network event interpretation. |
| `validation-template.csv` | Testing template | Records validation cases, expected results, observed results, and supporting evidence. |

## 📖 Step 2: Data Dictionary Analysis

The data dictionary defines the six fields contained in the practice dataset and provides examples to guide network log interpretation.

| Field | Example | Description |
|---|---|---|
| `event_id` | `EVENT-0001` | Synthetic event identifier; preserve as text. |
| `asset` | `LAB-02` | Identifies the fictional asset associated with the event. |
| `service` | `Installation` | Identifies the service associated with the event. |
| `severity` | `low` | Indicates the severity classification of the event. |
| `event_type` | `access_denied` | Describes the type of network event recorded. |
| `decision` | `allow` | Records the decision associated with the event. |

## 🔍 Step 3: Initial Data Analysis

The supplied network logs were examined using Linux command-line utilities (`awk`, `sort`, and `uniq`) to identify unique assets, services, severity levels, decisions, and event types without modifying the original dataset.

**Commands:**
```bash
awk -F',' 'NR>1 {print $2}' practice-data.csv | sort -u
awk -F',' 'NR>1 {print $3}' practice-data.csv | sort -u
awk -F',' 'NR>1 {print $4}' practice-data.csv | sort | uniq -c
awk -F',' 'NR>1 {print $6}' practice-data.csv | sort | uniq -c
awk -F',' 'NR>1 {print $5}' practice-data.csv | sort | uniq -c
```

**Analysis Results:**

| Category | Observed Values | Count | Key Observation |
|---|---|---:|---|
| Assets | LAB-01, LAB-02, LAB-03 | 3 | Three distinct laboratory assets |
| Services | Consultation, Installation, Repair | 3 | Three service categories |
| Severity | High: 10, Medium: 4, Low: 10 | 24 | High and low have equal counts |
| Decisions | Allow: 7, Deny: 5, Review: 12 | 24 | Review is the most frequent decision |
| Event Types | access_denied: 8, configuration_change: 11, login: 5 | 24 | Configuration changes are most frequent |

**Finding:** The dataset contains 24 records across three assets and three service categories. Configuration-change events and review decisions are the most frequent. These findings establish the baseline for asset-based alert grouping and subsequent false-positive analysis.

## 📊 Step 4: Network Alert Grouping by Asset

Network events were grouped by asset to examine event volume, severity, event types, and security decisions using Linux command-line utilities.

**Commands:**
```bash
awk -F',' 'NR>1 {print $2}' practice-data.csv | sort | uniq -c
awk -F',' 'NR>1 {print $2 "," $4}' practice-data.csv | sort | uniq -c
awk -F',' 'NR>1 {print $2 "," $5}' practice-data.csv | sort | uniq -c
awk -F',' 'NR>1 {print $2 "," $6}' practice-data.csv | sort | uniq -c
awk -F',' 'NR>1 && $4=="high" {print $1 "," $2 "," $3 "," $5 "," $6}' practice-data.csv
```

**Analysis Results:**

| Asset | Total Events | High | Medium | Low | Access Denied | Configuration Change | Login | Allow | Deny | Review |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| LAB-01 | 8 | 3 | 3 | 2 | 3 | 4 | 1 | 1 | 2 | 5 |
| LAB-02 | 10 | 4 | 0 | 6 | 4 | 3 | 3 | 5 | 1 | 4 |
| LAB-03 | 6 | 3 | 1 | 2 | 1 | 4 | 1 | 1 | 2 | 3 |
| **Total** | **24** | **10** | **4** | **10** | **8** | **11** | **5** | **7** | **5** | **12** |

**Finding:** LAB-02 recorded the highest event volume (10) and high-severity events (4), while LAB-01 had the most review decisions (5). Configuration changes were the most frequent event type (11). These patterns provide a baseline for further false-positive assessment.
