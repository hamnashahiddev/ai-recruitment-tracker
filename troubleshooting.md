# Troubleshooting Guide

This guide covers common issues you may encounter while setting up or running the **AI Recruitment Tracker** workflow and provides solutions to resolve them.

---

# 1. Workflow Does Not Start

## Possible Causes

- Workflow is inactive.
- Google Drive Trigger is not configured correctly.
- Incorrect folder selected.

## Solution

- Ensure the workflow is **Active**.
- Verify the correct Google Drive folder is selected.
- Confirm Google Drive credentials are valid.
- Upload a new resume to trigger the workflow.

---

# 2. Google Drive Trigger Not Detecting New Resumes

## Possible Causes

- Wrong folder ID.
- Invalid Google Drive credentials.
- Resume uploaded to a different folder.

## Solution

- Verify the monitored folder.
- Reconnect Google Drive credentials.
- Upload a new file after activating the workflow.

---

# 3. Resume Cannot Be Downloaded

## Possible Causes

- Missing file permissions.
- Invalid File ID.

## Solution

- Ensure the connected Google account has access to the folder.
- Verify the Download File node configuration.

---

# 4. Google Gemini AI Does Not Return a Response

## Possible Causes

- Invalid API key.
- Incorrect AI prompt.
- API quota exceeded.

## Solution

- Verify your Google Gemini API key.
- Check the AI Agent prompt.
- Ensure your API quota has not been exceeded.

---

# 5. Structured Output Parser Error

## Error Example

```
The string "number" can't be converted to a number.
```

## Cause

The Structured Output Parser is configured incorrectly. A JSON Schema was entered instead of a JSON example.

## Solution

Use an example JSON object instead of a schema.

✅ Correct Example

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "experience": "5 Years",
  "skills": "Python, SQL",
  "score": 87,
  "status": "Shortlisted",
  "summary": "Experienced backend developer."
}
```

---

# 6. IF Node Fails

## Cause

The score is being received as text instead of a number.

## Solution

Ensure the IF node compares:

```
Score >= 75
```

The mapped field should be:

```
output.score
```

Not:

```
output.properties.score.type
```

---

# 7. Google Sheets Is Not Updating

## Possible Causes

- Incorrect spreadsheet selected.
- Incorrect column mapping.
- Missing permissions.

## Solution

Verify that the spreadsheet contains the following columns:

| Name | Email | Experience | Skills | Score | Status | Summary |

Reconnect Google Sheets credentials if necessary.

---

# 8. Candidate Information Appears Incorrect

## Possible Causes

- AI prompt is incomplete.
- Resume format is unsupported.

## Solution

Review the AI prompt and ensure it extracts:

- Name
- Email
- Experience
- Skills
- Score
- Status
- Summary

---

# 9. Gmail Notification Is Not Sent

## Possible Causes

- Gmail credentials expired.
- Invalid recipient email.
- Gmail sending limits reached.

## Solution

- Reconnect Gmail credentials.
- Verify recipient email addresses.
- Test the Gmail node separately.

---

# 10. HR Does Not Receive Email

## Solution

Verify that:

- HR email address is correct.
- Gmail node is connected to the **Shortlisted** branch.
- Gmail credentials are authorized.

---

# 11. Candidate Does Not Receive Email

## Solution

Ensure:

- Candidate email is extracted correctly.
- The email field is mapped to the Gmail node.
- The candidate is marked as **Shortlisted**.

---

# 12. Google Sheets Contains Empty Fields

## Possible Causes

- Incorrect field mapping.
- Missing AI output.

## Solution

Verify that each Google Sheets column is mapped correctly:

| Google Sheets Column | AI Output |
|----------------------|-----------|
| Name | output.name |
| Email | output.email |
| Experience | output.experience |
| Skills | output.skills |
| Score | output.score |
| Status | output.status |
| Summary | output.summary |

---

# 13. AI Returns Invalid JSON

## Solution

Ensure your AI prompt instructs Gemini to return **only valid JSON** without markdown or extra text.

---

# 14. Workflow Stops Unexpectedly

## Possible Causes

- Missing credentials.
- Invalid node configuration.
- API errors.

## Solution

- Check the execution log in n8n.
- Review the failed node.
- Correct the configuration.
- Re-run the workflow.

---

# Best Practices

- Keep all credentials up to date.
- Test the workflow after making changes.
- Use sample resumes before processing real candidates.
- Regularly back up your workflow JSON.
- Never commit API keys or OAuth credentials to GitHub.

---

# Need More Help?

If you encounter an issue that isn't covered here:

1. Review the n8n execution logs.
2. Verify all credentials are connected.
3. Check node configurations and field mappings.
4. Open a GitHub Issue with:
   - A description of the problem
   - Error message
   - Steps to reproduce
   - Screenshots (if available)

We'll be happy to help improve the project and resolve any issues.