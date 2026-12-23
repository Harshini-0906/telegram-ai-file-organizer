# telegram-ai-file-organizer
# AI-Powered Telegram File Organizer

## Project Overview

The AI-Powered Telegram File Organizer is an intelligent file management automation built using **n8n, Telegram, Google Gemini, and Google Drive**.

It allows users to send PDF files directly through Telegram. The automation extracts the document content, uses AI to identify its category, and automatically organizes the file into the appropriate Google Drive location.

The user also receives a confirmation message through Telegram.

## Features

- **Telegram File Upload:** Users can send PDF documents directly through a Telegram bot.
- **PDF Content Extraction:** Automatically extracts text from uploaded PDF documents.
- **AI-Based Classification:** Uses Google Gemini to analyze document content and identify its category.
- **Automatic File Organization:** Routes files into five categories:
  - Academic
  - Financial
  - Personal
  - Work
  - Others
- **Google Drive Integration:** Uploads files to the appropriate Google Drive destination.
- **Telegram Notifications:** Sends a confirmation message after processing.

## Workflow Architecture

1. **File Reception:** Telegram Trigger receives the user's document.
2. **File Download:** Downloads the uploaded file from Telegram.
3. **Content Extraction:** Extracts text from the PDF.
4. **AI Classification:** Google Gemini analyzes the content and determines its category.
5. **Data Processing:** JavaScript prepares the file data for uploading.
6. **Category Routing:** A Switch node directs the file to the appropriate category.
7. **Google Drive Upload:** Uploads the document to its corresponding destination.
8. **Confirmation:** Sends a Telegram message to notify the user.

## Technologies Used

- n8n – Workflow Automation
- Telegram Bot API – File Reception and Notifications
- Google Gemini – AI-Based Document Classification
- Google Drive – File Storage
- JavaScript – Data Processing
- JSON – Workflow Export and Import

## Project Structure

```text
telegram-ai-file-organizer/
│
├── 01_Telegram_AI_File_Organizer.json
│
├── screenshots/
│   └── telegram-file-organizer.png
│
└── README.md
```

## Setup Instructions

1. Download the workflow JSON file from this repository.
2. Import it into your n8n instance.
3. Configure your Telegram Bot credentials.
4. Configure your Google Gemini credentials.
5. Connect your Google Drive account.
6. Configure the destination folders in Google Drive.
7. Verify the category routing rules.
8. Activate the workflow and send a test PDF through Telegram.

## Requirements

- n8n account or self-hosted n8n instance.
- Telegram bot.
- Google Gemini API access.
- Google Drive account.

**Note:** Configure your own credentials and Google Drive destinations before executing the workflow.

## Project Objective

The objective of this project is to simplify document management through AI-powered automation, reducing manual effort involved in identifying, categorizing, and organizing files.

---

**Built using n8n, Google Gemini, Telegram, and Google Drive.**
