# Node Explanation

This document explains the purpose of each node used in the **AI Recruitment Tracker** workflow.

---

# Workflow Overview

The AI Recruitment Tracker automates the recruitment process by analyzing resumes with Google Gemini AI, evaluating candidates, storing their information in Google Sheets, and sending automated email notifications to both the HR team and shortlisted candidates.

---

# 1. Google Drive Trigger

## Purpose

The workflow begins when a new resume is uploaded to the designated Google Drive folder.

## Responsibilities

- Monitors the recruitment folder.
- Detects newly uploaded resumes.
- Triggers the automation workflow.

---

# 2. Download File

## Purpose

Downloads the uploaded resume from Google Drive so it can be processed by the AI Agent.

## Input

- Resume File ID

## Output

- Resume Document

---

# 3. AI Agent (Google Gemini)

## Purpose

Analyzes the uploaded resume and extracts the candidate's information.

## Responsibilities

- Extract candidate name
- Extract email address
- Calculate total experience
- Identify technical and soft skills
- Evaluate resume quality
- Assign an AI score (0–100)
- Determine hiring status
- Generate a professional candidate summary

## Example Output

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "experience": "4 Years",
  "skills": "Python, SQL, Machine Learning, Docker",
  "score": 88,
  "status": "Shortlisted",
  "summary": "Experienced software engineer with strong backend development skills and relevant industry experience."
}
```

---

# 4. Structured Output Parser

## Purpose

Converts the AI response into a structured JSON object.

## Benefits

- Ensures consistent output
- Simplifies data mapping
- Prevents invalid responses
- Makes the workflow more reliable

---

# 5. IF Node

## Purpose

Determines whether a candidate is shortlisted based on the AI-generated score.

## Condition

```
Score >= 75
```

### If TRUE

- Candidate is marked as **Shortlisted**
- Candidate details are stored in Google Sheets
- HR receives a notification email
- Candidate receives a congratulatory email

### If FALSE

- Candidate is marked as **Rejected**
- Candidate information is still stored in Google Sheets for future reference

---

# 6. Google Sheets

## Purpose

Stores all processed candidate information in a centralized recruitment database.

## Stored Information

- Name
- Email
- Experience
- Skills
- Score
- Status
- Summary

This enables HR teams to easily track and manage candidate records.

---

# 7. Gmail – HR Notification

## Purpose

Automatically sends an email to the HR team whenever a candidate is shortlisted.

## Email Includes

- Candidate Name
- Candidate Email
- Experience
- Skills
- AI Score
- Candidate Status
- AI-generated Summary

### Benefit

HR can immediately review qualified candidates without manually checking resumes or spreadsheets.

---

# 8. Gmail – Candidate Notification

## Purpose

Automatically informs shortlisted candidates about their application status.

## Email Includes

- Congratulations message
- Confirmation that the candidate has been shortlisted
- Appreciation for applying
- Information about the next stage of the recruitment process
- HR contact information (optional)

### Benefit

Provides a professional and timely candidate experience through automated communication.

---

# Complete Workflow

```text
Google Drive (New Resume)
          │
          ▼
    Download Resume
          │
          ▼
Google Gemini AI Agent
          │
          ▼
Structured Output Parser
          │
          ▼
     IF (Score ≥ 75)
      ┌───────────────┐
      │               │
      ▼               ▼
Shortlisted       Rejected
      │               │
      ▼               ▼
 Google Sheets   Google Sheets
      │
      ├──────────────► Gmail (HR Notification)
      │
      └──────────────► Gmail (Candidate Notification)
```

---

# Workflow Summary

The **AI Recruitment Tracker** is an end-to-end recruitment automation solution built with **n8n** and **Google Gemini AI**. The workflow automatically monitors Google Drive for new resumes, analyzes each resume using AI, extracts candidate information, assigns a score, determines the hiring status, generates a professional summary, and stores the results in Google Sheets. For shortlisted candidates, the workflow automatically sends a detailed notification to the HR team and a personalized congratulatory email to the candidate. This automation significantly reduces manual screening effort, improves recruitment efficiency, and ensures consistent communication throughout the hiring process.