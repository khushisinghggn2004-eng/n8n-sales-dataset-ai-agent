# n8n-sales-dataset-ai-agent
# 🤖 Sales Data AI Agent (n8n + Google Gemini)

A no-code AI agent, built in n8n, that takes questions about a sales dataset in a chat window. It is connected to Google Sheets (to read the data) and Gmail (to email results).

## 📌 Project Overview

Getting a simple answer from a spreadsheet often means filtering, writing formulas and then sharing the result by email. This project explores how an AI agent can handle that from a single chat message, for example:

> "Find how many unique customers there are and send me the result by email."

**Purpose:** to learn how AI agents combine a language model, memory and tools to support everyday data analysis tasks.
# ✨ Features

- **Chat interface:** ask questions in plain English.
- **AI Agent:** decides which connected tool to use for a request.
- **Conversation memory:** Simple Memory keeps recent messages as context.
- **Google Sheets tool:** reads rows from the sales sheet.
- **Gmail tool:** can send a message with the result.

## 🔄 How It Works


```mermaid
flowchart LR
    A[Chat message] --> B[AI Agent]
    M[Google Gemini Chat Model] -.-> B
    S[Simple Memory] -.-> B
    B -.-> G[Google Sheets: Get rows]
    B -.-> E[Gmail: Send message]
```

| Node | Role |
|---|---|
| When chat message received | Starts the workflow from a chat message |
| AI Agent | Plans the steps and calls tools |
| Google Gemini Chat Model | The language model behind the agent |
| Simple Memory | Remembers recent conversation |
| Get row(s) in sheet (Google Sheets) | Reads the sales data |
| Send a message (Gmail) | Sends the email |
## 🛠️ Technologies Used

- **n8n** (workflow automation, including its LangChain-based AI nodes)
- **Google Gemini API** (`gemini-3-flash`)
- **Google Sheets API** (through the n8n node)
- **Gmail API** (through the n8n node)
### Prerequisites

- An n8n account (n8n Cloud) or a self-hosted n8n instance
- A Google account with Google Sheets and Gmail
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)
## ▶️ How to Run

1. Open the workflow in n8n.
2. Click the **Chat** button to open the chat panel.
3. Send `hi` to check that the agent replies.
4. Ask a question, for example:
   - `How many unique customers are there?`
   - `Find the number of unique customers and email it to me at your-email@example.com`
5. Check the execution logs to see which tools were used, then check your inbox.
## 👩‍💻 Author

**Your Name**, aspiring Data Analyst
[GitHub] (https://github.com/khushisinghggn2004-eng) · [LinkedIn] (https://www.linkedin.com/in/khushi-singh-4295b9426)
