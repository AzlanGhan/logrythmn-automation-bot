# 🛡️ SOC Hive-Mind: SIEM Triage Automator

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![Selenium](https://img.shields.io/badge/-selenium-%2343B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

> A distributed, serverless automation framework built to eliminate Security Operations Center (SOC) alert fatigue by automating SIEM triage, threat intelligence gathering, and incident response.

## ⚠️ Disclaimer
**This repository contains the core logic and architecture of the SOC Hive-Mind. All proprietary company data, actual Google Cloud credentials (`credentials.json`), and private API keys have been removed or anonymized for security purposes.**

---

## 1. The Problem
Security Operations Center (SOC) analysts suffer from massive alert fatigue. Triaging a single LogRhythm SIEM alarm requires an analyst to manually extract an IP, check it against multiple threat intelligence providers (VirusTotal, AbuseIPDB, Cisco Talos), calculate a risk score, paste the findings back into the SIEM, and close the ticket. Doing this hundreds of times a day leads to burnout and delayed response times for actual critical threats.

## 2. My Role & Tech Stack
* **Role:** Lead Security Automation Engineer
* **Frontend:** Streamlit (Custom Dark Mode UI, Real-time dashboards, CSS injections)
* **Backend:** Python, Multi-threading (`concurrent.futures`)
* **Database:** Google Cloud / Google Sheets API (`gspread` for serverless state management)
* **Automation:** Selenium WebDriver, `undetected_chromedriver`, JS DOM Injection
* **Threat Intel APIs:** VirusTotal, AbuseIPDB, Spamhaus, Cisco Talos, IBM X-Force

---

## 3. The Process & Technical Challenges

### 🔒 Solving the "Swarm" Collision Problem (Distributed Mutex Locks)
Because multiple analysts (and multiple instances of this bot) run simultaneously, there was a high risk of two bots processing the same alarm at once. I engineered a distributed mutex lock (`claim_alarm_in_cloud`) using Google Sheets. When a bot targets an alarm, it injects a unique UUID claim token. If a collision occurs, the system natively sorts the claims by UTC timestamp and assigns the ticket to the fastest bot, releasing the other to find a new task.

### ☁️ Preventing Data Loss via Atomic Cloud Operations
Using Google Sheets as a database often leads to data loss when multiple bots push data concurrently. Instead of downloading the sheet, sorting it locally, and re-uploading it, I utilized Google's Native Cloud API (`batch_update`). This forces the deduplication and sorting to happen **atomically** on Google's servers, ensuring zero data corruption during high-traffic SOC events.

### ⚡ Reducing a 3-Minute Task to 2 Seconds (Concurrency)
Checking 5 different threat intel sources sequentially was too slow. I used Python's `ThreadPoolExecutor` to dispatch API requests to VirusTotal, AbuseIPDB, and Spamhaus simultaneously. I combined this with a custom headless web-scraper for Cisco Talos, aggregating all the data into a custom risk algorithm that automatically determines if an IP should be blocked.

### 🤖 Bypassing Clunky UIs with Headless DOM Injection
Instead of relying on slow Selenium click events to navigate the SIEM's interface, I wrote custom JavaScript snippets (`JS_CLICK`, `JS_INJECT_READY_BUTTON`) that execute directly within the browser's DOM. This allows the bot to instantly inject threat summaries into comment boxes and change ticket statuses without waiting for the UI to fully render.

---

## 4. The Solution & Business Impact
The SOC Command Center is a fully operational, serverless dashboard that actively monitors SIEM queues, functioning as an automated Level 1 SOC Analyst.

* **Speed:** Reduced average ticket triage time from ~3 minutes to under 5 seconds.
* **Efficiency & Cost Savings:** Implemented a local caching mechanism (`check_daily_cache`) to remember previously scanned IPs for 24 hours, drastically reducing API quota consumption and saving licensing costs.
* **Visibility:** Built a real-time Streamlit dashboard featuring audio alerts for critical threats, Top 10 IP metrics, and live synchronization across all SOC nodes.

---
*Developed as a high-performance, concurrency-safe automation pipeline for modern Security Operations Centers.*
