# Architecture

## Overview

The **AI Recruitment Tracker** is an end-to-end recruitment automation workflow built with **n8n** and **Google Gemini AI**. It automates the resume screening process by analyzing candidate resumes, generating AI-powered evaluations, storing candidate information in Google Sheets, and sending automated email notifications to both the HR team and shortlisted candidates.

The architecture follows an event-driven workflow, where a new resume uploaded to Google Drive automatically triggers the recruitment pipeline.

---

# Architecture Diagram

```text
                         ┌─────────────────────┐
                         │     Google Drive    │
                         │   (New Resume)      │
                         └──────────┬──────────┘
                                    │
                                    ▼
                        ┌────────────────────────┐
                        │    Download Resume     │
                        └──────────┬─────────────┘
                                   │
                                   ▼
                      ┌────────────────────────────┐
                      │ Google Gemini AI Agent     │
                      │ Resume Analysis            │
                      │ Candidate Evaluation       │
                      └──────────┬─────────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────────┐
                  │ Structured Output Parser        │
                  │ Converts AI Response to JSON    │
                  └──────────┬──────────────────────┘
                             │
                             ▼
                   ┌─────────────────────┐
                   │      IF Node        │
                   │ Score >= 75 ?       │
                   └───────┬───────┬─────┘
                           │       │
                 Yes       │       │ No
                           │       │
                           ▼       ▼
              ┌────────────────┐  ┌────────────────┐
              │ Google Sheets  │  │ Google Sheets  │
              │ Shortlisted    │  │ Rejected       │
              └──────┬─────────┘  └────────────────┘
                     │
          ┌──────────┴───────────┐
          │                      │
          ▼                      ▼
┌──────────────────────┐  ┌─────────────────────────┐
│ Gmail (HR Email)     │  │ Gmail (Candidate Email) │
│ Candidate Details    │  │ Shortlisting Message    │
└──────────────────────┘  └─────────────────────────┘
```

---

# Workflow Components

## 1. Google Drive

Google Drive serves as the entry point for the workflow. Whenever a recruiter uploads a new candidate resume to the designated folder, the workflow is automatically triggered.

**Responsibilities**

- Detect new resume uploads
- Trigger the automation
- Provide the resume file for processing

---

## 2. Resume Processing

The uploaded resume is downloaded from Google Drive and passed to the AI Agent for analysis.

This ensures the AI receives the complete resume content for evaluation.

---

## 3. Google Gemini AI

Google Gemini AI is responsible for analyzing the resume and extracting relevant candidate information.

### AI Tasks

- Extract candidate name
- Extract email address
- Calculate work experience
- Identify technical skills
- Assign an AI score (0–100)
- Determine hiring status
- Generate a professional candidate summary

---

## 4. Structured Output Parser

The Structured Output Parser validates the AI response and converts it into a structured JSON object.

This ensures that every downstream node receives consistent data for processing.

---

## 5. Decision Layer (IF Node)

The workflow evaluates the AI-generated score.

### Rule

```
Score >= 75
```

### Shortlisted Candidate

- Save candidate details
- Notify HR
- Notify candidate

### Rejected Candidate

- Save candidate details with "Rejected" status
- No candidate email is sent

---

## 6. Google Sheets Database

Google Sheets acts as the recruitment database.

Each processed candidate is stored with the following information:

- Name
- Email
- Experience
- Skills
- Score
- Status
- Summary

This enables recruiters to track all applications in one place.

---

## 7. Gmail Notifications

### HR Notification

The HR team receives an email containing:

- Candidate Name
- Email
- Experience
- Skills
- AI Score
- Hiring Status
- AI-generated Summary

This allows recruiters to review qualified candidates immediately.

---

### Candidate Notification

If the candidate is shortlisted, an automated email is sent containing:

- Congratulations message
- Shortlisting confirmation
- Next steps in the recruitment process

This improves communication and enhances the candidate experience.

---

# Data Flow

```
Resume Upload
      │
      ▼
Google Drive
      │
      ▼
Download Resume
      │
      ▼
Google Gemini AI
      │
      ▼
Structured Output Parser
      │
      ▼
Candidate Evaluation
      │
      ▼
Score Decision
      │
      ▼
Google Sheets
      │
      ├────────────► HR Notification
      │
      └────────────► Candidate Notification
```

---

# Technology Stack

| Component | Technology |
|-----------|------------|
| Workflow Automation | n8n |
| Artificial Intelligence | Google Gemini AI |
| Resume Storage | Google Drive |
| Candidate Database | Google Sheets |
| Email Service | Gmail |
| Data Processing | Structured Output Parser |

---

# Key Features

- AI-powered resume analysis
- Automated candidate scoring
- Intelligent hiring decision
- Professional candidate summary generation
- Google Sheets integration
- Automated HR notifications
- Automated shortlisted candidate emails
- End-to-end recruitment automation
- No-code workflow built with n8n

---

# Benefits

- Reduces manual resume screening
- Saves recruiter time
- Improves hiring consistency
- Accelerates recruitment decisions
- Maintains a centralized candidate database
- Provides immediate notifications to HR and candidates
- Scalable and easy to customize for different hiring workflows