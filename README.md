# Cyber-Threat-Intelligence-System
Cyber Threat Intelligence Platform using Python, OpenSearch, and OpenSearch Dashboards for collecting, processing, and analyzing cyber threat data from OSINT sources. The system extracts IOCs, maps threats with MITRE ATT&amp;CK, and visualizes APT activities.

<p align="center">
  <b>Automated Cyber Threat Intelligence Collection, Processing, Analysis, and Visualization Platform</b>
</p>

---

# Overview

The Cyber Threat Intelligence (CTI) System is a Python-based intelligence framework designed to automate the collection, processing, enrichment, and visualization of cyber threat data from multiple Open-Source Intelligence (OSINT) sources.

The platform gathers cybersecurity information from:
- Threat Intelligence Blogs
- Malware Analysis Reports
- Cybersecurity News Websites
- Incident Response Reports
- Security Research Publications
- CVE Databases

Collected data is stored in JSON format and processed through cleaning, normalization, tagging, and enrichment pipelines.

The system extracts valuable threat intelligence indicators including:
- CVEs
- IP Addresses
- Domains
- File Hashes
- Malware Families
- Threat Actors
- APT Groups
- Indicators of Compromise (IOCs)
- MITRE ATT&CK Techniques
- Attack Patterns

Processed intelligence data is indexed into OpenSearch for high-speed search, filtering, correlation analysis, and threat hunting operations. OpenSearch Dashboards are used for visualization and monitoring of cyber threats and APT activities.

---

# Key Features

- Automated OSINT Threat Intelligence Collection
- JSON-Based Data Pipeline
- IOC Extraction and Enrichment
- MITRE ATT&CK Mapping
- APT Activity Monitoring
- Threat Correlation Engine
- OpenSearch Integration
- Interactive Threat Dashboards
- Threat Hunting Support
- Real-Time Threat Monitoring

---

# Technology Stack

## Backend
- Python
- BeautifulSoup
- Scrapy
- Requests
- Selenium (Optional)

## Data Processing
- Pandas
- Regex
- NLP Libraries
- JSON Processing

## Search & Analytics
- OpenSearch
- OpenSearch Dashboards

## Threat Intelligence Frameworks
- MITRE ATT&CK
- ATT&CK Navigator

## Deployment
- Docker (Optional)
- Linux Server / Cloud VM

---

# Project Architecture

```text
OSINT Sources
      │
      ▼
Web Scraping Engine
      │
      ▼
JSON Data Storage
      │
      ▼
Data Cleaning & Enrichment
      │
      ▼
IOC Extraction & MITRE Mapping
      │
      ▼
OpenSearch Indexing
      │
      ▼
OpenSearch Dashboards
      │
      ▼
Threat Intelligence Visualization
```

---

# Project Workflow

## 1. Data Collection

The platform collects threat intelligence from:
- Cybersecurity News Websites
- Threat Intelligence Blogs
- Malware Analysis Reports
- Security Research Publications
- CVE Databases
- Incident Response Reports

### Example Raw Data

```json
{
  "title": "APT29 phishing campaign detected",
  "source": "ThreatLab",
  "date": "2026-05-20",
  "content": "Threat actor using spear phishing...",
  "url": "https://example.com/report"
}
```

---

## 2. Data Processing

Collected data undergoes:
- Duplicate Removal
- HTML Tag Cleaning
- Timestamp Normalization
- Keyword Extraction
- Noise Filtering
- Threat Tagging

---

## 3. Threat Intelligence Enrichment

The system identifies and enriches:
- CVE IDs
- Malware Families
- IP Addresses
- Domains
- Hashes
- Threat Actors
- APT Groups
- MITRE ATT&CK Techniques

### Example Tagged Data

```json
{
  "apt_group": "APT29",
  "malware": "Cobalt Strike",
  "mitre_technique": "T1566 - Phishing",
  "ioc": [
    "192.168.1.10",
    "malicious-domain.com"
  ]
}
```

---

## 4. OpenSearch Integration

Processed intelligence data is indexed into OpenSearch for:
- Fast Searching
- Threat Correlation
- IOC Lookup
- Timeline Analysis
- Threat Hunting

---

## 5. Dashboard & Visualization

OpenSearch Dashboards provide:
- Threat Trend Visualization
- MITRE ATT&CK Mapping
- IOC Dashboards
- Threat Actor Tracking
- Geographic Attack Insights
- APT Activity Monitoring

---

# Repository Structure

```bash
Cyber-Threat-Intelligence-System/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── tagged/
│
├── scrapers/
│   ├── news_scraper.py
│   ├── blog_scraper.py
│   └── lab_report_scraper.py
│
├── processing/
│   ├── cleaner.py
│   ├── tagger.py
│   └── mitre_mapper.py
│
├── opensearch/
│   ├── index_data.py
│   └── query_engine.py
│
├── dashboards/
│   └── dashboard_configs/
│
├── ioc/
│   └── extractor.py
│
├── utils/
│   └── helpers.py
│
├── requirements.txt
├── README.md
└── main.py
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/Cyber-Threat-Intelligence-System.git
```

## Navigate to Project Directory

```bash
cd Cyber-Threat-Intelligence-System
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run Project

```bash
python main.py
```

---

# MITRE ATT&CK Mapping

The project maps extracted threat activities to the MITRE ATT&CK framework for identifying:
- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Credential Access
- Discovery
- Command and Control
- Exfiltration

| Threat Activity | MITRE Technique |
|----------------|----------------|
| Phishing Email | T1566 |
| PowerShell Abuse | T1059 |
| Credential Dumping | T1003 |

---

# Use Cases

- Security Operations Center (SOC)
- Cyber Threat Hunting
- Malware Intelligence Analysis
- Threat Intelligence Research
- Incident Response
- APT Monitoring
- Risk Analysis
- Security Analytics

---

# Future Enhancements

- AI-Based Threat Classification
- Machine Learning Risk Scoring
- STIX/TAXII Integration
- Real-Time Threat Feed Integration
- SOAR Integration
- Dark Web Monitoring
- Automated Alerting System
- Malware Sandbox Integration

---

# License

This project is intended for:
- Educational Purposes
- Cybersecurity Research
- Threat Intelligence Development
- Security Monitoring

Unauthorized or malicious usage is strictly prohibited.

---

# Author

**Cyber Threat Intelligence Research Project**  
Developed for cybersecurity research, threat intelligence analysis, and defensive security operations.


---

# Software & Installation Requirements

The following software and tools are required to set up and run the Cyber Threat Intelligence Platform.

# Required Software

| Software | Purpose |
|----------|----------|
| Python 3.10+ | Backend development and automation |
| Anaconda | Python environment and package management |
| Visual Studio Code | Code editor and development environment |
| Docker | Containerized deployment |
| OpenSearch | Search and analytics engine |
| OpenSearch Dashboards | Threat visualization and monitoring |
| Git | Version control system |

---

# System Requirements

| Component | Minimum Requirement |
|-----------|--------------------|
| OS | Windows 10/11, Ubuntu Linux, Kali Linux |
| RAM | 8 GB Recommended |
| Storage | 20 GB Free Space |
| Processor | Intel i5 or Higher |
| Internet | Required for OSINT data collection |

---

# Python Installation

Download and install Python:

- Python Official Website: https://www.python.org/downloads/

Verify installation:

```bash
python --version
```

---

# Anaconda Installation

Anaconda helps manage Python packages and virtual environments.

Download:
- https://www.anaconda.com/download

Verify installation:

```bash
conda --version
```

Create environment:

```bash
conda create -n cti python=3.10

conda activate cti
```

---

# Visual Studio Code Installation

Download Visual Studio Code:
- https://code.visualstudio.com/

Recommended Extensions:
- Python
- Docker
- JSON Tools
- GitHub Copilot (Optional)

---

# Docker Installation

Docker is used for OpenSearch deployment and container management.

Download Docker:
- https://www.docker.com/products/docker-desktop/

Verify installation:

```bash
docker --version
```

---

# OpenSearch Installation

Create Docker network:

```bash
docker network create opensearch-net
```

Run OpenSearch container:

```bash
docker run -d \
--name opensearch-node1 \
--network opensearch-net \
-p 9200:9200 \
-p 9600:9600 \
-e "discovery.type=single-node" \
-e "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m" \
-e "DISABLE_SECURITY_PLUGIN=true" \
opensearchproject/opensearch:latest
```

Verify OpenSearch:

```bash
curl http://localhost:9200
```

---

# OpenSearch Dashboards Installation

Run OpenSearch Dashboards container:

```bash
docker run -d \
--name opensearch-dashboards \
--network opensearch-net \
-p 5601:5601 \
-e 'OPENSEARCH_HOSTS=["http://opensearch-node1:9200"]' \
opensearchproject/opensearch-dashboards:latest
```

Access Dashboard:
- http://localhost:5601

---

# Git Installation

Download Git:
- https://git-scm.com/downloads

Verify installation:

```bash
git --version
```

---

# Install Project Dependencies

```bash
pip install -r requirements.txt
```

---

# Recommended Python Libraries

```txt
pandas
beautifulsoup4
scrapy
requests
opensearch-py
numpy
regex
selenium
lxml
python-dotenv
```

Install manually:

```bash
pip install pandas beautifulsoup4 scrapy requests opensearch-py selenium lxml python-dotenv
```

---

# Run the Project

```bash
python main.py
```

---

# Access Services

| Service | URL |
|---------|-----|
| OpenSearch | http://localhost:9200 |
| OpenSearch Dashboards | http://localhost:5601 |

---
