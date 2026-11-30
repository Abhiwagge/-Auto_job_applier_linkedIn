# 🤖 Auto Job Applier – LinkedIn & Naukri

> AI-powered job application automation for Data Analyst roles

[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)](https://python.org)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Automation-0077B5?logo=linkedin)](https://linkedin.com)
[![Naukri](https://img.shields.io/badge/Naukri-Automation-orange)](https://naukri.com)

## 🚀 What It Does

| Feature | Details |
|---|---|
| 🔍 Job Discovery | Searches LinkedIn & Naukri for Data Analyst roles in Hyderabad & Bengaluru |
| 🎯 ATS Scoring | Scores each job against your master resume (0–100) |
| 📄 Tailored Resumes | Auto-generates a custom PDF resume per job using keyword matching |
| ✅ Auto Apply | One-click Easy Apply on LinkedIn, Naukri with tailored resume upload |
| 📊 Dashboard | Live web dashboard at `localhost:8765` showing all stats & job pipeline |
| 🎙️ Voice Control | JARVIS-style bilingual voice commands (English + Hindi + Hinglish) |

## 🏗️ Architecture

```
agent/
├── orchestrator.py   # Main pipeline coordinator
├── naukri.py         # Naukri scraper & applier (Playwright)
├── linkedin.py       # LinkedIn Easy Apply automation
├── ats.py            # ATS scoring engine
├── tailoring.py      # Resume keyword tailoring & DOCX/PDF builder
├── voice.py          # Bilingual voice control (EN + HI + Hinglish)
├── dashboard.py      # Web dashboard (HTTP server + REST API)
├── daily.py          # Scheduler, profile sync, master resume
└── config.py         # Paths, candidate profile, ATS weights
```

## 📦 Setup

```bash
git clone https://github.com/Abhiwagge/-Auto_job_applier_linkedIn
cd -Auto_job_applier_linkedIn
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
python agent.py dashboard   # Opens dashboard at http://127.0.0.1:8765
```

## 📊 Sample Run Output

```
Applied 4 | Already 1 | External 7 | Unverified 7
ATS Top Score: 95/100 — Data Analyst @ Unknown
Tailored Resume: Data_Analyst_Resume.pdf (ATS 95/100)
```

## 🛠️ Tech Stack
`Python` · `Playwright` · `python-docx` · `pandas` · `SQLite` · `Windows Speech Recognition` · `pyttsx3`

## 👤 Author
**Abhishek Wagge** — [LinkedIn](https://linkedin.com/in/abhiwagge) · [Portfolio](https://abhiwagge.com)
