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
