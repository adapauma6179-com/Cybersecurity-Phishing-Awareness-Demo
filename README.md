# 🛡️ Cybersecurity Phishing Awareness & Authentication Demo

> ⚠️ **Disclaimer:** This project is developed **strictly for educational purposes** as part of a college cybersecurity awareness seminar. It is designed to demonstrate how credential harvesting attacks work and how users can identify and protect themselves from deceptive login pages.

## 📸 Live Simulation Preview
![Demo Preview]
(demo-preview.png)


## 📌 Project Overview
This lightweight web simulation demonstrates the mechanics of a lookalike authentication interface and real-time form data handling using serverless web technologies.

### 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3 (Responsive Mobile UI), Inline SVGs, Vanilla JavaScript (Fetch API)
* **Backend / Data Logging:** Google Apps Script (`Code.gs` Web App Endpoint)
* **Storage:** Google Sheets
* **Hosting:** Netlify

## ⚙️ System Architecture Flow
```text
[ User / Seminar Attendee ] 
          │
          ▼ (Enters Demo Credentials)
[ Netlify Hosted UI (index.html) ] 
          │
          ▼ (Async POST via Fetch API)
[ Google Apps Script (Code.gs) ] 
          │
          ▼ (Logs Timestamped Entry)
[ Google Sheets Live Dashboard ]
