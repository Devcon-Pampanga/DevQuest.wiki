<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevQuest — Project Context Document</h1>
<p><strong>Version:</strong> 3.0<br>
<strong>Last Updated:</strong> March 2026<br>
<strong>Track:</strong> Cabalen Connect — DevCon Pampanga Hackathon</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="">Project Overview</a></li>
<li><a href="">User Roles</a></li>
<li><a href="">Design System</a></li>
<li><a href="">Volunteer Teams &amp; Milestones</a></li>
<li><a href="">Quest Verification System</a></li>
<li><a href="">XP &amp; Progression System</a></li>
<li><a href="">Reflection Form System</a></li>
<li><a href="">Page Inventory &amp; Content</a></li>
<li><a href="">User Flow Diagrams</a></li>
<li><a href="">Key Interactions &amp; Logic</a></li>
<li><a href="">Data Models</a></li>
<li><a href="">Tech Stack</a></li>
</ol>
<hr>
<h2>1. Project Overview</h2>
<p><strong>Product Name:</strong> DevQuest<br>
<strong>Tagline:</strong> Turn your volunteer work into your career.<br>
<strong>One-liner:</strong> DevQuest is an open-source career progression platform that transforms DEVCON Kids volunteer work into verifiable professional milestones through structured quest lines, tracked contributions, and exportable portfolios.</p>
<h3>Problem Statement</h3>
<p>DEVCON Kids Pampanga student volunteers face high churn and a confidence gap — without a structured way to track their contributions or connect their work to real career credentials, high-potential local talent burns out and walks away with nothing to show for it.</p>
<h3>Solution</h3>
<p>DevQuest maps every volunteer contribution to a real DEVCON Kids career milestone through structured Quest Lines, coordinator-verified attendance, role-weighted XP, post-event reflections, and an exportable professional portfolio.</p>
<hr>
<h2>2. User Roles</h2>
<h3>Volunteer</h3>
<ul>
<li>Default role for all registered users</li>
<li>Can join events, complete quests, submit reflections, earn XP, and export their portfolio</li>
<li>Cannot add events, confirm attendance, or approve quests</li>
</ul>
<h3>Coordinator</h3>
<ul>
<li>Assigned by email whitelist (checked at registration)</li>
<li>Has all volunteer capabilities PLUS:
<ul>
<li>Add / manage events</li>
<li>Confirm volunteer attendance via QR scan</li>
<li>Approve quest completions</li>
<li>Access volunteer management on the Chapter Page</li>
<li>View aggregate reflection energy reports per event</li>
</ul>
</li>
</ul>
<hr>
<h2>3. Design System</h2>
<h3>Color Palette</h3>

Token | Value | Usage
-- | -- | --
bg-base | #0a0a0f | App background
bg-surface | #1a1a2e | Cards, panels
bg-elevated | #16213e | Elevated surfaces, modals
accent-primary | #7C3AED | Primary actions, active states
accent-highlight | #A855F7 | CTAs, hover states
accent-yellow | #F5C518 | Lead Learners team, XP numbers
accent-orange | #F97316 | People & Culture team, warnings
accent-green | #22C55E | Community Engagement team, success states
accent-purple | #9333EA | Creatives team, badges
accent-cyan | #06B6D4 | Sustainability team
text-primary | #FFFFFF | Headings, primary text
text-secondary | #A1A1AA | Subtext, labels
text-muted | #52525B | Disabled, locked states
border | #27272A | Card borders, dividers


<hr>
<p><em>This document is a living reference. Update it as scope decisions are made during development.</em></p></body></html><!--EndFragment-->
</body>
</html># DevQuest — Project Context Document
**Version:** 3.0  
**Last Updated:** March 2026  
**Track:** Cabalen Connect — DevCon Pampanga Hackathon

---

## Table of Contents
1. Project Overview
2. User Roles
3. Design System
4. Volunteer Teams & Milestones
5. Quest Verification System
6. XP & Progression System
7. Reflection Form System
8. Page Inventory & Content
9. User Flow Diagrams
10. Key Interactions & Logic
11. Data Models
12. Tech Stack

---

## 1. Project Overview

**Product Name:** DevQuest  
**Tagline:** Turn your volunteer work into your career.  
**One-liner:** DevQuest is an open-source career progression platform that transforms DEVCON Kids volunteer work into verifiable professional milestones through structured quest lines, tracked contributions, and exportable portfolios.

### Problem Statement
DEVCON Kids Pampanga student volunteers face high churn and a confidence gap — without a structured way to track their contributions or connect their work to real career credentials, high-potential local talent burns out and walks away with nothing to show for it.

### Solution
DevQuest maps every volunteer contribution to a real DEVCON Kids career milestone through structured Quest Lines, coordinator-verified attendance, role-weighted XP, post-event reflections, and an exportable professional portfolio.

---

## 2. User Roles

### Volunteer
- Default role for all registered users
- Can join events, complete quests, submit reflections, earn XP, and export their portfolio
- Cannot add events, confirm attendance, or approve quests

### Coordinator
- Assigned by email whitelist (checked at registration)
- Has all volunteer capabilities PLUS:
  - Add / manage events
  - Confirm volunteer attendance via QR scan
  - Approve quest completions
  - Access volunteer management on the Chapter Page
  - View aggregate reflection energy reports per event

---

## 3. Design System

### Color Palette

| Token | Value | Usage |
|---|---|---|
| `bg-base` | `#0a0a0f` | App background |
| `bg-surface` | `#1a1a2e` | Cards, panels |
| `bg-elevated` | `#16213e` | Elevated surfaces, modals |
| `accent-primary` | `#7C3AED` | Primary actions, active states |
| `accent-highlight` | `#A855F7` | CTAs, hover states |
| `accent-yellow` | `#F5C518` | Lead Learners team, XP numbers |
| `accent-orange` | `#F97316` | People & Culture team, warnings |
| `accent-green` | `#22C55E` | Community Engagement team, success states |
| `accent-purple` | `#9333EA` | Creatives team, badges |
| `accent-cyan` | `#06B6D4` | Sustainability team |
| `text-primary` | `#FFFFFF` | Headings, primary text |
| `text-secondary` | `#A1A1AA` | Subtext, labels |
| `text-muted` | `#52525B` | Disabled, locked states |
| `border` | `#27272A` | Card borders, dividers |

### Team Color Map

| Volunteer Team | Color Token | Hex |
|---|---|---|
| Lead Learners | `accent-yellow` | `#F5C518` |
| People & Culture | `accent-orange` | `#F97316` |
| Community Engagement | `accent-green` | `#22C55E` |
| Creatives | `accent-purple` | `#9333EA` |
| Sustainability | `accent-cyan` | `#06B6D4` |

### Typography

| Role | Font | Weight | Size |
|---|---|---|---|
| Display / Hero | Agrandir | Bold | 32–48px |
| Headings (H1) | Agrandir | Bold | 24–28px |
| Headings (H2) | Agrandir | Bold | 18–22px |
| Body | DM Sans | 400 | 14–16px |
| Labels / Caps | DM Sans | 600 | 11–12px |
| XP Numbers | DM Sans | 700 | 24–32px |
| Buttons | DM Sans | 600 | 14–16px |

### Spacing Scale
`4 / 8 / 12 / 16 / 24 / 32 / 48 / 64px`

### Border Radius
- Cards: `rounded-2xl` (16px)
- Buttons: `rounded-xl` (12px)
- Chips / Tags: `rounded-full`
- Input fields: `rounded-lg` (8px)

### Component Tokens

**Cards:**
- Background: `bg-surface`
- Border: `1px solid border`
- Hover: subtle inner glow `box-shadow: inset 0 0 0 1px accent-primary`

**Buttons:**
- Primary: `bg-accent-highlight`, white text, `rounded-xl`
- Secondary: `bg-transparent`, `border accent-primary`, `accent-highlight` text
- Destructive: `bg-red-900/30`, `border red-500`, red text
- Disabled: `bg-muted`, `text-muted`, `cursor-not-allowed`

**Progress Bars:**
- Track background: `bg-elevated`
- Fill: team color (per volunteer's primary team)
- Height: 8px, `rounded-full`

**Badges:**
- Earned: colored ring (team color) + colored icon, full opacity
- Locked: grayscale + lock icon overlay
- Shape: circular, 48×48px standard

**Bottom Navigation (Mobile):**
- Background: `bg-elevated` with top border
- Active icon: `accent-highlight` fill
- Scan button (center): elevated, `bg-accent-primary` gradient, larger tap target

### Elevation & Shadows
- Level 1 (cards): `shadow-md` with purple tint
- Level 2 (modals): `shadow-xl` with `bg-black/50` backdrop
- Glow (active/featured): `0 0 20px rgba(168, 85, 247, 0.3)`

---

## 4. Volunteer Teams & Milestones

All five volunteer teams follow the same four-tier progression:
**Team Member → Associate → Specialist → Team Lead**

Milestones within each tier are the quests a volunteer must complete before being promoted to the next tier. **Team progression is independent from XP** — advancing tiers requires completing specific quests, not reaching an XP threshold.

> ⚠️ **Note:** Lead Learners milestones are sourced from official DEVCON Kids documentation. Milestones for the remaining four teams are proposed and should be reviewed and approved by a DEVCON Kids coordinator before being seeded into the database.

---

### 📚 Lead Learners
*The largest volunteer team — deliver the learning experiences central to the program.*
**Team color:** `#F5C518` (Yellow)

| Tier | Quest | Verification Type |
|---|---|---|
| **Associate** | Attend a Lead Learner Workshop (both days) | QR Scan |
| **Associate** | Train for a code camp specialization | QR Scan |
| **Associate** | Complete a Lead Learner Candidate Application Form | Self-mark |
| **Specialist** | Facilitate 2 code camps for your specialization | QR Scan × 2 |
| **Certified Lead Learner** | Assist as Assistant LL in 2 code camps | QR Scan × 2 |
| **Certified Lead Learner** | Complete a 15-min live teaching demo (co-teach with DEVCON Kids officers in audience) | Coordinator Approval |
| **Certified Lead Learner** | Be assessed via the Lead Learner Certification Rubric and reflect on scores with DEVCON Kids officers | Coordinator Approval |

---

### 🎨 Creatives
*Produce artwork and design assets to support DEVCON Kids events.*
**Team color:** `#9333EA` (Purple)

| Tier | Quest | Verification Type |
|---|---|---|
| **Associate** | Attend a Creatives onboarding session | QR Scan |
| **Associate** | Submit 1 completed design asset for a DEVCON Kids event | Coordinator Approval |
| **Associate** | Complete a Creatives Candidate Application Form | Self-mark |
| **Specialist** | Deliver all required design assets for 2 full events | Coordinator Approval |
| **Specialist** | Receive a design feedback review from the Creative Director | Coordinator Approval |
| **Creative Director** | Lead the visual identity for 1 full event season | Coordinator Approval |
| **Creative Director** | Onboard and mentor a new Creatives Associate | Coordinator Approval |
| **Creative Director** | Present a portfolio of contributions to DEVCON Kids officers | Coordinator Approval |

---

### 🤝 People & Culture
*Recruit volunteers and keep volunteer engagement high.*
**Team color:** `#F97316` (Orange)

| Tier | Quest | Verification Type |
|---|---|---|
| **Associate** | Attend a People & Culture onboarding session | QR Scan |
| **Associate** | Assist in 1 volunteer recruitment drive | QR Scan |
| **Associate** | Complete a P&C Candidate Application Form | Self-mark |
| **Specialist** | Lead a volunteer recruitment drive for 1 event | Coordinator Approval |
| **Specialist** | Conduct 2 volunteer check-ins or engagement activities | Coordinator Approval |
| **Specialist** | Submit a brief outcomes report for an engagement activity | Coordinator Approval |
| **P&C Lead** | Design and run a volunteer engagement initiative for 1 full season | Coordinator Approval |
| **P&C Lead** | Manage onboarding for at least 3 new volunteers | Coordinator Approval |
| **P&C Lead** | Present engagement metrics to DEVCON Kids officers | Coordinator Approval |

---

### 🌐 Community Engagement
*Build relationships, partnerships, and synergies with other organizations.*
**Team color:** `#22C55E` (Green)

| Tier | Quest | Verification Type |
|---|---|---|
| **Representative Associate** | Attend a Community Engagement onboarding session | QR Scan |
| **Representative Associate** | Represent DEVCON Kids at 1 external event or meeting | Coordinator Approval |
| **Representative Associate** | Complete a CE Candidate Application Form | Self-mark |
| **Ambassador Specialist** | Represent DEVCON Kids at 2 external events | Coordinator Approval |
| **Ambassador Specialist** | Initiate or support 1 partnership or collaboration | Coordinator Approval |
| **Ambassador Specialist** | Submit a partnership outreach report | Coordinator Approval |
| **CE Lead** | Own and close 1 formal partnership or MOU | Coordinator Approval |
| **CE Lead** | Lead the CE team for 1 full event season | Coordinator Approval |
| **CE Lead** | Present partnership outcomes to DEVCON Kids officers | Coordinator Approval |

---

### ⚙️ Sustainability
*Work towards critical resource management and financial sustainability.*
**Team color:** `#06B6D4` (Cyan)

| Tier | Quest | Verification Type |
|---|---|---|
| **Sustainability Associate** | Attend a Sustainability onboarding session | QR Scan |
| **Sustainability Associate** | Assist in logistics and resource management for 1 event | QR Scan |
| **Sustainability Associate** | Complete a Sustainability Candidate Application Form | Self-mark |
| **Sustainability Specialist** | Manage logistics and resource tracking for 2 events | Coordinator Approval |
| **Sustainability Specialist** | Submit a post-event resource utilization report | Coordinator Approval |
| **Sustainability Lead** | Own financial and resource planning for 1 full event season | Coordinator Approval |
| **Sustainability Lead** | Identify and implement 1 cost-saving or process improvement | Coordinator Approval |
| **Sustainability Lead** | Present a sustainability report to DEVCON Kids officers | Coordinator Approval |

---

## 5. Quest Verification System

There are three types of quest completion. Each quest is assigned exactly one type.

### Type 1 — QR Scan (Attendance-based)
**Used for:** Onboarding sessions, event participation, code camp facilitation, external representation

**Flow:**
1. Volunteer registers for the event in DevQuest and selects their role
2. A unique QR code is generated and stored in Firestore for that volunteer + event
3. On the day, the coordinator scans the volunteer's QR code using the in-app scanner
4. Attendance confirmed → linked quest auto-completes → XP granted (role-weighted)

### Type 2 — Coordinator Approval (Submission-based)
**Used for:** Reports, portfolio reviews, teaching demos, rubric assessments, design deliverables, presentations, mentoring verification

**Flow:**
1. Volunteer completes the real-world task
2. Volunteer opens the quest card and taps "Submit for Approval"
3. Optional: volunteer attaches a Google Drive link, notes, or evidence
4. Quest status changes to "Pending Approval"
5. Coordinator reviews in the Approvals Queue:
   - **Approve** → XP granted, quest marked Completed ✓, volunteer notified
   - **Request Revision** → volunteer notified, quest returns to In Progress

### Type 3 — Self-mark (Acknowledgment-based)
**Used for:** Application form completion, reading guides, profile setup

**Flow:**
1. Volunteer completes the task
2. Volunteer taps "Mark Complete" on the quest card
3. Quest immediately marked Completed → XP granted (lower amount, unverified)

---

## 6. XP & Progression System

XP and team tier progression are two **fully independent systems.**

### Global XP
XP is a single cumulative number representing everything a volunteer has contributed — across all teams, all events, all quests. It feeds the leaderboard, market redemptions, and the portfolio's total XP display. It never resets (leaderboards are season-scoped, XP is not).

### Team Tier Progression
Tier advancement (Team Member → Associate → Specialist → Team Lead) is determined **entirely by quest completion**, not by XP thresholds. A volunteer can have high XP but remain an Associate if they haven't finished the required quests. Tier is a credential; XP is a measure of activity.

---

### XP Grant Rules

**Event Attendance — Role-weighted:**

| Role | XP Granted |
|---|---|
| Documentation | +30 |
| Usher | +30 |
| Registration | +30 |
| Tech | +40 |
| Host | +50 |
| Facilitator | +60 |

Facilitation and hosting carry the most responsibility and preparation, so they reward the most XP. New roles added by coordinators default to +40 XP until manually configured.

**Quest Completion:**

| Quest Type | XP Granted |
|---|---|
| Self-mark (e.g., application form) | +20 |
| Coordinator-approved (standard) | +75 |
| Coordinator-approved (major milestone, e.g., teaching demo, portfolio presentation) | +150 |

**Other Actions:**

| Action | XP Granted |
|---|---|
| Profile setup complete | +10 |
| Post-event reflection submitted | +25 |
| Tier promotion bonus | +100 |

---

### Dashboard Display — Two Separate Bars

The hero section on the Dashboard shows both systems clearly:

```
┌──────────────────────────────────────────┐
│  Lead Learners — Associate               │  ← team + current tier
│  ████████░░░░  2 of 4 quests complete    │  ← quest progress to next tier
│  "Complete 2 more quests to reach        │
│   Specialist"                            │
│                                          │
│  Total XP: 650  [Level 12]               │  ← global XP
│  ████████████░░░░  65%                   │  ← XP bar toward next level/reward
└──────────────────────────────────────────┘
```

- **Team bar:** shows quests completed / quests required for next tier
- **XP bar:** shows total XP progress toward the next XP level or market reward threshold

---

### XP Transaction Log
Every XP grant is logged as an individual transaction (see Data Models). This powers:
- An XP history feed on the Profile page ("where did my points come from")
- Audit trail for coordinators
- Portfolio display ("earned through X events, Y quests, Z reflections")

---

## 7. Reflection Form System

Post-event reflections replace the current Google Forms workflow. Reflections are tied directly to confirmed event attendance and reward XP on submission.

### Trigger Conditions
- A reflection form becomes available to a volunteer **after their attendance at an event is confirmed** by a coordinator
- The form is available for **72 hours** after the event date, then locked
- One reflection per event, per volunteer — cannot be resubmitted

### The Form (4 questions, ~3 minutes)

```
Post-Event Reflection — [Event Name]
Deadline: [date/time]

1. What was your role today, and what did you actually do?
   (short text, 2–3 sentences)

2. What's one thing that went well?
   (short text)

3. What's one thing you'd do differently?
   (short text)

4. How are you feeling after today's event?
   😴 Drained  |  😐 Okay  |  🙂 Good  |  🔥 Energized
   (single select)
```

### Volunteer Rewards
- **+25 XP** on submission (instant, no approval needed)
- Reflection logged in profile's activity history
- After 5 submitted reflections → unlocks "Reflective Contributor" badge (visible on portfolio)

### Coordinator View (aggregate only, anonymous)
- Completion rate per event: "6 of 8 volunteers submitted a reflection"
- Energy distribution chart per event (anonymous): breakdown of Drained / Okay / Good / Energized responses
- No access to individual volunteer responses by default
- If 50%+ of responses are "Drained" → coordinator sees a burnout warning flag on the event

### Where It Lives in the App
- Dashboard: pending reflection card appears after attendance is confirmed ("You have a reflection due for [Event] — due in 48 hours")
- Events Page / Event Details: "Submit Reflection" button visible on past events where reflection is pending
- Profile Page: submitted reflections logged in quest/activity history

---

## 8. Page Inventory & Content

### Page List

| # | Page | Route | Access |
|---|---|---|---|
| 8.1 | Sign-in | `/` | Public |
| 8.2 | Sign-up | `/register` | Public |
| 8.3 | Onboarding | `/onboarding` | Auth, first-time only |
| 8.4 | Dashboard | `/dashboard` | Auth |
| 8.5 | Quests | `/quests` | Auth |
| 8.6 | Events | `/events` | Auth |
| 8.7 | Event Details | `/events/[eventId]` | Auth |
| 8.8 | Add Event | `/events/new` | Coordinator only |
| 8.9 | Reflection Form | `/events/[eventId]/reflect` | Auth, attended volunteers only |
| 8.10 | Chapter | `/chapter` | Auth |
| 8.11 | Market | `/market` | Auth |
| 8.12 | Profile | `/profile` | Auth |
| 8.13 | Public Portfolio | `/profile/[username]` | Public |
| 8.14 | Notifications | `/notifications` | Auth |
| 8.15 | Settings | `/settings` | Auth |

---

### 8.1 Sign-in Page
**Route:** `/`
**Access:** Public (unauthenticated only)

**Content:**
- DevQuest logo + wordmark (top center)
- Tagline: *"Turn your volunteer work into your career."*
- Email input field
- Password input field
- "Sign In" primary button
- "Don't have an account? Sign up" link → `/register`
- Subtle dark purple gradient mesh background

**Logic:**
- On successful auth: check `onboardingComplete`
  - `false` → `/onboarding`
  - `true` → `/dashboard`
- Inline error on failed login

---

### 8.2 Sign-up Page
**Route:** `/register`
**Access:** Public (unauthenticated only)

**Content:**
- DevQuest logo + wordmark
- Email input
- Password input
- Confirm Password input
- "Create Account" primary button
- "Already have an account? Sign in" link → `/`

**Logic:**
- Create Firebase Auth account
- Check email against `coordinator_whitelist`
  - Match → `role: "coordinator"`
  - No match → `role: "volunteer"`
- Redirect to `/onboarding`

---

### 8.3 Onboarding Page
**Route:** `/onboarding`
**Access:** Authenticated, `onboardingComplete === false` only

**Content:**
- "Complete Your Profile" heading
- Avatar upload (optional — initials placeholder if skipped)
- Username, Contact Number, LinkedIn URL (optional), GitHub URL (optional)
- DEVCON Kids Chapter — dropdown
- Volunteer Team Selection — multiselect chips:
  - 🎨 Creatives · 🤝 People & Culture · 🌐 Community Engagement · 📚 Lead Learners · ⚙️ Sustainability
- "Let's Go" primary CTA

**Logic:**
- Write profile to `users/{uid}`
- Set `onboardingComplete: true`
- Initialize XP: 0, tier: "Team Member" per selected team
- Log +10 XP transaction for profile setup
- Redirect to `/dashboard`
- Inaccessible after `onboardingComplete === true`

---

### 8.4 Dashboard Page
**Route:** `/dashboard`
**Access:** Authenticated

**Content — Volunteer View:**

*Top Bar:* Hamburger menu / "DevQuest" wordmark / Bell → `/notifications` / Avatar → `/profile`

*Hero Card:*
- Chapter name + badge
- Primary team + current tier (e.g., "Lead Learners — Associate")
- Team color gradient background
- Quest progress bar: "X of Y quests to [next tier]"
- "View Badges" button + share icon

*XP Section:*
- Total XP (large, DM Sans Bold) + Level label
- XP progress bar toward next level/reward threshold
- Percentage + hint text

*Pending Reflection Card (conditional):*
- Shown if volunteer has an unsubmitted reflection within the 72-hour window
- "[Event Name] — Reflection due in [X hours]"
- "Submit Now" CTA → `/events/[eventId]/reflect`

*Stats Row:* Achievements (completed quests) / Events Attended

*Active Quests Widget:* 2–3 quest cards + "View All" → `/quests`

*Upcoming Events Widget:* 1–2 event cards + "View All" → `/events`

**Coordinator Additions:**
- Pending Approvals count → `/quests?tab=approvals`
- "Add Event" quick action → `/events/new`
- Chapter snapshot: active volunteers / events this month

---

### 8.5 Quests Page
**Route:** `/quests`
**Access:** Authenticated

**Content — Volunteer View:**

*Tab Bar:* One tab per enrolled team, active tab in team color

*Quest Path (per tab):*
- Vertical node path: Team Member → Associate → Specialist → Team Lead
- Each tier section header: tier name + lock/unlock status
- Each quest node (expandable):
  - Name + description (real DEVCON Kids requirement)
  - XP reward badge
  - Completion method label
  - Status: Locked / In Progress / Pending Approval / Completed ✓
  - Completion date (if done)
  - Action:
    - Self-mark → "Mark Complete"
    - Approval → "Submit for Approval" (opens notes/evidence input)
    - QR scan → "Completed via Event Attendance" (informational only)
- Locked quests visible but greyed + lock icon

**Coordinator Additions:**

*Approvals Tab:*
- All pending approvals in coordinator's chapter
- Per item: volunteer name + team tag, quest name, notes/evidence, date submitted
- "Approve" → XP granted, Completed ✓, volunteer notified
- "Request Revision" → In Progress, volunteer notified

---

### 8.6 Events Page
**Route:** `/events`
**Access:** Authenticated

**Content — Volunteer View:**
- "Events" heading, search bar, filter chips: All / Upcoming / Past
- Event cards: name, date/time, chapter, location, slot fill bar, role tags, status chip

**Coordinator Additions:**
- "Add Event" FAB (bottom right) → `/events/new`

---

### 8.7 Event Details Page
**Route:** `/events/[eventId]`
**Access:** Authenticated

**Content — Volunteer View:**

*Header:* Event name, date/time, location, chapter badge, description

*Roles Section:*
- Each role card: name, slots filled/total, XP reward label (e.g., "Facilitator — +60 XP")
- "Join Event" CTA → Role Confirmation Modal → confirm → registered + QR generated

*Joined State:*
- "You're registered as [Role] · +[XP] XP on attendance" banner
- Personal QR code (full width)
- "Show this to the coordinator on the day of the event"

*Reflection State (post-event, attended):*
- If reflection pending: "Submit your reflection — due in [X hours]" banner + "Submit Now" → `/events/[eventId]/reflect`
- If reflection submitted: "Reflection submitted ✓" chip

**Coordinator View — Volunteers Tab:**
- Summary: X registered / Y confirmed / Z reflections submitted
- Per volunteer: avatar, name, team badge, role, XP to be granted, attendance status
- "View QR" → full-screen QR
- "Confirm Attendance" → marks attended, grants role-weighted XP, triggers reflection window
- "Scan QR" → camera mode
- "Confirm All" bulk action
- "Export CSV"
- Energy report section (post-event): anonymous distribution of reflection energy responses + burnout flag if applicable

---

### 8.8 Add Event Page
**Route:** `/events/new`
**Access:** Coordinator only

**Content:**
- "Create New Event" heading
- Event Name, Date & Time, Location, Chapter (auto-filled), Description
- Available Roles — dynamic list builder:
  - Each row: role name + slot count + XP override (defaults to role preset) + remove
  - "Add Role" button
  - Quick-add chips: Usher (+30) / Facilitator (+60) / Host (+50) / Registration (+30) / Tech (+40) / Documentation (+30)
- "Create Event" primary button / "Cancel" secondary

**Logic:**
- Write to Firestore `events/{eventId}`
- Redirect to `/events/[eventId]`

---

### 8.9 Reflection Form Page
**Route:** `/events/[eventId]/reflect`
**Access:** Authenticated, attended volunteers only, within 72-hour window

**Content:**
- "Post-Event Reflection" heading
- Event name + date (read-only context)
- Deadline countdown: "Closes in [X hours]"
- **Q1:** "What was your role today, and what did you actually do?" — short text
- **Q2:** "What's one thing that went well?" — short text
- **Q3:** "What's one thing you'd do differently?" — short text
- **Q4:** "How are you feeling after today's event?" — single select:
  - 😴 Drained · 😐 Okay · 🙂 Good · 🔥 Energized
- "+25 XP on submission" reminder label
- "Submit Reflection" primary button

**Logic:**
- On submit: write to `users/{uid}/reflections/{reflectionId}`
- Grant +25 XP, log XP transaction
- Update `events/{eventId}/registrations/{uid}.reflectionSubmitted = true`
- Check if 5th reflection submitted → unlock "Reflective Contributor" badge
- Redirect back to `/events/[eventId]`
- Page inaccessible if: reflection already submitted, or deadline has passed, or attendance not confirmed

---

### 8.10 Chapter Page
**Route:** `/chapter`
**Access:** Authenticated

**Content:**
- Chapter name + region, chapter dropdown (top right, read-only for other chapters)
- Coordinator info card: avatar, name, contact
- Stats row: Total Events Hosted / Total Volunteers / Total Attendees
- Events carousel → tap → `/events/[eventId]`
- Volunteers section: search + filter, list with team badge / tier / XP, tap → read-only profile
- Leaderboard: Season / All-Time tabs, ranked by XP, current user highlighted

**Coordinator Additions:**
- Edit chapter info
- Remove volunteer (⋯ menu)

---

### 8.11 Market Page
**Route:** `/market`
**Access:** Authenticated

**Content:**
- "Market" heading + current XP balance chip
- *"Redeem your points for exclusive DEVCON Kids merch."*
- Large WIP illustration: DEVCON Kids robot mascot asleep on merch pile
- *"The market is coming soon. Keep earning XP — your points will be waiting."*
- Blurred, low-opacity merch grid in background (non-interactive)

---

### 8.12 Profile Page
**Route:** `/profile`
**Access:** Authenticated (own profile)

**Content:**

*Header:* Avatar (team color ring), username, chapter badge, contact, LinkedIn + GitHub links

*XP & Tier Summary:* Total XP (large), per-team tier chips

*Team Milestones Section (tabbed per team):*
- Progression ladder: Team Member → Associate → Specialist → Team Lead
- Completed: filled team color + checkmark + date
- Current: pulsing ring
- Remaining: greyed

*Activity History:*
- Combined feed of: quest completions, event attendances, reflection submissions
- Each entry: icon, description, XP earned, date
- Examples:
  - "Attended Code Camp as Facilitator · +60 XP"
  - "Quest approved: Facilitate 2 Code Camps · +75 XP"
  - "Reflection submitted: Pampanga Code Camp · +25 XP"
  - "Tier promoted: Lead Learner Specialist · +100 XP bonus"

*Portfolio Section:*
- Preview card:
  ```
  DEVCON Kids [Chapter] — [Team] Team
  Current Level: [Tier] | Total XP: [N] | Seasons Active: [N]

  Verified Milestones:
  ✓ [Quest] — verified by [Coordinator], [Date]
  ✓ [Quest] — verified by [Coordinator], [Date]

  Badges: [Badge] · [Badge] · [Badge]
  Events: [N] contributed | Est. [N] students reached
  Reflections submitted: [N]
  ```
- "Download PDF" primary button
- "Copy Share Link" secondary button → copies `/profile/[username]`

*Badges Grid:* Earned (team color ring) / Locked (grayscale + lock) / tap → tooltip

---

### 8.13 Public Portfolio Page
**Route:** `/profile/[username]`
**Access:** Public (no auth required)

**Content:**
- DevQuest logo + "Verified by DevQuest" badge
- Read-only portfolio card: name, chapter, team, tier, verified milestones, badges, XP, impact numbers, reflection count
- No edit controls
- "Join DevQuest" CTA → `/register`

---

### 8.14 Notifications Page
**Route:** `/notifications`
**Access:** Authenticated

**Content:**
- "Notifications" heading + "Mark all as read"
- Chronological list:
  - Quest approved: "[Coordinator] approved [Quest]. +[XP] XP"
  - Quest revision: "[Coordinator] requested a revision on [Quest]"
  - Attendance confirmed: "Attendance at [Event] confirmed. +[XP] XP"
  - Reflection due: "Reflection for [Event] due in [X hours]"
  - Reflection deadline approaching: "Last chance — reflection closes in 2 hours"
  - Tier promoted: "Promoted to [Tier] in [Team]! +100 XP 🎉"
  - New event: "New event: [Name] on [Date]"
- Each item: icon, message, timestamp, unread dot
- Empty state: "You're all caught up."

---

### 8.15 Settings Page
**Route:** `/settings`
**Access:** Authenticated

**Content:**

*Account:* Edit avatar, username, contact number, LinkedIn URL, GitHub URL, change password

*Team Preferences:*
- Enrolled teams (read-only post-onboarding)
- "Request team change" → sends note to coordinator

*Chapter:* Read-only — requires coordinator action to change

*Danger Zone:* "Delete Account" (confirmation modal)

---

## 9. User Flow Diagrams

### 9.1 New User Flow
```
Sign-in Page
    └──→ Sign-up Page
              │
              ├── Email vs coordinator whitelist
              │       ├── Match → role: coordinator
              │       └── No match → role: volunteer
              │
              └──→ Onboarding Page (+10 XP)
                        └──→ Dashboard
```

### 9.2 Returning User Flow
```
Sign-in Page
    ├── onboardingComplete: false ──→ Onboarding Page
    └── onboardingComplete: true  ──→ Dashboard
```

### 9.3 Event Attendance Flow
```
[VOLUNTEER]
Events Page → Event Details Page
    └── "Join Event" → Role Confirmation Modal → Confirm
            └── Registered ✓
                QR Code generated in Firestore
                QR displayed on volunteer's Event Details page
                Role XP displayed: "You'll earn +[XP] XP on attendance"

[COORDINATOR]
Event Details Page → Volunteers Tab
    ├── Option A: "Confirm Attendance" per volunteer row
    │       └── Role-weighted XP granted → reflection window opens (72hr)
    │
    └── Option B: "Scan QR" → Camera
              └── Scan → Confirmation dialog → Confirm
                      └── Role-weighted XP granted → reflection window opens
```

### 9.4 Reflection Flow
```
Attendance confirmed → reflection window opens (72 hours)

Volunteer receives notification: "Reflection due for [Event]"
Dashboard shows pending reflection card

Volunteer → /events/[eventId]/reflect
    └── Complete 4-question form → Submit
            └── +25 XP granted
                Logged in activity history
                [If 5th reflection] → "Reflective Contributor" badge unlocked

[COORDINATOR]
Event Details → Volunteers Tab (post-event)
    └── Energy distribution chart (anonymous)
            └── [If 50%+ Drained] → burnout warning flag shown
```

### 9.5 Quest Completion Flow
```
[SELF-MARK]
Quests Page → Quest Card → "Mark Complete"
    └── Completed ✓ → +20 XP → logged

[COORDINATOR APPROVAL]
Quests Page → Quest Card → "Submit for Approval" → optional notes/evidence
    └── Pending Approval
            └── Coordinator: Approvals Tab
                      ├── Approve → +75/+150 XP → Completed ✓ → volunteer notified
                      └── Request Revision → In Progress → volunteer notified

[QR SCAN]
Auto-completes on coordinator attendance confirmation
    └── +role XP → quest marked complete if conditions met
```

### 9.6 Tier Progression Flow
```
All quests for current tier completed & approved
    └──→ Tier promoted (e.g., Associate → Specialist)
              ├── +100 XP bonus
              ├── Dashboard hero card + quest bar updates
              ├── Profile milestones ladder updates
              ├── New quest nodes unlocked
              ├── Promotion notification sent
              └── [Future] Final tier → Credly badge via API
```

### 9.7 Portfolio Export Flow
```
Profile Page
    ├── "Download PDF" → PDF generated → downloaded
    └── "Copy Share Link" → /profile/[username] copied
                                └── Public, no login required
```

### 9.8 Add Event Flow (Coordinator)
```
Dashboard "Add Event"  OR  Events Page FAB
    └──→ /events/new → fill form → "Create Event"
              └── Event in Firestore → redirect to /events/[eventId]
                      └── Visible to all volunteers immediately
```

---

## 10. Key Interactions & Logic

### Role Detection at Registration
```
1. Create Firebase Auth account
2. Query: coordinator_whitelist WHERE email == submittedEmail
3. Match → role: "coordinator" | No match → role: "volunteer"
4. Write to users/{uid}
```

### QR Code Generation
```
On volunteer joins event:
1. Generate: "devquest://attendance?eventId={id}&userId={uid}&role={role}"
2. Store in Firestore: events/{eventId}/registrations/{uid}
   { role, roleXP, qrData, attended: false, reflectionSubmitted: false }
3. Render QR client-side from qrData
```

### Coordinator QR Scan → Attendance Confirmation
```
1. Parse scan → extract eventId, userId, role
2. Validate: event exists, user registered
3. Update: registrations/{uid}.attended = true, confirmedAt, confirmedBy
4. Grant XP: users/{uid}.xp += roleXP
5. Log XP transaction: source "event_attendance", description "Attended [Event] as [Role]"
6. Open reflection window: registrations/{uid}.reflectionDeadline = now + 72hr
7. Check quest conditions → auto-complete linked quests if satisfied
8. Send notification to volunteer
```

### Reflection Submission
```
1. Validate: attended = true, reflectionSubmitted = false, now < reflectionDeadline
2. Write to users/{uid}/reflections/{reflectionId}
3. Grant +25 XP, log XP transaction
4. Update registrations/{uid}.reflectionSubmitted = true
5. Count total reflections for user → if === 5, unlock "Reflective Contributor" badge
6. Redirect to /events/[eventId]
```

### XP Grant — All Sources Summary
```
Profile setup:          +10   (once)
Event attendance:       +30 to +60   (role-weighted, per event)
Quest self-mark:        +20   (per quest)
Quest approved:         +75 or +150   (per quest, standard or major)
Reflection submitted:   +25   (per event, within 72hr window)
Tier promotion bonus:   +100   (per tier, per team)
```

### Guard Conditions
- `/onboarding` → redirect to `/dashboard` if `onboardingComplete: true`
- All app pages → redirect to `/` if unauthenticated
- `/events/new` → redirect if `role !== "coordinator"`
- `/events/[eventId]/reflect` → 403 if not attended, already submitted, or deadline passed
- Coordinator UI elements → hidden if `role !== "coordinator"`
- Other chapters' volunteer PII → read-only, not exposed

---

## 11. Data Models

### User
```
users/{uid}
  ├── uid: string
  ├── email: string
  ├── role: "volunteer" | "coordinator"
  ├── username: string
  ├── contactNumber: string
  ├── linkedinUrl: string (optional)
  ├── githubUrl: string (optional)
  ├── chapterId: string
  ├── teams: string[]
  ├── xp: number
  ├── onboardingComplete: boolean
  └── createdAt: timestamp
```

### Team Progress
```
users/{uid}/teamProgress/{teamId}
  ├── teamId: string
  └── currentTier: "team_member" | "associate" | "specialist" | "team_lead"
```

### XP Transaction Log
```
users/{uid}/xpLog/{logId}
  ├── logId: string
  ├── source: "event_attendance" | "quest_completion" | "reflection" | "profile_setup" | "tier_bonus"
  ├── sourceId: string (eventId / questId / reflectionId)
  ├── description: string (e.g., "Attended Code Camp as Facilitator")
  ├── xp: number
  └── createdAt: timestamp
```

### Event
```
events/{eventId}
  ├── eventId: string
  ├── name: string
  ├── description: string
  ├── date: timestamp
  ├── location: string
  ├── chapterId: string
  ├── createdBy: string (coordinatorUid)
  ├── roles: { roleName: string, slots: number, xpReward: number }[]
  └── createdAt: timestamp
```

### Event Registration
```
events/{eventId}/registrations/{uid}
  ├── userId: string
  ├── role: string
  ├── roleXP: number
  ├── qrData: string
  ├── attended: boolean
  ├── reflectionSubmitted: boolean
  ├── reflectionDeadline: timestamp (set on attendance confirmation)
  ├── confirmedAt: timestamp (optional)
  └── confirmedBy: string (optional)
```

### Quest (seed data)
```
quests/{questId}
  ├── questId: string
  ├── teamId: string
  ├── tier: "associate" | "specialist" | "team_lead"
  ├── name: string
  ├── description: string
  ├── xpReward: number
  └── completionMethod: "qr_scan" | "coordinator_approval" | "self_mark"
```

### Quest Completion
```
users/{uid}/questCompletions/{questId}
  ├── questId: string
  ├── status: "in_progress" | "pending_approval" | "completed"
  ├── submissionNotes: string (optional)
  ├── evidenceUrl: string (optional)
  ├── approvedBy: string (optional)
  ├── completedAt: timestamp (optional)
  └── xpGranted: number
```

### Reflection
```
users/{uid}/reflections/{reflectionId}
  ├── reflectionId: string
  ├── eventId: string
  ├── eventName: string
  ├── role: string
  ├── whatDidYouDo: string
  ├── wentWell: string
  ├── doDifferently: string
  ├── energyLevel: "drained" | "okay" | "good" | "energized"
  ├── xpGranted: number (always 25)
  └── submittedAt: timestamp
```

### Chapter
```
chapters/{chapterId}
  ├── chapterId: string
  ├── name: string
  ├── region: string
  └── coordinatorUid: string
```

### Notification
```
users/{uid}/notifications/{notifId}
  ├── notifId: string
  ├── type: "quest_approved" | "quest_revision" | "attendance_confirmed" | "reflection_due" | "tier_promoted" | "new_event"
  ├── message: string
  ├── read: boolean
  ├── relatedId: string (optional)
  └── createdAt: timestamp
```

---

## 12. Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Fonts | Agrandir Bold, DM Sans |
| Auth | Firebase Authentication |
| Database | Firestore |
| File Storage | Firebase Storage (avatars) |
| Hosting | Vercel |
| QR Generation | `qrcode.react` (client-side) |
| QR Scanning | `react-qr-reader` or ZXing |
| PDF Export | `jsPDF` + `html2canvas` |
| State Management | React Context + `useReducer` |

---

*This document is a living reference. Update it as scope decisions are made during development.*