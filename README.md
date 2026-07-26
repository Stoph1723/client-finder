# Client Finder

![Client Finder Showcase](screenshot.png)

Free cold email automation tool with AI-powered personalized emails. Scrapes businesses, finds real emails, writes personalized cold emails, and sends them with tracking.

**100% free to use.** All APIs have free tiers — no credit card required.

**Created by Mustapha Elasri** — [GitHub](https://github.com/Stoph1723)

---

## What It Does

1. **Finds businesses** — scrapes Google Maps, directories, and websites
2. **Extracts real emails** — filters out junk, validates MX records
3. **Writes personalized emails** — AI writes a unique email for each business
4. **Sends with tracking** — opens, clicks, replies tracked automatically
5. **Alerts you on Telegram** — get notified when leads are found and emails sent

---

## Features

### Lead Scraping
- Google Maps scraping via Serper API (2,500 free searches)
- Business type filtering (excludes bars, casinos, adult content, etc.)
- Max 200 businesses per run

### Email Finding
- Extracts emails from any website
- Crawls 64+ contact paths (/contact, /about, /team, etc.)
- Decodes obfuscated emails (HTML entities, CSS rgb(), JavaScript arrays)
- WordPress REST API extraction
- MX record validation before sending
- Filters out junk: noreply, postmaster, placeholder emails, antispam services

### AI Email Writing
- **Groq** (recommended) — free, fast, no rate limits
- **Gemini** — 1,500 free requests/day
- **OpenRouter** — 50 free requests/day (fallback)
- Auto-detects website language (French, Spanish, German, etc.)
- Writes emails in the business's language
- Signature adapts to language (Best → Cordialement → Saludos, etc.)

### Email Sending
- **Brevo API** — 300 free emails/day
- Open tracking, click tracking
- MX record validation prevents bounces
- Configurable delay between emails

### Telegram Alerts
- Real-time notifications when emails are sent
- Lead summary with business details
- Create bot via @BotFather (free)

### Google Maps Search
- Direct Google Maps data via Serper API
- Name, address, phone, website, rating, reviews
- City and category suggestions
- 26 built-in business categories

---

## Menu Options

```
╔══════════════════════════════════════╗
║        CLIENT FINDER v1.0            ║
╠══════════════════════════════════════╣
║  1. Scrape    — Find + email leads   ║
║  2. Dork      — Search engine emails ║
║  3. Quick Dork — Fast email search   ║
║  4. Website List — Process file      ║
║  5. Google Maps — Serper API search  ║
╚══════════════════════════════════════╝
```

### 1. Scrape
Scrapes Google Maps for businesses, finds emails, writes AI emails, sends them.
- Choose business type (restaurant, gym, dentist, etc.)
- Choose location (city, country)
- Choose language
- Set max businesses and emails

### 2. Dork
Searches 7 search engines for business emails:
- Google (via Google Translate proxy)
- Brave, Ecosia, Startpage, Yandex, DuckDuckGo
- Direct website crawling

### 3. Quick Dork
One-command email search — type + location, done.

### 4. Website List
Process a file of website URLs:
```
www.example1.com
www.example2.com
```

### 5. Google Maps
Direct Google Maps search via Serper API:
- Type a category (restaurants, gyms, dentists)
- Type a city (New York, London, Paris)
- Get business data with emails

---

## Setup

### 1. Clone or Download

```bash
git clone https://github.com/your-username/client-finder.git
cd client-finder
```

### 2. Install Dependencies

```bash
pip install requests dnspython langdetect
```

### 3. Configure

```bash
cp config_template.py config.py
```

Edit `config.py` with your API keys (see below).

### 4. Run

```bash
python -m client_finder.main
```

Or use the batch file (Windows):
```bash
run.bat
```

---

## API Keys (All Free)

### Required

| Service | What For | Free Tier | Sign Up |
|---------|----------|-----------|---------|
| **Groq** | AI email writing | Unlimited | [console.groq.com](https://console.groq.com) |
| **Brevo** | Email sending + tracking | 300 emails/day | [app.brevo.com](https://app.brevo.com/account/keys/api) |
| **Telegram** | Alerts (optional) | Unlimited | [@BotFather](https://t.me/BotFather) |

### Optional

| Service | What For | Free Tier | Sign Up |
|---------|----------|-----------|---------|
| **Serper** | Google Maps search | 2,500 searches | [serper.dev](https://serper.dev) |
| **Gemini** | Alternative AI | 1,500 req/day | [aistudio.google.com](https://aistudio.google.com/apikey) |
| **OpenRouter** | Fallback AI | 50 req/day | [openrouter.ai](https://openrouter.ai) |

---

## Proxy Setup (Optional)

If your network blocks search engines, use Cloudflare WARP:

1. Install WARP: [1.1.1.1](https://1.1.1.1/)
2. The tool auto-detects WARP and routes requests through it
3. No configuration needed — just install and run

For custom proxies, edit `config.py`:
```python
PROXY_URL = "socks5://127.0.0.1:9050"  # Your proxy
```

---

## Configuration Reference

### Essential Settings

```python
# Your info (appears in emails)
SENDER_NAME = "Your Name"
SENDER_EMAIL = "you@yourdomain.com"  # Must be verified in Brevo
SENDER_PORTFOLIO = "See my work: https://yoursite.com"

# AI provider
AI_PROVIDER = "groq"  # or "gemini" or "openrouter"
AI_MODEL = "llama-3.3-70b-versatile"

# Limits
MAX_BUSINESSES = 200
MAX_EMAILS_TO_SEND = 200
DELAY_BETWEEN_EMAILS = 2  # seconds
```

### Your Services

Edit the services listed in cold emails:

```python
MY_SERVICES = [
    "Lead scraping bots — find new customers",
    "Email finders — extract emails from websites",
    "Telegram bots — customer support, notifications",
    "WhatsApp bots — auto-reply, order tracking",
    # Add your own services here
]
```

### Business Filtering

```python
# Auto-excluded business types
EXCLUDE_TYPES = [
    "bar", "nightclub", "casino", "adult",
    "funeral", "prison", "vape shop", ...
]
```

---

## How Emails Work

1. Tool finds a business (e.g., "Golden Dragon Restaurant" — 4.6 stars, 892 reviews)
2. AI reads the business type, rating, and description
3. AI picks 4 relevant services and writes a personalized email
4. Email is sent via Brevo with open/click tracking
5. You get a Telegram notification

### Example Email

```
Subject: Quick question about your business

Hi Golden Dragon Restaurant team,

I found your website business and wanted to reach out.

I'm a Python developer specializing in automation bots. I can build:

- WhatsApp bots — auto-reply, order tracking, support
- Email finders — extract emails from any website
- Facebook Messenger bots — auto-reply, customer support
- Email bots — auto-reply, email parsing, bulk sender

I work fast and deliver clean, working code.

Interested? Just reply to this email.

Best,
Your Name
See what I've built: https://yoursite.com
```

---

## File Structure

```
client-finder/
├── main.py           # Main entry point + menu
├── ai_writer.py      # AI email generation (Groq/Gemini/OpenRouter)
├── sender.py         # Brevo email sending + tracking
├── dorker.py         # Search engine email finding (7 engines)
├── emails.py         # Website email extraction
├── serper.py         # Google Maps via Serper API
├── scraper.py        # Google Maps scraping
├── tracker.py        # Email open/click tracking
├── inbox.py          # Gmail IMAP reply monitoring
├── notifier.py       # Telegram notifications
├── chatbot.py        # Telegram AI chatbot
├── reply_bot.py      # Telegram reply bot
├── config.py         # Your private config (gitignored)
├── config_template.py # Template with empty keys
└── run.bat           # Windows launcher
```

---

## Troubleshooting

### "No API key set"
→ Edit `config.py` and add your API keys

### "ImportError: cannot import name 'mark_sent'"
→ Delete `__pycache__` folder and try again

### Emails going to spam
→ Verify your domain in Brevo
→ Add SPF/DKIM records
→ Warm up your sending address

### Search engines blocked
→ Install Cloudflare WARP (free)
→ Tool auto-routes through WARP

### AI emails not personalized
→ Make sure you have a Groq API key (free)
→ Check `AI_PROVIDER = "groq"` in config.py

---

## License

**Created by Mustapha Elasri** — [GitHub](https://github.com/Stoph1723)

Free to use for personal and commercial purposes.
**You may NOT sell this software or claim it as your own.**
You may modify it for your own use but must keep this credit.
No warranty. Use responsibly.
