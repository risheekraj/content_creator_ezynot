# Content Creator AI Agent

An AI-powered content creation automation built with **n8n** that transforms topics into platform-specific social media content, ready for human review.

## 🎯 Objectives
- Automate social media content creation.
- Generate content based on topic, target audience, and tone.
- Organize generated content and track its status.
- Notify reviewers when content is ready.
- Handle empty or missing inputs gracefully.

## ✨ Features
- **Instagram:** Engaging captions with hooks and CTAs.
- **LinkedIn:** Professional and informative posts.
- **Hashtags:** Exactly 10 relevant hashtags.
- **Image Ideas:** Detailed prompts for image generation.
- **Video Scripts:** Approximately one-minute scripts.
- **Google Sheets:** Automated content storage and status tracking.
- **Telegram:** Notifications for human review.
- **AI Image Generation:** Optional image generation using Cloudflare Workers AI and `FLUX.1 Schnell`, with uploads to Google Drive.

## ⚙️ Tech Stack
- n8n – Workflow automation
- Google Gemini – Content generation
- Google Sheets – Data management
- Telegram Bot – Notifications
- Cloudflare Workers AI – Image generation
- FLUX.1 Schnell – Image model
- Google Drive – Image storage

## 🔄 Workflow
1. A new topic is added to Google Sheets.
2. n8n detects the entry and validates the input.
3. Gemini generates platform-specific content.
4. Structured output is processed and saved to Google Sheets.
5. Telegram notifies the reviewer.
6. If enabled, an AI-generated image is uploaded to Google Drive.

## 🧪 Testing
- Test five different topics.
- Compare the same topic in two different tones.
- Test empty-topic handling.
- Verify content generation, storage, notifications, and image generation.

## 🔮 Future Scope
- Reviewer approval and rejection mechanism.
- Support for more social media platforms.
- Scheduled content generation.
- Content analytics and direct publishing.

## 🚀 Getting Started
1. Import the workflow JSON into n8n.
2. Configure your Google Sheets, Gemini, Telegram, Google Drive, and Cloudflare credentials.
3. Connect your Google Sheet.
4. Activate the workflow and add a new topic.

**Note:** API credentials are not included. Configure your own credentials before running the workflow.

## 👨‍💻 Authors

**Risheek Raj**  
**Aadya Muskan**

B.Tech – Computer Science and Engineering  
Purnea College of Engineering, Purnea  
Bihar Engineering University, Patna

---

*Built with n8n, demonstrating AI integration, workflow automation, and automated media generation.*
# content_creator_ezynot
