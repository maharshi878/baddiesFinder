# Baddies Finder - Discord Bot Service
## Requirements Document v1.0

---

## 1. PROJECT OVERVIEW

**Baddies Finder** is a Discord bot service that allows users to rate, nominate, search, and celebrate "baddies" - attractive people, celebrities, and generally cool/awesome things. The service enables users to submit images, receive AI-powered baddie scores (0-100), search existing profiles, and compete on gamified leaderboards entirely within Discord.

### Project Metadata

| Field | Value |
|-------|-------|
| **Project Name** | Baddies Finder |
| **Platform** | Discord Bot |
| **Scope** | Single Discord Server (Internal Community Use) |
| **Status** | Requirements Phase |
| **Target Users** | Discord community members |
| **Deployment** | Discord Bot Only (Heroku/Railway/Replit) |
| **Database** | MongoDB |
| **Tone** | Pure meme/chaos energy |

---

## 2. CORE FEATURES & FUNCTIONALITY

### 2.1 Feature Overview

The bot provides five core commands that cover the complete baddie lifecycle:

1. **Rate & Score System** - Submit images and receive baddie scores
2. **Random Recommendations** - Discover random baddies from the database
3. **Search & Browse** - Find existing baddies by name, keyword, or category
4. **Profile Management** - View personal stats, achievements, and rankings
5. **Leaderboard System** - Compete with other community members

---

## 3. DETAILED FEATURES

### 3.1 Rating System (`/rate-baddie`)

**Purpose**: Users submit an image and receive an AI-generated baddie score with commentary.

**Input**:
- Image URL or direct Discord image attachment
- Optional: Custom name/description for the baddie

**Processing**:
- Image is validated and stored (Discord CDN or local cache)
- AI analyzes image and generates:
  - Baddie Score (0-100)
  - Category tags (auto-generated)
  - Funny vibe descriptor (chaos energy commentary)
  
**Output**: Embed card displaying:
```
🔥 BADDIE ALERT 🔥
━━━━━━━━━━━━━━━━━━━
Name: [auto-generated or user-provided]
Score: 87/100 [████████░] 
Vibe: "ABSOLUTE MENACE TO SOCIETY"
Category: main character energy, 10/10 drip
Submitted by: @user
━━━━━━━━━━━━━━━━━━━
+10 points for you!
```

**Points Awarded**: +10 points per submission (added to user stats)

**AI Commentary Examples**:
- "who hurt u with a 23" (low score)
- "YESSS THAT'S THE ONE" (high score)
- "she said 'main character energy' and MEANT IT" (70-85 range)
- "I'm not even gonna be mad if this wins" (85+ range)

---

### 3.2 Random Recommendations (`/random-baddie`)

**Purpose**: Discover a random baddie from the database.

**Command Options**:
- Optional: `category` filter (anime, celeb, main-character, general)
- Optional: `filter` (trending, highest-rated, newest)

**Output**: Full baddie profile card:
```
🎲 RANDOM BADDIE ALERT 🎲
━━━━━━━━━━━━━━━━━━━━━━━━━
📸 [Image display]
Name: [Baddie Name]
Score: 87/100
Category: anime baddie, drip
Vibe: "absolutely unhinged in the best way"
Submitted by: @username on Mar 15
Votes: 23 👍
━━━━━━━━━━━━━━━━━━━━━━━━━
React with 👍 to vote!
```

**Trending Variant** (`/random-baddie filter:trending`):
- Shows baddies from the last 7 days with most votes
- Rotates daily "Baddie of the Day"

---

### 3.3 Search & Browse System

#### Command: `/search <keyword>`
- Full-text search across baddie names and descriptions
- Returns up to 5 matching profiles in a compact list format
- Pagination support for large result sets

#### Command: `/browse <category>`
- Browse baddies by category tag
- Supported categories: anime, celeb, main-character, general, trending
- Shows paginated results with brief profiles

#### Command: `/top-baddies`
- Shows highest-rated baddies (all-time)
- Alternative: `/top-baddies timeframe:weekly` for weekly top 10
- Displays top 10 with scores and voter counts

---

### 3.4 Profile Cards & Data Display

Each baddie profile contains:

| Field | Description |
|-------|-------------|
| **Baddie Name** | User-provided or auto-generated title |
| **Baddie Score** | 0-100 rating with visual progress bar |
| **Category Tags** | Auto-generated tags (anime, celeb, main-character, etc.) |
| **Vibe Descriptor** | AI-generated funny commentary (chaos energy) |
| **Submission Date** | When the baddie was added |
| **Nominator** | Discord username who submitted |
| **Vote Count** | Community votes received |
| **Image** | Embedded image display |

---

### 3.5 User Stats & Profile (`/my-profile`)

**Display**:
```
👤 YOUR BADDIE STATS 👤
━━━━━━━━━━━━━━━━━━━━
All-Time: 420 points 🌟
Weekly: 89 points 📈
Rank: #7 globally

📊 Stats:
  • Nominations: 12
  • Successful Finds: 8
  • Achievements: 5

🏅 Badges Earned:
  ✓ Rising Star (5 noms)
  ✓ Perfectly Calibrated (found 100)
  ✓ Speed Rater (20 rates in 24h)

Next Badge: Baddie Hunter (need 10 noms, have 8)
━━━━━━━━━━━━━━━━━━━
```

---

### 3.6 Leaderboard System (`/leaderboard`)

**Global Leaderboard**:
```
🏆 GLOBAL BADDIE RANKINGS 🏆
━━━━━━━━━━━━━━━━━━━━━━━━
🥇 #1  @user1       2,847 pts
🥈 #2  @user2       2,104 pts
🥉 #3  @user3       1,923 pts
  #4  @user4       1,756 pts
  #5  @user5       1,642 pts
  ...
  #7  @yourname      420 pts ← YOU ARE HERE
━━━━━━━━━━━━━━━━━━━━━━━━
```

**Weekly Leaderboard** (`/leaderboard timeframe:weekly`):
- Resets every Monday
- Points earned this week only
- 1.5x point multiplier for weekly competition

---

## 4. GAMIFICATION SYSTEM

### 4.1 Points Economy

| Action | Points | Notes |
|--------|--------|-------|
| Submit baddie | +10 | Base for each nomination |
| Vote on baddie | +1 | Per upvote received on your submission |
| Reach score 100 | +50 | One-time bonus for perfect rating |
| Reach score 90+ | +5 | Per submission above 90 |
| Weekly top 10 | 1.5x multiplier | Applied to all points earned |

**Weekly Reset**: Every Monday 00:00 UTC, weekly points reset to 0.

---

### 4.2 Badges & Achievements

| Badge | Requirement | Description |
|-------|-------------|-------------|
| 🌟 **Rising Star** | 5 successful nominations | First milestone reached |
| 🔥 **Baddie Hunter** | 10 successful nominations | You've found double-digit baddies |
| 💎 **Perfectly Calibrated** | Find someone rated 100 | Flawless taste detected |
| ⚡ **Speed Rater** | Rate 20 baddies in 24 hours | Speed demon energy |
| 👑 **Hall of Fame** | 50 successful nominations | Legend status achieved |
| 🎯 **Accuracy King** | All submissions average 85+ score | Consistently fire picks |

Badges are displayed on profile and leaderboard.

---

### 4.3 Leaderboard Mechanics

**Global Leaderboard**:
- Persistent all-time ranking
- Updated in real-time after each point-earning action
- Top 25 displayed on command

**Weekly Leaderboard**:
- Separate rankings each week
- Resets Monday morning
- 1.5x multiplier on all points to encourage competition
- Displayed in bot status or via command

**Tied Scores**: When points are equal, sort by most recent achievement.

---

## 5. BOT TONE & VOICE

All bot responses and AI commentary embody **pure meme/chaos energy**.

### Response Style Examples

| Situation | Response |
|-----------|----------|
| Low score (0-30) | "who hurt u with a 23" |
| Mid score (50-70) | "mid but make it fashion" |
| High score (80-95) | "YESSS THAT'S BADDIE MATERIAL" |
| Perfect score (100) | "I'M DECEASED 💀💀💀" |
| Generic comment | "she said 'main character energy' and MEANT IT" |
| Achievement | "PROMOTION ALERT!! 🎉" |
| First-time user | "welcome to the baddie council, bestie" |

### AI Vibe Descriptor Guidelines

Generated by Claude/GPT:
- Funny, irreverent tone
- Reference meme culture
- 1-2 sentences max
- Exaggerate personality traits
- Use emoji liberally

**Examples**:
- "absolute MENACE to society (in a good way)"
- "has main character syndrome and they EARNED it"
- "walked so other girls could run"
- "if looks could kill, THAT would be the murder weapon"

---

## 6. SLASH COMMANDS REFERENCE

All commands use Discord's slash command system (/) for clean interface.

### Command: `/rate-baddie`
**Purpose**: Rate an image as baddie material
**Parameters**:
- `image` [required]: Image URL or attachment
- `name` [optional]: Custom name for this baddie

**Cooldown**: 5 seconds (prevent spam)

**Response**: Score card with points awarded

---

### Command: `/random-baddie`
**Purpose**: Get a random baddie from database
**Parameters**:
- `category` [optional]: Filter by anime/celeb/main-character/general
- `filter` [optional]: trending/highest/newest

**Cooldown**: 10 seconds

**Response**: Full baddie profile card

---

### Command: `/search`
**Purpose**: Find baddies by keyword
**Parameters**:
- `query` [required]: Name, keyword, or category to search
- `page` [optional]: Page number (default: 1)

**Cooldown**: 5 seconds

**Response**: Paginated list of matching profiles

---

### Command: `/top-baddies`
**Purpose**: View highest-rated baddies
**Parameters**:
- `timeframe` [optional]: all-time/weekly (default: all-time)
- `page` [optional]: Page number (default: 1)

**Cooldown**: 10 seconds

**Response**: Ranked list of top 10 baddies

---

### Command: `/my-profile`
**Purpose**: View personal stats and achievements
**Parameters**: None

**Cooldown**: 5 seconds

**Response**: User stats card with badges and rank

---

### Command: `/leaderboard`
**Purpose**: View global rankings
**Parameters**:
- `timeframe` [optional]: all-time/weekly (default: all-time)
- `page` [optional]: Page number (default: 1)

**Cooldown**: 10 seconds

**Response**: Ranked leaderboard of top 25 users

---

### Command: `/baddie-help`
**Purpose**: Display help and command guide
**Parameters**: None

**Response**: Formatted help embed with all commands

---

## 7. DATABASE SCHEMA

### Baddie Profiles Collection (`baddies`)

```javascript
{
  _id: ObjectId,
  imageUrl: String,           // URL to stored image (Discord CDN or cache)
  baddieName: String,         // Display name
  score: Number,              // 0-100 rating
  categories: [String],       // ["anime", "celeb", "main-character"]
  vibeDescription: String,    // AI-generated funny commentary
  nominatorId: String,        // Discord user ID
  nominatorName: String,      // Discord username
  createdAt: DateTime,        // Submission timestamp
  votes: Number,              // Community upvotes
  timesRated: Number,         // How many times this was /rate-baddie'd
  imageHash: String,          // For deduplication (prevent duplicates)
  active: Boolean             // Soft delete flag
}
```

**Indexes**:
- `nominatorId` (for user's nominations)
- `score` (for top-baddie queries)
- `createdAt` (for trending, newest)
- `categories` (for browsing)

---

### User Stats Collection (`users`)

```javascript
{
  _id: ObjectId,
  userId: String,             // Discord user ID (unique)
  userName: String,           // Discord username
  totalPoints: Number,        // All-time cumulative points
  weeklyPoints: Number,       // Current week points (resets Monday)
  nominations: Number,        // Total successful submissions
  votes: Number,              // Total votes received
  badges: [String],           // ["rising-star", "perfectly-calibrated"]
  badgeUnlockedAt: {          // Track when each badge was earned
    "rising-star": DateTime,
    "perfectly-calibrated": DateTime
  },
  globalRank: Number,         // Cached ranking (updated hourly)
  weeklyRank: Number,         // Weekly ranking
  lastActivityAt: DateTime,   // Last command used
  createdAt: DateTime         // Account creation date
}
```

**Indexes**:
- `userId` (unique, primary lookup)
- `totalPoints` (for global leaderboard)
- `weeklyPoints` (for weekly leaderboard)

---

### Weekly Leaderboard Archive (`weeklyArchive`)

```javascript
{
  _id: ObjectId,
  weekStarting: DateTime,     // Monday of that week
  topPlayers: [
    {
      userId: String,
      userName: String,
      weeklyPoints: Number,
      rank: Number
    }
  ],
  archivedAt: DateTime
}
```

---

## 8. DATA FLOW & INTERACTIONS

### Rating a Baddie Flow

1. User uploads image via `/rate-baddie`
2. Bot validates image (size, format)
3. Bot calls AI API (Claude/GPT) with image
4. AI returns: score, categories, vibe description
5. Bot saves baddie profile to MongoDB
6. Bot increments user points (+10)
7. Bot displays score card with emoji reactions
8. User can react with 👍 to vote

### Search & Browse Flow

1. User calls `/search [keyword]` or `/browse [category]`
2. Bot queries MongoDB for matches
3. Bot returns paginated results (5 per page)
4. User can react to pages with ◀️ ▶️ to navigate

### Leaderboard Update Flow

1. After each point-earning action, update user stats
2. Recalculate global rank (can be cached/updated hourly)
3. Weekly leaderboard calculated fresh each Monday
4. Archive previous week's standings

---

## 9. DEPLOYMENT ARCHITECTURE

### Discord Bot Only Setup

```
┌─────────────────────────────────────────┐
│         Discord Bot (discord.js)        │
│  • Slash Commands                       │
│  • Event Handlers                       │
│  • Image Caching                        │
└────────────┬────────────────────────────┘
             │
             ├──────────────────────────────┐
             │                              │
    ┌────────▼──────────┐      ┌──────────▼────┐
    │   MongoDB        │      │  OpenAI/Claude │
    │   (Profiles,     │      │  API           │
    │    User Stats)   │      │  (Commentary)  │
    └──────────────────┘      └────────────────┘
             │
             └──────────────────────────────┐
                                            │
                         ┌──────────────────▼──┐
                         │  Discord CDN        │
                         │  (Image Storage)    │
                         └─────────────────────┘
```

### Hosting Recommendation: **Railway or Heroku**

**Railway**:
- Cost: Pay-as-you-go (~$5-10/month for light usage)
- Deployment: Git push to Railway
- Supports: Node.js, MongoDB, environment variables
- Reliability: 99.9% uptime

**Heroku** (Alternative):
- Cost: $50/month for hobby dyno (free tier deprecated)
- Deployment: Git push to Heroku
- Easy for beginners
- Good for prototyping

**Self-Hosted VPS** (Advanced):
- Cost: $5-15/month (DigitalOcean, Linode)
- More control over resources
- Can run forever without dyno sleep
- Requires SSH knowledge

---

### Environment Variables (`.env` file)

```
# Discord
DISCORD_TOKEN=your_bot_token_here
DISCORD_APPLICATION_ID=your_app_id_here

# Database
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/baddies

# AI
OPENAI_API_KEY=sk-...
# OR for Claude
ANTHROPIC_API_KEY=sk-ant-...

# Deployment
NODE_ENV=production
BOT_PREFIX=/
```

---

## 10. TECHNICAL REQUIREMENTS

### Backend Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Runtime | Node.js | 18+ |
| Discord Framework | discord.js | 14+ |
| Database | MongoDB | Cloud (Atlas) |
| ODM | Mongoose | 7+ |
| AI API | OpenAI/Anthropic | Latest |
| Environment | dotenv | Latest |

### Dependencies (npm packages)

```json
{
  "discord.js": "^14.x",
  "mongoose": "^7.x",
  "openai": "^4.x",
  "@anthropic-ai/sdk": "^0.x",
  "dotenv": "^16.x",
  "axios": "^1.x"
}
```

### Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Command Response Time | <2 seconds |
| Database Query Latency | <500ms |
| Bot Uptime | 99%+ |
| Concurrent Users | 100+ in single server |
| Image Size Limit | 8MB max |
| Message Rate Limit | Respect Discord rate limits (5 req/5sec) |

---

## 11. MODERATION & SAFETY

### Content Filtering

- Reject explicit/NSFW images (optional, depends on crew preference)
- Spam prevention: Cooldown timers on commands
- Rate limiting: Max 10 submissions per user per day
- Image validation: Size, format, MD5 hash check (prevent duplicates)

### User Safety

- No personal data storage beyond Discord ID/username
- Images stored with Discord CDN (auto-delete after 30 days)
- Soft deletes for baddie profiles (keep history)
- Audit logging for admin actions

---

## 12. SUCCESS CRITERIA & ACCEPTANCE

- ✅ All 6 slash commands implemented and tested
- ✅ MongoDB integration working with persistent data
- ✅ Points system calculating correctly
- ✅ Leaderboard updating in real-time
- ✅ AI commentary generating funny, chaos energy responses
- ✅ Bot stable for 24+ hours with 20+ users
- ✅ No errors in Discord logs for test period
- ✅ All slash commands responding in <2 seconds

---

## 13. FUTURE ENHANCEMENTS (Out of Scope for v1)

- Web dashboard for viewing profiles and leaderboards
- Reaction-based voting system (👍👎)
- Custom categories created by users
- Scheduled "Baddie of the Week" announcements
- Export baddie stats as image
- Multi-server support
- Admin commands for moderation
- Baddie trading/gifting between users

---

## 14. PROJECT TIMELINE

| Phase | Duration | Deliverables |
|-------|----------|--------------|
| Setup & Architecture | 1 day | Project structure, DB schema, API setup |
| Core Commands | 3 days | /rate-baddie, /random, /search, /browse |
| User Stats & Gamification | 2 days | /my-profile, /leaderboard, points system |
| AI Integration | 1 day | Vibe descriptions, tone implementation |
| Testing & Refinement | 2 days | Bug fixes, performance tuning |
| Deployment | 1 day | Deploy to Railway/Heroku, go live |
| **Total** | **~10 days** | Full working bot |

---

## 15. DOCUMENT METADATA

- **Version**: 1.0
- **Last Updated**: March 2026
- **Author**: Discord Community
- **Status**: Ready for Development
- **Next Steps**: Code implementation, git repo setup, team assignment

---

**Ready to build? Let's gooooo! 🚀**
