# 🛡️ Cyber Threat Monitor

An automated **Cyber Threat Monitoring and Alerting System** that collects newly disclosed vulnerabilities, identifies high-severity threats, uses AI to generate security insights, and delivers real-time alerts.

The project combines **Cybersecurity + Threat Intelligence + AI + Workflow Automation** to reduce the manual effort required to monitor vulnerabilities.

---

## 🚀 Features

* 🔎 Automatically monitors newly published CVEs
* 🛡️ Filters vulnerabilities based on severity
* 🤖 Uses AI to analyze and summarize threats
* 📊 Extracts important vulnerability information
* 🚨 Sends real-time security alerts through Telegram
* ⚙️ Fully automated workflow using n8n
* 🐳 Docker-based deployment
* 🔗 Integrates with external threat-intelligence APIs

---

## 🏗️ Architecture

```text
                    ┌──────────────────┐
                    │     NVD API      │
                    │  CVE / Vuln Data │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │       n8n        │
                    │ Workflow Engine  │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │ Severity Filter  │
                    │  High / Critical │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │    AI Analysis   │
                    │   LLM / Groq API │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Threat Summary & │
                    │ Security Insight │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Telegram Alerts  │
                    └──────────────────┘
```

---

## ⚙️ How It Works

### 1. Collect Threat Intelligence

The system retrieves vulnerability information from the **National Vulnerability Database (NVD)**.

Information can include:

* CVE ID
* Vulnerability description
* CVSS score
* Severity
* Published date
* Affected products
* References

### 2. Filter Vulnerabilities

The n8n workflow evaluates the vulnerability severity and identifies threats that require attention.

For example:

```text
CVE
 │
 ├── Low ───────────► Ignore
 │
 ├── Medium ────────► Ignore / Log
 │
 ├── High ──────────► Analyze
 │
 └── Critical ──────► Analyze
```

### 3. AI-Powered Analysis

Selected vulnerabilities are passed to an LLM for analysis.

The AI generates information such as:

* What the vulnerability is
* Why it matters
* Potential impact
* Affected technologies
* Possible exploitation risks
* Recommended mitigation steps

### 4. Alert Generation

After analysis, the workflow sends a formatted notification through Telegram.

Example:

```text
🚨 CRITICAL VULNERABILITY

CVE: CVE-XXXX-XXXXX
CVSS: 9.8

Target:
Example Product

Summary:
A critical vulnerability allows...

⚠️ Impact:
Potential remote code execution.

🛡️ Recommendation:
Upgrade to the latest patched version.
```

---

## 🛠️ Tech Stack

| Technology           | Purpose                    |
| -------------------- | -------------------------- |
| **n8n**              | Workflow automation        |
| **NVD API**          | Vulnerability intelligence |
| **Groq API / LLM**   | AI threat analysis         |
| **Telegram Bot API** | Real-time notifications    |
| **Docker**           | Containerized deployment   |
| **REST APIs**        | System integration         |

---

## 📂 Project Structure

```text
cyber-threat-monitor/
│
├── README.md
│
├── workflows/
│   └── cyber-threat-monitor.json
│
├── prompts/
│   └── threat-analysis.txt
│
├── docs/
│   └── architecture.png
│
└── .env.example
```

> The exact structure may vary depending on how the n8n workflow is exported and deployed.

---

## 🔐 Environment Variables

Create a `.env` file and configure the required credentials.

```env
NVD_API_KEY=your_nvd_api_key
GROQ_API_KEY=your_groq_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
```

⚠️ **Never commit your `.env` file or API keys to GitHub.**

Add it to `.gitignore`:

```gitignore
.env
*.env
```

---

## 🐳 Running with Docker

If you're running n8n through Docker:

```bash
docker pull n8nio/n8n
```

Run the container:

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  n8nio/n8n
```

Then open:

```text
http://localhost:5678
```

Import the provided n8n workflow and configure the required credentials.

---

## 🔔 Telegram Notifications

The project uses a Telegram bot to deliver security alerts.

Typical notification flow:

```text
NVD
 ↓
n8n
 ↓
Severity Filter
 ↓
AI Analysis
 ↓
Telegram Bot
 ↓
Security Alert
```

This makes the system useful for quickly identifying newly published high-impact vulnerabilities without manually checking vulnerability databases.

---

## 🧠 Example AI Analysis

The AI can transform raw CVE information into an analyst-friendly format:

```text
CVE Information
      ↓
Technical Description
      ↓
AI Risk Analysis
      ↓
Potential Impact
      ↓
Affected Systems
      ↓
Recommended Mitigation
```

The purpose is not to replace a security analyst, but to **reduce repetitive analysis and improve the speed of initial triage**.

---

## 📈 Future Improvements

Planned improvements include:

* [ ] Add more threat-intelligence sources
* [ ] Monitor CISA KEV catalog
* [ ] Add Exploit-DB integration
* [ ] Add EPSS-based prioritization
* [ ] Add vulnerability deduplication
* [ ] Add email notifications
* [ ] Add Discord/Slack notifications
* [ ] Store historical vulnerabilities in a database
* [ ] Build a web dashboard
* [ ] Add CVE trend visualization
* [ ] Add asset-specific vulnerability matching
* [ ] Add automated daily/weekly security reports
* [ ] Add vulnerability prioritization based on organizational assets

---

## 🎯 Project Goals

The main goal of Cyber Threat Monitor is to demonstrate how **automation and AI can be integrated into cybersecurity workflows**.

Instead of manually:

```text
Search → Read → Analyze → Summarize → Notify
```

the system automates the process:

```text
Collect → Filter → Analyze → Alert
```

This approach can help security teams improve **threat awareness, vulnerability triage, and response time**.

---

## ⚠️ Disclaimer

This project is intended for **educational and defensive cybersecurity purposes**.

The information generated by the AI should be treated as an initial analysis and should be verified against authoritative security advisories and vendor documentation before taking production security actions.

---

## 👨‍💻 Author

**Kavin Dudeantha**

Computer Engineering Undergraduate
University of Ruhuna

Interested in:

* 🔐 Cybersecurity
* 🤖 Artificial Intelligence
* ⚙️ Automation
* 🛡️ Threat Intelligence
* 🧪 CTFs

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ and sharing your feedback!

**Built with curiosity, automation, and cybersecurity. 🔐**
