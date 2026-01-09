# True-Crime-Content-Factory

A faceless YouTube automation system that produces daily 12-minute true crime videos using n8n orchestration + AI video generation APIs. Zero Adobe software required.

## Overview

True-Crime-Content-Factory automates the complete video production pipeline from case details input to YouTube publication through API integrations with AI services. The system leverages ChatGPT for script generation, Google Cloud Text-to-Speech for voiceover, InVideo AI for video rendering, and YouTube Data API for publishing—all orchestrated through an 18-node n8n workflow.

**Project Type:** API & Automation System
**Status:** Initial Setup Complete
**Version:** 0.1.0
**Monthly Cost:** $29.30 (within $30 budget)

## Features

### MVP (Phase 1)

**F1: Automated Script Generation**
- ChatGPT API generates 2,000-2,500 word scripts from Google Sheet case details
- Includes retention hooks, scene descriptions, YouTube-safe language
- <2 minutes generation time

**F2: AI Voiceover Synthesis**
- Google Cloud Text-to-Speech converts script to professional male narrator MP3
- 10-14 minutes duration, 24kHz quality
- Natural pacing (150 words/minute)

**F3: AI Video Production**
- InVideo AI renders 1080p MP4 with motion graphics and stock footage
- 12 minutes duration, <500MB file size
- 10-15 minute rendering time

**F4: Automated YouTube Upload**
- YouTube API uploads video with SEO-optimized metadata
- Scheduled publish at 6:00 AM EST daily
- Auto-generated title/description/tags

**F5: Google Sheets Input Management**
- Centralized database for case details (19 columns)
- n8n polls daily at midnight, processes new rows
- Status tracking: Pending → Processing → Awaiting Review → Approved → Published

**F6: Manual Review Gate**
- 100% human approval required before publishing (months 1-3)
- Email notification when video ready for review
- 4.5-hour review window with quality checklist

### Planned (Phase 2)

**F7: Automated Thumbnail Generation**
- Canva API or Bannerbear integration (month 4+)
- Template-based design automation
- Still requires manual review before publish

**F8: SEO Optimization**
- Google Trends API integration for trending case selection
- Keyword research automation
- Metadata optimization based on search volume

**F9: YouTube Shorts Automation**
- Extract 60-90 sec clips from long-form videos
- Automated posting for discovery
- Cross-promotion strategy

**F10: Content Calendar Batching**
- Notion or Airtable integration for planning
- Queue management for 30-day buffer
- Analytics-driven case selection

**F11: Analytics Dashboard**
- Custom dashboard for YouTube metrics
- Track views, CTR, AVD, subscriber growth
- Performance insights per sub-niche

## Tech Stack

- **Workflow Orchestration:** n8n (Self-Hosted, Docker) - $0/month
- **Script Generation:** ChatGPT API (GPT-4o-mini) - $2.50/month
- **Voiceover:** Google Cloud Text-to-Speech (Journey voice, male) - $1.80/month
- **Video Rendering:** InVideo AI (Plus Plan) - $25.00/month
- **Publishing:** YouTube Data API v3 - $0/month
- **Data Management:** Google Sheets API v4 - $0/month

See [TECH-STACK.md](../ultrathink-docs/True-Crime-Content-Factory/TECH-STACK.md) for detailed rationale and budget decision (Google Cloud TTS vs. ElevenLabs).

## Architecture

The system implements an event-driven workflow architecture using n8n as the central orchestrator. The 18-node workflow processes one video per day through a fully automated pipeline: Google Sheets read → ChatGPT script generation → Google Cloud TTS voiceover → InVideo AI video rendering → Manual review gate (Node 18) → YouTube upload → Scheduled publish. Total processing time: 25-30 minutes automated + 15-20 minutes manual review.

See [ARCHITECTURE-v1.0.md](../ultrathink-docs/True-Crime-Content-Factory/ARCHITECTURE-v1.0.md) for complete architecture documentation.

## Getting Started

### Prerequisites

- Docker Desktop (for n8n self-hosted container)
- Node.js 18+ (for helper scripts)
- API Accounts:
  - OpenAI (ChatGPT API key)
  - Google Cloud Platform (Text-to-Speech API + Service Account)
  - InVideo AI Plus Plan subscription ($25/month)
  - YouTube (Channel + OAuth 2.0 credentials)
  - Google Sheets (Service Account JSON)

### Installation

```bash
# Clone the repository
git clone git@github.com-personal:cobautista/True-Crime-Content-Factory.git
cd True-Crime-Content-Factory

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys and credentials

# Start n8n container (requires Docker Desktop running)
cd ~/n8n-SelfHosted  # Navigate to n8n-SelfHosted project
docker-compose up -d

# Verify n8n is running
open http://localhost:5678

# Import n8n workflow
# 1. Open n8n at http://localhost:5678
# 2. Go to Workflows → Import from File
# 3. Select workflows/daily-video-production.json
# 4. Configure credentials for all API nodes
```

### Configuration

Required environment variables:

```bash
# OpenAI Configuration
OPENAI_API_KEY=sk-...

# Google Cloud Configuration
GOOGLE_CLOUD_TTS_SERVICE_ACCOUNT=/path/to/service-account.json

# InVideo AI Configuration
INVIDEO_API_KEY=your_invideo_api_key

# YouTube Configuration
YOUTUBE_OAUTH_REFRESH_TOKEN=your_refresh_token
YOUTUBE_CHANNEL_ID=your_channel_id

# Google Sheets Configuration
GOOGLE_SHEETS_SERVICE_ACCOUNT=/path/to/service-account.json
GOOGLE_SHEETS_SPREADSHEET_ID=your_spreadsheet_id

# Email Notifications (for manual review alerts)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
REVIEW_EMAIL=your_review_email@gmail.com
```

See [DEPLOYMENT-GUIDE.md](../ultrathink-docs/True-Crime-Content-Factory/DEPLOYMENT-GUIDE.md) for complete setup instructions.

## Project Structure

```
True-Crime-Content-Factory/
├── workflows/
│   └── daily-video-production.json   # 18-node n8n workflow
├── scripts/
│   ├── setup-google-sheets.js        # Initialize Google Sheets template
│   └── verify-api-credentials.js     # Test all API connections
├── templates/
│   └── google-sheets-template.csv    # Template for case input (19 columns)
├── docs/
│   └── api-setup-guide.md            # Step-by-step API configuration
├── .github/
│   └── workflows/
│       └── backup-n8n.yml            # Weekly n8n workflow backup
├── .env.example                       # Environment variables template
├── .gitignore
└── README.md
```

## Documentation

All project documentation is stored in `../ultrathink-docs/True-Crime-Content-Factory/`:

- **PRD-v1.0.md** - Product Requirements Document (10,000+ words)
- **ARCHITECTURE-v1.0.md** - System Architecture (18-node workflow specification)
- **TECH-STACK.md** - Technology choices and budget rationale
- **PROJECT-DECISIONS.md** - User-approved decisions (narrator voice, content warnings, etc.)
- **DEPLOYMENT-GUIDE.md** - Production deployment instructions
- **NEXT-STEPS.md** - Your first development tasks
- **diagrams/** - Visual documentation (Excalidraw prompts)
  - USER-FLOW-DIAGRAM-PROMPT.md
  - ARCHITECTURE-DIAGRAM-PROMPT.md
  - DATABASE-SCHEMA-DIAGRAM-PROMPT.md

## Development

### Setting Up n8n Workflow

1. **Import workflow:**
   ```bash
   # In n8n UI: Workflows → Import from File
   # Select: workflows/daily-video-production.json
   ```

2. **Configure credentials:**
   - OpenAI (ChatGPT API)
   - Google Cloud TTS (Service Account JSON)
   - InVideo AI (Bearer Token)
   - YouTube (OAuth 2.0 Refresh Token)
   - Google Sheets (Service Account JSON)

3. **Test each node:**
   - Execute workflow manually with test data
   - Verify each API integration works
   - Check error handlers trigger correctly

### Running Tests

```bash
# Test API credentials
node scripts/verify-api-credentials.js

# Test Google Sheets connection
node scripts/setup-google-sheets.js

# Test n8n workflow execution
# Manual execution via n8n UI with test case
```

### Workflow Monitoring

- **n8n Execution Logs:** http://localhost:5678/executions
- **Success Rate Target:** >95%
- **Average Processing Time:** <30 minutes
- **Manual Review Time:** 15-20 minutes

## Deployment

See [DEPLOYMENT-GUIDE.md](../ultrathink-docs/True-Crime-Content-Factory/DEPLOYMENT-GUIDE.md) for complete deployment instructions.

**Quick Start:**
1. ✅ Complete n8n-SelfHosted project setup (Docker + n8n running)
2. ✅ Create YouTube channel and verify
3. ✅ Obtain all API keys (ChatGPT, Google Cloud TTS, InVideo AI, YouTube, Google Sheets)
4. ✅ Subscribe to InVideo AI Plus ($25/month)
5. ✅ Enable Google Cloud TTS API (billing account required)
6. ✅ Create Google Sheets template (19 columns with validation)
7. ✅ Import n8n workflow and configure credentials
8. ✅ Test workflow with sample case
9. ✅ Enable daily schedule trigger (12:00 AM EST)

## Next Steps

See [NEXT-STEPS.md](../ultrathink-docs/True-Crime-Content-Factory/NEXT-STEPS.md) for your prioritized development tasks.

**Immediate Actions:**
1. Complete n8n-SelfHosted infrastructure setup (critical dependency)
2. Create YouTube channel + obtain API credentials
3. Set up Google Cloud Platform + enable Text-to-Speech API
4. Subscribe to InVideo AI Plus plan
5. Create Google Sheets template from CSV template
6. Import n8n workflow + configure all credentials
7. Test workflow with first true crime case
8. Enable daily schedule + monitor first production run

## Contributing

This is a personal automation project. For issues or questions, refer to the documentation library.

## License

Proprietary - Personal Project

## Contact

Project maintained by Cob (cobautista GitHub account)

---

**Generated by UltraThink Project Initialization** - 2026-01-09
