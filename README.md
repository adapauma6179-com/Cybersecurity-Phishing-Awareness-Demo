# 🛡️ Cybersecurity Phishing Awareness & Authentication Demo

> ⚠️ **Disclaimer:** This project is developed **strictly for educational purposes** as part of a college cybersecurity awareness seminar. It is designed to demonstrate how credential harvesting attacks work and how users can identify and protect themselves from deceptive login pages.

## 📌 Project Overview
This lightweight web simulation demonstrates the mechanics of a lookalike authentication interface and real-time form data handling using serverless web technologies.

### 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3 (Responsive Mobile UI), Inline SVGs, Vanilla JavaScript (Fetch API)
* **Backend / Data Logging:** Google Apps Script (Web App Endpoint)
* **Storage:** Google Sheets
* **Hosting:** Netlify

## ⚙️ How It Works (Architecture)
1. **User Interface:** A responsive mobile-first login layout built with pure HTML/CSS and inline vector graphics.
2. **Client-Side Handling:** JavaScript intercepts the form submission using `preventDefault()`, captures the input payload, and sends an asynchronous `POST` request.
3. **Serverless Endpoint:** A Google Apps Script Web App receives the JSON payload and logs the timestamped entry into a connected Google Sheet for live seminar demonstration.
4. **User Feedback:** Displays a realistic validation error message without page reloads.

## 🚀 Live Demo
🔗 [View Seminar Demo](https://cyber-awareness-uma.netlify.app)

## 🔒 How Users Can Stay Safe
* **Check the URL:** Always verify the domain name in the browser address bar before entering credentials.
* **Enable Two-Factor Authentication (2FA):** Even if a password is compromised, 2FA prevents unauthorized account access.
* **Use a Password Manager:** Password managers will not auto-fill credentials on lookalike domains.

---
*Created by **Uma** for Cybersecurity Awareness Education.*
