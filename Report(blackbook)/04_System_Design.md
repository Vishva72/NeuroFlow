# CHAPTER 4: SYSTEM DESIGN

## 4.1 Architecture Diagram Explanation

The NeuroFlow system implements a three-tier layered architecture with clear separation of concerns:

### Tier 1: Client Layer (Presentation & Storage)

The client layer consists of a React-based Single Page Application (SPA) coupled with multiple storage mechanisms for offline capability and session persistence.

**Components:**
- **React Application** (`/app/page.js`): Renders all UI components, manages state through hooks, and dispatches API requests
- **Tailwind CSS & Shadcn/ui**: Provides responsive styling and pre-built accessible components
- **localStorage**: Persists session authentication tokens (key: `nf_token`)
- **IndexedDB**: Stores offline mutation queue with transaction guarantees
- **Service Worker** (`/public/sw.js`): Intercepts network requests, serves cached assets for offline operation, and triggers sync upon reconnection

**Client Responsibilities:**
- Display user interface responsive to all viewport sizes
- Maintain authentication state through localStorage
- Queue mutations when offline to IndexedDB
- Automatically flush queue upon connectivity restoration
- Display real-time feedback through toast notifications
- Handle form input validation using React Hook Form + Zod

### Tier 2: API Layer (Business Logic & Orchestration)

The API layer implements all business logic as Next.js serverless functions within a single catch-all route (`/app/api/[[...path]]/route.js`). This monolithic endpoint approach simplifies deployment to serverless platforms.

**Components:**
- **Route Handler**: Maps HTTP requests to operation handlers based on path and method
- **Authentication Handler**: Validates bearer tokens and retrieves user context
- **Task Service**: Implements task CRUD, priority calculation, and lifecycle management
- **Habit Service**: Implements habit tracking, streak calculation, and strength metrics
- **Activity Scoring Engine**: Computes confidence scores and applies anti-fake penalties
- **Analytics Engine**: Derives insights and performance metrics from unflagged data
- **Chatbot NLU**: Parses natural language intent and executes corresponding operations
- **Workspace Service**: Manages collaborative workspaces, invitations, and team analytics
- **MongoDB Connection Pool**: Maintains persistent connections to database

**API Responsibilities:**
- Validate authentication on protected routes
- Enforce authorization constraints (user ownership, workspace membership)
- Calculate dynamic task priorities on each request
- Score user activities through behavioral analysis
- Generate insights respecting flagged data exclusion
- Manage offline action replay with ordered execution
- Provide CORS headers enabling cross-origin requests
- Implement graceful error handling with descriptive messages

### Tier 3: Data Layer (Persistence)

The data layer consists of MongoDB collections organized by entity type with appropriate indexes for query performance.

**Collections:**
- **users**: User profiles, authentication credentials, XP/level metrics
- **tasks**: Task lifecycle, priority scores, completion metadata
- **habits**: Habit configurations, check-in timestamps, streak data
- **activity_logs**: Action audit trail with confidence scores and reasoning
- **workspaces**: Collaborative workspaces, member management, invite codes

**Data Layer Responsibilities:**
- Persist user data with atomic transactions
- Support queries by user, workspace, or status with index efficiency
- Maintain referential integrity through foreign keys (soft constraints)
- Enable efficient sorting and filtering through indexed fields
- Archive historical data for analytics computation

---

## 4.2 Data Flow Diagrams (DFD)

### 4.2.1 DFD Level 0 (System Context Diagram)

The Level 0 DFD presents NeuroFlow as a single system interacting with external entities.

```
┌─────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL ENTITIES                          │
└─────────────────────────────────────────────────────────────────────┘

    │                           │                           │
    │                           │                           │
    ▼                           ▼                           ▼

┌──────────┐            ┌──────────────┐          ┌──────────────┐
│   USER   │            │ NEUROFLOW    │          │  MONGODB     │
│          │            │   SYSTEM     │          │  DATABASE    │
│          │            │              │          │              │
└──────────┘            └──────────────┘          └──────────────┘
    │                           │                           │
    │                           │                           │
    │                           │                           │

┌─────────────────────────────────────────────────────────────────────┐
│                         DATA FLOWS                                   │
└─────────────────────────────────────────────────────────────────────┘

1. User → NeuroFlow:
   - Task creation/update/completion requests
   - Habit check-in requests
   - Chatbot messages
   - Analytics queries

2. NeuroFlow → User:
   - Dashboard UI with tasks and analytics
   - Notifications and toast messages
   - Insight recommendations
   - Chatbot responses

3. NeuroFlow ↔ MongoDB:
   - Store/retrieve user profiles
   - Store/retrieve task and habit data
   - Store activity logs
   - Query historical data for analytics
```

### 4.2.2 DFD Level 1 (Process Decomposition)

The Level 1 DFD decomposes NeuroFlow into major functional processes.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE LAYER                             │
│                      (React Client - /app/page.js)                       │
└──────────────────────────────────────────────────────────────────────────┘

                   │                   │                    │
           ┌───────┴──────┐    ┌──────┴────────┐    ┌──────┴─────────┐
           │              │    │               │    │                │
           ▼              ▼    ▼               ▼    ▼                ▼
        ┌─────────┐   ┌──────────┐   ┌──────────────┐    ┌──────────────┐
        │ P1.0:   │   │ P2.0:    │   │ P3.0:        │    │ P4.0:        │
        │ Auth    │   │ Task     │   │ Habit        │    │ Analytics &  │
        │ Handler │   │ Manager  │   │ Tracker      │    │ Insights     │
        └────┬────┘   └────┬─────┘   └──────┬───────┘    └────┬─────────┘
             │             │                │                  │
             │             │                │                  │
             └──────┬──────┴────────┬───────┴──────────┬───────┘
                    │              │                  │
                    ▼              ▼                  ▼
             ┌─────────────────────────────────────────────────┐
             │     P5.0: CENTRAL API ROUTER                    │
             │    (/app/api/[[...path]]/route.js)             │
             │                                                 │
             │  Validates Bearer Token                         │
             │  Routes to appropriate handler                  │
             │  Implements CORS headers                        │
             │  Handles errors and logging                     │
             └────────────────┬────────────────────────────────┘
                              │
                ┌─────────────┬┴────────────┬──────────────┐
                │             │            │              │
                ▼             ▼            ▼              ▼
           ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐
           │ P6.0:   │  │ P7.0:   │  │ P8.0:   │  │ P9.0:    │
           │ Anti-   │  │ Behavior│  │ Chatbot │  │ Workspace│
           │ Fake    │  │ Analytics  │ NLU    │  │ Service  │
           │ Scoring │  │ Engine  │  │        │  │          │
           └────┬────┘  └────┬────┘  └───┬────┘  └────┬─────┘
                │            │           │            │
                └────────────┴───────────┴────────────┘
                             │
                   ┌─────────┴──────────┐
                   │                    │
                   ▼                    ▼
        ┌──────────────────┐   ┌─────────────────────┐
        │ MongoDB Database │   │ IndexedDB Offline   │
        │ (Server)         │   │ Queue (Client)      │
        └──────────────────┘   └─────────────────────┘
```

**Process Definitions:**

| Process | Responsibility | Input | Output |
|---------|---|---|---|
| P1.0 | Authentication | email, password, role | session token, user profile |
| P2.0 | Task CRUD & Priority | task data, deadline, category | updated task with priority |
| P3.0 | Habit Tracking | habit name, check-in | streak, strength, XP |
| P4.0 | Analytics & Insights | completed tasks, habits | charts, insights, scores |
| P5.0 | API Router | HTTP request | routed to handler + CORS |
| P6.0 | Anti-Fake Scoring | action metadata | confidence score (0–1) |
| P7.0 | Behavioral Analytics | unflagged completions | insights, patterns, metrics |
| P8.0 | Chatbot NLU | user message | reply, action, response data |
| P9.0 | Workspace Service | workspace, member ops | workspace state, analytics |

### 4.2.3 DFD Level 2 (Detailed Task Management Process)

Level 2 focuses on detailed data flow within the Task Management process (P2.0 from Level 1).

```
┌──────────────────────────────────────────────────────────────────────────┐
│           TASK MANAGEMENT PROCESS (P2.0) - DETAILED FLOW                │
└──────────────────────────────────────────────────────────────────────────┘

USER INPUT: Task Creation Request
│
├─ Task Metadata: {title, deadline, importance, effort, category, tags}
│
▼
┌────────────────────────────────────────┐
│ P2.1: VALIDATE INPUT                   │
├────────────────────────────────────────┤
│ • Check title not empty                │
│ • Validate deadline format (ISO)       │
│ • Check importance 1–10 range          │
│ • Verify user authentication            │
└────────────┬───────────────────────────┘
             │
             ├─ If invalid → Return 400 Error
             │
             ▼
┌────────────────────────────────────────┐
│ P2.2: CALCULATE URGENCY                │
├────────────────────────────────────────┤
│ • Get deadline timestamp                │
│ • Calculate hours until deadline        │
│ • Apply urgency formula:                │
│   if hours ≤ 0: urgency = 10           │
│   if hours ≤ 6: urgency = 9.5          │
│   if hours ≤ 24: urgency = 8.5         │
│   if hours ≤ 48: urgency = 7           │
│   if hours ≤ 168: urgency = 5          │
│   else: urgency = 3                    │
└────────────┬───────────────────────────┘
             │
             ▼ [urgency value]
┌────────────────────────────────────────┐
│ P2.3: QUERY DELAY HISTORY              │
├────────────────────────────────────────┤
│ • Filter tasks:                        │
│   - Same user (userId)                 │
│   - Same category                      │
│   - Status = completed                 │
│   - Flagged ≠ true                     │
│ • Get last 20 completions              │
│ • Calculate delay for each:            │
│   delay = completedAt - deadline       │
│ • Average delays                       │
│ • Normalize to 0–10 scale              │
└────────────┬───────────────────────────┘
             │
             ▼ [delay_history value]
┌────────────────────────────────────────┐
│ P2.4: CALCULATE PRIORITY               │
├────────────────────────────────────────┤
│ • effort_inverse = 10 - effort         │
│ • priority = 0.4×urgency               │
│            + 0.3×importance            │
│            + 0.2×effort_inverse        │
│            + 0.1×delay_history         │
│ • Clamp: priority ∈ [0, 10]            │
└────────────┬───────────────────────────┘
             │
             ▼ [priority value]
┌────────────────────────────────────────┐
│ P2.5: CREATE TASK DOCUMENT             │
├────────────────────────────────────────┤
│ • Generate UUID for task.id            │
│ • Set createdAt = now()                │
│ • Set status = "pending"               │
│ • Assign calculated values:            │
│   - urgency                            │
│   - priority                           │
│   - delayHistory                       │
│ • Insert to tasks collection           │
│ • Award +5 XP to user                  │
└────────────┬───────────────────────────┘
             │
             ▼ [task document + new XP]
┌────────────────────────────────────────┐
│ P2.6: FORMAT & RETURN RESPONSE         │
├────────────────────────────────────────┤
│ • Remove _id (Mongo internal)          │
│ • Keep: id, title, priority, deadline  │
│ • Include: confidenceScore, flagged    │
│ • Return HTTP 200 + task JSON          │
└────────────┬───────────────────────────┘
             │
             ▼
        UI UPDATE: Display task in priority-sorted list
```

---

## 4.3 UML Diagrams

### 4.3.1 UML Use Case Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         NEUROFLOW SYSTEM                                │
│                                                                          │
│    ┌────────────────────────────────────────────────────────────────┐  │
│    │                    Anonymous User                             │  │
│    │ (Not Authenticated)                                          │  │
│    └────────────────────────────────────────────────────────────────┘  │
│                         │                                               │
│              ┌──────────┴──────────┐                                    │
│              │                     │                                    │
│              ▼                     ▼                                    │
│         ╔─────────╗           ╔──────────╗                            │
│         ║Register ║           ║Login     ║                            │
│         ╚─────────╝           ╚──────────╝                            │
│              │                     │                                    │
│              └──────────┬──────────┘                                    │
│                         │                                               │
│                         ▼                                               │
│    ┌────────────────────────────────────────────────────────────────┐  │
│    │              Authenticated User                               │  │
│    │                                                                │  │
│    │  Task Management Flows:                                       │  │
│    │  ├─ ╔─────────────────╗                                       │  │
│    │  │  ║ Create Task    ║                                       │  │
│    │  │  ╚────────┬────────╝                                       │  │
│    │  │           │ «include»                                      │  │
│    │  │           ├──────────────────┐                             │  │
│    │  │           │                  │                             │  │
│    │  │           ▼                  ▼                             │  │
│    │  │  ╔──────────────╗  ╔──────────────────╗                 │  │
│    │  │  ║Calculate     ║  ║Query Delay      ║                 │  │
│    │  │  ║Urgency       ║  ║History          ║                 │  │
│    │  │  ╚──────────────╝  ╚──────────────────╝                 │  │
│    │  │           │                  │                             │  │
│    │  │           ├──────────┬───────┘                             │  │
│    │  │           │          │                                    │  │
│    │  │           ▼          ▼                                    │  │
│    │  │      ╔─────────────────────╗                             │  │
│    │  │      ║Calculate Priority   ║                             │  │
│    │  │      ╚─────────────────────╝                             │  │
│    │  │           │                                               │  │
│    │  ├─ ╔──────────────────────╗                                │  │
│    │  │  ║Mark Task Complete   ║                                │  │
│    │  │  ╚──────┬───────────────╝                                │  │
│    │  │         │ «include»                                       │  │
│    │  │         ├──────────────────┐                             │  │
│    │  │         │                  │                             │  │
│    │  │         ▼                  ▼                             │  │
│    │  │  ╔─────────────╗    ╔──────────────────╗               │  │
│    │  │  ║Score        ║    ║Log Activity    ║               │  │
│    │  │  ║Activity     ║    ║Confidently     ║               │  │
│    │  │  ╚─────────────╝    ╚──────────────────╝               │  │
│    │  │                                                         │  │
│    │  ├─ ╔────────────────────┐                                │  │
│    │  │  ║View Priority List   ║                               │  │
│    │  │  ╚────────────────────┘                                │  │
│    │  │                                                         │  │
│    │  ├─ ╔────────────────────┐                                │  │
│    │  │  ║Delete Task         ║                                │  │
│    │  │  ╚────────────────────┘                                │  │
│    │  │                                                         │  │
│    │  Habit Management Flows:                                  │  │
│    │  ├─ ╔──────────────────┐                                  │  │
│    │  │  ║Create Habit      ║                                  │  │
│    │  │  ╚──────────────────┘                                  │  │
│    │  │                                                         │  │
│    │  ├─ ╔──────────────────┐                                  │  │
│    │  │  ║Check-in Habit    ║                                  │  │
│    │  │  ║ «include» Score  ║                                  │  │
│    │  │  ║ Activity         ║                                  │  │
│    │  │  ╚──────────────────┘                                  │  │
│    │  │                                                         │  │
│    │  Analytics & Insights Flows:                              │  │
│    │  ├─ ╔──────────────────┐                                  │  │
│    │  │  ║View Insights     ║                                  │  │
│    │  │  ╚────────┬─────────┘                                  │  │
│    │  │           │ «include»                                   │  │
│    │  │           ▼                                             │  │
│    │  │    ╔────────────────────╗                              │  │
│    │  │    ║Generate Analytics  ║                              │  │
│    │  │    ╚────────────────────╝                              │  │
│    │  │                                                         │  │
│    │  Collaboration:                                           │  │
│    │  ├─ ╔──────────────────┐                                  │  │
│    │  │  ║Create Workspace  ║                                  │  │
│    │  │  ╚──────────────────┘                                  │  │
│    │  │                                                         │  │
│    │  ├─ ╔──────────────────┐                                  │  │
│    │  │  ║Invite Member     ║                                  │  │
│    │  │  ╚──────────────────┘                                  │  │
│    │  │                                                         │  │
│    │  Chatbot:                                                 │  │
│    │  ├─ ╔──────────────────┐                                  │  │
│    │  │  ║Send Message      ║                                  │  │
│    │  │  ║ «include» Parse  ║                                  │  │
│    │  │  ║ Intent            ║                                  │  │
│    │  │  ╚──────────────────┘                                  │  │
│    │                                                            │  │
│    └────────────────────────────────────────────────────────────────┘
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3.2 UML Class Diagram

```
┌───────────────────────────────────────────────────────────────────────────┐
│                         NEUROFLOW CLASS DIAGRAM                           │
└───────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│       User               │
├──────────────────────────┤
│ - id: UUID              │
│ - email: String         │
│ - passwordHash: String  │
│ - salt: String          │
│ - name: String          │
│ - role: Enum            │ ◄────┐
│ - xp: Integer           │      │ enum Role
│ - level: Integer        │      │ - STUDENT
│ - trustScore: Float     │      │ - PROFESSIONAL
│ - token: String         │      │ - FREELANCER
│ - createdAt: DateTime   │      │ - ADMIN
├──────────────────────────┤      └────────────────────┐
│ + register()            │                           │
│ + login()               │                           │
│ + updateProfile()       │                           │
│ + awardXP()            │                           │
│ + getStats()           │                           │
└──────────────────────────┘
        ▲
        │ 1 owns many
        │
        ├──────────────┬───────────────┬──────────────┐
        │              │               │              │
        │              │               │              │
        ▼              ▼               ▼              ▼

┌─────────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐
│    Task         │  │    Habit     │  │ ActivityLog  │  │  Workspace     │
├─────────────────┤  ├──────────────┤  ├──────────────┤  ├────────────────┤
│ - id: UUID      │  │ - id: UUID   │  │ - id: UUID   │  │ - id: UUID     │
│ - title: String │  │ - name: Str  │  │ - userId: UK │  │ - name: String │
│ - status: Enum  │ ◄──│ - streak: Int│  │ - action: En │  │ - ownerId: UK  │
│ - priority: Flt │  │ - strength:Fl│  │ - score: Flt │  │ - members: [ ] │
│ - urgency: Flt  │  │ - checkins:[]│  │ - flagged: Bo│  │ - inviteCode:S │
│ - deadline: DT  │  │ - createdAt:DT│ │ - timestamp:DT
│ - startedAt: DT │  ├──────────────┤  ├──────────────┤  ├────────────────┤
│ - completedAt:DT│  │ + checkin()  │  │ + getRecent()│  │ + addMember()  │
│ - effort: Int   │  │ + getStrength│  │ + getStats() │  │ + removeMember │
│ - importance:Int│  └──────────────┘  └──────────────┘  │ + getAnalytics │
│ - confidenceScor│  ▲                        ▲          └────────────────┘
│ - flagged: Bool │  │ 1 owns many            │ 1 logs
│ - completionRea │  │                        │ many
│ - category: Str │  │                        │
│ - tags: [ ]     │  │                   ┌────┴─────────────────┐
├─────────────────┤  │                   │ (all actions)        │
│ + create()      │  │                   │ Task Complete        │
│ + start()       │  │                   │ Habit Check-in       │
│ + complete()    │  │                   │ Action Type: Enum    │
│ + delete()      │  │                   └─────────────────────┘
│ + updatePriority│  │
│ + calculatePrio │  └────────────────────────────────────────┐
│   rity()        │    Algorithms & Utilities                │
└─────────────────┘                                          │
        ▲                                                   │
        │ 1 workspace owns many                            │
        │                                                   │
        └─ (optional workspaceId)                          │


┌──────────────────────────────────────────────────────────────┐
│            Algorithm Classes (Utilities)                     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  PriorityCalculator:                                        │
│    - calcUrgency(deadline: DT): Float                       │
│    - calcPriority(u,i,e,d): Float                          │
│    - getDelayHistory(user, cat): Float                      │
│                                                              │
│  HabitStrengthCalculator:                                   │
│    - calcHabitStrength(habit): Float                        │
│    - updateStreak(habit): Int                              │
│                                                              │
│  ActivityScorer:                                            │
│    - scoreActivity(action): {score, flagged, reasons}      │
│    - calculateConfidence(factors): Float                    │
│    - detectBatchPattern(logs): Bool                         │
│    - detectUnusualHour(user, hour): Bool                    │
│                                                              │
│  AnalyticsEngine:                                           │
│    - generateInsights(user): [Insights]                     │
│    - detectPeakHours(tasks): {start, end, count}           │
│    - calculateProcrastination(tasks): Float                │
│    - calculateProductivityScore(tasks, habits): Float       │
│                                                              │
│  ChatbotNLU:                                                │
│    - parseIntent(message: String): Intent                   │
│    - parseDateHint(text: String): DateTime                 │
│    - chatbotHandle(user, message): {reply, action}         │
│    - matchTaskByName(tasks, query): Task                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 4.3.3 UML Sequence Diagram (Task Completion Flow)

```
┌──────────────────────────────────────────────────────────────────────────┐
│         SEQUENCE DIAGRAM: MARK TASK COMPLETE                             │
└──────────────────────────────────────────────────────────────────────────┘

User                  Client                    API                    Database
 │                      │                        │                        │
 │                      │                        │                        │
 ├─ Clicks Complete ──┐ │                        │                        │
 │                    │ │                        │                        │
 │                    ├─ POST /tasks/:id/complete                        │
 │                    │                         │                        │
 │                    │                         ├─ Verify Auth          │
 │                    │                         │ (check Bearer token)   │
 │                    │                         │                        │
 │                    │                         ├─ Query Task        ─┐ │
 │                    │                         │                    │ ├─┤
 │                    │                         │                    │ │ │
 │                    │                         │◄─ Task Document ──┘ │ │
 │                    │                         │                        │
 │                    │                         ├─ scoreActivity()       │
 │                    │                         │   (compute confidence) │
 │                    │                         │                        │
 │                    │                         │  ├─ Check Duration     │
 │                    │                         │  │   now - startedAt   │
 │                    │                         │  │                     │
 │                    │                         │  ├─ Query Recent ──────┤
 │                    │                         │  │ Activity Logs       │
 │                    │                         │  │                     │
 │                    │                         │  ├─ Detect Batch ──────┤
 │                    │                         │  │ Pattern (4+ in 10s) │
 │                    │                         │  │                     │
 │                    │                         │  ├─ Calculate Temporal ├─┐
 │                    │                         │  │ Anomaly (hour)      │ │
 │                    │                         │  │                     │ │
 │                    │                         │  └─ Return Score ──────┼─┐
 │                    │                         │                        │ │
 │                    │                         ├─ logActivity() ────────┤─┤
 │                    │                         │   (INSERT to logs)     │ │
 │                    │                         │                        │ │
 │                    │                         ├─ Calculate XP ────┐   │ │
 │                    │                         │   baseXP × score  │   │ │
 │                    │                         │                   │   │ │
 │                    │                         ├─ Update Task  ────┤───┤─┤
 │                    │                         │   status=completed ├─┐│ │
 │                    │                         │   confidenceScore  │ ││ │
 │                    │                         │   flagged          │ ││ │
 │                    │                         │   completedAt      │ ││ │
 │                    │                         │                    │ ││ │
 │                    │                         ├─ Update User   ────┤─┤│ │
 │                    │                         │   xp += XP      ├───┼─┤
 │                    │                         │   level recalc     │ │
 │                    │                         │                    │ │
 │                    │◄─ 200 JSON Response ───┤                    │ │
 │                    │   {confidence, flagged,│                    │ │
 │                    │    reasons, xpEarned}  │                    │ │
 │◄── Toast Notif. ───┤                        │                    │ │
 │ "+15 XP (100%)"     │                        │                    │ │
 │ "Marked Complete"   │                        │                    │ │
 │                     │                        │                    │ │
 │◄── Dashboard ───────┤ (Re-query & update)    │                    │ │
 │ Reloads Tasks       │                        │                    │ │
 │ Updated XP/Level    │                        │                    │ │
```

### 4.3.4 UML Activity Diagram (Priority Calculation)

```
┌───────────────────────────────────────────────────────────────────────────┐
│          ACTIVITY DIAGRAM: PRIORITY CALCULATION FLOW                      │
└───────────────────────────────────────────────────────────────────────────┘

                          START
                            │
                            ▼
        ┌───────────────────────────────────┐
        │ Receive Task Fetch Request        │
        │ (taskId, userId)                  │
        └────────┬────────────────────────┘
                 │
                 ▼
        ┌───────────────────────────────────┐
        │ Query MongoDB:                    │
        │ - Load task document              │
        │ - Load user history (last 20)     │
        └────────┬────────────────────────┘
                 │
                 ▼
        ┌───────────────────────────────────┐
        │ Extract Task Metadata:            │
        │ - deadline                        │
        │ - importance (user-set)           │
        │ - effort (user-set)               │
        │ - category                        │
        └────────┬────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
        ▼                 ▼
   ┌─────────┐       ┌──────────────────┐
   │ CALC    │       │ QUERY DELAY      │
   │ URGENCY │       │ HISTORY          │
   └────┬────┘       └────┬─────────────┘
        │                 │
        │ if deadline     │ Filter tasks:
        │ ≤ 0 hrs:        │ • userId = user
        │ urgency = 10    │ • category = cat
        │ if deadline     │ • status = done
        │ ≤ 6 hrs:        │ • flagged ≠ true
        │ urgency = 9.5   │ • limit 20
        │ ... (5 rules)   │
        │                 │ For each past:
        │ Output:         │ • delay_hours =
        │ urgency ∈[0,10] │   (complete -
        │                 │    deadline)/60
        │                 │
        │                 │ average delays
        │                 │ normalize to[0,10]
        │                 │
        │                 │ Output:
        │                 │ delayHistory∈[0,10]
        │                 │
        └────────┬────────┘
                 │
                 │ [urgency, delayHistory]
                 │
                 ▼
        ┌──────────────────────────────┐
        │ CALCULATE PRIORITY           │
        │                              │
        │ effort_inverse = 10 - effort │
        │                              │
        │ priority = 0.4 × urgency     │
        │          + 0.3 × importance  │
        │          + 0.2 × effort_inv  │
        │          + 0.1 × delayHist   │
        │                              │
        │ Clamp to [0, 10]             │
        └─────────┬────────────────────┘
                  │
                  ▼
        ┌──────────────────────────────┐
        │ UPDATE TASK DOCUMENT         │
        │ • priority = new value       │
        │ • urgency = new value        │
        │ • delayHistory = new value   │
        └─────────┬────────────────────┘
                  │
                  ▼
        ┌──────────────────────────────┐
        │ FORMAT RESPONSE              │
        │ Remove MongoDB _id           │
        │ Serialize to JSON            │
        └─────────┬────────────────────┘
                  │
                  ▼
        ┌──────────────────────────────┐
        │ RETURN RESPONSE              │
        │ HTTP 200 + Task + Priority   │
        └─────────┬────────────────────┘
                  │
                  ▼
                 END
```

### 4.3.5 UML Object Diagram (Sample Instance)

```
┌──────────────────────────────────────────────────────────────────────────┐
│           OBJECT DIAGRAM: SAMPLE DATA INSTANCE                           │
└──────────────────────────────────────────────────────────────────────────┘

user1 : User
├─ id = "a1b2c3d4-e5f6-4ghj-ijkl-mnopqrstuvwx"
├─ email = "alice@example.com"
├─ name = "Alice Johnson"
├─ role = STUDENT
├─ xp = 245
├─ level = 3
├─ trustScore = 0.92
├─ passwordHash = "5a8d9e2c..." (PBKDF2-SHA512)
└─ createdAt = "2024-04-15T10:30:00Z"


task1 : Task [user1 owns]
├─ id = "t5k9m2n1-p0q1-2r3s-4tuv-5wxyz1234567"
├─ title = "Complete project report"
├─ status = PENDING
├─ priority = 8.2
├─ urgency = 9.5 (deadline in 4 hours)
├─ importance = 8 (user-set)
├─ effort = 3 (low effort)
├─ delayHistory = 7.1 (learned: "reports" category delayed ~7hrs avg)
├─ deadline = "2024-04-29T14:00:00Z"
├─ startedAt = "2024-04-29T09:15:00Z"
├─ completedAt = NULL
├─ confidenceScore = NULL
├─ flagged = NULL
├─ category = "work"
├─ tags = ["client-a", "urgent"]
└─ createdAt = "2024-04-29T08:00:00Z"


task2 : Task [user1 owns, COMPLETED]
├─ id = "t2k8m5n3-p1q4-7r8s-9tuv-0wxyz2345678"
├─ title = "Study Chapter 5 (Data Structures)"
├─ status = COMPLETED
├─ priority = 7.4 (was calculated when created)
├─ urgency = 6.5 (deadline 2 days away)
├─ importance = 9 (exam prep, high priority)
├─ effort = 7 (high effort expected)
├─ delayHistory = 4.2 (learned: "study" category delayed ~4hrs avg)
├─ deadline = "2024-05-01T18:00:00Z"
├─ startedAt = "2024-04-28T14:00:00Z"
├─ completedAt = "2024-04-28T16:35:00Z"
├─ confidenceScore = 0.95 (135 min work, legitimate effort)
├─ flagged = FALSE (high confidence)
├─ category = "study"
├─ tags = ["exam-prep", "dsa"]
├─ completionReasons = [] (no flags)
└─ createdAt = "2024-04-28T13:30:00Z"


habit1 : Habit [user1 owns]
├─ id = "h1q2w3e4-r5t6-7y8u-9iop-1asdfghjkl23"
├─ name = "Morning Meditation"
├─ target = 1 (daily)
├─ checkins = [
│    "2024-04-27T06:30:00Z",
│    "2024-04-26T06:15:00Z",
│    "2024-04-25T06:45:00Z",
│    "2024-04-24T06:20:00Z",
│    "2024-04-23T07:00:00Z"
│  ] (last 5 days)
├─ streak = 5 (consecutive days)
├─ strength = 112.5 (100 × 1.0 consistency × 0.92 decay × 1.1 streak bonus)
└─ createdAt = "2024-03-01T00:00:00Z"


activityLog1 : ActivityLog [from task2 completion]
├─ id = "l9z8x7c6-v5b4-3n2m-1qwe-rtyu1234asdf"
├─ userId = "a1b2c3d4-e5f6-4ghj-ijkl-mnopqrstuvwx"
├─ actionType = TASK_COMPLETE
├─ targetId = "t2k8m5n3-p1q4-7r8s-9tuv-0wxyz2345678"
├─ timestamp = "2024-04-28T16:35:00Z"
├─ completionTime = 155 (seconds: 135 minutes from startedAt)
├─ confidenceScore = 0.95
├─ flagged = FALSE
├─ reasons = [] (no penalties applied)
└─ durationSec = 8100


workspace1 : Workspace [user1 owns]
├─ id = "w4p5o6i7-u8y9-0t1r-2e3w-4q5a6s7d8f9g"
├─ name = "Study Group - DSA"
├─ ownerId = "a1b2c3d4-e5f6-4ghj-ijkl-mnopqrstuvwx" (user1)
├─ ownerName = "Alice Johnson"
├─ members = [
│    {
│      userId = "b2c3d4e5-f6g7-8hij-klmn-opqrstuvwxy1",
│      name = "Bob Smith",
│      email = "bob@example.com",
│      role = "member",
│      joinedAt = "2024-04-20T15:00:00Z"
│    },
│    {
│      userId = "c3d4e5f6-g7h8-9ijk-lmno-pqrstuvwxy12",
│      name = "Carol Lee",
│      email = "carol@example.com",
│      role = "member",
│      joinedAt = "2024-04-25T10:30:00Z"
│    }
│  ]
├─ inviteCode = "7d4f8a2c"
└─ createdAt = "2024-04-15T12:00:00Z"
```

---

## 4.4 Entity-Relationship Model

### ER Model Diagram (Chen Notation)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     ENTITY-RELATIONSHIP MODEL                            │
└──────────────────────────────────────────────────────────────────────────┘

┌──────────────┐
│    USER      │ Primary Entity
├──────────────┤
│ id (PK)      │◄──────────────────────────────────────┐
│ email        │                                       │
│ name         │                            1:N (owns) │
│ passwordHash │                                       │
│ salt         │                                       ▼
│ role (FK)    │                        ┌──────────────────────┐
│ xp           │                        │      TASK            │
│ level        │                        ├──────────────────────┤
│ trustScore   │                        │ id (PK)              │
│ token        │                        │ userId (FK)          │
│ createdAt    │                        │ title                │
└──────────────┘                        │ status               │
        │                               │ priority             │
        │                               │ urgency              │
        │ 1:N (creates)                │ importance           │
        │                               │ effort               │
        │                               │ delayHistory         │
        │                               │ deadline             │
        │                               │ startedAt            │
        │                               │ completedAt          │
        │                               │ confidenceScore      │
        │                               │ flagged              │
        │                               │ category             │
        │ 1:N (completes)              │ workspaceId (FK,null)│
        │                               │ createdAt            │
        │                               └──────────────────────┘
        │                                      │
        │                                      │ 1:1
        │                                      │ references
        │                                      │
        └──────────────────────────────┬───────┘
                                       │
                              ┌────────▼──────────┐
                              │  ACTIVITY_LOG     │
                              ├───────────────────┤
                              │ id (PK)           │
                              │ userId (FK)       │
                              │ actionType        │
                              │ targetId          │
                              │ timestamp         │
                              │ completionTime    │
                              │ confidenceScore   │
                              │ flagged           │
                              │ reasons           │
                              └───────────────────┘

        │
        │ 1:N (creates/tracks)
        │
        ▼
┌──────────────┐
│    HABIT     │
├──────────────┤
│ id (PK)      │
│ userId (FK)  │
│ name         │
│ target       │
│ checkins[]   │
│ streak       │
│ strength     │
│ createdAt    │
└──────────────┘

        │
        │ 1:N (owns/manages)
        │
        ▼
┌───────────────────┐
│    WORKSPACE      │
├───────────────────┤
│ id (PK)           │
│ name              │
│ ownerId (FK→User) │
│ members[] (M:N)   │
│ inviteCode        │
│ createdAt         │
└───────────────────┘
        │
        │ 1:N (contains)
        │
        └──────────────────┐
                           │
                           ▼
                   (Task workspaceId=FK)
```

### ER Model Attributes & Relationships

**Entity: USER**

| Attribute | Type | Constraint | Purpose |
|-----------|------|-----------|---------|
| id | UUID | PRIMARY KEY | Unique identifier |
| email | String | UNIQUE, NOT NULL | Authentication & contact |
| passwordHash | String | NOT NULL | Secure password storage |
| salt | String (hex) | NOT NULL | Password salt (16 bytes) |
| name | String | NOT NULL | Display name |
| role | Enum | NOT NULL | Student/Professional/Freelancer/Admin |
| xp | Integer | DEFAULT 0 | Gamification (experience points) |
| level | Integer | DEFAULT 1 | Calculated: floor(xp/100)+1 |
| trustScore | Float | DEFAULT 1.0 | Reputation metric |
| token | String | NULLABLE | Current session token |
| createdAt | DateTime | DEFAULT now() | Account creation timestamp |

**Relationships from USER:**
- 1:N with TASK (one user owns many tasks)
- 1:N with HABIT (one user tracks many habits)
- 1:N with ACTIVITY_LOG (one user generates many logs)
- 1:N with WORKSPACE (one user owns/manages many workspaces)

---

**Entity: TASK**

| Attribute | Type | Constraint | Purpose |
|-----------|------|-----------|---------|
| id | UUID | PRIMARY KEY | Unique identifier |
| userId | UUID | FOREIGN KEY (USER.id) | Task owner |
| title | String | NOT NULL | Task description |
| status | Enum | DEFAULT pending | pending/completed |
| priority | Float | RANGE [0,10] | Dynamic calculated priority |
| urgency | Float | RANGE [0,10] | Deadline proximity factor |
| importance | Integer | RANGE [1,10] | User-set importance |
| effort | Integer | RANGE [1,10] | User-set effort level |
| delayHistory | Float | RANGE [0,10] | Learned category delay avg |
| deadline | DateTime | NULLABLE | Due date/time |
| startedAt | DateTime | NULLABLE | Work start timestamp |
| completedAt | DateTime | NULLABLE | Completion timestamp |
| confidenceScore | Float | RANGE [0,1] | Anti-fake score |
| flagged | Boolean | DEFAULT false | Marked as low-confidence |
| completionReasons | String[] | NULLABLE | Flagging reasons |
| category | String | DEFAULT "general" | Task classification |
| tags | String[] | NULLABLE | User tags (client, project) |
| workspaceId | UUID | NULLABLE FK (WORKSPACE.id) | Shared task reference |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |

**Relationships from TASK:**
- N:1 with USER (many tasks to one user)
- 0:1 with WORKSPACE (optional, for shared tasks)
- 1:N with ACTIVITY_LOG (task completion events)

---

**Entity: HABIT**

| Attribute | Type | Constraint | Purpose |
|-----------|------|-----------|---------|
| id | UUID | PRIMARY KEY | Unique identifier |
| userId | UUID | FOREIGN KEY (USER.id) | Habit owner |
| name | String | NOT NULL | Habit description |
| target | Integer | DEFAULT 1 | Daily target (usually 1) |
| checkins | DateTime[] | NULLABLE | Array of check-in timestamps |
| streak | Integer | DEFAULT 0 | Consecutive days |
| strength | Float | RANGE [0,100] | Calculated strength |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |

**Relationships from HABIT:**
- N:1 with USER (many habits to one user)
- 1:N with ACTIVITY_LOG (check-in events)

---

**Entity: ACTIVITY_LOG**

| Attribute | Type | Constraint | Purpose |
|-----------|------|-----------|---------|
| id | UUID | PRIMARY KEY | Unique identifier |
| userId | UUID | FOREIGN KEY (USER.id) | Actor (user) |
| actionType | Enum | NOT NULL | task_complete/habit_check |
| targetId | UUID | NOT NULL | Task/Habit ID acted upon |
| timestamp | DateTime | DEFAULT now() | When action occurred |
| completionTime | Integer | NULLABLE | Duration in seconds |
| confidenceScore | Float | RANGE [0,1] | Anti-fake score |
| flagged | Boolean | NOT NULL | Marked as suspicious |
| reasons | String[] | NULLABLE | Scoring reason(s) |

**Relationships from ACTIVITY_LOG:**
- N:1 with USER (many logs to one user)
- N:1 with TASK/HABIT (references via targetId)

---

**Entity: WORKSPACE**

| Attribute | Type | Constraint | Purpose |
|-----------|------|-----------|---------|
| id | UUID | PRIMARY KEY | Unique identifier |
| name | String | NOT NULL | Workspace title |
| ownerId | UUID | FOREIGN KEY (USER.id) | Owner/creator |
| ownerName | String | NOT NULL | Owner display name |
| members | Object[] | NULLABLE | Array of member objects |
| inviteCode | String (hex) | UNIQUE, NOT NULL | 4-byte hex invite code |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |

**Member Object Structure (nested in members array):**
```javascript
{
  userId: UUID,
  name: String,
  email: String,
  role: "member" | "owner",
  joinedAt: DateTime
}
```

**Relationships from WORKSPACE:**
- N:1 with USER (owner relationship)
- 1:N with TASK (workspace contains tasks)
- M:N with USER (through members array)

---

### Referential Integrity Constraints

1. **USER → TASK**: When user deleted, cascade delete tasks (soft delete recommended)
2. **USER → HABIT**: When user deleted, cascade delete habits
3. **USER → WORKSPACE**: When user (owner) deleted, reassign workspace or delete
4. **TASK → WORKSPACE**: Shared task deletion does not cascade; workspace reference becomes orphaned
5. **ACTIVITY_LOG**: Maintains historical record even after source task/habit deletion

### Database Indexes for Performance

```
Index Name              Collection      Fields                  Rationale
─────────────────────────────────────────────────────────────────────────
idx_user_email          users           {email}                 Login queries
idx_user_token          users           {token}                 Auth verification
idx_task_user_status    tasks           {userId, status}        Fetch user tasks
idx_task_priority       tasks           {priority}              Sort by priority
idx_task_deadline       tasks           {deadline}              Urgency calc
idx_task_category       tasks           {category}              Delay history
idx_habit_user          habits           {userId}               Fetch user habits
idx_actlog_user_time    activity_logs   {userId, timestamp}     Recent logs query
idx_workspace_owner     workspaces      {ownerId}               User workspaces
idx_workspace_code      workspaces      {inviteCode}            Join by code
```

---

**Chapter 4 Complete**
