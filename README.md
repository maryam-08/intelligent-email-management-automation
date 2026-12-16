Intelligent Email Management Automation

1. Project Overview

Intelligent Email Management Automation is an AI-powered email assistant developed using n8n and Google Gemini.

The project aims to simplify email management for students and teachers by automatically analyzing incoming emails, classifying them, identifying their priority, organizing the inbox, and preparing replies when necessary.

It also generates a daily email digest summarizing important messages.

2. Objectives

Automatically classify incoming emails.

Identify email priority: Urgent, Normal, or Low.

Extract important information and generate summaries.

Detect emails that require a response.

Generate reply drafts using AI.

Require human approval before sending replies.

Organize emails using Gmail labels.

Record email information and actions in Google Sheets.

Generate and send a daily summary of important emails.

3. Technologies Used

Technology

Purpose

n8n

Workflow automation

Google Gemini

AI classification and summarization

Gmail

Email management

Google Sheets

Email logging and data storage

GitHub

Project version control and documentation

4. System Architecture

The project consists of two independent but connected workflows.

Workflow 01: Intelligent Email Assistant

File: 01-intelligent-email-assistant-public.json

This workflow processes incoming emails automatically.

Main steps:

Email Trigger: Detects new incoming Gmail messages.

Email Extraction: Extracts sender, subject, body, date, and attachment information.

AI Classification: Google Gemini analyzes the email.

Structured Output: The AI returns:

Category: Exam, Admin, Internship, Newsletter, Spam, or Other.

Priority: Urgent, Normal, or Low.

Whether a reply is needed.

Summary and reason.

Email Routing: The workflow routes messages according to their category.

Gmail Organization: Applies the appropriate Gmail label.

Archiving: Newsletters and spam are archived.

Google Sheets Logging: Stores email details and actions.

Reply Generation: Generates a draft reply when a response is required.

Human Approval: A person must approve the reply before it can be sent.

Important: Emails are not automatically sent as replies without human approval.

Workflow 02: Daily Email Digest

File: 02-daily-email-digest-public.json

This workflow generates a daily summary of important emails.

Main steps:

Schedule Trigger: Runs every day at 8:00 AM.

Google Sheets Retrieval: Reads the email log.

Date Filtering: Selects emails received the previous day.

Data Preparation: Combines the selected emails into one input.

AI Summarization: Google Gemini generates a concise summary.

Digest Delivery: Sends the daily digest to Gmail.

The digest highlights urgent emails, important updates, deadlines, and possible actions.

5. Email Classification

The system uses the following categories:

Category

Description

Exam

Examination schedules and academic updates

Admin

Administrative requests and announcements

Internship

Internship and professional opportunities

Newsletter

Newsletters and subscriptions

Spam

Unwanted or suspicious messages

Other

Messages that do not fit the other categories

Priority levels:

Urgent: Requires immediate attention.

Normal: Important but not immediate.

Low: Can be handled later.

6. Installation and Configuration

Requirements

An n8n account or self-hosted n8n instance.

A Google account with Gmail.

A Google Sheets spreadsheet.

A Google Gemini API key.

Setup Instructions

Clone or download this GitHub repository.

Open n8n.

Import both workflow JSON files.

Configure your own Gmail credentials.

Configure your Google Gemini API credentials.

Create a Google Sheets spreadsheet with the following columns:

Date | Sender | Subject | Category | Priority | Action Taken

Select your spreadsheet and sheet in the Google Sheets nodes.

Recreate the required Gmail labels:

AI/Exam

AI/Admin

AI/Internship

AI/Newsletter

AI/Spam

AI/Other

Reconfigure the label IDs in the corresponding Gmail nodes.

Replace placeholder email addresses and spreadsheet IDs with your own values.

Test both workflows before activating them.

Note: The exported workflows do not contain personal credentials. Each user must connect their own accounts and configure their own Gmail labels.

7. Testing

The system can be tested using different types of emails:

Examination schedule update.

Administrative request.

Internship offer.

Newsletter.

Spam message.

Email with an attachment.

Email requiring a reply.

Expected results include correct classification, priority assignment, Gmail labeling, Google Sheets logging, reply draft generation, and human approval.

The daily digest can be tested by executing the second workflow manually after adding test emails to the spreadsheet.

8. Project Structure

intelligent-email-management-automation/
│
├── README.md
│
├── 01-intelligent-email-assistant-public.json
│
└── 02-daily-email-digest-public.json

9. Security and Human Control

Credentials and API keys are not included in the exported workflows.

Users must configure their own accounts.

AI-generated replies remain drafts until approved by a human.

Email content is treated as untrusted input during AI classification.

10. Conclusion

This project demonstrates how Artificial Intelligence and workflow automation can improve email management in an academic environment.

By combining automated classification, intelligent summarization, inbox organization, human-approved replies, and daily reporting, the system reduces manual email processing and helps users focus on important messages.

Project: Intelligent Email Management Automation
Course: Advanced AI
Tools: n8n, Google Gemini, Gmail, Google Sheets
:::writing{variant="standard" id="59381"}
## 11. Screenshots

### Workflow 01 – Intelligent Email Assistant
![Email Assistant Workflow](screenshots/01-email-assistant-workflow.png)

### AI Email Classification
![AI Classification](screenshots/02-ai-classification.png)

### Gmail Organization
![Gmail Organization](screenshots/03-gmail-organization.png)

### Google Sheets Email Log
![Google Sheets Log](screenshots/04-google-sheets-log.png)

### Human Approval and Reply Draft
![Human Approval](screenshots/05-human-approval.png)

### Workflow 02 – Daily Email Digest
![Daily Email Digest Workflow](screenshots/06-daily-email-digest-workflow.png)
:::

