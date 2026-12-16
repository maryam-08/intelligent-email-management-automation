# Intelligent Email Management Automation

## 1. Project Overview

**Intelligent Email Management Automation** is an AI-powered email assistant developed using n8n and Google Gemini.

The project aims to simplify email management for students and teachers by automatically analyzing incoming emails, classifying them, identifying their priority, organizing the inbox, and preparing replies when necessary.

It also generates a daily email digest summarizing important messages.

## 2. Objectives

- Automatically classify incoming emails.
- Identify email priority: Urgent, Normal, or Low.
- Extract important information and generate summaries.
- Detect emails that require a response.
- Generate reply drafts using AI.
- Require human approval before sending replies.
- Organize emails using Gmail labels.
- Record email information and actions in Google Sheets.
- Generate and send a daily summary of important emails.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI classification and summarization |
| Gmail | Email management |
| Google Sheets | Email logging and data storage |
| GitHub | Project version control and documentation |

## 4. System Architecture

The project consists of two independent but connected workflows.

### Workflow 01: Intelligent Email Assistant

File: `01-intelligent-email-assistant-public.json`

This workflow processes incoming emails automatically.

**Main steps:**

1. **Email Trigger:** Detects new incoming Gmail messages.
2. **Email Extraction:** Extracts sender, subject, body, date, and attachment information.
3. **AI Classification:** Google Gemini analyzes the email.
4. **Structured Output:** The AI returns:
   - Category: Exam, Admin, Internship, Newsletter, Spam, or Other.
   - Priority: Urgent, Normal, or Low.
   - Whether a reply is needed.
   - Summary and reason.
5. **Email Routing:** The workflow routes messages according to their category.
6. **Gmail Organization:** Applies the appropriate Gmail label.
7. **Archiving:** Newsletters and spam are archived.
8. **Google Sheets Logging:** Stores email details and actions.
9. **Reply Generation:** Generates a draft reply when a response is required.
10. **Human Approval:** A person must approve the reply before it can be sent.

**Important:** Emails are not automatically sent as replies without human approval.

### Workflow 02: Daily Email Digest

File: `02-daily-email-digest-public.json`

This workflow generates a daily summary of important emails.

**Main steps:**

1. **Schedule Trigger:** Runs every day at 8:00 AM.
2. **Google Sheets Retrieval:** Reads the email log.
3. **Date Filtering:** Selects emails received the previous day.
4. **Data Preparation:** Combines the selected emails into one input.
5. **AI Summarization:** Google Gemini generates a concise summary.
6. **Digest Delivery:** Sends the daily digest to Gmail.

The digest highlights urgent emails, important updates, deadlines, and possible actions.

## 5. Email Classification

The system uses the following categories:

| Category | Description |
|---|---|
| Exam | Examination schedules and academic updates |
| Admin | Administrative requests and announcements |
| Internship | Internship and professional opportunities |
| Newsletter | Newsletters and subscriptions |
| Spam | Unwanted or suspicious messages |
| Other | Messages that do not fit the other categories |

Priority levels:


