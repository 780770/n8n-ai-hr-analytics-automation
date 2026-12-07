# AI-Powered HR Data Analysis & Email Automation using n8n

An AI agent workflow built in n8n that turns a plain-English chat request into an HR analytics report delivered to your inbox.

## Overview

HR reporting is often manual: pulling data from sheets, calculating metrics and emailing summaries. This workflow automates it. The user types one message in a chat, and the AI agent reads employee data, performs the calculations and emails a formatted report.

**Example prompt:**
> Calculate the department-wise average salary and employee count, identify the top 3 departments by average performance rating, and send it to my email.

## Workflow Architecture

| Component | Purpose |
|-----------|---------|
| Chat Trigger (When chat message received) | Accepts natural-language requests |
| AI Agent | Understands the request and decides which tools to call |
| Google Gemini Chat Model | LLM powering the agent's reasoning |
| Simple Memory | Maintains conversational context |
| Google Sheets (Get row(s)) | Reads employee data from the sheet |
| Code Tool | Performs calculations (averages, counts, rankings) |
| Gmail (Send a message) | Sends the final report by email |

## What the Report Contains

- Employee count and average salary per department
- Top 3 departments by average performance rating
- Overall totals (total employees, overall average salary)

## Screenshots
<img width="1920" height="730" alt="Screenshot (1390)" src="https://github.com/user-attachments/assets/e2db34d6-b801-49b9-aef0-a33fd62ad66c" />

<img width="1920" height="784" alt="Screenshot (1391)" src="https://github.com/user-attachments/assets/6a6964cf-f77f-4156-b85c-eb1405115b36" />
  
<img width="1920" height="832" alt="Screenshot (1392)" src="https://github.com/user-attachments/assets/15465ee5-62c8-4995-8466-aa126c359c3b" />

## Setup

1. Create an [n8n](https://n8n.io) account (cloud or self-hosted).
2. Import `workflow.json` (Workflows → Import from file).
3. Upload `sample-data.csv` to Google Sheets and select that sheet in the Google Sheets node.
4. Add your own credentials: Google Gemini API key, Google Sheets (OAuth) and Gmail (OAuth).
5. Open the chat, send the example prompt and check your inbox.

## Tech Stack

n8n · Google Gemini · Google Sheets · Gmail

## Notes

- This project uses a **sample/dummy dataset**. Salary values are not real.
- No credentials are stored in this repository.

## Possible Improvements

- Scheduled weekly reports
- Charts in the email
- Slack notifications
## Author

**Vishal Chandel**
Aspiring AI Automation & Data Analytics professional

🔗 [LinkedIn](www.linkedin.com/in/vishal-chandel-239a77291)
💻 [GitHub](https://github.com/780770)
