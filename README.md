# AI Blog Post Researcher & Generator
### From Topic to Published-Ready Article in Under 10 Minutes

> **Built once. Used forever.** — Built by [JeRoy | The Instructional Architect](https://linkedin.com/in/jerryogahroy)

---

## Overview

The AI Blog Post Researcher & Generator is a fully automated end-to-end content pipeline built on n8n. A user submits a topic, a target audience, and a preferred tone of voice through a simple web form. The system handles everything: live web research via Perplexity, structured outline creation, section-by-section writing with real citations, editorial assembly, title generation, Google Drive saving, and Gmail delivery — all without further human involvement.

**Category:** Marketing / Content Creation / SEO
**Platform:** n8n + OpenAI + Claude Sonnet (via OpenRouter) + Perplexity Sonar Pro + Google Drive + Gmail
**AI Models:** GPT-4.1-mini (planning), GPT-4o-mini (title + outline), Claude 3.5 Sonnet (research writing + editing), Perplexity Sonar Pro (live web research)
**Size:** Large (9 functional tasks)
**Version:** v1.0

---

## The Problem

A single professionally written article — with real sources, proper structure, and audience-appropriate tone — takes 4–8 hours to produce manually. For most businesses, this bottleneck means publishing infrequently, relying on generic content, or paying premium rates for every piece.

---

## How It Works

| Step | Node | Action |
|------|------|--------|
| Trigger | n8n Form | User submits: Topic, Target Audience, Tone of Voice |
| Step 1 | Set Variables | Form inputs mapped to `topic`, `targetAudience`, `TOV` |
| Step 2 | Newsletter Expert Agent | GPT-4.1-mini + Perplexity creates structured table of contents |
| Step 3 | Generate Outline | GPT-4o-mini converts ToC to JSON array (max 4 sections) |
| Step 4 | Split Out | Each section becomes a parallel item |
| Step 5 | Research Agent (parallel) | Claude 3.5 Sonnet + Perplexity writes each section with live citations |
| Step 6 | Merge & Aggregate | All section outputs recombined in order |
| Step 7 | Editor Agent | Claude 3.5 Sonnet assembles final article with HTML formatting |
| Step 8 | Create Title | GPT-4o-mini generates compelling headline |
| Step 9A | Save to Google Drive | Named folder created; article saved as Google Doc |
| Step 9B | Send to Gmail | HTML article emailed to configured recipient |

---

## Demo

📹 [Watch the Demo Video](https://drive.google.com/drive/folders/15uxDVtpZNOiKEkX8Adwem0bAle8y0BBn)

---

## Tools Required

| Tool | Purpose | Cost |
|------|---------|------|
| n8n | Workflow automation | Free / $20+/mo |
| OpenAI API | GPT-4.1-mini (planning), GPT-4o-mini (outline + title) | Pay-per-use |
| OpenRouter | Claude 3.5 Sonnet + Perplexity Sonar Pro | Pay-per-use |
| Google Drive (OAuth2) | Create folders, save Google Docs | Free |
| Gmail (OAuth2) | Email finished article | Free |

**Estimated API cost per article:** ~$0.10–$0.50

---

## Setup Requirements

- n8n instance (self-hosted or cloud)
- OpenAI API key with GPT-4.1-mini and GPT-4o-mini access
- OpenRouter API key with Claude 3.5 Sonnet and Perplexity Sonar Pro enabled
- Google Drive OAuth2 credentials — configure target parent folder ID
- Gmail OAuth2 credentials — configure recipient email address

---

## Deployment Time

| Scenario | Time |
|----------|------|
| Without customization | 2–4 hours |
| With customization | 1–3 days |

---

## Value Proposition

| Metric | Value |
|--------|-------|
| Manual blog post time | 5 hours |
| Automated pipeline time | < 10 minutes |
| API cost per article | ~$0.30 |
| Freelance writer cost per article | $50–$300 |
| Monthly savings (8 articles/month) | ~$797.60 |
| Break-even point | 1–2 months |

---

## Sample Output

The system has produced articles like *"AI Tools: Empowering Academic Research and Learning for Nigerian Students"* — 4 structured sections, 9 cited sources with hyperlinks, delivered to Google Drive and Gmail from a single form submission.

---

## Pricing

| Model | Price |
|-------|-------|
| Productized | $800–$1,500 |
| One-Time Project | $2,000–$4,000 |
| Retainer | $300–$600/month |

---

## Known Limitations

- 4-section cap per run (adjustable in Generate Outline node)
- 1,000-word output cap (adjustable in Editor Agent prompt)
- Single recipient email per run
- Perplexity citation quality not editorially verified
- No CMS publishing in v1.0 (WordPress, Ghost, etc.)

---

## Repo Structure

```
ai-blog-post-researcher-generator/
├── workflow/        # n8n JSON workflow file
├── screenshots/     # Workflow screenshots
├── demo/            # Demo video link
└── README.md
```

---

## Version History

| Version | Notes |
|---------|-------|
| v1.0 | Initial release — Form, planning agent, parallel section research, editor, Drive + Gmail delivery |
| v1.1 (planned) | Scheduling trigger, CMS integration, adjustable section count |
| v1.2 (planned) | Multi-recipient email, image generation for thumbnails |

---

*Built by [JeRoy | The Instructional Architect](https://linkedin.com/in/jerryogahroy) — Complex in. Simple out.*