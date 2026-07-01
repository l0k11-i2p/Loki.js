A TypeScript-powered Discord operations bot.

# ⚡ Loki.js

A modular Discord operations bot built with TypeScript, Discord.js, scheduled jobs, public data sources, and option

Loki.js helps teams organize information, track opportunities, automate daily intelligence feeds, create temporary workspaces, and route useful content into the right Discord channels.

It was originally built for CTF operations, but its architecture is modular: server owners can enable, disable, or customize features for their own community.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Discord.js](https://img.shields.io/badge/Discord.js-v14-5865F2?logo=discord&logoColor=white)
![Mistral AI](https://img.shields.io/badge/AI-Mistral-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## Why Loki.js?

Most Discord servers become messy: useful links disappear, CTF notes get buried, news is scattered, and temporary project discussions never get organized.

Loki.js turns Discord into a lightweight team operating system.

It can be adapted for:

- CTF and cybersecurity teams
- Coding communities
- Student clubs
- AI study groups
- Freelance teams
- Startup/project teams
- Research communities
- Personal knowledge servers

## Core Modules

Loki is designed as a modular system. Server owners can use only the features they need.

| Module | Purpose |
|---|---|
| Smart Drop Zone | Routes links, ideas, screenshots, and notes into the right channel |
| CTF Operations | Tracks CTFs, creates temporary workspaces, stores writeups |
| Intelligence Feeds | Posts AI, cybersecurity, tools, and market news digests |
| Server Setup | Creates organized categories, onboarding, and channel structure |
| Team Knowledge Base | Preserves tools, resources, reports, notes, and useful links |
| Optional Radio | Creates persistent study or music voice stations |

## Use Cases

### CTF / Cybersecurity Teams
- Daily CTF radar
- Private temporary CTF rooms
- CTF writeup workflow
- Cybersecurity advisories and CVE updates
- Recon tools and payload resource sharing

### Student or Tech Communities
- AI news digests
- Coding resources
- Study notes
- Event tracking
- Project idea routing

### Freelance or Startup Teams
- Lead collection
- Client idea channels
- Portfolio feedback
- Research/news digests
- Central inbox for links and tasks


## 🌟 Key Features

### 🏢 Server Management
- `/setup preview / apply` — Automatically scaffolds categories and channels without duplication.
- `/server inbox-apply` — Creates an intelligent inbox (`📥 START HERE`) and drops zone layout.
- `/server onboarding-apply` — Sets up the onboarding layout, permissions, and pins your team guide.

### 🏁 CTF Workspaces
- `/ctf create name:<string>` — Creates a CTF category with standard channels and pins a template.
- `/ctf start name:<string> teammate:<user>` — Creates a temporary private workspace that auto-deletes on expiry.
- `/ctf archive name:<string>` — Archives a CTF category securely.
- `/ctf status` — Lists all active temporary workspaces and their expiry times.

### 📡 Daily CTF Radar
- Automatically fetches upcoming CTF events from [CTFtime](https://ctftime.org) and [Unstop](https://unstop.com/hackathons).
- Posts a daily curated report every morning (Configurable via `/ctf radar-config`).
- Tracks online vs. offline status, prize pools, and team eligibility.
- Uses optional Mistral AI integration to intelligently parse unstructured HTML event pages.

### 📰 Daily Intelligence Digest
- Delivers automated daily news updates to `#ai-news`, `#cyber-news`, and `#tools-resources`.
- Pulls from CISA Alerts, The Hacker News, Hugging Face, ProjectDiscovery, and more.
- Mistral AI formats and scores news based on priority and relevance.

### 📻 24/7 Team Radio
- Integrated 24/7 radio streaming using `@discordjs/voice`.
- Supports dual streams (e.g., Lofi and Pop) running simultaneously in different voice channels.
- Configurable via `/radio setup` and controlled with `/radio start`, `stop`, and `restart`.

---

## 🚀 Quick Setup Instructions

### Prerequisites
- [Node.js](https://nodejs.org/) v16.14.0 or higher
- A Discord Application and Bot Token from the [Discord Developer Portal](https://discord.com/developers/applications)
- **Message Content Intent** enabled in your bot settings.
- Bot invited to your server with `Administrator` permissions.
- **FFmpeg** installed (Required for the 24/7 Radio feature). Included for Windows; for Linux, use `sudo apt install ffmpeg`.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ctf-team-bot.git
   cd ctf-team-bot
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your environment variables:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and fill in your `DISCORD_TOKEN`, `CLIENT_ID`, and `GUILD_ID`.
   *(Optional: Add `MISTRAL_API_KEY` to enable AI-powered news summaries and CTF parsing).*

4. Register the slash commands with Discord:
   ```bash
   npm run deploy-commands
   ```

5. Start the bot:
   ```bash
   # Development (auto-reloads on changes)
   npm run dev

   # Production
   npm run build
   npm start
   ```

---

## 🛠 Advanced Features

### 📡 Daily CTF Radar Policy
The radar respects public data sources and fetches responsibly with polite delays. Prize information is only shown when explicitly verifiable. Mistral AI is strictly instructed to format structured JSON data and never hallucinate event details. Data is stored safely using atomic writes in `data/ctf-radar.json`.

### 📰 Intelligence Digest AI Usage
Mistral AI formats and filters news strictly based on factual data. Outputs are structured JSON with `title`, `summary`, `whyItMatters`, and `priority`.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/ctf-team-bot/issues).

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License
Distributed under the MIT License. See `LICENSE` for more information.
