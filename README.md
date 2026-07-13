# 🤖 AI Job Search Automation using n8n

An AI-powered job search automation built with **n8n**, **OpenAI GPT-5**, **Apify**, and **Google Sheets**.

This workflow automatically searches for part-time jobs in Australia, evaluates each listing against my profile using AI, generates a personalized cover letter, and stores everything in Google Sheets for easy tracking.

---

## 🚀 Features

- ⏰ Runs automatically every morning
- 🔍 Scrapes Indeed job listings using Apify
- 📍 Filters jobs based on location (Werribee, VIC)
- 🤖 Uses GPT-5 to score each job out of 10
- 📝 Generates a customized cover letter for every job
- 📊 Saves job details, AI score, and cover letter into Google Sheets
- 🔄 Prevents duplicate entries by matching job links

---

## 🛠 Tech Stack

- n8n
- OpenAI GPT-5
- Apify Indeed Scraper
- Google Sheets API

---

## 📋 Workflow

```text
Schedule Trigger
        │
        ▼
Apify Indeed Scraper
        │
        ▼
Retrieve Dataset
        │
        ▼
Limit Results
        │
        ├──────────────► GPT-5 Job Scoring
        │                     │
        │                     ▼
        └──────────────► GPT-5 Cover Letter
                              │
                              ▼
                  Google Sheets Database
```

---

## 🤖 AI Job Scoring

Each job is evaluated based on:

- Resume match
- Salary
- Part-time / student suitability
- Location
- Eligibility
- Benefits

The AI returns:

```json
{
  "score": 8,
  "reasoning": "Excellent fit for the candidate..."
}
```

---

## ✍️ AI Cover Letter

For every shortlisted job, GPT generates a customized cover letter based on:

- Job description
- Candidate resume
- Skills
- Experience
- Availability

Example output:

```json
{
  "cover_letter": "Dear Hiring Manager..."
}
```

---

## 📊 Google Sheets Output

The workflow automatically stores:

- Job Title
- Company
- Location
- Salary
- Job Description
- AI Match Score
- Generated Cover Letter
- Job Link
- Status

---

## ⚙️ Configuration

Update the following before running:

- OpenAI API Key
- Apify API Credentials
- Google Sheets Credentials
- Search Query
- Preferred Location
- Google Sheet ID

---

## 📂 Import into n8n

1. Clone this repository.

```bash
git clone https://github.com/<your-username>/n8n-ai-job-search-agent.git
```

2. Open n8n.

3. Import:

```
workflow/job-search-agent.json
```

4. Configure your credentials.

5. Activate the workflow.

---

## 📈 Future Improvements

- Support Seek, LinkedIn and Jora
- AI ranking using multiple criteria
- Email top jobs daily
- One-click application automation
- Resume tailoring
- Interview preparation
- Telegram/Slack notifications
- Duplicate detection across job boards

---

## 📄 License

MIT License

---

## 👨‍💻 Author

Hariprasath Kumar

Master of Data Science
RMIT University
Melbourne, Australia