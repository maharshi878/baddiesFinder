# Baddies Finder - Discord Bot Service
## Requirements Document v1.1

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

## 3.2A 5-Minute Cooldown System

**Why the cooldown?**
- Prevents spam/abuse
- Respects free Gemini API limits (60 req/min is plenty)
- Makes gameplay fun ("let the AI cook")
- Keeps costs at $0

**How it works**:
1. User runs `/rate-baddie` or another generation command
2. Bot checks Firestore: `user.lastGenerationAt`
3. If `NOW - lastGenerationAt < 5 minutes` → Show cooldown message
4. If `NOW - lastGenerationAt >= 5 minutes` → Generate new score

**Cooldown Messages** (meme energy):
- "the AI is napping rn, check back in 5" ⏳
- "bestie ur moving too fast 💨 wait 5 mins"
- "gabagool my dude, let the algorithm rest"
- "the vibes aren't ready yet" ✨
- "did u just try to break the simulation?? slow down lmao"

**Stored in Firestore**:
```javascript
{
  userId: "123456",
  lastGenerationAt: DateTime.now(),
  // Calculate: NOW - lastGenerationAt > 5 mins? Proceed : Wait
}
```

**Commands affected by cooldown**:
- `/rate-baddie` (generates new score)
- Any future AI-powered features

**Bypass**: None (keep it fair for everyone)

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

## 7. DATABASE SCHEMA (Firebase Firestore)

### Baddie Profiles Collection (`baddies`)

```javascript
// Document structure in Firestore
{
  _id: "baddie_unique_id",        // Auto-generated by Firestore
  imageUrl: "gs://bucket/image.jpg", // Cloud Storage reference
  baddieName: String,              // Display name
  score: Number,                   // 0-100 rating
  categories: Array,               // ["anime", "celeb", "main-character"]
  vibeDescription: String,         // AI-generated funny commentary
  nominatorId: String,             // Discord user ID
  nominatorName: String,           // Discord username
  createdAt: Timestamp,            // Submission timestamp
  votes: Number,                   // Community upvotes
  timesRated: Number,              // Rating count
  imageHash: String,               // For deduplication
  active: Boolean                  // Soft delete flag
}
```

**Firestore Indexes** (auto-created):
- `nominatorId` (for user's nominations)
- `score` (for top-baddie queries)
- `createdAt` (for trending, newest)
- `categories` (for browsing)

---

### User Stats Collection (`users`)

```javascript
// Document structure in Firestore
{
  userId: "discord_user_id",      // Unique document ID (Discord user ID)
  userName: String,                // Discord username
  totalPoints: Number,             // All-time cumulative points
  weeklyPoints: Number,            // Current week points (resets Monday)
  nominations: Number,             // Total successful submissions
  votes: Number,                   // Total votes received
  badges: Array,                   // ["rising-star", "perfectly-calibrated"]
  badgeUnlockedAt: {              // Track when each badge was earned
    "rising-star": Timestamp,
    "perfectly-calibrated": Timestamp
  },
  globalRank: Number,              // Cached ranking (updated hourly)
  weeklyRank: Number,              // Weekly ranking
  lastGenerationAt: Timestamp,     // Last time AI generated (5min cooldown)
  lastActivityAt: Timestamp,       // Last command used
  createdAt: Timestamp             // Account creation date
}
```

**Firestore Indexes** (auto-created):
- `userId` (unique, primary lookup)
- `totalPoints` (for global leaderboard)
- `weeklyPoints` (for weekly leaderboard)

---

### Weekly Leaderboard Archive Collection (`weeklyArchive`)

```javascript
// Document structure in Firestore
{
  weekStarting: Timestamp,         // Monday of that week
  topPlayers: Array,               // [
                                   //   { userId, userName, weeklyPoints, rank }
                                   // ]
  archivedAt: Timestamp            // When archived
}
```

---

### Firebase Storage (Images)

```
gs://your-project-bucket/
├── baddies/
│   ├── baddie_id_1.jpg
│   ├── baddie_id_2.jpg
│   └── baddie_id_3.jpg
```

**Image Lifecycle**:
- User uploads via `/rate-baddie`
- Bot stores in Firebase Cloud Storage
- URL stored in Firestore baddie document
- Auto-deletes after 30 days (optional cleanup job)

---

### Why Firebase Firestore?

✅ **No schema migration** - Flexible document structure  
✅ **Real-time updates** - Changes sync instantly  
✅ **Easy queries** - Search, filter, sort built-in  
✅ **Scales automatically** - Free tier covers 10,000+ users  
✅ **Offline support** - Can work with cached data  
✅ **Cloud Storage included** - Store images natively  
✅ **Security rules** - Protect user data easily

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

### Discord Bot + Firebase Stack (FREE FOREVER)

```
┌──────────────────────────────────────────┐
│    Discord Bot (Replit)                  │
│    • Node.js + discord.js                │
│    • Slash Commands                      │
│    • Event Handlers                      │
│    • $0/month, always-on                 │
└────────────┬─────────────────────────────┘
             │
      ┌──────┴──────────────────┐
      │                         │
  ┌───▼──────────────┐   ┌─────▼──────────────┐
  │  Firebase        │   │  Google Gemini     │
  │  • Firestore DB  │   │  AI Studio         │
  │  • Cloud Storage │   │  (Image Analysis)  │
  │  • Images        │   │  5min Cooldown     │
  │  • $0/month      │   │  • $0/month        │
  └──────────────────┘   └────────────────────┘
```

### Hosting: **Replit (Free Forever)**

**Replit**:
- Cost: **$0/month** (free tier always-on)
- Deployment: Connect GitHub repo, auto-deploy on push
- Features: 1GB RAM, unlimited projects, environment variables
- Reliability: 99%+ uptime
- Perfect for: Discord bots
- Why: Always-on free tier, no credit card needed, dead simple

**Alternative Free Hosting**:
- **Firebase Cloud Functions** ($0): Serverless, but cold starts (1-2s lag)
- **Glitch** ($0): Similar to Replit, slightly slower
- **Heroku** ($50+): Now paid, not recommended

### Database: **Firebase Firestore (Free Forever)**

**Firestore Free Tier**:
- **50K reads/day** (you'll use <1%)
- **20K writes/day** (you'll use <1%)
- **1GB storage** (room for 1M+ baddie profiles)
- **5GB Cloud Storage** for images
- Auto-scales, zero management

**Why Firebase**:
- ✅ No setup required (managed service)
- ✅ Real-time updates
- ✅ Built-in authentication (future-proof)
- ✅ Image storage included
- ✅ Easy to query (search, filter, sort)

### AI Commentary: **Google Gemini API (Free Forever)**

**Gemini API Studio**:
- Cost: **$0/month** (no credit card needed)
- Rate limit: **60 requests/minute** (plenty)
- Capabilities: Image analysis, text generation, multimodal
- Setup: 2 minutes (get API key, add to `.env`)

**5-Minute Cooldown System**:
- Users can generate/rate once per 5 minutes max
- Prevents spam, respects free API limits
- Cooldown tracked in Firestore (`lastGenerationAt`)
- Meme responses: "the AI is napping rn, check back in 5" ⏳

### Cost Breakdown (Actual)

| Service | Free Tier | Your Usage | Cost |
|---------|-----------|-----------|------|
| **Replit** | Always-on | 24/7 bot | $0 |
| **Firebase Firestore** | 50K reads/day | ~100 reads/day | $0 |
| **Firebase Storage** | 5GB/month | ~10 images/month | $0 |
| **Gemini API** | 60 req/min | ~100/day (5min cooldown) | $0 |
| **Discord Bot Token** | Free | ∞ | $0 |
| **GitHub** | Free tier | Code repo | $0 |
| **TOTAL MONTHLY** | | | **$0** 🎉 |

### Scaling (Still Free!)

As your community grows:
- **1,000 users**: Still under free limits
- **10,000 users**: Still under free limits  
- **100,000 users**: Might hit Firebase free tier limits
  - Solution: Firebase paid tier (~$50/month) or migrate
- **At scale**: This setup can grow 100x before needing paid tier

---

### Environment Variables (`.env` file)

```
# Discord
DISCORD_TOKEN=your_bot_token_here
DISCORD_APPLICATION_ID=your_app_id_here

# Firebase (from Firebase console)
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_PRIVATE_KEY=your_private_key
FIREBASE_CLIENT_EMAIL=your_client_email

# AI
GEMINI_API_KEY=your_gemini_api_key_here

# Deployment
NODE_ENV=production
BOT_PREFIX=/
```

---

## 10. TECHNICAL REQUIREMENTS

### Backend Stack

| Component | Technology | Version | Cost |
|-----------|-----------|---------|------|
| Runtime | Node.js | 18+ | Free |
| Discord Framework | discord.js | 14+ | Free |
| Database | Firebase Firestore | Latest | Free tier |
| Image Storage | Firebase Cloud Storage | Latest | Free tier |
| AI API | Google Gemini | Latest | Free tier |
| Environment | dotenv | Latest | Free |

### Dependencies (npm packages)

```json
{
  "discord.js": "^14.x",
  "firebase": "^10.x",
  "@google/generative-ai": "^0.x",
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

## 16. QUICK START GUIDE (FREE FOREVER STACK)

### Prerequisites
- GitHub account (free)
- Replit account (free)
- Discord bot token (free)
- Google account (free)
- Firebase account (free)

### Setup Steps (30 minutes total)

#### Step 1: Discord Bot Token (5 min)
1. Go to https://discord.com/developers/applications
2. Click "New Application"
3. Name it "Baddies Finder"
4. Go to "Bot" → "Add Bot"
5. Copy token to safe location
6. Enable "Message Content Intent" under Privileged Gateway Intents
7. Go to OAuth2 → URL Generator
8. Select scopes: `bot`
9. Select permissions: `applications.commands`, `send_messages`, `embed_links`
10. Copy generated URL, open in browser, invite bot to your server

#### Step 2: Firebase Setup (10 min)
1. Go to https://console.firebase.google.com
2. Click "Create Project"
3. Name it "baddies-finder"
4. Disable Google Analytics (optional)
5. Go to "Firestore Database" → "Create Database"
6. Start in test mode (temporary, secure later)
7. Go to "Storage" → "Get Started"
8. Go to "Project Settings" → "Service Accounts"
9. Click "Generate Private Key" (JSON)
10. Save this file securely (contains credentials)

#### Step 3: Gemini API Key (2 min)
1. Go to https://aistudio.google.com/app/apikey
2. Click "Create API Key"
3. Copy the key

#### Step 4: Replit Deployment (10 min)
1. Create GitHub repo with bot code (see Development section)
2. Go to https://replit.com
3. Click "Import from GitHub"
4. Paste your repo URL
5. Add `.env` file in Replit with all secrets:
   ```
   DISCORD_TOKEN=xxx
   DISCORD_APPLICATION_ID=xxx
   FIREBASE_PROJECT_ID=xxx
   FIREBASE_PRIVATE_KEY=xxx
   FIREBASE_CLIENT_EMAIL=xxx
   GEMINI_API_KEY=xxx
   ```
6. Click "Run"
7. Bot goes live! 🎉

#### Step 5: Secure Firebase (5 min)
1. Go to Firestore → Rules
2. Update rules from test mode to production:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
3. Save

### Total Cost
**$0/month forever** ✅

### Next: Start Coding!
See Development section below.

---

## 17. DEVELOPMENT ROADMAP

### Phase 1: Project Setup (1-2 hours)
- [ ] Create GitHub repo
- [ ] Setup Node.js project structure
- [ ] Install dependencies (discord.js, firebase, gemini SDK)
- [ ] Configure environment variables
- [ ] Test Firebase connection
- [ ] Test Discord bot token

### Phase 2: Core Commands (6-8 hours)
- [ ] `/rate-baddie` command structure
- [ ] `/random-baddie` command
- [ ] `/search` command
- [ ] `/browse` command  
- [ ] `/top-baddies` command
- [ ] Test all commands locally

### Phase 3: AI Integration (2-3 hours)
- [ ] Integrate Gemini API
- [ ] Test image analysis
- [ ] Build meme commentary prompts
- [ ] Implement 5-min cooldown logic
- [ ] Test vibe descriptions

### Phase 4: User Stats & Gamification (4-6 hours)
- [ ] `/my-profile` command
- [ ] `/leaderboard` command
- [ ] Points calculation system
- [ ] Badge unlock logic
- [ ] Weekly reset scheduler
- [ ] Rank calculation

### Phase 5: Testing & Polish (3-4 hours)
- [ ] Full integration testing
- [ ] Discord server test with crew
- [ ] Bug fixes
- [ ] Performance optimization
- [ ] Error handling
- [ ] Rate limit handling

### Phase 6: Deploy to Replit (1 hour)
- [ ] Push to GitHub
- [ ] Connect Replit to GitHub
- [ ] Add environment variables in Replit
- [ ] Test live bot
- [ ] Monitor for 24 hours
- [ ] Go live! 🚀

**Total Estimated Time**: 17-25 hours (doable in 2-3 days of active work)

---

## 18. DOCUMENT METADATA

- **Version**: 2.0 (Updated for Free Forever Stack)
- **Last Updated**: March 2026
- **Stack**: Replit + Firebase + Gemini
- **Cost**: $0/month (forever)
- **Status**: Ready for Development Phase
- **Next Steps**: Create GitHub repo, start coding bot

---

**LET'S BUILD THIS! 🚀🔥**
