# 🗺️ LocalPulse AI — Hyperlocal Commerce Intelligence Platform

> **Empowering UK small businesses to compete digitally using nothing but WhatsApp — powered by Claude AI**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Claude](https://img.shields.io/badge/AI-Claude%20by%20Anthropic-blue)](https://anthropic.com)
[![Self-Hosted](https://img.shields.io/badge/Deployment-Self--Hosted-green)](https://coolify.io)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🌍 The Problem

Over **5.5 million small businesses** in the UK have no meaningful digital presence. They cannot afford developers, don't have time to manage social media, and are being left behind as commerce moves online.

Meanwhile, **97% of UK adults** use their phones daily — and most are already on WhatsApp.

**The gap: small businesses need a digital presence, but the barrier to entry is too high.**

---

## 💡 The Solution

**LocalPulse AI** is an open-source hyperlocal commerce platform that lets any business — a corner shop, a restaurant, a market stall — publish real-time offers to a live map by simply **sending a WhatsApp message**.

No app. No website. No technical knowledge. Just WhatsApp.

Customers open LocalPulse, see what's on offer within walking distance, and discover businesses they never knew existed.

```
Store Owner sends:
"OFFER: Fresh sourdough 20% off. Valid today until 6pm. 14 Baker Street, London."

→ LocalPulse AI processes the message
→ Extracts the offer, address, and expiry automatically
→ Pins it live on the map within seconds
→ Nearby customers discover it instantly
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    BUSINESS LAYER                        │
│   WhatsApp Message → Evolution API → n8n Processor      │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                   INTELLIGENCE LAYER                     │
│   Claude AI (Anthropic) — extracts, validates,          │
│   enriches, and categorises offer data                  │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                     DATA LAYER                          │
│   Supabase (PostgreSQL + Realtime + PostGIS)            │
│   Stores offers, locations, businesses, analytics       │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                   CUSTOMER LAYER                        │
│   Next.js Web App — Live Map — Nearby Offers Feed       │
└─────────────────────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                    VOICE AI LAYER                       │
│   Vapi.ai + Claude — Inbound & Outbound calling agents  │
│   Customers call in — Stores get reminder calls         │
└─────────────────────────────────────────────────────────┘
```

---

## ✨ Key Features

### For Businesses
- 📱 **WhatsApp-first** — post offers by sending a message, nothing else required
- 🤖 **AI-powered parsing** — Claude extracts offer details automatically, no formatting required
- 📞 **Voice agent** — receives automated reminder calls before offers expire
- 📊 **Analytics** — see how many customers viewed and engaged with each offer
- 🆓 **Always free** to list offers

### For Customers
- 🗺️ **Live map** — see all active offers within walking or driving distance
- 🔔 **Real-time updates** — new offers appear instantly, expired ones disappear automatically
- 📍 **Location-aware** — automatically shows what's closest to you
- 🔍 **Smart search** — find offers by category, distance, or keyword
- 📱 **Mobile-first** — works perfectly on any smartphone browser

### For Developers
- 🔓 **Fully open source** — MIT licensed, deploy your own instance
- 🏠 **Self-hosted** — runs entirely on your own VPS via Coolify
- 🔌 **API-first** — every feature is accessible via REST API
- 🧩 **Modular** — swap out any component with your preferred tool
- 📚 **Well documented** — full guides for setup, customisation, and contribution

---

## 🤖 AI Agent System

LocalPulse uses **5 specialised Claude AI agents**, each with a distinct role:

| Agent | Role | Trigger |
|-------|------|---------|
| **OfferParser** | Extracts structured data from natural language WhatsApp messages | New WhatsApp message received |
| **LocationResolver** | Converts address mentions to precise GPS coordinates | Offer created |
| **ExpiryManager** | Monitors offer validity and triggers renewals | Scheduled every hour |
| **CustomerAgent** | Answers inbound calls about nearby offers | Customer phone call |
| **OutreachAgent** | Calls businesses proactively before offers expire | 2 hours before expiry |

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| AI Brain | Claude (Anthropic) | Best-in-class reasoning and instruction following |
| Backend | Supabase (PostgreSQL + PostGIS) | Realtime + geospatial queries built in |
| Automation | n8n | Visual workflow builder, self-hostable |
| WhatsApp | Evolution API | Open-source WhatsApp Business API bridge |
| Voice | Vapi.ai | Production-grade AI calling infrastructure |
| Frontend | Next.js 14 | Fast, SEO-friendly, App Router |
| Maps | Mapbox GL JS | Smooth, customisable map rendering |
| Hosting | Coolify (self-hosted) | Full infrastructure control on any VPS |
| Auth | Supabase Auth | Built-in, secure, supports social login |

---

## 🚀 Getting Started

### Prerequisites
- A VPS (minimum 2GB RAM) — Hostinger, DigitalOcean, Hetzner all work
- [Coolify](https://coolify.io) installed on your VPS
- A WhatsApp Business number
- An [Anthropic API key](https://console.anthropic.com)

### One-Click Deploy via Coolify

1. Log into your Coolify dashboard
2. Go to **New Project → New Resource → Docker Compose**
3. Paste the contents of `docker-compose.yml` from this repo
4. Set your environment variables (see `.env.example`)
5. Click **Deploy**

### Manual Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/local-ai-commerce
cd local-ai-commerce

# Copy environment variables
cp .env.example .env

# Fill in your API keys in .env
# ANTHROPIC_API_KEY=your_key_here
# SUPABASE_URL=your_supabase_url
# SUPABASE_ANON_KEY=your_anon_key
# EVOLUTION_API_KEY=your_evolution_key

# Install dependencies
npm install

# Run database migrations
npm run db:migrate

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the map.

---

## 📁 Project Structure

```
local-ai-commerce/
├── agents/                  # Claude AI agent definitions
│   ├── offer-parser.js      # Parses WhatsApp messages
│   ├── location-resolver.js # Converts addresses to coordinates
│   ├── expiry-manager.js    # Manages offer lifecycle
│   ├── customer-agent.js    # Handles inbound customer calls
│   └── outreach-agent.js    # Handles outbound store calls
├── app/                     # Next.js 14 App Router
│   ├── map/                 # Live offers map
│   ├── api/                 # API routes
│   └── dashboard/           # Business analytics dashboard
├── n8n/                     # n8n workflow exports
│   ├── whatsapp-processor.json
│   └── offer-lifecycle.json
├── supabase/                # Database schema and migrations
│   ├── migrations/
│   └── seed.sql
├── docker-compose.yml       # Full stack deployment
└── docs/                    # Full documentation
```

---

## 🗄️ Database Schema

```sql
-- Businesses table
CREATE TABLE businesses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  whatsapp_number TEXT UNIQUE NOT NULL,
  location GEOGRAPHY(POINT, 4326),
  address TEXT,
  category TEXT,
  verified BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Offers table  
CREATE TABLE offers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES businesses(id),
  raw_message TEXT NOT NULL,        -- original WhatsApp message
  title TEXT NOT NULL,              -- AI extracted title
  description TEXT,                 -- AI extracted description
  discount_percent INTEGER,         -- AI extracted discount
  location GEOGRAPHY(POINT, 4326),  -- geocoded location
  expires_at TIMESTAMPTZ,           -- AI extracted expiry
  is_active BOOLEAN DEFAULT true,
  views INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for fast geospatial queries
CREATE INDEX offers_location_idx ON offers USING GIST (location);
```

---

## 🧪 How the AI Parsing Works

A business sends this WhatsApp message:
```
hey got fresh mangoes today only £1 for 6 
come before 5 shop is on green lane n13
```

Claude parses this into:
```json
{
  "title": "Fresh Mangoes Special",
  "description": "6 fresh mangoes for £1",
  "price_offer": "£1 for 6",
  "address": "Green Lane, N13",
  "expires_at": "today at 17:00",
  "category": "groceries",
  "confidence": 0.94
}
```

No structured format required from the business owner. Natural language works.

---

## 📊 Roadmap

- [x] WhatsApp offer ingestion via Evolution API
- [x] Claude AI offer parsing
- [x] Live map with PostGIS geospatial queries
- [x] Offer expiry management
- [ ] Inbound voice agent (customers call for offers)
- [ ] Outbound voice agent (store renewal calls)
- [ ] Business analytics dashboard
- [ ] Multi-language support (Arabic, Urdu, Somali — UK communities)
- [ ] Mobile app (React Native)
- [ ] Offer image support via WhatsApp media
- [ ] Business verification system
- [ ] Community moderation tools

---

## 🤝 Contributing

Contributions are what make open source thrive. Any contribution you make is **genuinely appreciated**.

1. Fork the repo
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📖 Documentation

Full documentation is available at [docs.localpulse.ai](https://docs.localpulse.ai) *(coming soon)*

- [Architecture Deep Dive](docs/architecture.md)
- [AI Agent Design](docs/agents.md)
- [API Reference](docs/api.md)
- [Deployment Guide](docs/deployment.md)
- [Contributing Guide](CONTRIBUTING.md)

---

## 👤 Author

**A Haque**
- AI/ML Engineer | MSc Data Science
- Member, Royal Statistical Society
- 🐙 GitHub: [@zaid3](https://github.com/zaid3)
- 📧 Email: [ahaque@atomicmail.io](mailto:ahaque@atomicmail.io)
- ✍️ Writing: [hackernoon.com/u/ahaque](https://hackernoon.com/u/ahaque)

---

## 📄 Licence

This project is licensed under the **MIT Licence** — see the [LICENSE](LICENSE) file for details.

You are free to use, modify, and distribute this project for any purpose, including commercial use.

---

## ⭐ Support the Project

If LocalPulse AI has been useful or interesting to you, please consider:
- ⭐ **Starring this repository** — it helps others find the project
- 🐛 **Reporting bugs** — open an issue
- 💡 **Suggesting features** — open a discussion
- 🤝 **Contributing code** — PRs are always welcome
- 📣 **Sharing it** — tell others who might benefit

---

> *"The best technology is the kind that disappears — where the user just does what they've always done, and the magic happens invisibly."*
>
> Built with ❤️ by A Haque in London, UK.
