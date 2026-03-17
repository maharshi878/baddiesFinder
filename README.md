# 🔥 Baddies Finder — Discord Bot

AI-powered baddie rating bot with multi-factor scoring, selfie verification, and gamified leaderboards. Built in Python with discord.py.

## Features

- **Multi-Factor Rating** — AI rates on Face, Fashion, Rizz, Vibe, and Aura (0-100 each)
- **Selfie Verification** — AI rejects memes, anime, landscapes — only real pics allowed
- **Multi-Image Support** — Upload 1-4 pics per rating for better analysis
- **Gamification** — Points, badges, weekly/global leaderboards
- **Meme Energy** — AI commentary is pure chaos
- **SQLite Database** — Local, fast, zero-cost, no external DB needed
- **OpenRouter AI** — Use any model (Gemini, Claude, GPT, Llama, etc.)

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.10+ |
| Discord | discord.py 2.3+ |
| Database | SQLite (built-in) |
| AI | OpenRouter API (aiohttp) |
| Config | python-dotenv |

## Slash Commands

| Command | Description |
|---------|-------------|
| `/rate-baddie` | Upload 1-4 pics, get multi-factor AI rating |
| `/random-baddie` | Discover a random baddie from the database |
| `/search` | Find baddies by name, keyword, or tag |
| `/top-baddies` | View highest-rated baddies (all-time or weekly) |
| `/my-profile` | View your stats, rank, and badges |
| `/leaderboard` | Global and weekly rankings |
| `/baddie-help` | Full command guide |

## Setup (15 minutes)

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd baddies-finder
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Create Discord Bot

1. Go to https://discord.com/developers/applications
2. Click **New Application** → name it "Baddies Finder"
3. Go to **Bot** → copy the token
4. Enable **Message Content Intent** under Privileged Gateway Intents
5. Go to **OAuth2 → URL Generator**
6. Scopes: `bot`, `applications.commands`
7. Permissions: `Send Messages`, `Embed Links`, `Use Slash Commands`
8. Open the generated URL to invite the bot to your server

### 3. Get OpenRouter API Key

1. Go to https://openrouter.ai
2. Sign up and get an API key
3. Add credits (or use free models like `google/gemini-2.0-flash-001`)

### 4. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your keys:

```
DISCORD_TOKEN=your_bot_token
DISCORD_APPLICATION_ID=your_app_id
DISCORD_GUILD_ID=your_server_id
OPENROUTER_API_KEY=your_openrouter_key
AI_MODEL=google/gemini-2.0-flash-001
COOLDOWN_MINUTES=5
MAX_IMAGES_PER_RATING=4
MAX_SUBMISSIONS_PER_DAY=10
```

### 5. Run the Bot

```bash
python src/bot.py
```

The bot will automatically:
- Create the SQLite database on first run
- Sync slash commands to your server
- Start the weekly reset scheduler

## Scoring System

| Category | What It Measures |
|----------|-----------------|
| 😍 Face | Features, symmetry, expressions |
| 👗 Fashion | Outfit, drip, accessories |
| 😏 Rizz | Charisma, confidence, pose |
| ✨ Vibe | Overall energy, aesthetic |
| 💫 Aura | X-factor, star quality |

## Points & Badges

| Action | Points |
|--------|--------|
| Submit baddie | +10 |
| Score 90+ | +5 bonus |
| Perfect 100 | +50 bonus |
| Vote received | +1 |
| Weekly top 10 | 1.5x multiplier |

| Badge | Requirement |
|-------|-------------|
| 🌟 Rising Star | 5 nominations |
| 🔥 Baddie Hunter | 10 nominations |
| 💎 Perfectly Calibrated | Find a 100 |
| 👑 Hall of Fame | 50 nominations |
| 🎯 Accuracy King | Avg score 85+ |

## Project Structure

```
baddies-finder/
├── requirements.txt
├── .env.example
├── .gitignore
├── baddies.db              # Auto-created on first run
└── src/
    ├── __init__.py
    ├── bot.py               # Entry point
    ├── database.py          # SQLite schema & queries
    ├── ai.py                # OpenRouter integration
    ├── commands/
    │   ├── __init__.py
    │   ├── rate_baddie.py    # /rate-baddie
    │   ├── random_baddie.py  # /random-baddie
    │   ├── search.py         # /search
    │   ├── top_baddies.py    # /top-baddies
    │   ├── my_profile.py     # /my-profile
    │   ├── leaderboard.py    # /leaderboard
    │   └── help.py           # /baddie-help
    └── utils/
        ├── __init__.py
        └── embeds.py         # Discord embed builders
```

## Changing AI Model

Edit `AI_MODEL` in `.env` to use any OpenRouter model:

```
AI_MODEL=google/gemini-2.0-flash-001    # Default (fast + cheap/free)
AI_MODEL=anthropic/claude-sonnet-4       # Smarter ratings
AI_MODEL=openai/gpt-4o                    # GPT-4o
AI_MODEL=meta-llama/llama-3-70b          # Open source
```

See https://openrouter.ai/models for all available models.
