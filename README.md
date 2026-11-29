# 🛡️ Cybersecurity Phishing Awareness & Authentication Demo

![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity%20Awareness-red?style=for-the-badge&logo=securityscorecard)
![HTML5](https://img.shields.io/badge/Frontend-HTML5%20%26%20CSS3-orange?style=for-the-badge&logo=html5)
![JavaScript](https://img.shields.io/badge/Logic-JavaScript-yellow?style=for-the-badge&logo=javascript)
![Google Apps Script](https://img.shields.io/badge/Backend-Google%20Apps%20Script-4285F4?style=for-the-badge&logo=google)
![Netlify](https://img.shields.io/badge/Hosted%20On-Netlify-00C7B7?style=for-the-badge&logo=netlify)

> ⚠️ **Disclaimer:** This project is developed **strictly for educational purposes** as part of a college cybersecurity awareness seminar. It is designed to demonstrate how credential harvesting attacks work and how users can identify and protect themselves from deceptive login pages.

## 📸 Live Simulation Preview
![Demo Preview](Screenshot%20.png)

## 📌 Project Overview
This lightweight web simulation demonstrates the mechanics of a lookalike authentication interface and real-time form data handling using serverless web technologies.

### 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3 (Responsive Mobile UI), Inline SVGs, Vanilla JavaScript (Fetch API)
* **Backend / Data Logging:** Google Apps Script (`code.gs` Web App Endpoint)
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
[ Google Apps Script (code.gs) ] 
          │
          ▼ (Logs Timestamped Entry)
[ Google Sheets Live Dashboard ]
