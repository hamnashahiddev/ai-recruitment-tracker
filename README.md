<!-- ========================================================= -->
<!--                      AI Recruitment Tracker               -->
<!-- ========================================================= -->

<div align="center">

<img src="https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-logo.png" width="90" alt="n8n Logo"/>


---

# 🤖 AI Recruitment Tracker

### *An Intelligent AI-Powered Recruitment Automation System built with n8n + Google Gemini AI*

<img src="./hamnashahiddev-banner.png" width="100%" alt="AI Recruitment Tracker Banner">

</div>

---

<div align="center">

![GitHub stars](https://img.shields.io/github/stars/YOUR_USERNAME/AI-Recruitment-Tracker?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/YOUR_USERNAME/AI-Recruitment-Tracker?style=for-the-badge)
![GitHub issues](https://img.shields.io/github/issues/YOUR_USERNAME/AI-Recruitment-Tracker?style=for-the-badge)
![GitHub License](https://img.shields.io/github/license/YOUR_USERNAME/AI-Recruitment-Tracker?style=for-the-badge)

![n8n](https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![AI Agent](https://img.shields.io/badge/AI-Agent-blueviolet?style=for-the-badge)
![Resume Parser](https://img.shields.io/badge/Resume-Parser-success?style=for-the-badge)
![MIT License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

</div>

---

# 🚀 AI Recruitment Tracker

### AI-Powered Resume Screening & Recruitment Automation Workflow

Finding the right candidate from hundreds or even thousands of resumes is one of the biggest challenges for recruiters. Manual screening is repetitive, time-consuming, inconsistent, and prone to human bias.

**AI Recruitment Tracker** automates the entire recruitment pipeline using **n8n**, **Google Gemini AI**, **Google Drive**, **Google Sheets**, and **Gmail**.

Simply upload a resume to Google Drive and the workflow automatically:

- 📄 Extracts resume data
- 🤖 Analyzes candidate skills using Google Gemini AI
- 📊 Generates an AI hiring score
- 📋 Stores candidate information inside Google Sheets
- 📁 Moves resumes into Shortlisted or Rejected folders
- 📧 Sends automated emails to HR and shortlisted candidates
- ⚡ Completes the entire hiring workflow without manual intervention

The project demonstrates how modern AI Agents can streamline HR processes while significantly reducing recruitment time and improving hiring consistency.

---

# ❗ Problem Statement

Recruitment teams often spend countless hours manually reviewing resumes before identifying suitable candidates.

Traditional hiring workflows introduce several challenges:

- Manual resume screening is slow and repetitive.
- Human evaluation varies between recruiters.
- Important candidate skills can be overlooked.
- HR teams waste valuable time sorting resumes.
- Candidate communication is delayed.
- Maintaining recruitment records becomes difficult.
- Large-scale hiring becomes expensive and inefficient.

As organizations receive hundreds of applications daily, these inefficiencies significantly impact productivity and hiring quality.

---

# ✅ Solution

AI Recruitment Tracker solves these problems by introducing an intelligent, fully automated recruitment workflow powered by AI.

Whenever a new resume is uploaded:

✔ Resume is automatically downloaded

✔ Candidate information is extracted

✔ Google Gemini evaluates the candidate

✔ AI generates a recruitment score

✔ Resume is categorized automatically

✔ Candidate information is stored in Google Sheets

✔ Resume is moved into the appropriate Drive folder

✔ HR receives notification emails

✔ Shortlisted candidates receive confirmation emails

✔ Entire workflow executes without human intervention

This allows recruiters to focus only on qualified candidates instead of spending hours on repetitive screening tasks.

---

# 🔎 Overview

AI Recruitment Tracker is an end-to-end intelligent recruitment automation system designed with a scalable, modular architecture using **n8n**.

Unlike traditional ATS (Applicant Tracking Systems), this project integrates Large Language Models (LLMs) to perform intelligent candidate evaluation instead of relying solely on keyword matching.

---
    


# 🎥 Demo

## Watch the Complete Workflow in Action

The repository includes a complete demonstration video showing the automation from resume upload to candidate selection.


## 🎥 Demo

[Watch the demo on LinkedIn](https://www.linkedin.com/posts/your-post)


<p align="center">
<img src="./docs/demo.gif" width="900">
</p>

<p align="center">
<a href="./demo.mp4">🎬 Watch Full Demo</a>
</p>

---




# 📚 Table of Contents

<div align="center">

[🚀 Introduction](#-ai-recruitment-tracker) •
[❗ Problem](#-problem-statement) •
[✅ Solution](#-solution) •
[🔎 Overview](#-overview) •
[🎥 Demo](#-demo) •
[🏗️ Architecture](#️-system-architecture) •
[⚙️ Workflow](#️-complete-workflow) •
[📸 Screenshots](#-project-screenshots) •
[✨ Features](#-features) •
[🛠️ Tech Stack](#️-technologies-used)

<br><br>

[🧩 Pipeline](#-recruitment-intelligence-pipeline) •
[📂 Repository](#-repository-structure) •
[🧠 AI Prompts](#-ai-prompt-documentation) •
[⚙️ Setup](#️-setup-guide) •
[⭐ Key Features](#-key-features) •
[🔐 Security](#-security-disclosure) •
[📌 Notes](#-notes) •
[🚀 Roadmap](#-future-improvements) •
[⚡ How It Works](#-how-it-works)

<br><br>

[📜 License](#-license) •
[🤝 Contributing](#-contributing) •
[❓ FAQ](#-frequently-asked-questions-faq) •
[📄 Changelog](#-changelog) •
[👩‍💻 Author](#-author) •
[❤️ Support](#️-support)

</div>

---



# 🏗️ System Architecture

The AI Recruitment Tracker follows a modular event-driven architecture that combines **Google Workspace**, **n8n Automation**, and **Google Gemini AI** to create an intelligent hiring pipeline.

Each service is responsible for a specific task, making the workflow highly scalable, maintainable, and easy to extend.

<div align="center">

<img src="./architecture.png" width="100%" alt="AI Recruitment Tracker Architecture">

</div>

### Architecture Highlights

- 📁 Google Drive acts as the resume upload gateway.
- ⚡ n8n orchestrates the entire automation workflow.
- 🤖 Google Gemini AI performs intelligent resume analysis.
- 📊 Google Sheets stores candidate records.
- 📧 Gmail automatically notifies HR and shortlisted candidates.
- 📂 Google Drive organizes resumes into Shortlisted and Rejected folders.
- 🔄 Every component works independently while remaining fully connected.

---

# ⚙️ Complete Workflow

The recruitment process is fully automated from the moment a candidate uploads a resume.

<div align="center">

<img src="./workflow.png" width="100%" alt="Workflow">

</div>

## Workflow Execution

### 1️⃣ Resume Upload

The recruiter or applicant uploads a resume into the designated Google Drive folder.

↓

### 2️⃣ Google Drive Trigger

n8n continuously monitors the folder.

Whenever a new PDF appears, the workflow starts automatically.

↓

### 3️⃣ Resume Download

The uploaded resume is downloaded for processing.

↓

### 4️⃣ PDF Text Extraction

The resume content is extracted into plain text so the AI can understand it.

↓

### 5️⃣ Google Gemini AI

The AI Agent receives the extracted resume together with a carefully designed prompt.

Gemini evaluates the candidate based on:

- Technical Skills
- Experience
- Education
- Certifications
- Soft Skills
- Projects
- Overall Profile Quality

↓

### 6️⃣ Structured Output Parser

The AI response is converted into structured JSON.

Example:

```json
{
  "candidateName": "Sarah Khan",
  "score": 87,
  "status": "Shortlisted",
  "skills": [
    "Python",
    "React",
    "Node.js"
  ]
}
```

↓

### 7️⃣ Google Sheets

Candidate information is automatically stored.

This creates a live recruitment database.

↓

### 8️⃣ Decision Engine

If

```text
Score >= 75
```

Candidate becomes:

✅ Shortlisted

Otherwise:

❌ Rejected

↓

### 9️⃣ Resume Organization

The workflow automatically moves resumes into:

```
📂 Shortlisted Folder

or

📂 Rejected Folder
```

↓

### 🔟 Automated Notifications

For shortlisted candidates:

- HR receives candidate details.
- Candidate receives a confirmation email.

For rejected candidates:

- Resume is archived.
- Candidate record is stored.
- No email is sent.

---

# 📸 Project Screenshots

To keep the README clean and lightweight, screenshots are stored inside the **docs/** directory.

Click any image below to view it.

| Screenshot | Description |
|------------|-------------|
| [📷 Workflow](./workflow.png) | Complete n8n automation workflow |
| [🏗️ Architecture](./architecture.png) | System Architecture |
| [📁 Database Sheet](./docs/database.png) | Google Sheets Candidate Database |
| [📧 Gmail Notification](./docs/gmail.png) | Automated Email |
| [📂 Incoming Folder](./docs/incomingCvs_folder.png) | Incoming Resumes |
| [📂 Shortlisted Folder](./docs/shortlisted_folder.png) | Shortlisted Candidates |
| [📂 Rejected Folder](./docs/rejected_folder.png) | Rejected Candidates |

---

# ✨ Features

## 🤖 AI Resume Analysis

- Intelligent resume understanding
- Skill extraction
- Experience analysis
- Education detection
- Candidate evaluation
- Hiring recommendation

---

## ⚡ Complete Recruitment Automation

- Google Drive Trigger
- Automatic Resume Download
- PDF Parsing
- AI Evaluation
- Score Generation
- Resume Classification

---

## 📊 Smart Candidate Database

Automatically stores:

- Candidate Name
- Email
- Skills
- Experience
- Score
- Recommendation
- Resume Link
- Timestamp

inside Google Sheets.

---

## 📂 Automatic Resume Organization

The workflow automatically separates resumes into dedicated folders.

```
Incoming CVs
      │
      ▼

AI Evaluation

      │
      ├────────► Shortlisted

      └────────► Rejected
```

---

## 📧 Intelligent Email Automation

Automatically sends

✅ HR Notification

✅ Candidate Confirmation

without manual intervention.

---

## 📈 AI Hiring Score

Every candidate receives an intelligent score based on multiple recruitment factors instead of simple keyword matching.

Example

```
Technical Skills      35%

Experience            25%

Education             15%

Projects              15%

Soft Skills           10%
```

Final Score

```
87 / 100
```

---

## 🔄 Fully Automated Pipeline

The entire recruitment lifecycle executes automatically.

```
Resume Upload

↓

Extract Data

↓

Gemini Analysis

↓

Generate Score

↓

Decision

↓

Update Sheet

↓

Move Resume

↓

Send Emails
```

No manual work required.

---

# 🛠️ Technologies Used

## Automation

- n8n

## Artificial Intelligence

- Google Gemini AI
- Prompt Engineering
- Structured Output Parser

## Cloud Services

- Google Drive
- Google Sheets
- Gmail

## File Processing

- PDF Parser
- Resume Text Extraction

## Programming & Formats

- JSON
- Markdown
- JavaScript (n8n)
- HTTP API

## Workflow Components

- Google Drive Trigger
- Download File Node
- Extract From PDF Node
- AI Agent Node
- Output Parser
- IF Node
- Google Sheets Node
- Gmail Node
- Google Drive Move Node

---

# 🧩 Recruitment Intelligence Pipeline

> **The Intelligent Decision Engine Behind Every Hiring Recommendation**
  
---
```mermaid
flowchart TD
    A[📄 Resume Uploaded] --> B[📁 Google Drive Trigger]
    B --> C[📥 Download Resume]
    C --> D[📑 Extract PDF Content]
    D --> E[🤖 Google Gemini AI]

    E --> F1[💻 Technical Skills]
    E --> F2[💼 Experience]
    E --> F3[🎓 Education]
    E --> F4[🚀 Projects]
    E --> F5[🤝 Soft Skills]

    F1 --> G[🧠 Candidate Intelligence Engine]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G

    G --> H[📋 Structured JSON]
    H --> I[📊 AI Recruitment Score]
    I --> J{Score ≥ 75?}

    J -->|Yes| K[🌟 Shortlisted]
    J -->|No| L[❌ Rejected]

    K --> M[📂 Move Resume]
    L --> N[📂 Move Resume]

    M --> O[📊 Update Google Sheets]
    N --> O

    O --> P[📧 Notify HR]
    P --> Q[✉️ Candidate Email]
    Q --> R[✅ Process Completed]
```

---

# 📂 Repository Structure

```text
AI-Recruitment-Tracker
│
├── 📂 docs
│   ├── database.png
│   ├── gmail.png
│   ├── incomingCvs_folder.png
│   ├── shortlisted_folder.png
│   └── rejected_folder.png
│
├── 📂 prompts
│   ├── gmail-shortlisted-candidate-prompt.md
│   ├── resume-parser-agent.md
│   └── shortlisted-candidate-email-prompt.md
│
├── 📂 sample_resumes
│   ├── Biomedical-Engineering.pdf
│   ├── Computer-Science.pdf
│   ├── Environmental-Science.pdf
│   ├── Example_CV_2_Sarah_Khan.pdf
│   ├── Low_Score_CV_1_David_Miller.pdf
│   └── ...
│
├── 📄 AI Recruitment Tracker.json
├── 📄 README.md
├── 📄 installation.md
├── 📄 CONTRIBUTING.md
├── 📄 CHANGELOG.md
├── 📄 FAQ.md
├── 📄 workflow.png
├── 📄 architecture.png
├── 📄 sample-output.json
├── 📄 demo.mp4
└── 📄 LICENSE
```

---

---

# 🧠 AI Prompt Documentation

One of the most important parts of this project is its carefully engineered prompts. Instead of relying on hard-coded rules or keyword matching, the workflow uses **Google Gemini AI** with specialized prompts to make intelligent recruitment decisions.

The prompts are organized inside the `prompts/` directory for easy customization and future improvements.

| Prompt File | Purpose |
|-------------|---------|
| `resume-parser-agent.md` | Main AI prompt responsible for extracting candidate information, evaluating resumes, assigning scores, and generating structured JSON output. |
| `gmail-shortlisted-candidate-prompt.md` | Creates a professional email containing complete candidate details for the HR team. |
| `shortlisted-candidate-email-prompt.md` | Generates a personalized congratulatory email for shortlisted candidates. |

---

## 🤖 Prompt Design Philosophy

The prompts are designed around four core principles:

- **Consistency** – Every candidate is evaluated using the same criteria.
- **Accuracy** – AI focuses on meaningful qualifications rather than simple keyword matching.
- **Structured Output** – Responses are returned as clean JSON for downstream automation.
- **Extensibility** – Prompts can easily be modified for different hiring roles.

---

## 📊 Candidate Evaluation Criteria

The AI evaluates resumes based on multiple dimensions rather than a single factor.

```text
Technical Skills           ⭐⭐⭐⭐⭐

Work Experience            ⭐⭐⭐⭐⭐

Projects Portfolio         ⭐⭐⭐⭐☆

Education                  ⭐⭐⭐⭐☆

Certifications             ⭐⭐⭐☆☆

Soft Skills                ⭐⭐⭐⭐☆

Communication              ⭐⭐⭐☆☆

Overall Profile            ⭐⭐⭐⭐⭐
```

---

## 📝 AI Output

Gemini returns a structured response similar to:

```json
{
  "candidateName": "Sarah Khan",
  "email": "sarah@example.com",
  "skills": [
    "Python",
    "React",
    "Node.js"
  ],
  "experience": "3 Years",
  "score": 87,
  "status": "Shortlisted",
  "summary": "Strong technical profile with relevant experience."
}
```

---

# ⚙️ Setup Guide

Follow these steps to configure the project from scratch.

---

## 📌 Prerequisites

Before starting, make sure you have:

- Google Account
- n8n Installed
- Google Gemini API Key
- Google Drive
- Google Sheets
- Gmail Account

---

## Step 1 — Clone Repository

```bash
git clone https://github.com/hamnashahiddev/AI-Recruitment-Tracker.git

cd AI-Recruitment-Tracker
```

---

## Step 2 — Import Workflow

Open **n8n**

↓

Import

↓

Select

```text
AI Recruitment Tracker.json
```

---

## Step 3 — Configure Google Credentials

Connect:

- Google Drive
- Google Sheets
- Gmail

using OAuth credentials.

---

## Step 4 — Configure Gemini API

Inside the AI Agent node:

```
Provider

↓

Google Gemini

↓

Paste API Key

↓

Save
```

---

## Step 5 — Create Google Drive Folders

Create the following folders:

```text
Incoming CVs

Shortlisted

Rejected
```

Update the folder IDs inside n8n.

---

## Step 6 — Configure Google Sheets

Create a spreadsheet containing columns like:

```
Candidate Name

Email

Score

Recommendation

Skills

Resume Link

Date
```

Connect the Google Sheets node.

---

## Step 7 — Update Email Templates

Customize the prompts inside

```
prompts/
```

to match your organization's branding.

---

## Step 8 — Activate Workflow

Turn the workflow ON.

Now every uploaded resume will be processed automatically.

---

# ⭐ Key Features

## 🚀 Intelligent Resume Screening

Automatically extracts and understands resume content using Google Gemini AI.

---

## 🤖 AI Candidate Evaluation

Scores every applicant based on experience, education, projects, certifications, and technical skills.

---

## 📊 Recruitment Dashboard

Maintains a centralized hiring database inside Google Sheets.

---

## 📂 Smart File Organization

Automatically categorizes resumes into:

```
Incoming

↓

Shortlisted

↓

Rejected
```

---

## 📧 Automated Communication

Eliminates repetitive manual emails by notifying HR and candidates automatically.

---

## ⚡ Zero Manual Processing

From upload to hiring decision, the workflow executes completely without human intervention.

---

## 🧩 Modular Workflow

Every node can be modified independently, allowing developers to extend or replace components without affecting the entire system.

---

## 🔄 Scalable Design

Suitable for:

- Small Businesses
- Startups
- HR Agencies
- Enterprise Recruitment Teams
- University Hiring Portals


---





# 📌 Notes

- The AI score is intended as a recommendation, not a final hiring decision.
- Human review is always recommended before making employment decisions.
- Resume quality directly affects AI evaluation accuracy.
- Large PDF files may increase processing time.
- API rate limits depend on your Google Gemini plan.
- Email delivery depends on Gmail API quotas.
- Folder IDs and Spreadsheet IDs must be updated before running the workflow.

---

# 🚀 Future Improvements

The project roadmap includes several exciting enhancements.

## Planned Features

- Multi-language resume support
- OCR support for scanned resumes
- LinkedIn profile analysis
- Portfolio website evaluation
- GitHub profile scoring
- AI interview question generation
- AI interview scheduling
- WhatsApp notifications
- Telegram notifications
- Slack integration
- Microsoft Outlook integration
- PostgreSQL database support
- Dashboard Analytics
- Candidate Ranking Leaderboard
- Resume Duplicate Detection
- HR Approval Workflow
- Multi-role Recruitment Support
- Docker Deployment
- REST API
- Web Dashboard

---

## Long-Term Vision

```text
Resume Upload

↓

AI Analysis

↓

Skill Matching

↓

Candidate Ranking

↓

Interview Scheduling

↓

HR Approval

↓

Offer Letter Generation

↓

Employee Onboarding
```

---

# 📜 License

This project is licensed under the **MIT License**, allowing anyone to use, modify, distribute, and build upon this project while retaining the original license.

You are free to:

- ✅ Use this project commercially
- ✅ Modify the source code
- ✅ Distribute your own versions
- ✅ Use it for educational purposes
- ✅ Build your own automation workflows based on this project

For complete details, please see the [LICENSE](LICENSE) file.

---

# 🤝 Contributing

Contributions are always welcome!

Whether you want to fix a bug, improve documentation, optimize the workflow, or introduce exciting new features, your contributions are highly appreciated.

## How to Contribute

### 1. Fork the Repository

Click the **Fork** button on GitHub.

↓

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/AI-Recruitment-Tracker.git
```

↓

### 3. Create a New Branch

```bash
git checkout -b feature/your-feature-name
```

↓

### 4. Make Your Changes

Improve the workflow, documentation, prompts, or automation logic.

↓

### 5. Commit Changes

```bash
git commit -m "Add amazing feature"
```

↓

### 6. Push Changes

```bash
git push origin feature/your-feature-name
```

↓

### 7. Open a Pull Request

Describe your changes clearly and submit a Pull Request.

---

## Contribution Ideas

You can contribute by adding:

- New AI prompts
- Better scoring algorithms
- OCR support
- LinkedIn integration
- Docker deployment
- Dashboard UI
- Better email templates
- Additional cloud storage providers
- More ATS features
- Performance optimizations

---

# ❓ Frequently Asked Questions (FAQ)

<details>

<summary><strong>Does this project require coding experience?</strong></summary>

No.

The workflow is built with **n8n**, making it accessible to both developers and no-code users.

</details>

---

<details>

<summary><strong>Which AI model is used?</strong></summary>

Google Gemini AI is used for resume understanding, candidate evaluation, and hiring recommendations.

</details>

---

<details>

<summary><strong>Can I customize the prompts?</strong></summary>

Yes.

All AI prompts are stored inside the **prompts/** folder and can be modified to suit different recruitment requirements.

</details>

---

<details>

<summary><strong>Can I change the minimum hiring score?</strong></summary>

Absolutely.

Simply update the IF node inside the n8n workflow.

</details>

---

<details>

<summary><strong>Can this workflow support multiple job roles?</strong></summary>

Yes.

You can create different AI prompts for various roles such as:

- Frontend Developer
- Backend Developer
- Data Scientist
- UI/UX Designer
- DevOps Engineer
- AI Engineer

</details>

---

<details>

<summary><strong>Can I deploy this workflow on my own server?</strong></summary>

Yes.

Since n8n is self-hostable, you can deploy the workflow on your own infrastructure using Docker, VPS, or cloud platforms.

</details>

---

# 📄 Changelog

All notable changes to this project will be documented here.

## Version 1.0.0

### Added

- Google Drive Trigger
- Resume Parser
- Google Gemini AI Integration
- Candidate Scoring
- JSON Output Parser
- Google Sheets Integration
- Gmail Notifications
- Resume Classification
- Shortlisted Folder Automation
- Rejected Folder Automation
- Documentation
- Installation Guide
- AI Prompt Documentation

---

## Upcoming Releases

### Version 1.1

- OCR Support
- Docker Deployment
- Resume Ranking

### Version 1.2

- LinkedIn Analysis
- GitHub Profile Analysis
- AI Interview Questions

### Version 2.0

- Web Dashboard
- REST API
- Analytics
- Multi-role Hiring
- PostgreSQL Database

---

# 🌟 Acknowledgements

Special thanks to the amazing technologies that made this project possible.

- ❤️ n8n Community
- ❤️ Google Gemini AI
- ❤️ Google Drive API
- ❤️ Google Sheets API
- ❤️ Gmail API
- ❤️ Open Source Community

Your incredible tools and documentation inspired the development of this project.

---

# 🏆 Why This Project?

Unlike traditional recruitment systems, **AI Recruitment Tracker** combines modern automation with Large Language Models to create an intelligent recruitment assistant.

### Traditional Hiring

```text
Resume Collection
      │
Manual Screening
      │
Manual Evaluation
      │
Manual Shortlisting
      │
Manual Emailing
```

### AI Recruitment Tracker

```text
Resume Upload
      │
AI Analysis
      │
Automatic Evaluation
      │
Automatic Scoring
      │
Automatic Classification
      │
Automatic Emails
      │
Google Sheets Database
```

---

# 📊 Project Highlights

| Feature | Status |
|---------|:------:|
| Resume Parsing | ✅ |
| Google Gemini AI | ✅ |
| AI Candidate Scoring | ✅ |
| Google Drive Integration | ✅ |
| Google Sheets Integration | ✅ |
| Gmail Notifications | ✅ |
| Resume Classification | ✅ |
| Automated Hiring Workflow | ✅ |
| Structured JSON Output | ✅ |
| No-Code Automation | ✅ |

---

# 💡 Project Inspiration

Recruiters spend countless hours manually reviewing resumes.

This project demonstrates how AI Agents and workflow automation can significantly improve recruitment by:

- Saving time
- Reducing manual work
- Improving hiring consistency
- Eliminating repetitive tasks
- Building scalable recruitment pipelines

It serves as an educational example of combining **LLMs**, **workflow automation**, and **Google Workspace** to solve real-world business challenges.

---

# 👩‍💻 Author

<div align="center">

## **Hamna Shahid**

### AI Automation Engineer

Building intelligent AI workflows, automation systems, and practical solutions using modern technologies.

</div>

### 🌐 Connect with Me

- 💼 **LinkedIn:** https://www.linkedin.com/in/hamna-shahid-a3738a339/
- 💻 **GitHub:** https://github.com/hamnashahiddev

If you like this project, feel free to connect and explore more of my work.

---

# ❤️ Support

If you found this project helpful, consider supporting it by:

⭐ **Starring this repository**

🍴 **Forking the repository**

🛠️ **Contributing new features**

🐞 **Reporting bugs**

💬 **Sharing feedback**

📢 **Sharing the project with others**

Every contribution, suggestion, and star helps improve the project and encourages further development.

---

# 📬 Contact

Have questions, suggestions, or collaboration ideas?

Feel free to reach out through:

- 💼 LinkedIn: https://www.linkedin.com/in/hamna-shahid-a3738a339/
- 💻 GitHub: https://github.com/hamnashahiddev

I'm always open to discussing AI, automation, workflow engineering, and open-source collaboration.

---

<div align="center">

# ⭐ If you found this project useful, don't forget to Star the Repository!

Your support motivates continued development and helps others discover the project.

### 🚀 Happy Automating with n8n & Google Gemini AI!

---

Made with ❤️ by **Hamna Shahid**

</div>



