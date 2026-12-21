# Tech Research Digest Agent

An automated AI agent built with **n8n** and **Google Gemini** that fetches, filters, summarizes, and logs technology research articles from MIT Technology Review.

## Workflow Overview

1. **Form Submission:** Captures the user's research topic and target year range.
2. **RSS Read:** Fetches the latest articles from MIT Technology Review (`https://www.technologyreview.com/feed/`).
3. **JavaScript Filtering:** Filters articles strictly by topic relevance and year range.
4. **AI Agent (Google Gemini + Simple Memory):** Analyzes matched articles, generates concise summaries, and applies data governance statuses (`Approved`, `No Match`, `Human Review`, `Risk Flag`).
5. **Output & Parallel Logging:**
   - **User Interface (`Form Ending`):** Displays clean, readable HTML summaries and article links.
   - **Cumulative Logging (`Google Sheets`):** Appends each execution as a new row for tracking, auditing, and quality control.

## Repository Contents
- `Tech_Research_Digest.json`: Exported n8n workflow (credentials excluded for security).
- `workflow.png`: Visual overview of the n8n workflow architecture.

## Architecture Diagram
![Workflow Diagram](workflow.png)

## How to Import
1. Open your **n8n** instance and create a new workflow.
2. Click the menu (`...`) → **Import from File** → select `Tech_Research_Digest.json`.
3. Configure your own credentials for **Google Gemini** and **Google Sheets**.
