<div align="center">

# 🛍️ DealAgent – AI Product Price Tracker

### An intelligent, no-code product price monitoring system built with n8n, Telegram, Google Sheets, and Apify.

Track Flipkart products automatically and receive instant Telegram notifications whenever the price reaches your desired target.

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![n8n](https://img.shields.io/badge/Built%20With-n8n-ff6d5a)
![Telegram](https://img.shields.io/badge/Telegram-Bot-2CA5E0)
![Google%20Sheets](https://img.shields.io/badge/Google%20Sheets-34A853)
![Apify](https://img.shields.io/badge/Powered%20by-Apify-00C853)

</div>

---

## 📖 Overview

**DealAgent** is a workflow automation project that continuously monitors Flipkart product prices without requiring manual intervention.

Users simply submit product information through a Telegram bot. The workflow stores the details in Google Sheets, periodically checks the latest product price using Apify, compares it with the target price, and sends an instant Telegram notification when the desired price is reached.

The project demonstrates how modern automation tools can replace traditional backend services for real-world use cases.

---

## ✨ Features

- 🤖 Telegram-based product management
- 📦 Add products with target prices
- 📋 View tracked products
- ⏰ Automatic hourly price monitoring
- 🔍 Live Flipkart price scraping using Apify
- 💰 Smart target price comparison
- 🔔 Instant Telegram price drop alerts
- 📊 Google Sheets as a lightweight database
- 🔄 Automatic workflow execution using n8n

---

# 🏗️ System Architecture

```text
                  Telegram User
                        │
                        ▼
                Telegram Bot (n8n)
                        │
                        ▼
              Google Sheets Database
                        │
                        ▼
          Hourly Schedule Trigger (n8n)
                        │
                        ▼
              Apify Flipkart Scraper
                        │
                        ▼
              Price Comparison Logic
                        │
           ┌────────────┴────────────┐
           │                         │
      Price > Target          Price ≤ Target
           │                         │
           ▼                         ▼
      Continue               Telegram Alert
                                      │
                                      ▼
                          Update Google Sheet
```

---

# ⚙️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **n8n** | Workflow Automation |
| **Telegram Bot API** | User Interface |
| **Google Sheets API** | Product Database |
| **Apify** | Flipkart Product Scraping |
| **JavaScript** | Data Parsing & Processing |

---

# 🚀 Workflow Modules

## 1. Telegram Bot Workflow

Handles all user interactions.

### Supported Commands

| Command | Description |
|----------|-------------|
| `/start` | Welcome message |
| `/add` | Add a new product |
| `/list` | Display tracked products |
| `/help` | Show available commands |

---

## 2. Product Tracking Workflow

Runs automatically every hour.

Workflow Steps

1. Read products from Google Sheets
2. Scrape latest Flipkart price using Apify
3. Compare with target price
4. Send Telegram notification if target is reached
5. Update latest price in Google Sheets

---

# 📂 Google Sheet Structure

| Column | Description |
|---------|-------------|
| Product | Product Name |
| URL | Flipkart Product URL |
| Target Price | User Desired Price |
| Last Price | Latest Checked Price |
| Alert Sent | Notification Status |

---

# 📱 Example Usage

### Add a Product

```
Product: iPhone 16

URL: https://www.flipkart.com/...

Target Price: 85000
```

---

### Telegram Confirmation

```
✅ Product Added Successfully!

📦 Product:
iPhone 16

🎯 Target Price:
₹85,000

⏰ Price will be monitored every hour.
```

---

### Price Drop Alert

```
🔥 PRICE DROP ALERT

📱 Product:
iPhone 16

💰 Current Price:
₹82,999

🎯 Target Price:
₹85,000

⭐ Rating:
4.6 / 5

🔗 Product Link
https://www.flipkart.com/...
```

---

# 📁 Project Structure

```
DealAgent
│
├── workflows
│   ├── telegram-bot.json
│   └── product-tracker.json
│
├── README.md
│
└── screenshots
```

---

# 🛠️ Installation

## Clone Repository

```bash
git clone https://github.com/your-username/dealagent.git
```

---

## Install n8n

```bash
npm install -g n8n
```

---

## Import Workflows

Import both workflow JSON files into n8n.

Configure the required credentials for:

- Telegram Bot API
- Google Sheets API
- Apify

Activate both workflows.

---

# 🔄 Workflow Execution

```text
User
 │
 ▼
Telegram Bot
 │
 ▼
Google Sheets
 │
 ▼
Scheduler
 │
 ▼
Apify
 │
 ▼
Compare Price
 │
 ▼
Telegram Alert
 │
 ▼
Update Sheet
```

---

# 💡 Future Enhancements

- Amazon support
- Myntra support
- Croma support
- Price history visualization
- Daily summary reports
- Email notifications
- Product removal command
- Duplicate product detection
- AI-powered deal recommendations
- Multi-user support

---

# 🎯 Learning Outcomes

This project demonstrates practical experience with:

- Workflow Automation
- No-Code Development
- API Integration
- Telegram Bot Development
- Data Processing
- Event-Driven Architecture
- Cloud Automation
- Real-Time Notifications

---

# 👨‍💻 Author

**Vamshi**

B.Tech – Computer Science & Engineering (AI & ML)

Institute of Aeronautical Engineering

📧 Email: your-email@example.com

🔗 LinkedIn: https://linkedin.com/in/your-profile

💻 GitHub: https://github.com/your-username

---

# 📄 License

This project is licensed under the **MIT License**.

---

<div align="center">

⭐ If you found this project useful, consider giving it a star on GitHub!

</div>
