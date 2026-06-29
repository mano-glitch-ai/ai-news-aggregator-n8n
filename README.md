# 📰 AI News Aggregator using n8n

An automated workflow built with **n8n** that fetches news from an RSS feed, filters relevant articles, stores them in Google Sheets, summarizes them using AI, and sends the summary to Slack.

---

## 🚀 Features

- ⏰ Runs automatically on a schedule
- 📰 Reads the latest news from an RSS feed
- 🔍 Filters relevant articles
- 📝 Cleans and formats the extracted data
- 📊 Stores articles in Google Sheets
- 📦 Aggregates multiple news items
- 🤖 Uses an AI model to generate concise summaries
- 💬 Sends the summarized news directly to Slack

---

## 🏗️ Workflow Architecture

```
Schedule Trigger
       │
       ▼
    RSS Read
       │
       ▼
     Filter
       │
       ▼
   Edit Fields
       │
       ▼
 Google Sheets
(Append/Update)
       │
       ▼
    Aggregate
       │
       ▼
 Code in Python
       │
       ▼
 Message AI Model
       │
       ▼
 Send to Slack
```

---

## 🛠️ Technologies Used

- n8n
- RSS Feed
- Google Sheets API
- Python
- AI Language Model (OpenAI/Gemini or compatible)
- Slack API

---

## 📂 Project Files

```
.
├── README.md
└── AI_News_Aggregator.json
```

---

## ⚙️ Prerequisites

Before running the workflow, configure:

- n8n instance
- RSS Feed URL
- Google Sheets credentials
- Slack credentials
- AI model credentials

---

## 📥 Installation

1. Download or clone this repository.
2. Open your n8n instance.
3. Import the workflow JSON file.
4. Configure all required credentials.
5. Set your preferred schedule.
6. Activate the workflow.

---

## 🔄 Workflow Description

### Schedule Trigger
Starts the workflow automatically at predefined intervals.

### RSS Read
Fetches the latest news articles from the configured RSS feed.

### Filter
Filters articles based on predefined conditions.

### Edit Fields
Formats and keeps only the required information.

### Google Sheets
Stores new articles or updates existing entries.

### Aggregate
Combines multiple news articles into a single collection.

### Python
Processes the aggregated data before AI summarization.

### AI Model
Generates a concise summary of the collected news.

### Slack
Posts the AI-generated summary to a Slack channel.

---

## 📈 Use Cases

- Daily AI news updates
- Technology news monitoring
- Team knowledge sharing
- Automated research summaries
- Market trend tracking

---

## 📸 Workflow Preview

Import the provided workflow JSON into n8n to view the complete automation pipeline.

---

## 📄 License

This project is created for educational and automation purposes.
