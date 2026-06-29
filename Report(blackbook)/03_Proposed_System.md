# CHAPTER 3: PROPOSED SYSTEM

## 3.1 System Overview

NeuroFlow is an integrated local-first adaptive productivity operating system designed to function across desktop and mobile environments with minimal dependency on cloud infrastructure. The system architecture prioritizes data sovereignty (user data remains on user devices), offline operability (full functionality without network connectivity), and locally-computable intelligence (behavioral insights derived through rule-based algorithms without external API dependencies).

The system operates on a principle of distributed trust and graduated acceptance. Rather than treating task completions as binary accepted/rejected events, every user action receives a confidence score between 0.0 and 1.0. Actions scoring below 0.5 confidence are flagged as low-confidence (potentially spoofed) and excluded from productivity analytics and insight generation. This approach maintains user agency while protecting data integrity against metric gaming.

The core insight driving system design is that a productivity system cannot simultaneously achieve three objectives: (1) offline-first operation, (2) collaborative functionality, and (3) zero-configuration deployment. NeuroFlow makes deliberate trade-offs, prioritizing offline-first operation and simplicity of deployment while implementing eventually-consistent collaboration rather than real-time synchronization. This trade-off enables deployment to free-tier cloud platforms and offline operation without sacrificing core functionality.

NeuroFlow differentiates itself through role-aware customization. Upon account creation, users select from four predefined roles: Student, Professional, Freelancer, or Admin. This role selection influences task prioritization strategies, notification patterns, dashboard layout, and the specific insights generated from behavioral data. For example, a student receives insights about study session Pomodoro optimization and exam scheduling, while a freelancer receives insights about top-client-by-task-volume and project profitability indicators.

## 3.2 Modules

The system comprises nine interconnected modules, each responsible for distinct functional domains:

### 3.2.1 Authentication Module

**Responsibility:** User credential management, session token generation, and authorization verification.

**Functionality:**
- User registration with email uniqueness constraint and role selection
- Password hashing using PBKDF2-SHA512 (10,000 iterations, 64-byte output)
- Stateless session management through UUID-based bearer tokens
- Token refresh and invalidation mechanisms

**Key Operations:**
- `POST /auth/register` - Create user account with encrypted password
- `POST /auth/login` - Issue session token upon successful credential verification
- `GET /auth/me` - Retrieve current user profile

**Design Decision:** Rather than implementing traditional server-side session storage, NeuroFlow uses token-based authentication where tokens are random UUIDs stored on the user document. This approach enables serverless deployment without session store dependency while remaining compatible with offline-first architecture.

### 3.2.2 Task Management Module

**Responsibility:** Task lifecycle management including creation, prioritization, completion, and deletion.

**Functionality:**
- Task creation with metadata (title, description, category, tags, deadline, importance, effort estimation)
- Dynamic priority calculation with recalculation on task fetch
- Task status transitions (pending → completed)
- Task start timestamp recording for behavioral analysis
- Task filtering by workspace, user, or status

**Key Operations:**
- `POST /tasks` - Create task with initial priority calculation
- `GET /tasks` - Fetch user tasks sorted by priority
- `POST /tasks/:id/start` - Record task start timestamp
- `POST /tasks/:id/complete` - Complete task with anti-fake scoring
- `PUT /tasks/:id` - Update task fields with priority recalculation
- `DELETE /tasks/:id` - Remove task

**Priority Recalculation Logic:**
Priority is recalculated on each task fetch rather than cached, ensuring priority remains current as deadlines approach. The calculation incorporates historical delay data from past completions, enabling the system to learn that certain categories (e.g., "writing") historically incur delays and should receive priority boost.

### 3.2.3 Habit Tracking Module

**Responsibility:** Daily habit habit check-in management and strength calculation.

**Functionality:**
- Habit creation with targeted frequency
- Daily check-in recording with timestamp
- Streak calculation tracking consecutive check-in days
- Habit strength computation considering consistency, temporal decay, and streak bonuses
- Habit status visualization and motivation

**Key Operations:**
- `POST /habits` - Create new habit with target frequency
- `GET /habits` - Fetch habits with calculated strength
- `POST /habits/:id/checkin` - Record daily check-in (one per day enforced)
- `DELETE /habits/:id` - Remove habit

**Strength Calculation:**
Habit strength combines multiple dimensions: (1) consistency (check-in frequency relative to days since creation), (2) exponential decay penalizing gaps since last check-in, and (3) streak bonuses providing multiplicative improvements at 7, 14, and 30 day milestones. This multi-factor approach incentivizes both consistency and sustained engagement.

### 3.2.4 Anti-Fake Activity Validation Module

**Responsibility:** Behavioral scoring and integrity monitoring.

**Functionality:**
- Multi-factor behavioral scoring on all user actions
- Confidence score computation (0.0–1.0 range)
- Reason classification (too-fast completion, batch actions, unusual hour, suspicious patterns)
- Flagged activity logging for transparency
- XP reward scaling based on confidence score

**Key Operations:**
- `scoreActivity()` - Internal function computing confidence score for action
- `logActivity()` - Record action to activity logs with score and reasons
- `GET /activity-logs` - Retrieve user's activity history with summary statistics

**Scoring Factors:**
The scoring algorithm evaluates four dimensions: (1) completion duration (tasks completed in <3 seconds receive -0.7 score penalty), (2) batch pattern detection (4+ actions in 10-second window receive -0.5 penalty), (3) temporal pattern anomaly (unusual-hour check considering user's historical patterns), and (4) zero-duration suspicious patterns. These factors combine additively (clamped to 0.0–1.0 range) to produce final confidence score.

### 3.2.5 Behavioral Analytics Engine Module

**Responsibility:** Deriving actionable insights from legitimate user behavior.

**Functionality:**
- Peak productivity hour detection through temporal analysis
- Procrastination pattern identification
- Category-specific delay learning
- Habit degradation detection
- Role-specific insight generation
- Productivity score calculation

**Key Operations:**
- `GET /insights` - Generate array of behavioral insights
- `GET /analytics` - Compute productivity metrics and charts
- `generateInsights()` - Internal function deriving insights from valid completions

**Insight Generation:**
The module generates insights only from unflagged (high-confidence) task completions, ensuring analytics remain unbiased by spoofed activities. It identifies peak productivity by analyzing hour-of-day bins and detecting 3-hour windows with maximum completion concentrations. Procrastination is quantified as the percentage of completions occurring after deadline.

### 3.2.6 Chatbot Natural Language Module

**Responsibility:** Conversational task management and intent parsing.

**Functionality:**
- Intent classification through regex pattern matching
- Date/time parsing from natural language
- Task and habit manipulation through conversation
- Analytics querying through natural language
- Motivation and help request handling

**Key Operations:**
- `POST /chatbot` - Send user message, receive reply and action
- `chatbotHandle()` - Internal function implementing 40+ distinct intents
- `parseDateHint()` - Extract date/time from text

**Intent Coverage:**
The chatbot recognizes intents including: greeting/small talk, task creation with deadline parsing, task completion via conversation, task deletion, task prioritization adjustment, habit creation, habit check-in, statistics queries, insight requests, workspace creation, and motivational support. Date parsing handles natural language constructs ("tomorrow at 5 PM", "Monday", "in 3 days") converting them to ISO-8601 timestamps.

### 3.2.7 Workspace Collaboration Module

**Responsibility:** Team productivity tracking and task delegation.

**Functionality:**
- Workspace creation with unique invitation codes
- Member management (invite by email, join via code)
- Shared task creation and assignment
- Workspace-level analytics
- Role-based access control (owner/member)

**Key Operations:**
- `POST /workspaces` - Create workspace
- `POST /workspaces/:id/invite` - Invite member by email
- `POST /workspaces/join` - Join by invite code
- `GET /workspaces/:id/analytics` - Retrieve team productivity statistics
- `DELETE /workspaces/:id` - Remove workspace (owner only)

**Eventual Consistency Model:**
Workspace tasks support offline creation and completion with automatic replay upon reconnection. Multiple users may mark the same shared task complete offline; the system handles this through timestamp-based conflict resolution (first completion timestamp recorded is primary).

### 3.2.8 Offline-First Synchronization Module

**Responsibility:** IndexedDB-based offline queueing and automatic sync replay.

**Functionality:**
- Offline action queueing to browser-based IndexedDB storage
- Automatic queue flush upon connectivity restoration
- Ordered replay of queued actions
- Partial failure handling with queue truncation
- Queue status visibility to user

**Key Operations:**
- `enqueue()` - Add action to offline queue
- `flushQueue()` - Replay queued actions to server
- `getQueueSize()` - Display pending offline actions
- `clearQueue()` - Remove flushed items

**Implementation Details:**
The module uses IndexedDB's transaction model to ensure atomic queue operations. Upon connectivity restoration, the `flushQueue()` function replays queued actions in order, stopping on first failure to preserve ordering. If partial flush occurs (first 3 of 5 actions succeed), the function removes succeeded items and leaves failed items for retry.

### 3.2.9 UI Component Module

**Responsibility:** Frontend user interface implementation.

**Functionality:**
- Dashboard layout with role-specific customization
- Task creation and management interface
- Habit tracking interface
- Analytics visualization (charts, statistics)
- Chatbot conversation interface
- Workspace collaboration interface

**Key Components:**
- Landing page with feature explanation and role selection
- Authenticated dashboard with main task view
- Charts displaying weekly trends, hourly distribution, category breakdown
- Toast notifications for action feedback
- Modal dialogs for task creation and settings
- Mobile-responsive design through Tailwind CSS

**Design System:**
The module utilizes 40+ pre-built shadcn/ui components (button, card, dialog, table, chart, etc.) composed with custom logic. Styling uses Tailwind CSS utility classes with CSS variables for theme customization. Forms implement React Hook Form with Zod validation.

## 3.3 Workflow

### High-Level User Workflow

The typical user workflow encompasses the following sequence:

**Phase 1: Onboarding**
1. User visits landing page and clicks "Get Started"
2. User selects role (Student/Professional/Freelancer/Admin)
3. User enters name, email, password
4. System creates user account with role-specific defaults
5. User receives session token and is redirected to dashboard

**Phase 2: Task Creation**
1. User clicks "Add Task" button or uses chatbot ("Add task finish report tomorrow at 5 PM")
2. System extracts task metadata: title, deadline, (optional) importance, effort
3. System calculates initial urgency, delay history, and priority
4. Task is created in pending status
5. User receives 5 XP for task creation
6. Dashboard updates to show new task in priority-sorted order

**Phase 3: Task Execution**
1. User views top-priority task based on dynamic ranking
2. User clicks "Start" button, recording startedAt timestamp
3. User performs actual work described by task
4. User clicks "Complete" button
5. System evaluates anti-fake scoring:
   - Calculates duration from startedAt (or createdAt) to completion
   - Detects batch patterns (recent rapid actions)
   - Analyzes temporal anomalies
   - Checks for suspicious zero-duration patterns
6. System applies confidence score (0.0–1.0)
7. If score ≥ 0.5: XP awarded = 15 × score, task flagged = false
8. If score < 0.5: Reduced XP awarded, task flagged = true
9. Task moved to completed status with confidence score recorded
10. Dashboard analytics update

**Phase 4: Behavioral Insights**
1. After 3+ completed tasks, "Insights" becomes available
2. User clicks "Show Insights" or uses chatbot ("Give me insights")
3. System analyzes unflagged completions across multiple dimensions:
   - Temporal: peak hours, evening drops, unusual patterns
   - Categorical: specific category delays
   - Behavioral: procrastination percentage, fast completion rate
   - Habit-specific: slipped habits, streak status
   - Trust: flagged action percentage and security warnings
4. Role-specific insights supplement general insights
5. System displays 3–5 most impactful insights with actionable recommendations

### Offline Workflow Modification

When user operates offline:

1. All task creation, completion, habit check-in operations proceed normally
2. At completion of mutation operation, system attempts `fetch()` to API
3. If fetch fails due to offline status, action is queued to IndexedDB
4. User receives notification: "Offline — change queued and will sync when online"
5. UI remains responsive; user continues working
6. Upon reconnection detection, system calls `flushQueue()`
7. Queued actions are replayed to server in order
8. If all replay succeeds, queue is cleared
9. If partial replay succeeds, succeeded items are cleared; failed items remain for retry
10. User receives notification of sync completion

## 3.4 Architecture

### System Architecture Overview

NeuroFlow implements a three-tier architecture consisting of client-side, edge API, and database layers:

```
┌─────────────────────────────────────────┐
│         CLIENT TIER (Browser)           │
├─────────────────────────────────────────┤
│                                         │
│  React SPA (/app/page.js)              │
│  ├─ Task Management Component          │
│  ├─ Habit Tracking Component           │
│  ├─ Analytics Dashboard                │
│  ├─ Chatbot Interface                  │
│  └─ Workspace Collaboration UI         │
│                                         │
│  Storage Layer:                        │
│  ├─ localStorage (session tokens)      │
│  ├─ IndexedDB (offline queue)          │
│  └─ Service Worker (/public/sw.js)    │
│                                         │
└──────────────┬──────────────────────────┘
               │ HTTPS (Bearer Token Auth)
               ▼
┌─────────────────────────────────────────┐
│        EDGE/API TIER (Next.js)          │
├─────────────────────────────────────────┤
│                                         │
│  Route Handler                         │
│  (/app/api/[[...path]]/route.js)      │
│  │                                     │
│  ├─ Auth Handler                      │
│  ├─ Task CRUD Handler                 │
│  ├─ Habit CRUD Handler                │
│  ├─ Activity Scoring Engine           │
│  ├─ Analytics Computation             │
│  ├─ Chatbot Intent Handler            │
│  └─ Workspace Collaboration Handler   │
│                                         │
│  Stateless HTTP Handlers               │
│  └─ Global MongoDB Connection Pool     │
│                                         │
└──────────────┬──────────────────────────┘
               │ MongoDB Driver
               ▼
┌─────────────────────────────────────────┐
│        DATA TIER (MongoDB)              │
├─────────────────────────────────────────┤
│                                         │
│  Database: neuroflow                   │
│  ├─ users (authentication, stats)      │
│  ├─ tasks (task lifecycle)             │
│  ├─ habits (habit tracking)            │
│  ├─ activity_logs (behavior audit)     │
│  └─ workspaces (collaboration)         │
│                                         │
│  Indexes:                              │
│  ├─ users: {id, email}                 │
│  ├─ tasks: {userId, status, priority}  │
│  ├─ habits: {userId, createdAt}        │
│  └─ activity_logs: {userId, timestamp} │
│                                         │
└─────────────────────────────────────────┘
```

### Component Interaction Diagram

```
USER BROWSER
    │
    ├─ Creates Task
    │    └─ POST /api/tasks
    │         │
    │         ├─ Calculate Urgency (deadline)
    │         ├─ Query Historic Delays (category)
    │         ├─ Calculate Priority
    │         └─ Insert to DB
    │              └─ Return to UI
    │
    ├─ Marks Complete
    │    └─ POST /api/tasks/:id/complete
    │         │
    │         ├─ Score Activity (anti-fake)
    │         ├─ Log to activity_logs
    │         ├─ Award XP (base × score)
    │         ├─ Update user.xp, user.level
    │         └─ Return confidence, flagged, reasons
    │
    ├─ Requests Insights
    │    └─ GET /api/insights
    │         │
    │         ├─ Fetch all tasks (user)
    │         ├─ Filter unflagged completions
    │         ├─ Analyze temporal patterns
    │         ├─ Detect procrastination
    │         ├─ Generate role-specific tips
    │         └─ Return [insights]
    │
    ├─ Sends Message
    │    └─ POST /api/chatbot
    │         │
    │         ├─ Parse Intent (regex)
    │         ├─ Execute Intent Handler
    │         │    ├─ Create/update task
    │         │    ├─ Check-in habit
    │         │    ├─ Query analytics
    │         │    └─ Generate response
    │         └─ Return {reply, action, data}
    │
    └─ Goes Offline
         ├─ Mutation fails (fetch error)
         ├─ Action queued to IndexedDB
         └─ Upon reconnection:
              └─ Replay from queue (ordered)
                   └─ Sync complete
```

### Data Flow Through Priority Calculation

The priority calculation exemplifies how the system integrates multiple modules:

```
Task Fetch Requested
    │
    ├─ Query Task Document
    │    └─ Load: title, deadline, importance, effort, category, userId
    │
    ├─ Calculate Urgency(deadline)
    │    ├─ If deadline ≤ 0 hours: urgency = 10
    │    ├─ If deadline ≤ 6 hours: urgency = 9.5
    │    ├─ If deadline ≤ 24 hours: urgency = 8.5
    │    ├─ If deadline ≤ 48 hours: urgency = 7
    │    ├─ If deadline ≤ 7 days: urgency = 5
    │    └─ Else: urgency = 3
    │
    ├─ Query Delay History
    │    ├─ Get past 20 completions (category, user)
    │    ├─ Filter unflagged only
    │    ├─ Calculate: (completedAt - deadline) hours
    │    ├─ Average delays
    │    └─ Normalize to 0–10 scale
    │
    ├─ Calculate Priority
    │    ├─ effort_inverse = 10 - effort
    │    ├─ priority = 0.4×urgency + 0.3×importance 
    │    │             + 0.2×effort_inverse + 0.1×delay_history
    │    └─ Clamp: max(0, min(10, priority))
    │
    └─ Return Task with Updated Priority
```

### Authentication and Authorization Flow

```
Login Request
    │
    ├─ Receive {email, password}
    ├─ Query users collection: {email: lowercased_email}
    │
    ├─ If user not found: Return 401 (Invalid credentials)
    │
    ├─ Verify Password
    │    ├─ pbkdf2(password, user.salt, 10000, 64) → computed_hash
    │    ├─ Compare computed_hash == user.passwordHash
    │    └─ If mismatch: Return 401
    │
    ├─ Generate Token
    │    ├─ token = uuidv4() + uuidv4()
    │    └─ Update users: {token}
    │
    └─ Return {token, user} to Client
         └─ Client stores token to localStorage
              └─ Subsequent requests include: 
                    Authorization: Bearer <token>
```

### Role-Specific Customization Flow

```
User Registration
    │
    ├─ Select Role: Student | Professional | Freelancer | Admin
    │
    ├─ Create User Document
    │    ├─ Store role field
    │    └─ Initialize: xp=0, level=1, trustScore=1.0
    │
    ├─ Dashboard Renders
    │    └─ Load role from user.role
    │
    ├─ Conditionally Render:
    │    ├─ If Student:
    │    │    ├─ Pomodoro recommendation component
    │    │    ├─ Study category emphasis
    │    │    └─ Exam task detection
    │    │
    │    ├─ If Professional:
    │    │    ├─ Meeting load analysis
    │    │    ├─ Deep-work blocking insights
    │    │    └─ Project categorization
    │    │
    │    ├─ If Freelancer:
    │    │    ├─ Client tag tracking
    │    │    ├─ Billable hour estimation
    │    │    └─ Top-client identification
    │    │
    │    └─ If Admin:
    │         ├─ Workspace team analytics
    │         └─ Member productivity comparison
    │
    └─ Insights Generation:
         └─ Include role-specific recommendations
```

---

**Chapter 3 Complete**
