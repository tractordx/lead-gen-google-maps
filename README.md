# Lead Generation Using Google Maps

An n8n workflow that generates business leads by scraping contact information from Google Maps via the Serper API. Users describe what they're looking for in chat, and the agent extracts structured lead data directly into Google Sheets.

## Features

- Chat-based interface — just say "real estate agents in London"
- Supports latitude/longitude coordinates for precise location targeting
- Pagination support for larger result sets
- Extracts: Name, Address, Phone, Website, Rating, Opening Hours
- Appends each lead as a new row in Google Sheets

## Workflow Overview

```
User Chat → AI Agent (GPT-4o-mini)
  → Serper Maps API (Google Maps search)
  → Code Node (parse JSON results)
  → Google Sheets (append leads)
```

## Tech Stack

| Component | Service |
|-----------|---------|
| Workflow Engine | n8n |
| LLM / Agent | OpenAI GPT-4o-mini |
| Maps Search | Serper Maps API (google.serper.dev/maps) |
| Output | Google Sheets |

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- Serper API account (serper.dev)
- Google Sheet to store leads

### Required Credentials in n8n

| Credential | Used For |
|------------|----------|
| OpenAI API Key | GPT-4o-mini agent |
| Serper API Key | Google Maps queries |
| Google Sheets OAuth2 | Saving lead data |

### Google Sheet Output Format

| Name | Address | Phone | Website | Rating | Opening Hours |
|------|---------|-------|---------|--------|---------------|
| ABC Realty | 123 High St, London | +44... | https://... | 4.5 | Mon-Fri 9-5 |

### Import & Run

1. Import `Lead Generation Using Google Maps.json` into n8n
2. Add all required credentials
3. Update the Google Sheets node with your sheet ID
4. Activate the workflow — the chat interface goes live
5. Start a chat: `"Find dentists in New York"` or `"gyms near lat:51.5 lon:-0.1"`
