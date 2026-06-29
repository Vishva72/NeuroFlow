# NeuroFlow - Complete Project Documentation

## Project Overview

**NeuroFlow** is a local-first, adaptive productivity OS that combines intelligent task management, habit tracking, behavior-aware insights, and anti-fake activity validation. It's designed for four user roles: **Students**, **Professionals**, **Freelancers**, and **Admins**.

**Core Promise**: Smart priorities, behavior-aware insights, anti-fake activity validation, and a rule-based assistant — all running without paid AI APIs.

---

## 1. Architecture

### High-Level Flow

```
Browser (React SPA + PWA)
    ↓ fetch /api/* (Bearer token)
Next.js API Route Handler (/app/api/[[...path]]/route.js)
    ├─ Auth (PBKDF2 + UUID tokens)
    ├─ Task Service (Priority algorithm, anti-fake scoring)
    ├─ Habit Service (Streak tracking, habit strength)
    ├─ AI Insights Engine (Behavior analytics, local-only)
    ├─ Rule-Based Chatbot (Regex + intent mapping)
    └─ Workspace/Collaboration Service
    ↓ MongoDB driver
MongoDB (self-hosted or Atlas)
```

### Key Characteristics
- **100% local intelligence** - No paid AI APIs, no external ML
- **Monolithic API** - All server logic in one catch-all route (`/app/api/[[...path]]/route.js`)
- **Stateless HTTP auth** - Bearer tokens stored on user document (UUID format)
- **UUID v4 for all IDs** - No Mongo ObjectIds (safe for JSON serialization)
- **Offline-first PWA** - IndexedDB queue syncs when online
- **Zero-trust activity scoring** - Every action scored for genuineness

---

## 2. Technology Stack

### Frontend
- **Next.js 14.2.3** with App Router
- **React 18** - React hooks, context, useState
- **Tailwind CSS** - Styling
- **Shadcn/ui** - Pre-built component library (accordion, dialog, tabs, charts, etc.)
- **Radix UI** - Headless component primitives
- **Recharts** - Data visualization (line, bar, pie charts)
- **Lucide React** - Icon library
- **React Hook Form** - Form handling
- **Zod** - Schema validation
- **Sonner** - Toast notifications
- **Service Worker** - PWA offline support

### Backend
- **Node.js** (runtime)
- **Next.js 14** API Routes - Serverless-ready
- **MongoDB 6.6** - Document database
- **PBKDF2-SHA512** - Password hashing (10000 iterations, 64 bytes)
- **Crypto** - Random token generation

### Dev Tools
- **Webpack** - Build optimization (watch mode configuration)
- **PostCSS + Autoprefixer** - CSS processing
- **Yarn 1.22.22** - Package manager

---

## 3. Core Concepts & Engines

### 3.1 Dynamic Priority Algorithm

**Formula:**
```
Priority = 0.4×urgency + 0.3×importance + 0.2×effort_inverse + 0.1×delay_history

Where:
  urgency = calcUrgency(deadline)      // 0-10 scale based on time until deadline
  importance = user_set                 // 1-10 scale
  effort_inverse = 10 - effort         // Lower effort = higher priority
  delay_history = learned_category_avg // 0-10, from past completion patterns
```

**Urgency Calculation** (hours until deadline):
- ≤ 0 hours → 10 (overdue)
- ≤ 6 hours → 9.5
- ≤ 24 hours → 8.5
- ≤ 48 hours → 7
- ≤ 7 days → 5
- > 7 days → 3

### 3.2 Anti-Fake Activity Scoring Layer

Every task completion & habit check-in gets scored 0.0-1.0 (confidence). Actions scored < 0.5 are **flagged** and don't count toward analytics/insights.

**Scoring Rules:**
1. **Too-fast completion** (< 3s → -0.7, < 10s → -0.5)
2. **Batch pattern detection** (4+ actions in 10s → -0.5)
3. **Unusual hour check** (only for users with 10+ clean logs; compares current hour vs typical pattern)
4. **Zero-duration suspicious** (completion < 30s without "Start" → -0.25)

**Result:** `{ score, flagged, reasons[], durationSec }`

**XP Reward** = `baseXP × score`
- Task completion: 15 base XP × score
- Habit check-in: 10 base XP × score

### 3.3 Habit Strength Tracking

**Formula:**
```
HabitStrength = base × consistency × decay × streak_bonus

Where:
  base = 100
  consistency = min(1, checkins_count / days_alive)
  decay = 0.92^max(0, days_since_last_checkin - 1)  // Exponential decay
  streak_bonus:
    - 30+ days → 1.3
    - 14+ days → 1.2
    - 7+ days → 1.1
    - else → 1.0
```

**Streak Calculation:** Counts consecutive days with check-ins (reset on miss).

### 3.4 AI Insights Engine (Local-Only)

Runs after user completes 3+ tasks. Generates insights based on:
- **Peak Hours** - Hour range with most completions (detected from valid tasks only)
- **Evening Productivity Drop** - If late-night completions < early-morning by 2×
- **Procrastination Pattern** - If > 30% of tasks complete after deadline
- **Category Delays** - If > 50% of category X tasks are late
- **Fast Completer** - If > 70% of tasks beat deadline
- **Habit Slips** - Habits not checked in 2+ days
- **Trust Score Warning** - If > 20% of recent actions flagged
- **Role-Specific Tips** - Student (Pomodoro), Professional (meeting load), Freelancer (top client)

**Important:** Insights are computed ONLY from unflagged completions (behavior engine protection).

### 3.5 Rule-Based Chatbot (NLU)

**Approach:** Regex + intent mapping, NO external LLMs.

**Capabilities:**
- Greeting/small talk
- Task management (add, list, complete, delete, update priority)
- Habit management (add, list, check-in, delete)
- Analytics queries (stats, XP, trust score, peak hours)
- Motivation quotes (random from pool)
- Workspace commands (create, list, show, join)

**Natural Date Parsing:**
- "tomorrow" → tomorrow at 17:00
- "today" → today at 17:00
- "tonight" → today at 21:00
- "in 3 days" → 3 days from now
- "Monday" → next Monday at 17:00
- "at 5 PM" → specified time
- Combinations: "Add task finish report tomorrow at 5 PM"

---

## 4. Database Design (MongoDB)

Database name from `DB_NAME` env var (default: `neuroflow`). All timestamps are ISO-8601 strings, all IDs are UUIDs.

### Collections

#### 4.1 `users`
```javascript
{
  id: "uuid",
  name: "Ada Lovelace",
  email: "ada@example.com",              // lowercased, unique
  passwordHash: "hex",                   // PBKDF2-SHA512, 10000 iters, 64 bytes
  salt: "hex",                           // 16 random bytes
  role: "student|professional|freelancer|admin",
  preferences: {},                       // free-form user settings
  behaviorLogs: [],                      // legacy embedded log (unused now)
  productivityScore: 0..100,             // cached, recomputed on /analytics
  workingHoursPattern: {},
  procrastinationScore: 0..1,
  xp: 0,                                 // total experience points
  level: 1,                              // floor(xp / 100) + 1
  trustScore: 0..1,                      // (valid_actions / total_actions)
  token: "uuid+uuid",                    // current session token (stateless auth)
  createdAt: "ISO"
}
```

#### 4.2 `tasks`
```javascript
{
  id: "uuid",
  userId: "uuid",                        // creator (owner for personal tasks)
  workspaceId: null | "uuid",            // if set, shared task in workspace
  assignedTo: null | "uuid",             // delegated to team member
  title: "string",
  description: "string",
  category: "string",                    // "general", "work", "study", etc.
  tags: ["client-a", "urgent"],
  urgency: 0..10,                        // computed from deadline
  importance: 1..10,                     // user-set
  effort: 1..10,                         // user-set (low effort = higher priority)
  delayHistory: 0..10,                   // learned average delay in this category
  priority: 0..10,                       // dynamic: 0.4u + 0.3i + 0.2(10-e) + 0.1d
  deadline: null | "ISO",
  status: "pending|completed",
  startedAt: null | "ISO",               // when user hit Start
  completedAt: null | "ISO",             // when task marked done
  confidenceScore: 0..1,                 // anti-fake engine output
  flagged: boolean,                      // true if score < 0.5
  completionReasons: [string],           // human-readable flags (too fast, batch, etc.)
  createdAt: "ISO"
}
```

#### 4.3 `habits`
```javascript
{
  id: "uuid",
  userId: "uuid",
  name: "string",                        // "Read 30 min", "Meditate", etc.
  target: 1,                             // daily goal
  checkins: ["ISO", "ISO", ...],         // timestamps of check-ins
  streak: 0,                             // current streak (days)
  strength: 0..100,                      // calculated strength
  createdAt: "ISO"
}
```

#### 4.4 `activity_logs`
```javascript
{
  id: "uuid",
  userId: "uuid",
  actionType: "task_complete|habit_check",
  targetId: "uuid",                      // task or habit ID
  timestamp: "ISO",
  completionTime: null | number,         // seconds (if task_complete)
  confidenceScore: 0..1,
  flagged: boolean,
  reasons: [string]                      // ["Instant completion (<3s)", ...]
}
```

#### 4.5 `workspaces`
```javascript
{
  id: "uuid",
  name: "string",
  ownerId: "uuid",
  ownerName: "string",
  members: [
    { userId: "uuid", name: "string", email: "string", role: "member", joinedAt: "ISO" },
    ...
  ],
  inviteCode: "hex4",                    // e.g. "a1b2c3d4"
  createdAt: "ISO"
}
```

---

## 5. API Endpoints

All endpoints require Bearer token in `Authorization: Bearer <token>` header (except `/auth/*` for registration/login).

### 5.1 Auth
- `POST /auth/register` - Create account (name, email, password, role)
- `POST /auth/login` - Get session token (email, password)
- `GET /auth/me` - Fetch current user profile

### 5.2 Tasks
- `GET /tasks` - Fetch user's tasks (sorted by priority)
  - Query: `?workspaceId=<id>` to filter by workspace
- `POST /tasks` - Create task (title, description, category, tags, deadline, importance, effort, workspaceId, assignedTo)
- `POST /tasks/:id/start` - Mark task as started (sets startedAt)
- `POST /tasks/:id/complete` - Mark task as completed (runs anti-fake scoring, awards XP)
- `PUT /tasks/:id` - Update task fields (recalculates priority if deadline/importance/effort/category changed)
- `DELETE /tasks/:id` - Delete task

### 5.3 Habits
- `GET /habits` - Fetch user's habits (includes calculated strength)
- `POST /habits` - Create habit (name, target)
- `POST /habits/:id/checkin` - Check in habit today (runs anti-fake scoring, awards XP)
- `DELETE /habits/:id` - Delete habit

### 5.4 Activity Logs (Transparency)
- `GET /activity-logs` - Fetch last 50 activity logs with summary stats

### 5.5 Insights & Analytics
- `GET /insights` - Generate behavioral insights (peak hours, patterns, etc.)
- `GET /analytics` - Compute productivity score, completion rate, weekly/hourly charts, category breakdown

### 5.6 Chatbot
- `POST /chatbot` - NLU intent handler (send message, get reply + action)

### 5.7 Workspaces / Collaboration
- `GET /workspaces` - List owned + member workspaces
- `POST /workspaces` - Create workspace (name)
- `GET /workspaces/:id` - Fetch workspace details + tasks
- `POST /workspaces/:id/invite` - Invite user by email (owner only)
- `POST /workspaces/join` - Join workspace by invite code
- `GET /workspaces/:id/analytics` - Team productivity stats
- `DELETE /workspaces/:id` - Delete workspace (owner only)

---

## 6. Frontend Architecture

### 6.1 App Structure (`/app`)
- `layout.js` - Root layout (Next.js, Sonner toast, PWA service worker registration)
- `page.js` - Main client component (landing page + app dashboard)

### 6.2 UI Components (`/components/ui/`)
Pre-built shadcn/ui components for:
- Layout: accordion, card, sidebar, sheet, dialog, drawer
- Forms: input, textarea, button, label, checkbox, radio, select, slider, toggle
- Data: table, tabs, pagination, progress, chart, skeleton
- Feedback: alert, alert-dialog, badge, toast, tooltip, popover
- Navigation: menubar, navigation-menu, dropdown-menu, breadcrumb, command

### 6.3 Hooks (`/hooks`)
- `use-mobile.jsx` - Detect mobile viewport
- `use-toast.js` - Toast notification hook (from sonner)

### 6.4 Lib (`/lib`)
- `utils.js` - `cn()` helper for Tailwind class merging
- `offline.js` - IndexedDB offline queue manager

### 6.5 Main Page Features
The landing page (`page.js`) includes:
- **Public Landing** - Features, steps, role selection
- **Login/Register** - Auth forms with role picker
- **Dashboard** - Task manager, habit tracker, charts, analytics
- **Chatbot Chat UI** - Message input + reply display
- **Team Workspaces** - Workspace creation, invite management
- **Role-Specific Views** - Student (study focus), Professional (meetings), Freelancer (clients)

---

## 7. Offline-First PWA

### Service Worker (`/public/sw.js`)
- Registered on load in layout.js
- Caches critical files for offline access
- Enables installation as mobile/desktop app

### IndexedDB Queue (`/lib/offline.js`)
**When offline + mutation attempt:**
1. Action queued to IndexedDB (`neuroflow_offline` DB)
2. User shown "Offline — change queued"
3. On reconnect, `flushQueue()` replays all queued actions in order
4. Stops on first failure (preserves ordering)

**Supported Offline Actions:**
- Create/update/complete tasks
- Check-in habits
- Any POST/PUT/DELETE to /api/*

---

## 8. Deployment

### 8.1 Environment Variables

```env
# MongoDB
MONGO_URL=mongodb+srv://neuroflow:<password>@cluster0.xxx.mongodb.net/?retryWrites=true&w=majority
DB_NAME=neuroflow              # Optional, defaults to "neuroflow"

# CORS
CORS_ORIGINS=*                 # Optional, defaults to "*"

# Node
NODE_ENV=production|development
```

### 8.2 Deployment Targets
- **Vercel** (serverless Next.js, free tier works)
- **Render** (Node.js, free tier)
- **Self-hosted** VPS + Node.js + MongoDB
- **MongoDB Atlas** (free M0 tier sufficient)

### 8.3 Build & Start
```bash
npm run build     # Next.js build (output: .next/)
npm run start     # Production start (port 3000)
npm run dev       # Development with hot reload
```

### 8.4 Next.js Config (`next.config.js`)
- Output: `standalone` (single deployable unit)
- Images: unoptimized (no optimization in serverless)
- MongoDB external package
- CORS headers + frame-ancestors
- Watch mode optimization (dev only)

---

## 9. Key Data Flows

### 9.1 Task Creation
```
User "Add task finish report tomorrow at 5 PM"
  ↓ Chatbot parses date
  ↓ POST /tasks { title, deadline, ... }
  ↓ Backend calculates: urgency, delayHistory, priority
  ↓ Insert to DB
  ↓ Award +5 XP
  ↓ Response: task object
```

### 9.2 Task Completion
```
User clicks "Complete" on task
  ↓ POST /tasks/:id/complete
  ↓ Anti-fake scoring: scoreActivity() checks duration, batch, unusual hour
  ↓ Log to activity_logs collection
  ↓ Update task: status=completed, confidenceScore, flagged, completionReasons
  ↓ Award XP = 15 × score (max 15 if score=1.0, 0 if score=0)
  ↓ Response: { confidence, flagged, reasons, xpEarned }
```

### 9.3 Insights Generation
```
User requests insights (3+ completed tasks required)
  ↓ GET /insights
  ↓ Fetch all tasks for user
  ↓ Filter to completed + unflagged ONLY
  ↓ Analyze: peak hours, procrastination, delays, category patterns
  ↓ Return array of { type, icon, title, message }
```

### 9.4 Analytics Recompute
```
User views dashboard
  ↓ GET /analytics
  ↓ Fetch tasks & habits
  ↓ Filter valid = completed & !flagged
  ↓ Build weekly chart (7 days), hourly chart (24 hours), category breakdown
  ↓ Compute productivityScore = 60% completion_rate + 40% habit_strength_avg
  ↓ Update user.productivityScore
  ↓ Return: completionRate, trustScore, XP, level, charts
```

---

## 10. User Roles & Customization

### Roles
| Role | Icon | Color | Focus |
|------|------|-------|-------|
| Student | 🎓 | blue-cyan | Study hours, exams, subjects |
| Professional | 💼 | purple-pink | Deadlines, meetings, projects |
| Freelancer | 💰 | amber-orange | Clients, projects, billing |
| Admin | 🛡️ | emerald-teal | Team oversight, productivity |

### Customizations by Role
- **Student Insights**: Pomodoro study sessions, exam task detection
- **Professional Insights**: Meeting load detection, deep-work blocking
- **Freelancer Insights**: Top client by tag, pricing recommendations
- **Admin Workspaces**: Full team workspace access, member analytics

---

## 11. Security Model

### Authentication
- **No session storage** - Stateless Bearer tokens
- **Tokens = UUID + UUID** (random, no predictable pattern)
- **Password hashing** - PBKDF2-SHA512, 10000 iterations, 64-byte output
- **CORS headers** - Configurable, defaults to "*"

### Authorization
- **User tasks** - Owned by user OR shared in user's workspace
- **Workspace tasks** - Only workspace members can view/edit
- **Workspace ownership** - Only owner can delete workspace or invite members

### Data Privacy
- **Activity logs** - User can view their own logs (transparency)
- **Flagged data excluded** - Insights/analytics skip flagged actions
- **No external APIs** - All data stays on self-hosted MongoDB or Atlas

---

## 12. Development Setup

### Prerequisites
- Node.js 18+
- Yarn 1.22.22+
- MongoDB (local or Atlas)
- Git

### Local Setup
```bash
# 1. Clone & install
git clone <repo>
cd NeuroHub
npm install

# 2. Set .env.local
MONGO_URL=mongodb://localhost:27017/neuroflow
DB_NAME=neuroflow

# 3. Run dev server
npm run dev
# Open http://localhost:3000

# 4. Build & start production
npm build
npm start
```

### Common Tasks
- **Add API endpoint** - Edit `/app/api/[[...path]]/route.js`, add new route handler
- **Add UI component** - Create in `/components/ui/` or use shadcn CLI
- **Update priority algorithm** - Modify `calcPriority()` in route.js
- **Add chatbot intent** - Add regex + handler in `chatbotHandle()` function

---

## 13. Known Limitations & Future Work

### Current Limitations
- **Single API route** - All endpoints in one file (monolithic)
- **No real-time** - Polling-based updates only
- **No mobile app** - PWA only (no native iOS/Android)
- **No backup/export** - Must export via API manually
- **Limited team features** - No task comments, no file attachments

### Potential Enhancements
- Real-time collaboration (WebSocket)
- Task templates / recurring tasks
- Integration with Google Calendar, Slack
- Advanced ML for anomaly detection (on-device)
- Mobile native apps (React Native)
- Multi-language support
- Dark/light theme toggle
- Task dependencies & critical path

---

## 14. Code Organization Checklist

- ✅ API route handler: `/app/api/[[...path]]/route.js` (2000+ lines)
- ✅ Frontend page: `/app/page.js` (React SPA)
- ✅ Auth helpers: `hashPassword()`, `verifyPassword()`, `getUserFromReq()`
- ✅ Priority engine: `calcPriority()`, `calcUrgency()`, `getDelayHistory()`
- ✅ Habit engine: `calcHabitStrength()`, `updateStreak()`
- ✅ Anti-fake layer: `scoreActivity()`, `logActivity()`
- ✅ Insights engine: `generateInsights()`
- ✅ Chatbot NLU: `chatbotHandle()`, `parseDateHint()`, intent matchers
- ✅ Offline queue: `/lib/offline.js` (IndexedDB)
- ✅ UI components: `/components/ui/` (40+ Radix-based components)
- ✅ Styling: Tailwind CSS + CSS variables
- ✅ Forms: React Hook Form + Zod validation

---

## Summary

**NeuroFlow** is a sophisticated, local-first productivity system that combines:
1. **Dynamic prioritization** based on behavior patterns
2. **Anti-fake validation** to prevent gaming the system
3. **Adaptive habit tracking** with streak mechanics
4. **Team collaboration** via workspaces
5. **Rule-based AI** (no paid APIs)
6. **Offline-first PWA** with sync queue

All built with Next.js, React, MongoDB, and deployed to any serverless platform.
