# Installation Guide

This guide explains how to set up and run the **AI Recruitment Tracker** workflow in **n8n**.

---

# Prerequisites

Before importing the workflow, ensure you have the following:

- An active n8n instance (Cloud or Self-hosted)
- Google Account
- Google Drive
- Google Sheets
- Gmail
- Google Gemini API Key (Google AI Studio)

---

# Required Services

The workflow uses the following services:

- n8n
- Google Drive
- Google Sheets
- Gmail
- Google Gemini AI

---

# Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/ai-recruitment-tracker.git
```

Or download the repository as a ZIP file.

---

# Step 2: Import the Workflow

1. Open your **n8n** dashboard.
2. Click **Import Workflow**.
3. Select the file located in:

```
workflow/ai-recruitment-tracker.json
```

4. Save the workflow.

---

# Step 3: Configure Credentials

Before executing the workflow, connect the required credentials.

## Google Drive

Create a Google Drive OAuth2 credential and authorize access to the folder containing resumes.

---

## Google Sheets

Connect your Google account and select the spreadsheet used to store candidate information.

Required Columns:

| Name | Email | Experience | Skills | Score | Status | Summary |
|------|-------|------------|--------|-------|--------|---------|

---

## Gmail

Connect your Gmail account.

This workflow sends:

- Notification email to the HR team
- Shortlisting email to selected candidates

---

## Google Gemini AI

Create an API key from **Google AI Studio**.

Configure the Google Gemini credentials inside n8n.

---

# Step 4: Configure Google Drive Folder

Create a folder in Google Drive.

Example:

```
Recruitment Resumes
```

Upload candidate resumes into this folder.

The workflow automatically monitors this folder for new resumes.

---

# Step 5: Configure Google Sheets

Create a spreadsheet with the following columns:

| Name | Email | Experience | Skills | Score | Status | Summary |

This spreadsheet stores all processed candidate information.

---

# Step 6: Configure AI Prompt

Open the **AI Agent** node.

Use the provided prompt from:

```
prompts/ai-candidate-analysis-prompt.md
```

The AI should return the following fields:

- Name
- Email
- Experience
- Skills
- Score
- Status
- Summary

---

# Step 7: Configure Email Prompts

Import the Gmail prompts from the **prompts/** folder.

### HR Notification

```
prompts/gmail-hr-notification-prompt.md
```

### Candidate Notification

```
prompts/gmail-shortlisted-candidate-email-prompt.md
```

---

# Step 8: Verify the IF Node

The workflow shortlists candidates based on their AI score.

Condition:

```
Score >= 75
```

You can change this value according to your hiring requirements.

---

# Step 9: Test the Workflow

Upload a sample resume to the monitored Google Drive folder.

The workflow should:

- Detect the new resume
- Download the file
- Analyze the resume using Google Gemini AI
- Extract candidate information
- Generate an AI score
- Generate a candidate summary
- Determine the candidate status
- Save the information to Google Sheets
- Send an email to the HR team (if shortlisted)
- Send a congratulatory email to the shortlisted candidate

---

# Expected Output

Google Sheets will automatically contain:

| Name | Email | Experience | Skills | Score | Status | Summary |

Example:

| John Smith | john@example.com | 5 Years | Python, SQL, Docker | 87 | Shortlisted | Experienced backend developer with strong technical expertise.|

---

# Project Structure

```
ai-recruitment-tracker/
│
├── README.md
├── LICENSE
├── workflow/
│   └── ai-recruitment-tracker.json
├── prompts/
├── screenshots/
├── demo/
├── docs/
└── assets/
```

---

# Troubleshooting

### Google Drive is not triggering

- Verify the folder ID.
- Check Google Drive credentials.
- Ensure the workflow is active.

---

### Google Sheets is not updating

- Verify the spreadsheet ID.
- Confirm the column names match the workflow mappings.
- Check Google Sheets credentials.

---

### Gmail email is not sent

- Verify Gmail OAuth credentials.
- Ensure the recipient email address is valid.
- Check Gmail sending limits.

---

### Google Gemini AI is not responding

- Verify your API key.
- Check the AI prompt.
- Ensure the Structured Output Parser is correctly configured.

---

# Congratulations!

Your **AI Recruitment Tracker** is now ready to automate resume screening, candidate evaluation, Google Sheets updates, and email notifications using **n8n** and **Google Gemini AI**.