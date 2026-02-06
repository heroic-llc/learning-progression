# AI Chat Gamification System - Implementation Plan

**Target:** `writing.io/new_chat`
**Author:** Implementation Plan for Writing.io AI Chat
**Date:** February 2026

---

## Executive Summary

This document outlines a comprehensive gamification system for Writing.io's AI chat feature. The system introduces levels, XP, achievements, badges, and social sharing to increase user engagement, retention, and conversion to paid plans.

---

## Table of Contents

1. [Level & XP System](#1-level--xp-system)
2. [Monthly Badges & Login Rewards](#2-monthly-badges--login-rewards)
3. [Achievement System](#3-achievement-system)
4. [Profile Value & Employer Visibility](#4-profile-value--employer-visibility)
5. [Social Media Sharing](#5-social-media-sharing)
6. [Token-Based Rewards (Future)](#6-token-based-rewards-future)
7. [AI Program Variety Achievements](#7-ai-program-variety-achievements)
8. [First-Time Action Achievements](#8-first-time-action-achievements)
9. [Token Usage Progression Bar](#9-token-usage-progression-bar)
10. [Database Schema](#10-database-schema)
11. [Implementation Phases](#11-implementation-phases)

---

## 1. Level & XP System

### Overview
A natural progression system where users earn XP through AI chat interactions, unlocking levels that provide recognition and future benefits.

### XP Awards Table

| Action | XP Earned | Notes |
|--------|-----------|-------|
| Send chat message | 2 XP | Base interaction |
| Complete a conversation (5+ messages) | 10 XP | Encourages meaningful exchanges |
| Use a new AI model for first time | 25 XP | Encourages exploration |
| Upload first image | 15 XP | One-time bonus |
| Use reasoning mode | 10 XP | Per session |
| Use web search | 10 XP | Per session |
| Daily login | 5 XP | Once per day |
| Streak bonus (7+ days) | 2x daily XP | Multiplier |

### Level Progression

| Level | Title | Total XP Required | Badge Color |
|-------|-------|-------------------|-------------|
| 1 | Novice | 0 | Gray |
| 2 | Explorer | 100 | Bronze |
| 3 | Apprentice | 300 | Bronze |
| 4 | Practitioner | 600 | Silver |
| 5 | Adept | 1,000 | Silver |
| 6 | Expert | 1,500 | Gold |
| 7 | Master | 2,500 | Gold |
| 8 | Virtuoso | 4,000 | Platinum |
| 9 | Sage | 6,000 | Platinum |
| 10 | Luminary | 10,000 | Diamond |

### Level Benefits (Future Consideration)
- Level 5+: Display badge on public profile
- Level 7+: Priority support queue
- Level 10: Exclusive beta features access

---

## 2. Monthly Badges & Login Rewards

### Login Streak Badges

| Badge | Requirement | Icon | Description |
|-------|-------------|------|-------------|
| **Weekly Regular** | 7 logins in a month | `fa-calendar-check` | "Showed up for a full week" |
| **Bi-Weekly Champion** | 14 logins in a month | `fa-calendar-plus` | "Two weeks of dedication" |
| **Monthly Devotee** | 21 logins in a month | `fa-calendar-star` | "Three weeks strong" |
| **Daily Dedication** | 28+ logins in a month | `fa-trophy` | "Nearly perfect attendance" |

### Consecutive Day Streaks

| Badge | Requirement | Icon | XP Bonus |
|-------|-------------|------|----------|
| **3-Day Streak** | 3 consecutive days | `fa-fire` | 15 XP |
| **Week Warrior** | 7 consecutive days | `fa-fire-flame-curved` | 50 XP |
| **Fortnight Force** | 14 consecutive days | `fa-bolt` | 100 XP |
| **Monthly Master** | 30 consecutive days | `fa-crown` | 250 XP |

### Implementation Notes
- Track `last_login_date` and `current_streak` in `ChatProgress` model
- Reset monthly login count on 1st of each month
- Streak breaks after 24+ hours of inactivity
- Display streak prominently in chat interface sidebar

---

## 3. Achievement System

### Achievement Categories

#### Usage Milestones
| Achievement | Requirement | XP Reward |
|-------------|-------------|-----------|
| First Chat | Complete 1 conversation | 10 XP |
| Getting Started | Complete 10 conversations | 25 XP |
| Regular Chatter | Complete 50 conversations | 50 XP |
| Power User | Complete 100 conversations | 100 XP |
| Chat Veteran | Complete 500 conversations | 250 XP |
| Chat Legend | Complete 1,000 conversations | 500 XP |

#### Message Milestones
| Achievement | Requirement | XP Reward |
|-------------|-------------|-----------|
| First Words | Send 10 messages | 10 XP |
| Conversationalist | Send 100 messages | 25 XP |
| Prolific Writer | Send 500 messages | 50 XP |
| Message Master | Send 1,000 messages | 100 XP |
| Communication Champion | Send 5,000 messages | 250 XP |

#### Exploration Achievements
| Achievement | Requirement | XP Reward |
|-------------|-------------|-----------|
| Model Explorer | Try 3 different AI models | 30 XP |
| Model Connoisseur | Try 5 different AI models | 50 XP |
| AI Polyglot | Try all available AI models | 100 XP |

#### Feature Discovery
| Achievement | Requirement | XP Reward |
|-------------|-------------|-----------|
| Visual Learner | Upload first image | 15 XP |
| Deep Thinker | Use reasoning mode first time | 15 XP |
| Web Explorer | Use search feature first time | 15 XP |
| Multi-Modal Master | Use images, reasoning, AND search | 50 XP |

---

## 4. Profile Value & Employer Visibility

### Public Profile Enhancements

#### Displayed Elements
- **Current Level** with badge icon
- **Total XP** (lifetime, not monthly)
- **Top 5 Achievements** (user-selectable featured achievements)
- **AI Skills Summary**: Models used, features mastered
- **Streak Record**: Longest streak achieved
- **Member Since**: Account age for credibility

#### Skill Badges for Employers
| Badge | Criteria | Display Text |
|-------|----------|--------------|
| **AI Proficient** | Level 5+ | "Demonstrates AI tool proficiency" |
| **Prompt Expert** | 500+ conversations | "Experienced in AI communication" |
| **Multi-Model User** | Used 5+ AI models | "Versatile across AI platforms" |
| **Consistent Learner** | 30-day streak achieved | "Shows dedication and consistency" |
| **Power User** | Level 8+ | "Advanced AI platform user" |

#### Profile URL Structure
```
writing.io/profile/{username}
writing.io/profile/{username}/achievements
writing.io/profile/{username}/badges
```

#### Privacy Controls
- Toggle: Show/hide level and XP
- Toggle: Show/hide achievements
- Toggle: Show/hide activity stats
- Option: Make profile public/private

---

## 5. Social Media Sharing

### Shareable Content Types

#### Achievement Shares
```
I just earned the "Chat Legend" achievement on Writing.io!
1,000 AI conversations completed.
Join me: writing.io/signup?ref={user_id}
#WritingIO #AI #Achievement
```

#### Level Up Shares
```
Level Up! I'm now a "Master" (Level 7) on Writing.io's AI Chat.
4,000+ XP earned through AI conversations.
writing.io/signup?ref={user_id}
#WritingIO #AI #LevelUp
```

#### Streak Shares
```
30-day streak on Writing.io!
Consistency is key to mastering AI tools.
writing.io/signup?ref={user_id}
#WritingIO #AI #Streak
```

### Supported Platforms
| Platform | Share Method | Special Features |
|----------|--------------|------------------|
| **LinkedIn** | Native share API | Add to profile credentials |
| **Twitter/X** | Intent URL | Pre-filled tweet with hashtags |
| **Facebook** | Share dialog | Open Graph meta tags |
| **Copy Link** | Clipboard | Shareable achievement URL |

### LinkedIn Credential Integration
```ruby
{
  organizationName: "Writing.io",
  certificationName: "AI Chat {Level} - Level {number}",
  certificationUrl: "writing.io/profile/{username}",
  issueYear: 2026,
  issueMonth: 2
}
```

### Share Button Locations
- Achievement unlock celebration modal
- Profile page (each achievement)
- Level up notification
- Streak milestone notifications
- Settings > Achievements page

---

## 6. Token-Based Rewards (Future)

### Token Earning Through Achievements

| Achievement Tier | Bonus Tokens | Description |
|------------------|--------------|-------------|
| Bronze Achievement | +100 tokens | Basic milestones |
| Silver Achievement | +250 tokens | Intermediate milestones |
| Gold Achievement | +500 tokens | Advanced milestones |
| Platinum Achievement | +1,000 tokens | Expert milestones |

### Level-Based Token Bonuses
| Level Reached | One-Time Token Bonus |
|---------------|---------------------|
| Level 3 | +500 tokens |
| Level 5 | +1,000 tokens |
| Level 7 | +2,000 tokens |
| Level 10 | +5,000 tokens |

### Streak Token Rewards
| Streak | Monthly Token Bonus |
|--------|---------------------|
| 7-day streak maintained | +200 tokens/month |
| 14-day streak maintained | +500 tokens/month |
| 30-day streak maintained | +1,000 tokens/month |

### Implementation Notes
- Token rewards encourage free users to engage more
- Creates natural upgrade path when free tokens run out
- Rewards should be meaningful but not replace subscription value

---

## 7. AI Program Variety Achievements

### Model-Specific Achievements

| Achievement | Requirement | XP Reward |
|-------------|-------------|-----------|
| **Claude Curious** | First conversation with Claude | 10 XP |
| **GPT Explorer** | First conversation with GPT | 10 XP |
| **Gemini Adventurer** | First conversation with Gemini | 10 XP |
| **Model Mixer** | Use 3 different models in one day | 25 XP |
| **AI Sommelier** | Use each model 10+ times | 100 XP |

### Feature Combination Achievements

| Achievement | Requirement | XP Reward |
|-------------|-------------|-----------|
| **Visual Claude** | Use image upload with Claude | 20 XP |
| **Research Assistant** | Use search with any model | 20 XP |
| **Deep Analysis** | Use reasoning mode 10 times | 30 XP |
| **Full Stack AI** | Use all features with all models | 200 XP |

### Daily Variety Bonus
- Use 2+ different models in one day: +10 XP bonus
- Use 3+ different features in one day: +15 XP bonus
- Encourages exploration without forcing it

---

## 8. First-Time Action Achievements

### Discovery Achievements

| Achievement | Trigger | XP | Icon |
|-------------|---------|----|----|
| **Picture Perfect** | First image upload | 15 XP | `fa-image` |
| **Think Deep** | First reasoning mode use | 15 XP | `fa-brain` |
| **Web Walker** | First search use | 15 XP | `fa-globe` |
| **Token Tracker** | View token usage stats | 5 XP | `fa-chart-line` |
| **Settings Savvy** | Customize chat settings | 5 XP | `fa-cog` |
| **History Buff** | Access chat history | 5 XP | `fa-history` |

### Onboarding Achievements

| Achievement | Trigger | XP | Icon |
|-------------|---------|----|----|
| **Welcome Aboard** | Complete first chat | 10 XP | `fa-door-open` |
| **Profile Builder** | Complete profile setup | 15 XP | `fa-user-check` |
| **Tour Complete** | View all main features | 20 XP | `fa-map` |

### Token Usage Achievements

| Achievement | Trigger | XP | Icon |
|-------------|---------|----|----|
| **Token Starter** | Use 1,000 tokens | 10 XP | `fa-coins` |
| **Token Investor** | Use 10,000 tokens | 25 XP | `fa-money-bill` |
| **Token Tycoon** | Use 100,000 tokens | 50 XP | `fa-gem` |
| **Token Titan** | Use 1,000,000 tokens | 150 XP | `fa-crown` |

---

## 9. Token Usage Progression Bar

### Visual Design

```
┌─────────────────────────────────────────────────────┐
│  Your AI Tokens                                      │
│  ████████████████████░░░░░░░░░░  Getting Low        │
│                                                      │
│  [Upgrade for Unlimited →]                          │
└─────────────────────────────────────────────────────┘
```

### Display Logic

| Token Level | Show Bar? | Color | Message |
|-------------|-----------|-------|---------|
| 75-100% | No | - | Hidden |
| 50-75% | No | - | Hidden |
| 25-50% | Yes | Yellow | "Tokens running low" |
| 10-25% | Yes | Orange | "Almost out of tokens" |
| 0-10% | Yes | Red | "Upgrade now for more" |
| 0% | Yes | Red | "Out of tokens - Upgrade to continue" |

### Bar Behavior
- **Never show exact number** - only visual bar
- Animate bar depletion smoothly
- Pulse animation when below 25%
- Show upgrade CTA button when below 50%
- Full-screen modal when tokens depleted

### Upgrade Messaging

| Threshold | Message | CTA |
|-----------|---------|-----|
| 50% | "Running low? Upgrade for unlimited AI access" | "See Plans" |
| 25% | "Almost out! Don't lose your momentum" | "Upgrade Now" |
| 10% | "Last few tokens - upgrade to keep chatting" | "Upgrade Now" |
| 0% | "You're out of tokens this month" | "Upgrade for Unlimited" |

### Placement
- Sidebar of chat interface (when triggered)
- Top banner (when below 25%)
- Modal overlay (when depleted)

---

## 10. Database Schema

### New Tables

```ruby
# Chat XP and Level Tracking
create_table :chat_progresses do |t|
  t.references :profile, null: false, foreign_key: true
  t.integer :total_xp, default: 0
  t.integer :level, default: 1
  t.integer :messages_sent, default: 0
  t.integer :conversations_completed, default: 0
  t.integer :current_streak, default: 0
  t.integer :longest_streak, default: 0
  t.integer :monthly_logins, default: 0
  t.date :last_active_date
  t.date :streak_start_date
  t.jsonb :models_used, default: {}
  t.jsonb :features_used, default: {}
  t.timestamps
end

# Chat-specific Achievements
create_table :chat_achievements do |t|
  t.string :name, null: false
  t.string :description
  t.string :category # usage, exploration, streak, token, first_time
  t.string :achievement_type # messages, conversations, streak, model, feature
  t.integer :threshold
  t.integer :xp_reward, default: 10
  t.integer :token_reward, default: 0 # future
  t.string :badge_icon
  t.string :badge_color
  t.string :tier # bronze, silver, gold, platinum
  t.boolean :shareable, default: true
  t.boolean :active, default: true
  t.timestamps
end

# User Achievement Records
create_table :profile_chat_achievements do |t|
  t.references :profile, null: false, foreign_key: true
  t.references :chat_achievement, null: false, foreign_key: true
  t.datetime :earned_at
  t.boolean :featured, default: false # for profile display
  t.boolean :shared, default: false
  t.timestamps

  t.index [:profile_id, :chat_achievement_id], unique: true
end

# Monthly Badges
create_table :monthly_badges do |t|
  t.references :profile, null: false, foreign_key: true
  t.string :badge_type # login_streak, usage, etc.
  t.string :badge_name
  t.integer :year
  t.integer :month
  t.integer :value # logins count, streak days, etc.
  t.timestamps

  t.index [:profile_id, :year, :month, :badge_type], unique: true
end

# Token Usage Tracking (for achievements)
create_table :token_usage_stats do |t|
  t.references :profile, null: false, foreign_key: true
  t.bigint :lifetime_tokens_used, default: 0
  t.bigint :monthly_tokens_used, default: 0
  t.integer :monthly_token_limit
  t.date :period_start
  t.timestamps
end
```

### Model Additions

```ruby
# Add to existing Profile model
class Profile < ApplicationRecord
  has_one :chat_progress, dependent: :destroy
  has_many :profile_chat_achievements, dependent: :destroy
  has_many :chat_achievements, through: :profile_chat_achievements
  has_many :monthly_badges, dependent: :destroy
  has_one :token_usage_stat, dependent: :destroy
end
```

---

## 11. Implementation Phases

### Phase 1: Core XP & Levels (Week 1-2)
- [ ] Create `ChatProgress` model and migrations
- [ ] Implement XP calculation service
- [ ] Build level progression logic
- [ ] Add XP display to chat interface
- [ ] Create level-up celebration modal

### Phase 2: Basic Achievements (Week 3-4)
- [ ] Create `ChatAchievement` model and seed data
- [ ] Implement achievement checking service
- [ ] Build achievement unlock notifications
- [ ] Add achievements page to user settings
- [ ] Create achievement celebration modal

### Phase 3: Streaks & Monthly Badges (Week 5-6)
- [ ] Implement daily login tracking
- [ ] Build streak calculation logic
- [ ] Create monthly badge system
- [ ] Add streak display to chat sidebar
- [ ] Implement streak-break warning notifications

### Phase 4: Profile Enhancements (Week 7-8)
- [ ] Design public profile achievements section
- [ ] Implement featured achievements selection
- [ ] Create employer-friendly skill badges
- [ ] Add privacy controls
- [ ] Build profile sharing preview

### Phase 5: Social Sharing (Week 9-10)
- [ ] Implement LinkedIn share integration
- [ ] Add Twitter/X share functionality
- [ ] Create Facebook share support
- [ ] Build shareable achievement cards
- [ ] Add referral tracking to shared links

### Phase 6: Token Progress Bar (Week 11-12)
- [ ] Create token usage tracking
- [ ] Build progress bar component
- [ ] Implement threshold-based display logic
- [ ] Design upgrade CTAs
- [ ] Add depletion notifications

### Phase 7: AI Model Variety (Week 13-14)
- [ ] Track model usage per user
- [ ] Implement model exploration achievements
- [ ] Add feature usage tracking
- [ ] Create variety bonus calculations
- [ ] Build model-specific badges

### Phase 8: Token Rewards - Future (TBD)
- [ ] Design token reward economy
- [ ] Implement achievement token bonuses
- [ ] Add level-up token rewards
- [ ] Create streak token incentives
- [ ] Balance reward amounts

---

## Success Metrics

### Engagement Metrics
- Daily Active Users (DAU) increase
- Average session duration
- Messages per session
- Return user rate

### Gamification Metrics
- Achievement unlock rate
- Average user level
- Streak maintenance rate
- Social shares per user

### Conversion Metrics
- Free to paid conversion rate
- Time to first upgrade
- Upgrade rate at token depletion
- Revenue per user

---

## Technical Considerations

### Performance
- Cache user level and XP in Redis
- Batch achievement checks (not on every action)
- Lazy-load achievement images
- Use background jobs for XP calculations

### Scalability
- Index all foreign keys
- Partition monthly data tables
- Use read replicas for leaderboards
- CDN for badge/achievement images

### Security
- Validate all XP awards server-side
- Rate limit achievement checks
- Prevent XP manipulation
- Audit log for token rewards

---

## Appendix: Achievement Icons Reference

All icons use Font Awesome 6.x:

| Category | Icons |
|----------|-------|
| Levels | `fa-star`, `fa-medal`, `fa-crown`, `fa-gem` |
| Streaks | `fa-fire`, `fa-bolt`, `fa-calendar-check` |
| Usage | `fa-comments`, `fa-message`, `fa-keyboard` |
| Models | `fa-robot`, `fa-microchip`, `fa-brain` |
| Features | `fa-image`, `fa-globe`, `fa-lightbulb` |
| Tokens | `fa-coins`, `fa-money-bill`, `fa-wallet` |
| Social | `fa-share`, `fa-linkedin`, `fa-twitter` |

---

*Document Version: 1.0*
*Last Updated: February 2026*
