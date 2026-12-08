# SkillRadar: From Job Postings to a Weekly Learning Plan

An n8n workflow that reads real job postings, compares them with a CV, and sends a weekly learning plan.

![Flow screenshot](flow-screenshot.png)

## What it does
1. **Trigger:** a weekly schedule pulls remote jobs from the Remotive API, or I paste job postings into an n8n form.
2. **AI analysis:** Gemini returns the most common skills, 3 skill gaps with a mini-syllabus and a project idea, and one weekly task. A code step validates the JSON and recounts every skill in the job texts.
3. **Action:** skills are saved to a Notion database with a Status (Learning / In progress / Completed / Watching), and a formatted email report is sent via Gmail SMTP.

## Tools
n8n (Docker), Google Gemini API, Notion, Gmail SMTP, Remotive API.

## Setup
1. Import `skill-analyzer.json` into n8n.
2. Create credentials: Gemini (Header Auth with name `x-goog-api-key`), Notion, and SMTP.
3. Create a Notion database called Skills with: Skill (title), Frequency (number), Category, Priority, Status (select), Why it matters, Syllabus, Project idea, Resources (text), Date added (date).
4. Replace the placeholder email addresses in the Send Weekly Report node.

The CV inside the workflow is fictional.
