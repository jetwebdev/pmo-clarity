# 🧠 PMO Clarity 
 
**AI-powered PM co-pilot that connects your project tools and automates the operational grind — so you can focus on strategy, not status chasing.** 

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) 
[![Built with Make.com](https://img.shields.io/badge/Built%20with-Make.com-6d3fc0)](https://make.com) 
[![Powered by OpenAI](https://img.shields.io/badge/Powered%20by-OpenAI-412991)](https://openai.com) 
 
--- 
 
## The Problem 
 
PMs spend **54% of their time** on status reporting, data gathering, and admin coordination — not strategy or delivery. PMO Clarity automates that operational layer so the PM can do what actually commands premium rates: strategic thinking, stakeholder alignment, and decision-making. 
 
## What It Does 
 
| Capability | What happens | How often | 
|-----------|-------------|-----------| 
| **Status Report Generator** | Pulls live sprint data from Jira, generates an executive-ready report, posts to Slack | Weekly (scheduled) | 
| **RAID Log Auto-Updater** | Detects risks, issues, and dependencies from Jira flags and overdue items | Daily (scheduled) | 
| **SAFe PI Planning Assistant** | Generates PI plan drafts from backlog epics + team velocity data | On-demand | 
| **Scope Drift Detector** | Alerts when sprint scope changes >10% after sprint start | Twice daily | 
 
## Architecture 
 
``` 
[Jira / Asana / Slack]  →  [Make.com Scenarios + OpenAI]  →  [Reports / RAID / PI Plans / Alerts] 
``` 
 
![Architecture Diagram](screenshots/architecture-diagram.png) 
 
## Demo 
 
### Weekly Status Report (auto-generated from Jira data) 
![Status Report Demo](screenshots/status-report-output.png) 
 
### RAID Log (auto-classified from flagged Jira issues) 
![RAID Log Demo](screenshots/raid-log-output.png) 
 
### Make.com Scenario Flow 
![Make.com Flow](screenshots/make-scenario-status-report.png) 
 
## Quick Start 
 
### Prerequisites 
- Jira Cloud account (free tier works) 
- Make.com account (Pro plan recommended, ~$16/month) 
- OpenAI API key 
- Slack workspace (optional — can use email output instead) 
 
### Setup 
1. Clone this repo: `git clone https://github.com/[yourusername]/pmclarity-ai.git` 
2. Import the Jira CSV: see `/docs/jira-setup.md` 
3. Import Make.com scenarios: see `/make-scenarios/README.md` 
4. Configure your API connections 
5. Run your first status report 
 
See the [full setup guide](docs/setup-guide.md) for detailed instructions. 
 
## Tech Stack 
 
| Layer | Tool | 
|-------|------| 
| Orchestration | Make.com | 
| AI Engine | OpenAI GPT-4o / GPT-4o-mini | 
| Data Sources | Jira Cloud API, Asana API, Slack API | 
| Output | Slack, Email, Google Sheets | 
| Storage | Google Sheets / Airtable | 
 
## Roadmap 
 
- [x] Weekly Status Report Generator 
- [x] RAID Log Auto-Updater 
- [x] SAFe PI Planning Assistant 
- [x] Scope Drift Detector 
- [ ] Confluence integration (auto-update project wiki pages) 
- [ ] Multi-project portfolio dashboard 
- [ ] Natural language query ("What's blocking Sprint 12?") 
- [ ] OpenClaw agent integration (v2 — autonomous PM assistant) 
 
## Built By 
 
**Robert Novak** — Strategic Project Manager | SAFe POPM · PSPO-I · CSPO 
 
- 🌐 [novak.best](https://novak.best) 
- 💼 [LinkedIn](https://linkedin.com/in/therobertnovak) 
- 📧 finfastlane@gmail.com 
 
> *"I walk into messy, high-stakes projects and build the systems, clarity, and delivery cadence that turn chaos into predictable, measurable results."* 
 
## License 
 
MIT — see [LICENSE](LICENSE) for details. 
