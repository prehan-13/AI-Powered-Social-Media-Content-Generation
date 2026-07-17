# 🚀 AI Social Media Content Automation

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google)
![LinkedIn](https://img.shields.io/badge/LinkedIn-Automation-0A66C2?style=for-the-badge&logo=linkedin)
![Freepik](https://img.shields.io/badge/Freepik-AI%20Image-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

> An AI-powered n8n workflow that converts news articles into professional LinkedIn posts, generates AI images, and automatically publishes complete posts to LinkedIn.

---

# 📖 Overview

Creating consistent, high-quality LinkedIn content is time-consuming. Professionals often spend hours reading articles, writing posts, designing visuals, and publishing content manually.

This workflow automates the entire process.

Whenever a new article link is added to Google Sheets, the workflow automatically:

- Reads the article
- Summarizes it using Google Gemini
- Creates a professional LinkedIn post
- Generates an AI image prompt
- Creates an image using Freepik AI
- Publishes everything directly to LinkedIn

No manual writing.

No manual designing.

No manual posting.

---

# ✨ Features

- 📰 Automatic article summarization
- 🤖 AI-powered LinkedIn content generation
- 🎨 AI image generation
- 💼 Professional LinkedIn formatting
- ⚡ Fully automated publishing
- 📊 Google Sheets integration
- 🔄 Trigger-based workflow
- 🚀 End-to-end AI content pipeline

---

# 🏗 Workflow Architecture

```
Google Sheets Trigger
          │
          ▼
Summarize Article (Gemini)
          │
          ▼
Generate LinkedIn Post
          │
          ▼
Generate Image Prompt
          │
          ▼
Freepik Image Generation
          │
          ▼
Wait for Image Generation
          │
          ▼
Check Generation Status
          │
          ▼
Download Image
          │
          ▼
Publish to LinkedIn
```

---

# ⚙ Workflow Breakdown

## Step 1 — Google Sheets Trigger

The workflow starts automatically whenever a new article URL is added to a Google Sheet.

---

## Step 2 — AI Article Summarization

Google Gemini reads the article and produces a concise summary highlighting the key insights.

---

## Step 3 — LinkedIn Post Generation

Using the summary, Gemini creates a professional LinkedIn post with:

- Industry insights
- Professional tone
- Call-to-action
- Engagement-focused writing

---

## Step 4 — Image Prompt Generation

A second Gemini prompt creates a descriptive image prompt optimized for AI image generation.

---

## Step 5 — AI Image Generation

The workflow sends the prompt to Freepik AI through its REST API to generate a custom image.

---

## Step 6 — Wait for Processing

Since image generation is asynchronous, the workflow waits before checking generation status.

---

## Step 7 — Download Generated Image

The completed image is downloaded automatically.

---

## Step 8 — Publish to LinkedIn

The workflow publishes:

- Generated LinkedIn post
- Generated AI image

directly to LinkedIn.

---

# 🛠 Tech Stack

| Component | Technology |
|------------|------------|
| Workflow Automation | n8n |
| LLM | Google Gemini |
| Image Generation | Freepik AI API |
| Data Source | Google Sheets |
| Social Platform | LinkedIn |
| REST APIs | HTTP Request |

---

# 📂 Repository Structure

```
AI-Social-Media-Content-Automation/

├── images/
│      └── workflow.png
│
├── workflow/
│      └── ai-social-media-content-automation.json
│
├── README.md
├── LICENSE
├── .gitignore
└── .env.example
```

---

# 📷 Workflow

<p align="center">
<img src="images/workflow.png" width="100%">
</p>

---

# 🚀 Getting Started

## Requirements

- n8n
- Google Gemini API
- Google Sheets
- LinkedIn OAuth
- Freepik API Key

---

## Installation

1. Clone this repository.

2. Import the workflow into n8n.

3. Configure your credentials.

4. Update the Google Sheet ID.

5. Replace the API keys.

6. Activate the workflow.

---

# 🔐 Configuration

Configure the following credentials before running the workflow.

| Service | Required |
|----------|----------|
| Google Gemini | ✅ |
| Google Sheets | ✅ |
| LinkedIn OAuth | ✅ |
| Freepik API | ✅ |

---

# 🔒 Security

Sensitive information has been removed before publishing.

The repository does **not** include:

- API Keys
- OAuth Tokens
- Personal Email Addresses
- Google Sheet IDs
- LinkedIn IDs
- Credential IDs
- Workflow Metadata

---

# 💡 Why This Project?

This project demonstrates practical experience with:

- AI Workflow Automation
- Prompt Engineering
- LLM Orchestration
- REST API Integration
- AI Image Generation
- Social Media Automation
- Event-based Automation
- Content Generation Pipelines

---

# 🔮 Future Improvements

- Twitter/X publishing
- Instagram integration
- Facebook integration
- Buffer scheduling
- Canva integration
- Multi-image carousel generation
- Brand-specific writing styles
- Approval workflow
- Hashtag optimization
- Analytics dashboard

---

# 🤝 Contributing

Contributions are welcome.

Feel free to fork this repository and submit pull requests.

---

# 📄 License

MIT License

---

# 👨‍💻 Author

**Prehan Shah**

Engineering Student • AI • LLMs • Workflow Automation • Agentic AI

⭐ If you found this project useful, consider starring the repository.