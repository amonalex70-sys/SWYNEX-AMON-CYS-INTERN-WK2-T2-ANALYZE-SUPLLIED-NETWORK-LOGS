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
# Identify unique assets
awk -F',' 'NR>1 {print $2}' practice-data.csv | sort -u

# Identify unique services
awk -F',' 'NR>1 {print $3}' practice-data.csv | sort -u

# Count events by severity
awk -F',' 'NR>1 {print $4}' practice-data.csv | sort | uniq -c

# Count events by security decision
awk -F',' 'NR>1 {print $6}' practice-data.csv | sort | uniq -c

# Count events by event type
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

<img width="1366" height="622" alt="Pratice-data-analysis" src="https://github.com/user-attachments/assets/c175c7b5-7b6f-4d47-9894-c70757640482" />

## 📊 Step 4: Network Alert Grouping by Asset

Network events were grouped by asset to examine event volume, severity, event types, and security decisions using Linux command-line utilities.

**Commands:**
```bash
# Count network events per asset
awk -F',' 'NR>1 {print $2}' practice-data.csv | sort | uniq -c

# Group events by asset and severity
awk -F',' 'NR>1 {print $2 "," $4}' practice-data.csv | sort | uniq -c

# Group events by asset and event type
awk -F',' 'NR>1 {print $2 "," $5}' practice-data.csv | sort | uniq -c

# Group events by asset and security decision
awk -F',' 'NR>1 {print $2 "," $6}' practice-data.csv | sort | uniq -c

# Display all high-severity events with their asset, service, event type, and decision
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

<img width="1366" height="622" alt="Network-logs" src="https://github.com/user-attachments/assets/e444bf05-b423-4e11-b839-b01370609e18" />

## 🔎 Step 5: False-Positive Identification

Potential false-positive patterns were examined by comparing event severity, security decisions, and recurring event types using Linux command-line utilities.

**Commands:**
```bash
# Identify high-severity events marked as allowed
awk -F',' 'NR>1 && $4=="high" && $6=="allow" {print $1 "," $2 "," $3 "," $4 "," $5 "," $6}' practice-data.csv

# Identify low-severity events marked for review
awk -F',' 'NR>1 && $4=="low" && $6=="review" {print $1 "," $2 "," $3 "," $4 "," $5 "," $6}' practice-data.csv

# Examine recurring asset and event-type patterns
awk -F',' 'NR>1 {print $2 "," $5}' practice-data.csv | sort | uniq -c
```

**Analysis Results:**

| Test | Observed Result | Records |
|---|---|---:|
| High severity + Allow | No matching records | 0 |
| Low severity + Review | No matching records | 0 |
| Asset and event-type patterns | Recurring combinations identified | 9 |

**Finding:** Neither of the two tested severity-and-decision combinations produced matching records. Configuration-change events appeared across all three assets, with four occurrences each on LAB-01 and LAB-03. Further examination of review-marked events is required before confirming any false positives.

<img width="1366" height="622" alt="False-postive" src="https://github.com/user-attachments/assets/12259867-56dc-4d2f-a7ae-be55cb6e6d5b" />

## 🧪 Step 6: Empty Input Validation

An empty-input test was performed to verify that the analysis correctly identifies a CSV file containing headers but no data records. The original dataset remained unchanged.

**Commands:**
```bash
# Create an empty test dataset containing only the header
head -n 1 practice-data.csv > empty-input.csv

# Verify that the test dataset contains no records
awk -F',' 'NR>1 {count++} END {if (count==0) print "PASS: No data records found"; else print "FAIL: Records found"}' empty-input.csv
```

## ⚙️ Step 7: Constraint Violation Validation

Constraint validation was performed to verify that invalid field values are detected while valid security decisions are accepted. A separate test dataset was used to preserve the original input.

**Commands:**
```bash
# Create a separate validation dataset
cp practice-data.csv constraint-test.csv

# Introduce an invalid severity value
sed -i '2s/,low,/,critical,/' constraint-test.csv

# Validate severity values
awk -F',' 'NR>1 && $4!="high" && $4!="medium" && $4!="low" {print "FAIL: Invalid severity in " $1 ": " $4; found=1} END {if (!found) print "PASS: All severity values are valid"}' constraint-test.csv

# Validate security decision values, accounting for CRLF line endings
awk -F',' 'NR>1 {sub(/\r$/, "", $6)} NR>1 && $6!="allow" && $6!="deny" && $6!="review" {print "FAIL: Invalid decision in " $1 ": " $6; found=1} END {if (!found) print "PASS: All decision values are valid"}' constraint-test.csv
```

**Validation Results:**

| Test | Observed Result | Status |
|---|---|---|
| Invalid severity | Detected `critical` in EVENT-0001 | Passed |
| Valid decisions | Accepted allow, deny, and review | Passed |

**Finding:** The validation successfully detected the invalid severity value. A CRLF line-ending issue was also identified and handled during decision validation, allowing all valid decision values to pass.

## 🐞 Problems Encountered & Solutions

During the analysis, attention was given to preserving the original dataset and handling CSV formatting issues.

**Solution:** The original `practice-data.csv` was preserved, while separate working and test files were used for validation. A CRLF line-ending issue was also identified during security decision validation and handled using `awk` to normalize the field before comparison.

# 💡 What I Learned

Through this project, I gained practical experience in network log analysis and data validation using Linux command-line tools.

The key concepts I learned include:

### 1. CSV Data Analysis
Using Linux command-line utilities such as `awk`, `sort`, and `uniq` to inspect structured network log data and summarize event patterns.

### 2. Network Event Analysis
Identifying unique lab assets, services, severity levels, security decisions, and event types from supplied network logs.

### 3. Alert Grouping
Grouping network events by asset to examine event distribution, recurring patterns, and high-severity activity.

### 4. False-Positive Assessment
Comparing event severity, security decisions, and recurring event patterns to identify combinations that may require further investigation.

### 5. Data Validation
Testing empty input and invalid severity values, while verifying that valid security decision values are accepted.

### 6. Data Integrity and Documentation
Preserving original datasets, using separate test files, and documenting analysis procedures, findings, and validation evidence.

## 🔐 Security & Ethical Use

This project used fictional network log data within a controlled learning environment. No production systems, real organizational data, or unauthorized network activities were involved.

## 🔗 Tools & Resources

- **Kali Linux:** https://www.kali.org/
- **GNU Awk:** https://www.gnu.org/software/gawk/

## 👤 Author

**Amon Alex**  
Cybersecurity Student | Electronics & Telecommunications

**LinkedIn:** [Amon Alex](https://www.linkedin.com/in/amon-lowasa-60877a42a/)

## 📌 Project Information

**Program:** Cybersecurity Internship at SWYNEX Technologies | **Week:** 02 | **Task:** Analyze Supplied Network Logs | **Repository:** GitHub
