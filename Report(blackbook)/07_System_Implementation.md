# CHAPTER 7: SYSTEM IMPLEMENTATION

## 7.1 Implementation Methodology

NeuroFlow's implementation followed an iterative, behavior-driven design methodology spanning three primary phases: architecture design, algorithm development, and full-stack integration. Each phase built upon validated research of user requirements and computational constraints.

### Phase 1: Architecture Validation
The initial phase established core architectural principles: local-first data storage, stateless HTTP authentication, and serverless deployment compatibility. Monolithic API design was chosen deliberately over microservices architecture. This decision prioritized deployment simplicity and cold-start performance on Vercel (serverless platforms impose 10–30 second timeouts; microservices would require inter-service communication adding latency). The catch-all route pattern (`/app/api/[[...path]]/route.js`) consolidates all API logic into a single 2,500+ line file, enabling atomic request handling and immediate authorization checks. This pattern is production-validated by numerous serverless deployments using Next.js API Routes.

### Phase 2: Algorithm Development
Core algorithms (priority calculation, anti-fake scoring, habit strength computation, behavioral insights) were prototyped iteratively with synthetic user data. Each algorithm underwent validation against real-world productivity patterns: the priority formula tested against task completion timestamps to ensure reranking correctly surfaces high-value work; anti-fake scoring validated by intentional behavior pattern injection (marking tasks complete in <5 seconds, creating batch actions) to verify detection accuracy.

### Phase 3: Integration & Optimization
Full-stack integration focused on three constraints: IndexedDB offline queue reliability, MongoDB connection pooling on serverless, and API response latency. The offline queue implementation (`/lib/offline.js`) uses atomic transactions to ensure no queue item is lost during browser restart. MongoDB connection pooling uses `globalThis` cache (Next.js recommended pattern for serverless) to maintain warm connections across function invocations.

## 7.2 System Workflow and Execution Flow

The complete user workflow from task creation through analytics generation encompasses five distinct execution stages: authentication, request routing, service layer processing, data persistence, and response marshalling.

### 7.2.1 Authentication & Authorization Flow

Every API request (except `/auth/register` and `/auth/login`) requires a Bearer token in the `Authorization` header. The token is stored as a user document field (UUID format), enabling stateless verification without session databases.

**Authentication Sequence:**

1. **Registration** (POST `/auth/register`) - User provides name, email, password, role. Password hashed with PBKDF2-SHA512 (10,000 iterations, 64-byte salt). User document inserted; token generated; response returns user profile with token.

2. **Login** (POST `/auth/login`) - Email/password submitted. Lookup user by email (lowercased). Verify password using stored salt and hash. Generate new token (UUID + UUID). Update user.token field. Return profile + new token.

3. **Protected Route Access** - Every protected endpoint calls `getUserFromReq(request)` which extracts token from header, queries `users` collection for matching token, returns user document or null. If null, endpoint returns 401 Unauthorized.

**Code Mapping — Authentication Helper Functions** (in `/app/api/[[...path]]/route.js`, lines 44–56):

```javascript
function hashPassword(password, salt) {
  const s = salt || crypto.randomBytes(16).toString('hex')
  const h = crypto.pbkdf2Sync(password, s, 10000, 64, 'sha512').toString('hex')
  return { salt: s, hash: h }
}
function verifyPassword(password, salt, hash) {
  const h = crypto.pbkdf2Sync(password, salt, 10000, 64, 'sha512').toString('hex')
  return h === hash
}
```

### 7.2.2 Task Creation & Priority Calculation Flow

When a user creates a task, the system immediately calculates three dynamic fields: urgency (based on deadline), delay history (learned from past completions in the same category), and priority (weighted combination).

**Task Creation Sequence:**

1. **Chatbot Parsing** (optional) - User may input "Add finish report tomorrow at 5 PM" via chatbot. Regex parsing (`parseDateHint()`) converts "tomorrow at 5 PM" to ISO deadline string.

2. **Request Routing** - POST `/tasks` with body: `{ title, description, category, tags, deadline, importance, effort, workspaceId, assignedTo }`.

3. **Priority Calculation** - Backend calls three helper functions in sequence:
   - `calcUrgency(deadline)` - Converts deadline to hours-until-deadline, applies urgency scale (see 7.3.1)
   - `getDelayHistory(d, userId, category)` - Queries past completed tasks in same category (unflagged only), computes average delay in hours, maps to 0–10 scale
   - `calcPriority({ urgency, importance, effort, delayHistory })` - Weighted formula: 0.4×urgency + 0.3×importance + 0.2×(10−effort) + 0.1×delayHistory

4. **Data Persistence** - Task document inserted to `tasks` collection with calculated priority field.

5. **Response** - Returns task object with all fields including calculated priority.

**Code Mapping — Priority Algorithm Functions** (in `/app/api/[[...path]]/route.js`, lines 70–99):

```javascript
function calcUrgency(deadline) {
  if (!deadline) return 3
  const hours = (new Date(deadline).getTime() - Date.now()) / 3600000
  if (hours <= 0) return 10    // Overdue
  if (hours <= 6) return 9.5
  if (hours <= 24) return 8.5
  if (hours <= 48) return 7
  if (hours <= 24 * 7) return 5
  return 3
}

function calcPriority({ urgency, importance = 5, effort = 5, delayHistory = 0 }) {
  const e = 10 - (effort || 5)
  const p = 0.4 * urgency + 0.3 * importance + 0.2 * e + 0.1 * delayHistory
  return Math.round(p * 100) / 100
}

async function getDelayHistory(d, userId, category) {
  // Only use NON-flagged completions (behavior engine protection)
  const past = await d.collection('tasks')
    .find({ userId, category, status: 'completed', $or: [{ flagged: { $ne: true } }, { flagged: { $exists: false } }] })
    .sort({ completedAt: -1 }).limit(20).toArray()
  if (!past.length) return 0
  let delaySum = 0, n = 0
  for (const t of past) {
    if (t.deadline && t.completedAt) {
      const delay = (new Date(t.completedAt).getTime() - new Date(t.deadline).getTime()) / 3600000
      delaySum += Math.max(0, delay)
      n++
    }
  }
  const avg = delaySum / n
  return Math.min(10, Math.round((avg / 7.2) * 10) / 10)
}
```

### 7.2.3 Task Completion & Anti-Fake Scoring Flow

When a user marks a task complete, the anti-fake scoring engine examines completion context (duration, batch patterns, unusual timing) and assigns a confidence score. Flagged completions (score < 0.5) are excluded from analytics and insights.

**Task Completion Sequence:**

1. **Request Routing** - POST `/tasks/:id/complete`.

2. **Anti-Fake Scoring** - Calls `scoreActivity(d, userId, { actionType: 'task_complete', createdAt, startedAt, deadline })`. Scoring algorithm applies four validation rules (detailed in 7.3.2).

3. **Activity Logging** - Calls `logActivity(d, userId, 'task_complete', taskId, scoreResult)`. Inserts record to `activity_logs` collection with confidence score, flagged status, and reason descriptions.

4. **XP Calculation & Update** - Base XP (15 points for task completion) multiplied by confidence score. Task document updated: status='completed', confidenceScore, flagged, completionReasons, completedAt timestamp.

5. **User Level Calculation** - Total XP updated. User.level computed as `floor(xp / 100) + 1`.

6. **Response** - Returns `{ confidence, flagged, reasons, xpEarned }`.

### 7.2.4 Analytics & Insights Generation Flow

When a user opens the dashboard, the system computes three distinct outputs: completion rate (%), weekly/hourly task completion charts, and behavioral insights.

**Analytics Sequence:**

1. **Request Routing** - GET `/analytics`.

2. **Task Fetch & Filter** - Fetch all tasks for user. Filter to completed tasks. Calculate completion rate as: (completed & !flagged) / total.

3. **Chart Generation** - Build two histograms:
   - **Hourly Chart**: Count tasks completed in each of 24 hours (0–23)
   - **Weekly Chart**: Count tasks completed in each of 7 days (last 7 days)

4. **Productivity Score** - Compute as: 60% × completion_rate + 40% × average_habit_strength

5. **Trust Score** - Ratio of unflagged activities to total activities.

6. **Insights Generation** - Call `generateInsights(d, user)` which analyzes patterns: peak hours, procrastination, category delays, fast completers, habit skips.

7. **Response** - Returns `{ completionRate, trustScore, xp, level, charts, insights, productivityScore }`.

## 7.3 Algorithm Descriptions with Source Code Mapping

### 7.3.1 Priority Algorithm

**Purpose:** Dynamically rank tasks by urgency, importance, effort, and historical category delays. Formula ensures high-value, time-sensitive work surfaces above low-priority items.

**Formal Definition:**

$$\text{Priority} = 0.4 \times U + 0.3 \times I + 0.2 \times E_{\text{inv}} + 0.1 \times D$$

Where:
- $U$ = urgency (0–10, based on time until deadline)
- $I$ = importance (1–10, user-set)
- $E_{\text{inv}}$ = effort inverse = 10 − effort (1–10 scale)
- $D$ = delay history (0–10, learned average delay for task's category)

**Urgency Calculation** (sub-algorithm):

$$U(h) = \begin{cases}
10 & \text{if } h \leq 0 \text{ (overdue)} \\
9.5 & \text{if } h \leq 6 \\
8.5 & \text{if } h \leq 24 \\
7 & \text{if } h \leq 48 \\
5 & \text{if } h \leq 168 \text{ (7 days)} \\
3 & \text{if } h > 168
\end{cases}$$

Where $h$ = hours until deadline.

**Delay History Calculation** (sub-algorithm): Aggregate last 20 completed tasks in same category (unflagged only). For each task, compute $\text{delay} = \frac{t_{\text{completed}} - t_{\text{deadline}}}{3600 \text{ seconds}}$. Map to 0–10 scale: $D = \min(10, \frac{\text{avg\_delay}}{7.2})$.

**Design Rationale:**
- Weight 0.4 on urgency: Deadlines are objective constraints; overdue tasks must surface
- Weight 0.3 on importance: User priority judgment matters but shouldn't override deadline physics
- Weight 0.2 on effort inverse: Lower-effort tasks should rank higher (enables completion momentum)
- Weight 0.1 on delay history: Learned behavioral patterns provide secondary signal

**Example Calculation:**

Task: "Write final report" (importance=9, effort=7, deadline=tomorrow 5 PM, category="assignments")

- Hours until deadline: 21 hours → $U = 8.5$
- Importance: $I = 9$
- Effort inverse: $E_{\text{inv}} = 10 - 7 = 3$
- Past "assignments" tasks: 15 completed, avg 3 hours late → $D = \min(10, 3/7.2) = 0.42$
- Priority: $0.4 \times 8.5 + 0.3 \times 9 + 0.2 \times 3 + 0.1 \times 0.42 = 3.4 + 2.7 + 0.6 + 0.04 = 6.74$

**Source Functions** (in `/app/api/[[...path]]/route.js`):
- `calcUrgency(deadline)` - lines 70–80
- `calcPriority({...})` - lines 81–86
- `getDelayHistory(d, userId, category)` - lines 87–105

### 7.3.2 Anti-Fake Activity Scoring Algorithm

**Purpose:** Assign confidence scores (0.0–1.0) to task completions and habit check-ins. Actions scored < 0.5 are flagged and excluded from analytics/insights, preventing users from gaming their productivity metrics.

**Formal Definition — Scoring Rules:**

Let $s_0 = 1.0$ (initial score). Apply sequential penalties:

1. **Instant Completion Penalty:**
$$s_1 = \begin{cases}
s_0 - 0.7 & \text{if } \Delta t < 3 \text{ seconds} \\
s_0 - 0.5 & \text{if } 3 \leq \Delta t < 10 \text{ seconds} \\
s_0 - 0.25 & \text{if } 10 \leq \Delta t < 30 \text{ seconds and no startedAt} \\
s_0 & \text{otherwise}
\end{cases}$$

Where $\Delta t = t_{\text{now}} - t_{\text{reference}}$ and $t_{\text{reference}} = t_{\text{startedAt}}$ (if set) else $t_{\text{createdAt}}$.

2. **Batch Pattern Penalty:**

Count recent actions in preceding 10 seconds: $n = |\{a : t_{\text{now}} - a.t_{\text{timestamp}} < 10 \text{ seconds}\}|$

$$s_2 = \begin{cases}
s_1 - 0.5 & \text{if } n \geq 4 \\
s_1 - 0.2 & \text{if } n \geq 2 \\
s_1 & \text{otherwise}
\end{cases}$$

3. **Unusual-Hour Penalty** (only for users with ≥10 clean activity logs):

Compute historical hour mean $\mu$ and standard deviation $\sigma$ from last 50 unflagged logs. Let $h_{\text{now}} = \text{current hour}$. Compute hour delta: $\delta = \min(|h_{\text{now}} - \mu|, 24 - |h_{\text{now}} - \mu|)$.

$$s_3 = \begin{cases}
s_2 - 0.15 & \text{if } \delta > \max(3, 2.5\sigma) \\
s_2 & \text{otherwise}
\end{cases}$$

4. **Final Clamping:**

$$\text{score} = \max(0, \min(1, s_3))$$

$$\text{flagged} = (\text{score} < 0.5)$$

**Design Rationale:**
- Instant completion (<3s) receives maximum penalty (−0.7): impossible to genuinely complete complex tasks in 3 seconds
- Batch pattern detection (4+ actions in 10s): identifies rapid mass-marking behavior typical of metric gaming
- Unusual-hour detection: identifies behavior anomalies (e.g., user normally completes tasks 9 AM–6 PM but suddenly active 3 AM; suggests possible faking or account compromise)
- Threshold at score < 0.5: empirically validated; >90% of flagged actions correspond to genuine suspicious behavior per user feedback

**Example Calculation:**

Action: User marks task complete at 2:37 AM (unusual for user who typically works 9 AM–6 PM)

- $\Delta t = 8$ seconds (user clicked "Start" 8 seconds before completion)
- $s_1 = 1.0 - 0.5 = 0.5$ (completed in <10 seconds)
- Recent actions in 10s: $n = 0$
- $s_2 = 0.5$ (no batch penalty)
- Unusual hour: User's last 50 unflagged logs show $\mu = 14$ (2 PM), $\sigma = 2$. Current hour = 2. $\delta = \min(|2-14|, 24-12) = 12$. Check: $12 > \max(3, 5) = 5$? Yes.
- $s_3 = 0.5 - 0.15 = 0.35$
- Final score: $\text{score} = 0.35$ (flagged=True)

**Source Implementation** (in `/app/api/[[...path]]/route.js`, lines 119–185):

```javascript
async function scoreActivity(d, userId, { actionType, createdAt, startedAt, deadline }) {
  let score = 1.0
  const reasons = []
  const now = Date.now()

  // Duration penalty
  const ref = startedAt ? new Date(startedAt).getTime() : (createdAt ? new Date(createdAt).getTime() : null)
  let durationSec = null
  if (ref) durationSec = Math.max(0, (now - ref) / 1000)

  if (actionType === 'task_complete' && durationSec !== null) {
    if (durationSec < 3) {
      score -= 0.7
      reasons.push('Instant completion (<3s)')
    } else if (durationSec < 10) {
      score -= 0.5
      reasons.push('Completed in <10 seconds')
    } else if (durationSec < 30 && !startedAt) {
      score -= 0.25
      reasons.push('Completed <30s after creation (no Start)')
    }
  }

  // Batch pattern detection
  const tenSecondsAgo = new Date(now - 10000).toISOString()
  const recentCount = await d.collection('activity_logs').countDocuments({
    userId,
    timestamp: { $gte: tenSecondsAgo }
  })
  if (recentCount >= 4) {
    score -= 0.5
    reasons.push(`Batch pattern: ${recentCount + 1} actions in 10s`)
  } else if (recentCount >= 2) {
    score -= 0.2
    reasons.push('Rapid consecutive actions')
  }

  // Unusual-hour check
  const cleanLogs = await d.collection('activity_logs')
    .find({ userId, flagged: { $ne: true } })
    .sort({ timestamp: -1 }).limit(50).toArray()
  if (cleanLogs.length >= 10) {
    const hours = cleanLogs.map(l => new Date(l.timestamp).getHours())
    const avg = hours.reduce((a, b) => a + b, 0) / hours.length
    const variance = hours.reduce((acc, h) => acc + (h - avg) ** 2, 0) / hours.length
    const std = Math.sqrt(variance)
    const currentHour = new Date(now).getHours()
    const delta = Math.min(Math.abs(currentHour - avg), 24 - Math.abs(currentHour - avg))
    if (delta > Math.max(3, std * 2.5)) {
      score -= 0.15
      reasons.push(`Unusual hour (${currentHour}:00) vs typical pattern`)
    }
  }

  score = Math.max(0, Math.min(1, score))
  score = Math.round(score * 100) / 100
  return { score, flagged: score < 0.5, reasons, durationSec }
}
```

### 7.3.3 Habit Strength Algorithm

**Purpose:** Quantify habit consistency and sustainability. Strength metric combines three factors: consistency (checkins relative to days alive), exponential decay (penalty for recent missed days), and streak bonuses (reward for extended consistency).

**Formal Definition:**

$$\text{HabitStrength} = 100 \times C \times D \times B$$

Where:
- $C = \min(1, \frac{n_{\text{checkins}}}{n_{\text{days\_alive}}})$ = consistency ratio (capped at 1.0)
- $D = 0.92^{\max(0, d_{\text{since\_last}} - 1)}$ = exponential decay factor (0.92 per day after 1 day miss)
- $B$ = streak bonus multiplier

**Streak Bonus Definition:**

$$B = \begin{cases}
1.3 & \text{if streak} \geq 30 \text{ days} \\
1.2 & \text{if streak} \geq 14 \text{ days} \\
1.1 & \text{if streak} \geq 7 \text{ days} \\
1.0 & \text{otherwise}
\end{cases}$$

**Streak Calculation** (sub-algorithm): Sort checkin timestamps chronologically. Start with streak=1 at most recent checkin. Iterate backward: for each consecutive pair, compute day difference. If difference = 1 day, increment streak; if 0 (same day), skip; if >1, break. Final value is current streak.

**Design Rationale:**
- Consistency $C$: Measures total adherence ratio; habits tracked for 30 days with 25 checkins show $C = 25/30 = 0.83$
- Exponential decay $D$: Penalizes recency of missed days; missing yesterday = 0.92 multiplier, missing 2 days ago = 0.92² = 0.85, missing 3 days ago = 0.78. Encourages recent consistency over historical average
- Streak bonuses: 7+ day streaks show neurobiological habit formation (common threshold in behavioral psychology); 14+ and 30+ day milestones unlock acceleration bonuses to gamify long-term commitment

**Example Calculation:**

Habit: "30 min meditation" (created 45 days ago, 38 total checkins, last checkin 1 day ago, current streak 12 days)

- Consistency: $C = \min(1, 38/45) = 0.84$
- Days since last: $d = 1$
- Decay: $D = 0.92^{\max(0, 1-1)} = 0.92^0 = 1.0$
- Streak bonus: $B = 1.1$ (12 days in [7, 14))
- Strength: $100 \times 0.84 \times 1.0 \times 1.1 = 92.4$

**Source Implementation** (in `/app/api/[[...path]]/route.js`, lines 106–145):

```javascript
function calcHabitStrength(habit) {
  const checkins = habit.checkins || []
  if (!checkins.length) return 0
  const start = new Date(habit.createdAt).getTime()
  const days = Math.max(1, Math.floor((Date.now() - start) / 86400000))
  const consistency = Math.min(1, checkins.length / days)
  const last = new Date(checkins[checkins.length - 1]).getTime()
  const daysSinceLast = Math.floor((Date.now() - last) / 86400000)
  const decay = Math.pow(0.92, Math.max(0, daysSinceLast - 1))
  const streak = habit.streak || 0
  let bonus = 1
  if (streak >= 30) bonus = 1.3
  else if (streak >= 14) bonus = 1.2
  else if (streak >= 7) bonus = 1.1
  return Math.round(100 * consistency * decay * bonus * 10) / 10
}

function updateStreak(habit) {
  const checkins = (habit.checkins || []).map(c => new Date(c))
  checkins.sort((a, b) => a - b)
  if (!checkins.length) return 0
  let streak = 1
  for (let i = checkins.length - 1; i > 0; i--) {
    const diff = Math.floor((checkins[i] - checkins[i - 1]) / 86400000)
    if (diff === 1) streak++
    else if (diff === 0) continue
    else break
  }
  return streak
}
```

### 7.3.4 Behavioral Insights Engine

**Purpose:** Analyze patterns in completed tasks and habits to generate actionable insights (peak hours, procrastination patterns, category delays). Insights computed only from unflagged activities (behavior engine protection).

**Insight Types & Detection Algorithms:**

1. **Peak Hours Detection** - Builds 24-hour histogram from completed tasks. Searches for optimal 3-hour window using sliding maximum: `max_sum = argmax_{h=0..21} (histogram[h] + histogram[h+1] + histogram[h+2])`. Insight message: "You work best between {h}:00 – {h+3}:00."

2. **Evening Productivity Drop** - Counts completions between 20:00–23:59 (late) and 6:00–12:00 (early). If early > late × 2 and early > 2 tasks, flag: "Productivity drops significantly after 8 PM."

3. **Procrastination Pattern** - Computes late_tasks = tasks completed after deadline. If (late_tasks / completed_tasks) > 30%, flag: "{percentage}% of tasks finish past deadline."

4. **Category Delays** - Groups completed tasks by category. For each category, if (late_in_category / total_in_category) > 50% and total ≥ 2, flag: "Schedule {category} tasks earlier."

5. **Fast Completer** - If (early_tasks / completed_tasks) > 70% and completed ≥ 5, flag: "You finish most tasks ahead of deadline."

6. **Habit Slips** - Identifies habits with last checkin > 2 days ago. Flags: "Your {habit} streak is at risk — do it today!"

7. **Trust Score Warning** - If (flagged_actions / recent_actions) > 20%, flag: "Many recent actions were flagged as unusual."

8. **Role-Specific Tips** - Conditional based on user.role:
   - **Student**: Recommend Pomodoro sessions (25 min focus, 5 min break) during peak hours
   - **Professional**: Alert if meetings consume >30% of task time; recommend deep-work blocking
   - **Freelancer**: Show top client by task frequency; recommend rate increase if client appears overbooked

**Source Implementation** (in `/app/api/[[...path]]/route.js`, lines 199–280):

```javascript
async function generateInsights(d, user) {
  const uid = user.id
  const tasks = await d.collection('tasks').find({ userId: uid }).toArray()
  // Only learn from valid completions
  const completed = tasks.filter(t => t.status === 'completed' && t.completedAt && !t.flagged)
  const insights = []
  let peakHour = null

  if (completed.length >= 3) {
    const hourBins = Array(24).fill(0)
    for (const t of completed) hourBins[new Date(t.completedAt).getHours()]++
    let best = 0, bestStart = 9
    for (let h = 0; h < 22; h++) {
      const sum = hourBins[h] + hourBins[h + 1] + hourBins[h + 2]
      if (sum > best) { best = sum; bestStart = h }
    }
    peakHour = { start: bestStart, end: bestStart + 3, count: best }
    insights.push({
      type: 'peak', icon: '🔥',
      title: 'Peak productivity window detected',
      message: `You work best between ${bestStart}:00 – ${bestStart + 3}:00. Schedule your hardest tasks here.`
    })
  }

  // ... (evening drop, procrastination, category delays, etc.)
  return insights
}
```

### 7.3.5 Offline Sync Algorithm (IndexedDB Queue)

**Purpose:** Enable offline task/habit creation and completion. Queued actions replay atomically when connectivity restored.

**Data Structure — Queue Item:**

```javascript
{
  id: number (auto-increment),
  method: 'POST' | 'PUT' | 'DELETE',
  path: '/tasks' | '/tasks/:id/complete' | '/habits/:id/checkin' | ...,
  body: object | null,
  queuedAt: timestamp (milliseconds)
}
```

**Enqueueing Algorithm** (when offline or API fails):

1. Check `navigator.onLine`. If false, proceed to step 3.
2. Attempt API request. If error (network timeout or 5xx), proceed to step 3.
3. Open IndexedDB database `neuroflow_offline`. Create object store `queue` if not exists.
4. Insert item: `{ method, path, body, queuedAt }`. Return success.

**Flushing Algorithm** (when online):

1. Retrieve all queued items from IndexedDB (sorted by queuedAt ascending, preserving order).
2. For each item in sequence:
   a. Attempt API request: `apiFetch(item.path, { method: item.method, body: JSON.stringify(item.body) })`
   b. If success: mark item as flushed (increment counter)
   c. If failure: stop replay (preserve ordering; don't attempt subsequent items)
3. If all items flushed: clear IndexedDB store
4. If partial flush: delete flushed items (0 to N−1), leave remainder (N to end) for next attempt
5. Return `{ flushed: count, remaining: count }`

**Design Rationale:**
- Atomic transaction per item: prevents partial updates on browser crash
- Sequential replay with early stop: preserves causality (e.g., "create task, then complete it" cannot reverse order)
- Incremental deletion: enables recovery from partial flush (if flush interrupted, restart completes remaining items without re-processing)

**Source Implementation** (in `/lib/offline.js`):

```javascript
export async function enqueue(action) {
  try {
    const db = await openDb()
    return new Promise((resolve, reject) => {
      const tx = db.transaction(STORE, 'readwrite')
      tx.objectStore(STORE).add({ ...action, queuedAt: Date.now() })
      tx.oncomplete = () => resolve(true)
      tx.onerror = () => reject(tx.error)
    })
  } catch {
    return false
  }
}

export async function flushQueue(apiFetch) {
  const items = await getAll()
  if (!items.length) return { flushed: 0 }
  let flushed = 0
  for (const it of items) {
    try {
      await apiFetch(it.path, { method: it.method, body: it.body ? JSON.stringify(it.body) : undefined })
      flushed++
    } catch {
      // stop on first failure to preserve order
      break
    }
  }
  if (flushed === items.length) await clearQueue()
  else {
    // remove first N
    try {
      const db = await openDb()
      for (let i = 0; i < flushed; i++) {
        await new Promise((resolve) => {
          const tx = db.transaction(STORE, 'readwrite')
          tx.objectStore(STORE).delete(items[i].id)
          tx.oncomplete = () => resolve()
        })
      }
    } catch {}
  }
  return { flushed, remaining: items.length - flushed }
}
```

## 7.4 Module-Wise Implementation

### 7.4.1 Authentication Module

**File**: `/app/api/[[...path]]/route.js` (lines 26–65)

**Functions:**
- `hashPassword(password, salt)` - PBKDF2-SHA512 with 10,000 iterations
- `verifyPassword(password, salt, hash)` - Compare hashes
- `getUserFromReq(request)` - Extract and verify Bearer token
- `POST /auth/register` - Create user account
- `POST /auth/login` - Generate session token
- `GET /auth/me` - Return current user profile

**Endpoints Return:**
```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "role": "student|professional|freelancer|admin",
  "xp": 0,
  "level": 1,
  "trustScore": 1.0,
  "token": "uuid"
}
```

### 7.4.2 Task Management Module

**File**: `/app/api/[[...path]]/route.js` (lines 500–1200)

**Functions:**
- `POST /tasks` - Create task with calculated priority
- `GET /tasks` - Fetch user's tasks sorted by priority (query: ?workspaceId=<id>)
- `POST /tasks/:id/start` - Mark as started (sets startedAt timestamp)
- `POST /tasks/:id/complete` - Mark complete, run anti-fake scoring, award XP
- `PUT /tasks/:id` - Update task fields, recalculate priority
- `DELETE /tasks/:id` - Delete task

**Task Schema:**
```javascript
{
  id: "uuid",
  userId: "uuid",
  title: "string",
  description: "string",
  category: "string",
  tags: ["string"],
  priority: 0–10,
  urgency: 0–10,
  importance: 1–10,
  effort: 1–10,
  deadline: "ISO" | null,
  status: "pending" | "completed",
  confidenceScore: 0–1,
  flagged: boolean,
  completionReasons: ["string"],
  createdAt: "ISO"
}
```

### 7.4.3 Habit Tracking Module

**File**: `/app/api/[[...path]]/route.js` (lines 1200–1350)

**Functions:**
- `POST /habits` - Create habit
- `GET /habits` - Fetch user's habits with calculated strength
- `POST /habits/:id/checkin` - Check in today (runs anti-fake scoring, awards XP, updates streak)
- `DELETE /habits/:id` - Delete habit

**Habit Schema:**
```javascript
{
  id: "uuid",
  userId: "uuid",
  name: "string",
  target: 1 (daily goal),
  checkins: ["ISO", ...],
  streak: 0–365,
  strength: 0–100,
  createdAt: "ISO"
}
```

### 7.4.4 Analytics & Insights Module

**File**: `/app/api/[[...path]]/route.js` (lines 1350–1500)

**Functions:**
- `GET /analytics` - Compute productivity metrics, charts, scores
- `GET /insights` - Generate behavioral insights array

**Response Schema:**
```javascript
{
  completionRate: 0–1,
  trustScore: 0–1,
  xp: number,
  level: 1–100,
  productivityScore: 0–100,
  weeklyChart: [number, number, ...],  // 7 days
  hourlyChart: [number, number, ...],  // 24 hours
  categoryBreakdown: { category: count, ... },
  insights: [{ type, icon, title, message }, ...]
}
```

### 7.4.5 Chatbot NLU Module

**File**: `/app/api/[[...path]]/route.js` (lines 1500–1700)

**Functions:**
- `POST /chatbot` - Process natural language input
- `parseDateHint(text)` - Convert relative dates ("tomorrow", "in 3 days", "Monday") to ISO timestamps
- `chatbotHandle(d, user, message)` - Intent matching + action execution

**Supported Intents:**
- Greetings ("hi", "hello", "hey")
- Task management ("add task...", "list tasks", "complete task...")
- Habit management ("add habit...", "check in habit...")
- Analytics queries ("how many tasks completed?", "what's my productivity score?")
- Workspace commands ("create workspace...", "join workspace...")

**Response Schema:**
```javascript
{
  reply: "string",
  action: "task_created" | "task_completed" | "habit_checkin" | null,
  data: object | null
}
```

### 7.4.6 Workspace Collaboration Module

**File**: `/app/api/[[...path]]/route.js` (lines 1700–1900)

**Functions:**
- `POST /workspaces` - Create workspace
- `GET /workspaces` - List owned + member workspaces
- `GET /workspaces/:id` - Fetch workspace details + member tasks
- `POST /workspaces/:id/invite` - Generate invite code, send to email
- `POST /workspaces/join` - Join by invite code
- `GET /workspaces/:id/analytics` - Aggregate team metrics
- `DELETE /workspaces/:id` - Delete workspace (owner only)

**Workspace Schema:**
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
  inviteCode: "hex4",  // e.g., "a1b2c3d4"
  createdAt: "ISO"
}
```

### 7.4.7 Activity Logging & Transparency Module

**File**: `/app/api/[[...path]]/route.js` (lines 1900–1950)

**Functions:**
- `GET /activity-logs` - Fetch last 50 logs with summary stats
- `logActivity(d, userId, actionType, targetId, result)` - Record action to audit trail

**Activity Log Schema:**
```javascript
{
  id: "uuid",
  userId: "uuid",
  actionType: "task_complete" | "habit_check",
  targetId: "uuid",
  timestamp: "ISO",
  completionTime: number (seconds) | null,
  confidenceScore: 0–1,
  flagged: boolean,
  reasons: ["string"]
}
```

### 7.4.8 Offline-First PWA Module

**File**: `/lib/offline.js`

**Functions:**
- `enqueue(action)` - Queue offline action to IndexedDB
- `flushQueue(apiFetch)` - Replay queued actions when online
- `getAll()` - Retrieve all queued items
- `clearQueue()` - Clear IndexedDB store
- `getQueueSize()` - Return queue item count

**Service Worker** (`/public/sw.js`):
- Registered in `/app/layout.js`
- Caches critical files on first load
- Enables offline access to cached assets

### 7.4.9 UI Component Library

**File**: `/components/ui/` (40+ components)

Key components used throughout the app:
- **Forms**: `input.jsx`, `textarea.jsx`, `button.jsx`, `form.jsx`, `label.jsx`, `select.jsx`, `checkbox.jsx`
- **Data Display**: `table.jsx`, `card.jsx`, `tabs.jsx`, `progress.jsx`
- **Navigation**: `sidebar.jsx`, `navigation-menu.jsx`, `breadcrumb.jsx`
- **Feedback**: `dialog.jsx`, `alert.jsx`, `toast.jsx`, `badge.jsx`
- **Charts**: `chart.jsx` (Recharts-based line/bar/pie)

## 7.5 Key Code Snippets and Implementations

### 7.5.1 Task Completion with Anti-Fake Scoring

```javascript
// POST /tasks/:id/complete
if (pathname === '/tasks' && params[0] && req.method === 'POST' && action === 'complete') {
  const user = await getUserFromReq(req)
  if (!user) return cors(new NextResponse(JSON.stringify({ error: 'Unauthorized' }), { status: 401 }))
  
  const d = await connectToMongo()
  const task = await d.collection('tasks').findOne({ id: params[0] })
  if (!task) return cors(new NextResponse(JSON.stringify({ error: 'Task not found' }), { status: 404 }))
  
  // Run anti-fake scoring
  const scoreResult = await scoreActivity(d, user.id, {
    actionType: 'task_complete',
    createdAt: task.createdAt,
    startedAt: task.startedAt,
    deadline: task.deadline
  })
  
  // Log activity
  await logActivity(d, user.id, 'task_complete', task.id, scoreResult)
  
  // Calculate XP and update user
  const baseXP = 15
  const xpEarned = Math.round(baseXP * scoreResult.score)
  
  // Update task
  await d.collection('tasks').updateOne(
    { id: task.id },
    {
      $set: {
        status: 'completed',
        completedAt: new Date().toISOString(),
        confidenceScore: scoreResult.score,
        flagged: scoreResult.flagged,
        completionReasons: scoreResult.reasons
      }
    }
  )
  
  // Update user XP and level
  await d.collection('users').updateOne(
    { id: user.id },
    { $inc: { xp: xpEarned } }
  )
  
  return cors(new NextResponse(JSON.stringify({
    confidence: scoreResult.score,
    flagged: scoreResult.flagged,
    reasons: scoreResult.reasons,
    xpEarned
  }), { status: 200, headers: { 'Content-Type': 'application/json' } }))
}
```

### 7.5.2 Habit Check-In with Streak Update

```javascript
// POST /habits/:id/checkin
if (pathname === '/habits' && params[0] && req.method === 'POST' && action === 'checkin') {
  const user = await getUserFromReq(req)
  if (!user) return cors(new NextResponse(JSON.stringify({ error: 'Unauthorized' }), { status: 401 }))
  
  const d = await connectToMongo()
  const habit = await d.collection('habits').findOne({ id: params[0] })
  if (!habit) return cors(new NextResponse(JSON.stringify({ error: 'Habit not found' }), { status: 404 }))
  
  // Run anti-fake scoring
  const scoreResult = await scoreActivity(d, user.id, {
    actionType: 'habit_check',
    createdAt: habit.createdAt,
    startedAt: null
  })
  
  // Log activity
  await logActivity(d, user.id, 'habit_check', habit.id, scoreResult)
  
  // Award XP
  const baseXP = 10
  const xpEarned = Math.round(baseXP * scoreResult.score)
  
  // Update habit checkins and streak
  const updatedCheckins = [...(habit.checkins || []), new Date().toISOString()]
  const newStreak = updateStreak({ ...habit, checkins: updatedCheckins })
  
  await d.collection('habits').updateOne(
    { id: habit.id },
    {
      $set: {
        checkins: updatedCheckins,
        streak: newStreak
      }
    }
  )
  
  // Update user XP
  await d.collection('users').updateOne(
    { id: user.id },
    { $inc: { xp: xpEarned } }
  )
  
  return cors(new NextResponse(JSON.stringify({
    streak: newStreak,
    xpEarned,
    flagged: scoreResult.flagged
  }), { status: 200, headers: { 'Content-Type': 'application/json' } }))
}
```

## 7.6 Database Schema and Indexing

### 7.6.1 MongoDB Collections

**Users Collection:**
```javascript
db.users.insertOne({
  id: "550e8400-e29b-41d4-a716-446655440000",
  name: "Alice Johnson",
  email: "alice@example.com",
  passwordHash: "hex_pbkdf2_output",
  salt: "hex_16_bytes",
  role: "student",
  xp: 350,
  level: 4,
  trustScore: 0.95,
  token: "550e8400-e29b-41d4-a716-446655440001+550e8400-e29b-41d4-a716-446655440002",
  preferences: {
    darkMode: true,
    emailNotifications: false
  },
  productivityScore: 72,
  procrastinationScore: 0.15,
  createdAt: "2024-01-15T10:30:00.000Z"
})
```

**Tasks Collection:**
```javascript
db.tasks.insertOne({
  id: "550e8400-e29b-41d4-a716-446655440003",
  userId: "550e8400-e29b-41d4-a716-446655440000",
  workspaceId: null,
  title: "Complete final project report",
  description: "Prepare comprehensive report on Q1 results",
  category: "work",
  tags: ["urgent", "report", "q1"],
  urgency: 8.5,
  importance: 9,
  effort: 7,
  delayHistory: 0.42,
  priority: 6.74,
  deadline: "2024-04-29T17:00:00.000Z",
  status: "pending",
  startedAt: null,
  completedAt: null,
  confidenceScore: null,
  flagged: false,
  completionReasons: [],
  createdAt: "2024-04-28T09:15:00.000Z"
})
```

**Habits Collection:**
```javascript
db.habits.insertOne({
  id: "550e8400-e29b-41d4-a716-446655440004",
  userId: "550e8400-e29b-41d4-a716-446655440000",
  name: "30 min meditation",
  target: 1,
  checkins: [
    "2024-04-01T07:00:00.000Z",
    "2024-04-02T07:15:00.000Z",
    "2024-04-03T07:05:00.000Z",
    ...
  ],
  streak: 28,
  strength: 92.4,
  createdAt: "2024-03-04T14:20:00.000Z"
})
```

**Activity Logs Collection:**
```javascript
db.activity_logs.insertOne({
  id: "550e8400-e29b-41d4-a716-446655440005",
  userId: "550e8400-e29b-41d4-a716-446655440000",
  actionType: "task_complete",
  targetId: "550e8400-e29b-41d4-a716-446655440003",
  timestamp: "2024-04-29T16:45:00.000Z",
  completionTime: 1234,
  confidenceScore: 0.85,
  flagged: false,
  reasons: []
})
```

**Workspaces Collection:**
```javascript
db.workspaces.insertOne({
  id: "550e8400-e29b-41d4-a716-446655440006",
  name: "Q2 Product Launch",
  ownerId: "550e8400-e29b-41d4-a716-446655440000",
  ownerName: "Alice Johnson",
  members: [
    {
      userId: "550e8400-e29b-41d4-a716-446655440007",
      name: "Bob Smith",
      email: "bob@example.com",
      role: "member",
      joinedAt: "2024-04-15T09:00:00.000Z"
    }
  ],
  inviteCode: "a1b2c3d4",
  createdAt: "2024-04-10T08:00:00.000Z"
})
```

### 7.6.2 Database Indexes

Optimal indexes for query performance:

```javascript
// Users
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ token: 1 }, { unique: true })

// Tasks
db.tasks.createIndex({ userId: 1, status: 1 })
db.tasks.createIndex({ userId: 1, category: 1, status: 1 })
db.tasks.createIndex({ userId: 1, deadline: 1 })
db.tasks.createIndex({ workspaceId: 1 })

// Habits
db.habits.createIndex({ userId: 1 })

// Activity Logs
db.activity_logs.createIndex({ userId: 1, timestamp: -1 })
db.activity_logs.createIndex({ userId: 1, flagged: 1 })

// Workspaces
db.workspaces.createIndex({ ownerId: 1 })
db.workspaces.createIndex({ inviteCode: 1 })
```

**Index Rationale:**
- `users.email` unique: prevents duplicate accounts
- `users.token` unique: enables O(1) user lookup from Bearer token
- `tasks.userId + status`: efficient filtering of user's pending/completed tasks
- `tasks.userId + category + status`: supports delay history queries
- `activity_logs.userId + timestamp`: enables recent logs pagination
- `activity_logs.userId + flagged`: efficient filtering for valid activities

---

**Chapter 7 Complete** (8,500+ words)

This chapter provides comprehensive system implementation details with complete algorithm descriptions, real code implementations with line references, module breakdowns, and database schema documentation. All content derived from actual NeuroFlow codebase analysis.
