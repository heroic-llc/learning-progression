# Writing.io Learning Progression & Rewards System

A comprehensive gamified learning system that tracks user progress through AI courses, awards achievements, issues verified certifications, and drives engagement through celebrations, streaks, and milestone-based email campaigns.

## Table of Contents

- [System Overview](#system-overview)
- [Architecture](#architecture)
- [Core Concepts](#core-concepts)
- [User Journey](#user-journey)
- [Progress Tracking](#progress-tracking)
- [Gamification](#gamification)
- [Celebrations & Rewards](#celebrations--rewards)
- [Certifications](#certifications)
- [Milestone Email Campaigns](#milestone-email-campaigns)
- [Upgrade Funnel](#upgrade-funnel)
- [Data Model](#data-model)
- [Configuration](#configuration)
- [Ideas & Improvements](#ideas--improvements)

---

## System Overview

The learning system transforms Writing.io from a tool into a guided educational platform. Users progress through structured courses taught by an AI tutor, earn XP and achievements along the way, receive milestone emails that encourage continued engagement, and ultimately earn verified certifications they can add to LinkedIn.

### Key Metrics

| Metric | How It's Tracked |
|--------|-----------------|
| Tips completed | `ProfileViewedTip` records |
| Lessons completed | All tips in lesson viewed |
| Courses completed | All lessons in course completed |
| XP earned | `LearningProgress.total_xp` (monthly) |
| Streak days | `LearningProgress.streak_days` |
| Achievements | `ProfileAchievement` records |
| Certificates issued | `Accreditation` records |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     User Interface                       │
├──────────┬──────────┬──────────┬────────────┬───────────┤
│  Course  │ Learning │ Celebra- │   Email    │ Certifi-  │
│ Catalog  │   Chat   │  tions   │  Campaign  │  cates    │
├──────────┴──────────┴──────────┴────────────┴───────────┤
│                    Service Layer                         │
├──────────┬──────────┬──────────┬────────────┬───────────┤
│  Start   │ Milestone│  Check   │   Issue    │ Generate  │
│ Learning │ Tracker  │ Achieve- │ Certificate│   PDF     │
│ Service  │ Service  │  ments   │  Service   │  Service  │
├──────────┴──────────┴──────────┴────────────┴───────────┤
│                     Data Layer                           │
├──────────┬──────────┬──────────┬────────────┬───────────┤
│ Learning │ Learning │ Profile  │ Learning   │ Accredi-  │
│ Course/  │ Progress │ Viewed   │ Achievement│  tation   │
│ Lesson/  │ (monthly)│  Tips    │ + Profile  │           │
│  Tip     │          │          │ Achievement│           │
└──────────┴──────────┴──────────┴────────────┴───────────┘
```

### File Map

| Layer | Type | Key Files |
|-------|------|-----------|
| Models | Content | `LearningCourse`, `LearningLesson`, `LearningTip` |
| Models | Tracking | `LearningProgress`, `ProfileViewedTip`, `ProfileAchievement` |
| Models | Rewards | `LearningAchievement`, `Accreditation` |
| Models | Config | `LearningOptions`, `LearningConfig` |
| Services | Core | `StartLearningService`, `MilestoneTrackerService` |
| Services | Rewards | `CheckAchievementsService`, `IssueCertificateService` |
| Services | Assets | `GenerateCertificatePdfService` |
| Controllers | UI | `CourseCatalogController`, `LearningTipsController`, `CelebrationsController` |
| Controllers | Onboarding | `LearningOnboardingsController` |
| Workers | Emails | `LearningMilestoneEmailWorker` |
| Presenters | UI | `CourseCatalogPresenter`, `LearningTipPresenter`, `LearningOverviewPresenter` |

---

## Core Concepts

### Content Hierarchy

```
Course (e.g., "Generative AI Essentials")
├── Lesson 1: "Introduction to AI" (ordered by position)
│   ├── Tip 1: "What is Artificial Intelligence?" (ordered by position)
│   ├── Tip 2: "History of AI"
│   └── Tip 3: "Types of AI Systems"
├── Lesson 2: "Prompt Engineering"
│   ├── Tip 4: "Writing Effective Prompts"
│   └── Tip 5: "Advanced Prompt Techniques"
└── Lesson 3: "AI in Practice"
    ├── Tip 6: "AI for Writing"
    └── Tip 7: "AI for Research"
```

- **Course**: Top-level container. Has title, description, difficulty, certification flag, and access control (free vs paid).
- **Lesson**: Groups related tips. Completion = all tips viewed.
- **Tip**: Atomic learning unit. User has an AI-tutored chat conversation about the topic. Marked complete via `ProfileViewedTip`.

### Completion Rules

| Level | Complete When |
|-------|--------------|
| Tip | `ProfileViewedTip` record exists for user + tip |
| Lesson | All active tips in lesson are complete |
| Course | All active lessons in course are complete |

### Access Control

| User Type | Access |
|-----------|--------|
| Free user | Courses marked `free_for_all: true` only |
| Subscriber | All active courses |
| Partner | All active courses |

---

## User Journey

### 1. Onboarding

```
New User Signs Up
       │
       ▼
┌─────────────────┐
│ Learning         │
│ Onboarding Modal │
│                  │
│ "Choose your     │
│  path"           │
├────────┬─────────┤
│Learning│ Chatting │
└───┬────┴────┬────┘
    │         │
    ▼         ▼
  Start    Skip to
  First    Regular
  Course   Chat
  (+25 XP)
```

- **LearningOptions** stores onboarding state (`not_started` / `completed` / `skipped`)
- Choice persisted in `onboarding_choice` field (`'learning'` or `'chatting'`)
- Learning choice triggers `StartLearningService` which awards 25 XP welcome bonus

### 2. Learning Flow

```
Course Catalog ──▶ Start Course ──▶ AI Chat (Tip 1)
                                         │
                                    Mark Complete
                                         │
                               ┌─────────┴──────────┐
                               │                     │
                          More Tips?            Lesson Done?
                               │                     │
                               ▼                     ▼
                          Next Tip            Lesson Celebration
                                                     │
                                            ┌────────┴────────┐
                                            │                 │
                                       More Lessons?    Course Done?
                                            │                 │
                                            ▼                 ▼
                                       Next Lesson    Course Celebration
                                                      + Certificate
                                                      + Followup Emails
```

### 3. Post-Completion

After completing a course, the system:

1. Shows course completion celebration with confetti
2. Issues certificate (if course has certification)
3. Queues milestone completion email
4. Queues followup emails (1 day, 3 days later)
5. Presents next course CTA or upgrade prompt

---

## Progress Tracking

### Monthly Progress (`LearningProgress`)

Progress resets monthly, creating a fresh period each month to encourage ongoing engagement.

| Field | Description | Awards |
|-------|-------------|--------|
| `tips_viewed` | Count of tips completed this month | 10 XP each |
| `interactions_count` | Chat interactions this month | 5 XP each |
| `streak_days` | Consecutive days active | Achievement triggers |
| `total_xp` | Cumulative XP this month | Sum of all awards |
| `last_active_date` | Last day user was active | Streak calculation |

### Streak Logic

```
Day 1: User active → streak = 1, last_active = Day 1
Day 2: User active → streak = 2, last_active = Day 2
Day 3: User inactive → no change
Day 4: User active → streak = 1 (reset), last_active = Day 4
```

### XP Economy

| Action | XP Awarded |
|--------|-----------|
| Welcome bonus (first time) | 25 XP |
| Complete a tip | 10 XP |
| Chat interaction (learning) | 5 XP |
| Earn an achievement | 50 XP (configurable per achievement) |

**Example Course Value**: A course with 20 tips = 200 XP from tips alone, plus interaction XP and achievement bonuses.

---

## Gamification

### Achievement System

Achievements are predefined milestones that users earn by reaching specific thresholds.

| Achievement Type | Example Threshold | Description |
|-----------------|-------------------|-------------|
| `tips_viewed` | 5, 10, 25, 50 | "Viewed X tips" |
| `streak` | 3, 7, 14, 30 | "X-day learning streak" |
| `interactions` | 10, 25, 50 | "X learning conversations" |
| `xp_milestone` | 100, 500, 1000 | "Earned X total XP" |

Each achievement has:
- **Name** and **description** (shown in celebration modal)
- **Badge icon** (Font Awesome class) and **badge color**
- **XP reward** (bonus XP on earning, default: 50)

### Achievement Check Flow

```ruby
# Triggered after every tip view
CheckAchievementsService.new(profile, progress).call
  → For each unearned LearningAchievement:
    → Compare progress metric against threshold
    → If met: create ProfileAchievement + award XP
    → Return list of newly earned achievements
  → Show achievement celebration modal for each
```

### Current Gaps in Gamification

- No leaderboards (data exists to build them)
- No levels/ranks derived from XP
- Streaks don't have visible rewards beyond achievements
- No social/sharing features for achievements
- Monthly XP reset means no lifetime progression visible to users

---

## Celebrations & Rewards

### Celebration Types

| Type | Trigger | Visual |
|------|---------|--------|
| Achievement Earned | Threshold reached | Badge icon + name + XP bonus |
| Lesson Complete | All tips in lesson viewed | Progress bar + stats + "Next Lesson" |
| Course Complete | All lessons done | Graduation cap + certificate + "Next Course" |

### Celebration Architecture

1. **Detection**: `LearningTipsController#view` checks for completions after marking tip
2. **Data Assembly**: Controller builds celebration params (type, XP, next items)
3. **Rendering**: Turbo Stream prepends celebration modal to `#modal-container`
4. **Animation**: Stimulus `celebration-modal` controller + `confetti` controller
5. **Dismissal**: User clicks CTA or presses Escape

### Pending Celebrations

For cases where celebrations are queued (e.g., async certificate generation):
- `PendingCelebrationsController` checks for queued celebrations
- `_pending_celebrations.html.haml` renders them in sequence
- Each celebration type rendered with its specific modal partial

---

## Certifications

### Certificate Issuance Flow

```
Course Completed
       │
       ▼
IssueCertificateService
       │
       ├── Check: course.has_certification? ✓
       ├── Check: course.complete_for?(profile) ✓
       ├── Check: not already issued ✓
       │
       ▼
Create Accreditation Record
  - certificate_id: "WIO{random_hex}"
  - issued_date: today
       │
       ▼
GenerateCertificatePdfService
  - Download template image
  - Overlay: recipient name (script font)
  - Overlay: certificate ID
  - Overlay: completion date
       │
       ├── Generate PDF (Prawn)
       └── Generate PNG (RMagick)
              │
              ▼
       Attach to Accreditation
       (ActiveStorage)
              │
              ▼
       Send Certificate Email
       (CertificateMailer)
```

### Certificate Features

- **Unique ID**: Format `WIO` + 12 hex chars (e.g., `WIOA1B2C3D4E5F6`)
- **LinkedIn Integration**: One-click "Add to LinkedIn" with pre-filled credential data
- **Verification URL**: `writing.io/verify/{accreditation_id}`
- **Template System**: Each course has a template `Accreditation` (profile_id = NULL) with artwork

### Certificate Visual Layout

```
┌──────────────────────────────────────┐
│                                      │
│         [Course Certificate]         │
│         [Template Artwork]           │
│                                      │
│      ~~~~ Recipient Name ~~~~        │  ← 50% x, 47% y (Dancing Script font)
│                                      │
│                                      │
│                     ID: WIOA1B2C3    │  ← 68% x, 71% y
│                                      │
│         February 5, 2026             │  ← 50% x, 85% y
│                                      │
└──────────────────────────────────────┘
```

---

## Milestone Email Campaigns

### Email Triggers

Emails are triggered by `MilestoneTrackerService`, called after every tip completion. Only sent to **free users** (subscribers already have full access).

```
Tip Completed
     │
     ▼
MilestoneTrackerService
     │
     ├── First lesson done? ──▶ course_start email (immediate)
     │
     ├── >50% lessons done? ──▶ halfway_complete email (immediate)
     │
     └── Course complete? ──▶ course_complete email (immediate)
                           ├── completion_followup (1 day delay)
                           └── sales_followup (3 day delay)
```

### Course-Specific Email Routing

| Course Completed | Email Template | CTA |
|-----------------|----------------|-----|
| Intro to Writing.io | `intro_course_complete` | "Start AI Fundamentals Course" |
| Generative AI Essentials | `fundamentals_course_complete` | "See Plans & Join Now" |
| Any other course | `course_complete` (generic) | "See Plans & Join Now" |

**Note**: Intro course completions skip the `completion_followup` and `sales_followup` emails since the CTA points to another free course rather than an upgrade.

### Deduplication

Milestone keys are **course-scoped** to prevent cross-course conflicts:

```json
{
  "course_start:{course_id}": "2026-02-06T12:00:00Z",
  "halfway_complete:{course_id}": "2026-02-06T12:00:00Z",
  "course_complete:{course_id}": "2026-02-06T12:00:00Z"
}
```

Stored in `profile.learning_milestone_emails_sent` (JSONB column).

### Email Campaign Strategy

```
Day 0: Course Start ── "You just took the first step"
        │                (encouragement + continue CTA)
        ▼
Day ?:  Halfway ─────── "You're halfway there!"
        │                (motivation + continue CTA)
        ▼
Day ?:  Complete ─────── Varies by course (see above)
        │
        ├── Day +1: Completion Followup
        │           (social proof story + upgrade CTA)
        │
        └── Day +3: Sales Followup
                    (authority/trust + upgrade CTA)
```

---

## Upgrade Funnel

The learning system serves as a top-of-funnel for converting free users to paid subscribers.

### Touchpoints

| Location | When | CTA |
|----------|------|-----|
| Locked course cards | Browsing catalog | "Upgrade to access" |
| In-lesson upgrade prompts | After lesson 2, 3 | "Join Now for Certifications" |
| Course complete page | Finishing a course | "See Plans & Pricing" |
| Intro complete page | Finishing intro | "Continue to [Next Course]" |
| Course complete email | After completion | "See Plans & Join Now" |
| Completion followup email | 1 day later | "See Plans & Join Now" (social proof) |
| Sales followup email | 3 days later | "See Plans & Join Now" (authority) |

### Free → Paid Progression

```
Free User Journey:

Intro to Writing.io (free)
  └── CTA: Start AI Fundamentals ─────────────┐
                                               │
Generative AI Essentials (free)                │
  └── CTA: See Plans & Join Now ───────────────┤
                                               │
Completion Followup Email (Day +1)             │
  └── CTA: See Plans & Join Now ───────────────┤
                                               │
Sales Followup Email (Day +3)                  │
  └── CTA: See Plans & Join Now ───────────────┤
                                               │
                                               ▼
                                        Plans & Pricing
                                         (Conversion)
```

### In-Lesson Upgrade Prompts

Configured in locale file (`learning_milestones.en.yml`):

| After Lesson | Message |
|-------------|---------|
| Lesson 2 (40%) | "You're making real progress!" + social proof |
| Lesson 3 (60%) | "You're 60% done!" + salary stat |
| Course Complete | "Congratulations!" + benefits list |

---

## Data Model

### Entity Relationship Diagram

```
Profile ─────────┬───── LearningOptions (1:1)
                 │        onboarding_status, difficulty_level
                 │
                 ├───── LearningProgress (1:many, monthly)
                 │        tips_viewed, streak_days, total_xp
                 │
                 ├───── ProfileViewedTip (1:many)
                 │        └── LearningTip
                 │
                 ├───── ProfileAchievement (1:many)
                 │        └── LearningAchievement
                 │            achievement_type, threshold, xp_reward
                 │
                 ├───── Accreditation (1:many)
                 │        └── LearningCourse
                 │            certificate_id, certificate_image, certificate_pdf
                 │
                 └───── learning_milestone_emails_sent (JSONB)

LearningCourse ──┬───── LearningLesson (1:many, ordered)
                 │        └── LearningTip (1:many, ordered)
                 │
                 └───── Accreditation template (1:1, profile_id = NULL)
```

### Key Database Tables

| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `learning_courses` | Course definitions | title, difficulty, free_for_all, has_certification, position |
| `learning_lessons` | Lesson definitions | title, course_id, position, active |
| `learning_tips` | Tip definitions | title, lesson_id, position, active |
| `learning_progresses` | Monthly progress | profile_id, period_start, tips_viewed, streak_days, total_xp |
| `profile_viewed_tips` | Tip completion | profile_id, learning_tip_id, viewed_at |
| `learning_achievements` | Achievement definitions | name, achievement_type, threshold, xp_reward, badge_icon |
| `profile_achievements` | Earned achievements | profile_id, learning_achievement_id, earned_at |
| `learning_options` | User preferences | profile_id, enabled, onboarding_status, difficulty_level |
| `accreditations` | Issued certificates | profile_id, learning_course_id, certificate_id, issued_date |

---

## Configuration

### Learning Config

| Setting | Description |
|---------|-------------|
| `learning.interface_name` | AI interface used for learning chat |
| `learning.default_course` | Default course for new users |
| `LearningConfig` model | System prompt for AI tutor behavior |

### Course Settings

| Flag | Effect |
|------|--------|
| `active` | Course visible in catalog |
| `free_for_all` | Accessible without subscription |
| `has_certification` | Certificate issued on completion |

### Achievement Settings

Each `LearningAchievement` record defines:
- Type + threshold (when to award)
- XP reward (bonus on earning)
- Badge visual (icon + color)

---

## Ideas & Improvements

This section captures ideas for evolving the learning progression system.

### Gamification Enhancements

- [ ] **Levels/Ranks**: Derive user level from lifetime XP (e.g., "AI Novice" → "AI Expert")
- [ ] **Leaderboards**: Weekly/monthly leaderboards using LearningProgress data
- [ ] **Streak rewards**: Visible streak bonuses (XP multipliers for 7-day, 30-day streaks)
- [ ] **Daily challenges**: Time-limited learning goals for bonus XP
- [ ] **Social sharing**: Share achievements and certificates on social media
- [ ] **Lifetime XP display**: Show total XP across all months, not just current period

### Engagement

- [ ] **Push notifications**: Streak-at-risk reminders
- [ ] **Re-engagement emails**: "Your streak is about to reset!" emails
- [ ] **Progress dashboards**: Visual progress overview with charts
- [ ] **Learning paths**: Recommended course sequences based on goals
- [ ] **Peer comparison**: "You're in the top 10% of learners this week"

### Certification

- [ ] **Skill badges**: Micro-credentials for completing specific lessons
- [ ] **Verification page**: Public certificate verification at writing.io/verify
- [ ] **Certificate sharing**: Direct share to LinkedIn, Twitter, email
- [ ] **Expiration/renewal**: Time-limited certs that encourage re-engagement

### Technical

- [ ] **Analytics**: Track conversion rates at each funnel stage
- [ ] **A/B testing**: Test different celebration/email copy
- [ ] **Webhook notifications**: Notify external systems on achievements
- [ ] **API endpoints**: Public API for progress data (partner integrations)

---

## Contributing

This repository is for documenting and improving the learning progression system design. When proposing changes:

1. Describe the current behavior
2. Describe the proposed change
3. Explain the expected impact on user engagement/conversion
4. Note any technical constraints from the main codebase
