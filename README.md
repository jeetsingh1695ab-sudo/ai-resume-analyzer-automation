# ai-resume-analyzer-automation
AI-powered Resume Analyzer built with n8n to automate resume screening, extract candidate details, evaluate skills, and generate hiring insights.
# AI Resume Analyzer Automation

An AI-powered Resume Analyzer built using **n8n workflow automation** to simplify and automate the recruitment screening process.

## Project Overview

This project automates the initial resume screening process using AI. It extracts candidate information from resumes, analyzes skills and experience, compares candidate profiles with job requirements, and generates structured hiring insights.

## Key Features

- Automated resume processing
- PDF text extraction
- Candidate information extraction
- AI-powered skill analysis
- Experience evaluation
- Job description matching
- Candidate scoring and recommendations
- Google Sheets integration for storing results
- Email notifications for recruiters

## Technologies Used

- n8n – Workflow Automation
- Ollama / AI Model – Resume Analysis
- PDF Extraction – Resume Text Processing
- Google Sheets – Candidate Data Storage
- Gmail – Email Notifications

## Workflow Process

1. Receive candidate resume.
2. Extract text from the PDF file.
3. Send extracted resume text to the AI model.
4. Analyze candidate skills, experience, and qualifications.
5. Compare the resume with the job description.
6. Generate a structured analysis and matching score.
7. Store candidate results in Google Sheets.
8. Notify the recruiter through email.

## Example AI Analysis

The system can generate:

- Candidate Name
- Email Address
- Technical Skills
- Work Experience
- Education
- Job Match Score
- Strengths
- Skill Gaps
- Hiring Recommendation

## Project Structure

```text
ai-resume-analyzer-automation/
│
├── workflow/
│   └── resume-analyzer-workflow.json
│
├── screenshots/
│   └── workflow-overview.png
│
├── README.md
└── .gitignore
```

## Setup Instructions

1. Install or access n8n.
2. Import the workflow JSON file.
3. Configure the required AI model credentials or local Ollama connection.
4. Connect Google Sheets.
5. Configure Gmail credentials if email notifications are enabled.
6. Test the workflow using sample resumes.
7. Activate the workflow.

## Important Note

This project is designed to assist recruiters with initial resume screening. AI-generated scores and recommendations should not be treated as final hiring decisions. Human review is essential.

## Future Improvements

- Multiple resume processing
- Advanced job description matching
- Candidate ranking dashboard
- Automated interview scheduling
- More detailed recruitment analytics


Created as an AI and workflow automation portfolio project.

**Tools:** n8n | AI | Ollama |
