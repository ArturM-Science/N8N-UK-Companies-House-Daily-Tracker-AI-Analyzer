# 🤖 n8n Workflow: Companies House API & AI Summary Agent

This repository contains an automated [n8n](https://n8n.io/) workflow that tracks newly incorporated businesses in the UK. It fetches daily data from the Companies House API, logs the records into a Google Sheet, uses a Google Gemini AI Agent to analyze the data for trends, and automatically emails an executive summary.

## ✨ Workflow Overview

This workflow is designed to run automatically at the end of every day (23:55). Here is the step-by-step data pipeline:

1. **Trigger:** Can be executed manually or automatically via the built-in **Schedule Trigger**.
2. **Data Extraction:** An **HTTP Request** node securely calls the UK Companies House API to fetch up to 500 companies incorporated on the current date.
3. **Data Formatting:** A **Split Out** node breaks down the API response array into individual workable items.
4. **Database Logging:** The **Google Sheets** node maps and appends the daily company data (Name, Number, Status, Profile Link, City, Postcode, Address, and SIC Code) to a designated spreadsheet.
5. **Aggregation:** An **Aggregate** node bundles the processed data back together so it doesn't trigger the AI node hundreds of times.
6. **AI Analysis:** A LangChain **AI Agent** powered by the **Google Gemini Chat Model** reads the data. It is equipped with a **Google Sheets Tool** to fetch context directly from the spreadsheet and a **Simple Memory** buffer. The AI is prompted to summarize key trends and highlight the top 3 growing industries in bold Markdown.
7. **Delivery:** The final AI-generated summary is sent directly to the specified email address via the **Gmail** node.

## 🛠️ Prerequisites & Credentials

To successfully import and run this workflow in your own n8n instance, you will need to set up the following credentials in n8n:

* **Companies House API Key:** Set up as `httpBasicAuth` (Use the API key as the username, leave the password blank).
* **Google Sheets OAuth2 API:** To allow n8n to read and write to your spreadsheet.
* **Google Gemini (PaLM) API Account:** To power the LangChain Chat Model.
* **Gmail OAuth2 API:** To authorize the workflow to send the final email report.

## 🚀 Setup Instructions

1. **Clone or Download:** Download the `Companies House API Call Ai Agent.json` file from this repository.
2. **Import to n8n:** * Open your n8n workspace.
   * Go to the **Workflows** dashboard and click **Add Workflow**.
   * Click the **three-dot menu (...)** in the top right corner of the canvas.
   * Select **Import from File** and upload the `.json` file.
3. **Connect Credentials:** Once imported, you will see warning icons on several nodes. Click into the HTTP Request, Google Sheets, Gemini, and Gmail nodes to select your local credentials.
4. **Update Spreadsheet IDs:** * Open the **Append or update row in sheet** node.
   * Update the `documentId` to point to your own Google Sheet.
   * Repeat this for the **Google Sheets Tool** node attached to the AI Agent.
5. **Update Email Destination:** Open the **Send a message** (Gmail) node and change the `sendTo` address to your preferred recipient.
6. **Activate:** Toggle the workflow to **Active** in the top right corner so the daily schedule takes effect!

## 🧠 AI Prompt Configuration

The AI Agent is configured with the following system parameters:
* **System Message:** *"You are a helpful data analyst. You have access to a Google Sheets tool. Always use the tool to fetch the data before answering questions about the spreadsheet"*
* **User Prompt:** *"Please use the Google Sheets tool to read the data in my spreadsheet and provide a concise brief. Summarise the key trends and give me a breakdown of the most important info. Please provide the summary in Markdown format with clear headers and bullet points. Also, highlight the top 3 growing industries in bold."*

---
*Built for n8n version 1.x*
