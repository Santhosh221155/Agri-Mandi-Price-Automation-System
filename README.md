# Smart Agri Price Bot (n8n + Telegram + data.gov.in)

A fully automated system that fetches daily mandi (market) prices from the Government of India API, computes district-wise average vegetable rates, converts them to Tamil, and sends separate Telegram alerts to farmers. Data is also stored in Google Sheets for historical analysis.

## 🚀 Features
- Automates data fetching from `data.gov.in` API
- District-wise grouping & average price calculation
- Tamil message generation
- Sends daily alerts through Telegram bot
- Stores historical data in Google Sheets
- Built entirely with n8n (no manual coding)
- Uses delay & batching to avoid Telegram rate limits

## 🛠 Technologies
- n8n Automation
- data.gov.in API
- Telegram Bot API
- Google Sheets API
- JavaScript (Code Nodes)

## 📂 Included Files
- `workflow.json` — The exported n8n automation workflow
- `/images` — Screenshots of the workflow
- `/scripts` — Helper JS code snippets

## 📸 Screenshots
(Add your images here)

## 👨‍🌾 Use Case
Helps farmers receive real-time district-wise vegetable price updates in Tamil, improving awareness and reducing middlemen exploitation.

## 📬 Author
Santosh P
