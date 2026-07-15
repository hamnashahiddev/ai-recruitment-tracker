# Frequently Asked Questions (FAQ)

## 1. What is the AI Recruitment Tracker?

The AI Recruitment Tracker is an end-to-end recruitment automation workflow built with **n8n** and **Google Gemini AI**. It automatically analyzes resumes, extracts candidate information, assigns a candidate score, generates a professional summary, updates Google Sheets, and sends email notifications to shortlisted candidates.

---

## 2. What technologies are used in this project?

- n8n
- Google Gemini AI
- Google Drive
- Google Sheets
- Gmail
- AI Agent
- Structured Output Parser

---

## 3. How does the workflow work?

1. A resume is uploaded to Google Drive.
2. The workflow downloads the resume.
3. Google Gemini AI analyzes the resume.
4. Candidate information is extracted.
5. A candidate score is generated.
6. The candidate status is determined.
7. A professional summary is created.
8. Candidate data is stored in Google Sheets.
9. Shortlisted candidates automatically receive an email.

---

## 4. What candidate information is extracted?

The workflow extracts:

- Name
- Email
- Experience
- Skills
- Score
- Status
- Summary

---

## 5. How is the candidate score calculated?

Google Gemini AI evaluates the resume based on factors such as:

- Technical skills
- Work experience
- Relevant qualifications
- Overall resume quality

The AI assigns a score between **0 and 100**.

---

## 6. What is the shortlisting criteria?

Candidates with a score of **75 or above** are marked as **Shortlisted**.

Candidates scoring below **75** are marked as **Rejected**.

You can easily change this threshold in the **IF** node within the n8n workflow.

---

## 7. Where is the candidate data stored?

All processed candidate information is automatically saved in a Google Sheets spreadsheet.

The stored fields include:

- Name
- Email
- Experience
- Skills
- Score
- Status
- Summary

---

## 8. Does the workflow send emails automatically?

Yes.

Once a candidate is shortlisted, the workflow automatically sends a professional email using Gmail.

---

## 9. Can I customize the email templates?

Yes.

The email prompts are stored in the **prompts/** directory and can be modified to match your company's branding and communication style.

---

## 10. How do I import the workflow?

1. Download the workflow JSON file.
2. Open n8n.
3. Click **Import Workflow**.
4. Select the exported JSON file.
5. Configure your credentials.
6. Execute the workflow.

---

## 11. Which credentials are required?

Before running the workflow, configure:

- Google Gemini API Key
- Google Drive OAuth2
- Google Sheets OAuth2
- Gmail OAuth2

---

## 12. Are API keys included in this repository?

No.

For security reasons, API keys, OAuth tokens, and other sensitive credentials are **never** included.

---

## 13. Can I use another AI model instead of Google Gemini?

Yes.

You can replace Google Gemini with any AI model supported by n8n, such as OpenAI, Anthropic Claude, or other compatible providers. You may need to update the prompt and output format accordingly.

---

## 14. Can I change the Google Sheet structure?

Yes.

You can modify the spreadsheet columns, but you should also update the corresponding field mappings in the Google Sheets node within the workflow.

---

## 15. Is coding required to use this project?

No.

This project is built using **n8n**, allowing you to automate the recruitment process with minimal or no coding experience.

---

## 16. How can I contribute?

Contributions are welcome!

You can:

- Report bugs
- Suggest new features
- Improve documentation
- Optimize the workflow
- Submit pull requests

---

## 17. How can I report an issue?

If you encounter a bug or have a feature request, please open an issue in this GitHub repository with:

- A clear description
- Steps to reproduce
- Screenshots (if applicable)
- Error messages (if any)

---

## 18. What future improvements are planned?

Planned enhancements include:

- LinkedIn recruiter notifications
- Slack integration
- ATS integration
- Resume ranking dashboard
- Candidate analytics
- Interview scheduling
- PDF evaluation reports
- Multi-language support

---

## Need Help?

If you found this project helpful, consider giving it a ⭐ on GitHub.

Feedback and suggestions are always welcome!