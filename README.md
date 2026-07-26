# Client Finder

Private cold email automation tool with AI-powered personalized emails.

## Features

- **Lead Scraping** — Google Maps, directories, websites
- **Email Finding** — Extract emails from any website
- **AI Email Writing** — Personalized cold emails using Groq/Gemini/OpenRouter
- **Email Sending** — Brevo API with open/click tracking
- **Telegram Alerts** — Get notified of leads and sent emails
- **Inbox Monitoring** — Check for replies via Gmail IMAP
- **Google Maps Search** — Serper API for direct Google Maps data

## Setup

1. Copy `config_template.py` to `config.py`
2. Fill in your API keys in `config.py`
3. Run: `python -m client_finder.main`

## Required API Keys

- **Groq** — Free AI emails (primary)
- **Brevo** — Email sending with tracking
- **Telegram** — Alerts and chatbot
- **Serper** — Google Maps search (optional)

## Menu Options

1. Scrape — Find businesses and send emails
2. Dork — Search engines for business emails
3. Quick Dork — Fast email search
4. Website List — Process websites from file
5. Google Maps — Search via Serper API
