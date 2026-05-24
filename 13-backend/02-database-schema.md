# Database Schema -- Designing the Data Foundation

## Why Database Schema Design Matters

The database schema is the foundation of the entire application. Every feature -- matches, chat, activity, notifications, subscriptions -- depends on how data is structured, related, and queried.

A well-designed schema:
- Makes queries fast (proper indexing, normalized relationships)
- Prevents data anomalies (consistent state across related records)
- Enables new features (flexible enough to extend)
- Maintains data integrity (constraints, foreign keys)

A poorly designed schema leads to:
- Slow queries that frustrate users
- Duplicate or inconsistent data
- Complex application code to compensate
- Painful migrations when adding features

## Entity Relationship Overview

```mermaid
erDiagram
    User ||--|| Profile : has
    Profile ||--o{ Photo : contains
    Profile ||--o{ Hobby : has
    Profile ||--o{ Interest : sends
    Profile ||--o{ Interest : receives
    Profile ||--o{ Shortlist : bookmarks
    Profile ||--o{ Block : blocks
    Profile ||--o{ Conversation : participates
    Conversation ||--o{ Message : contains
    Profile ||--o{ Notification : receives
    Profile ||--o{ UserSubscription : has
    UserSubscription ||--o{ Transaction : generates
    SubscriptionPlan ||--o{ UserSubscription : defines
```

## Core Entities

### User (Authentication Base)

```sql
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    phone_number    VARCHAR(20) UNIQUE NOT NULL,
    email           VARCHAR(255) UNIQUE,
    password_hash   VARCHAR(255),
    is_active       BOOLEAN DEFAULT true,
    last_login      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_phone ON users(phone_number);
CREATE INDEX idx_users_email ON users(email) WHERE email IS NOT NULL;
```

**Design decisions:**
- Phone number is the primary identifier (not email) -- social apps in many markets use phone-based auth
- Email is nullable -- not all users provide email
- `is_active` flag enables soft deactivation without data loss

### Profile (User's Social Identity)

```sql
CREATE TABLE profiles (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100),
    date_of_birth   DATE,
    gender          VARCHAR(20),
    height_cm       INTEGER,
    marital_status  VARCHAR(50),
    bio             TEXT,
    profile_completion INTEGER DEFAULT 0,
    is_premium      BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_profiles_user ON profiles(user_id);
CREATE INDEX idx_profiles_gender ON profiles(gender);
CREATE INDEX idx_profiles_completion ON profiles(profile_completion);
```

**Why separate User and Profile tables?**
- Separation of auth data (phone, password) from profile data (name, bio, photos)
- Enables different access control (user data is more sensitive)
- Cleaner when users can have multiple profiles (future feature)

### Photo (Profile Media)

```sql
CREATE TABLE photos (
    id              BIGSERIAL PRIMARY KEY,
    profile_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    image_url       VARCHAR(500) NOT NULL,
    thumbnail_url   VARCHAR(500),
    is_profile_photo BOOLEAN DEFAULT false,
    sort_order      INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_photos_profile ON photos(profile_id);
CREATE INDEX idx_photos_profile_photo ON photos(profile_id, is_profile_photo) WHERE is_profile_photo = true;
```

**Design decisions:**
- Photos are a separate table (not JSON array in profile) -- enables independent management
- `is_profile_photo` flag for the main display photo
- `sort_order` enables drag-to-reorder
- `thumbnail_url` stores the compressed version separately

### Interest (Matchmaking Core)

```sql
CREATE TABLE interests (
    id              BIGSERIAL PRIMARY KEY,
    sender_id       BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    receiver_id     BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    status          VARCHAR(20) DEFAULT 'pending',
    -- status values: pending, accepted, declined, cancelled
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    reminded_at     TIMESTAMPTZ,
    
    CONSTRAINT unique_interest UNIQUE (sender_id, receiver_id)
);

CREATE INDEX idx_interests_sender ON interests(sender_id, status);
CREATE INDEX idx_interests_receiver ON interests(receiver_id, status);
CREATE INDEX idx_interests_created ON interests(created_at DESC);
```

**Why a unique constraint on (sender, receiver)?** Prevents duplicate interest requests from the same user to the same profile.

### Shortlist (Bookmark)

```sql
CREATE TABLE shortlists (
    id              BIGSERIAL PRIMARY KEY,
    profile_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    target_id       BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT unique_shortlist UNIQUE (profile_id, target_id)
);

CREATE INDEX idx_shortlists_profile ON shortlists(profile_id);
```

### Block (User Moderation)

```sql
CREATE TABLE blocks (
    id              BIGSERIAL PRIMARY KEY,
    blocker_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    blocked_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT unique_block UNIQUE (blocker_id, blocked_id)
);

CREATE INDEX idx_blocks_blocker ON blocks(blocker_id);
```

### Conversation and Message (Chat System)

```sql
CREATE TABLE conversations (
    id              BIGSERIAL PRIMARY KEY,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE conversation_participants (
    id              BIGSERIAL PRIMARY KEY,
    conversation_id BIGINT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    profile_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    last_read_at    TIMESTAMPTZ,
    
    CONSTRAINT unique_participant UNIQUE (conversation_id, profile_id)
);

CREATE TABLE messages (
    id              BIGSERIAL PRIMARY KEY,
    conversation_id BIGINT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    sender_id       BIGINT NOT NULL REFERENCES profiles(id),
    content         TEXT NOT NULL,
    message_type    VARCHAR(20) DEFAULT 'text',
    -- types: text, image, system, predefined
    status          VARCHAR(20) DEFAULT 'sent',
    -- status: sending, sent, delivered, read, failed
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    edited_at       TIMESTAMPTZ,
    is_deleted      BOOLEAN DEFAULT false
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id, created_at DESC);
CREATE INDEX idx_messages_sender ON messages(sender_id);
```

**Why a separate participants table instead of a participants array?** Enables independent `last_read_at` tracking per user per conversation.

### Notification (Push + In-App)

```sql
CREATE TABLE notifications (
    id              BIGSERIAL PRIMARY KEY,
    profile_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    type            VARCHAR(50) NOT NULL,
    -- types: interest_received, interest_accepted, new_message, profile_view, etc.
    title           VARCHAR(255),
    body            TEXT,
    data            JSONB,
    is_read         BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notifications_profile ON notifications(profile_id, is_read, created_at DESC);
```

### Subscription and Payment

```sql
CREATE TABLE subscription_plans (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    code            VARCHAR(50) UNIQUE NOT NULL,
    price           DECIMAL(10, 2) NOT NULL,
    currency        VARCHAR(3) DEFAULT 'USD',
    duration_days   INTEGER NOT NULL,
    features        JSONB,
    is_active       BOOLEAN DEFAULT true,
    sort_order      INTEGER DEFAULT 0
);

CREATE TABLE user_subscriptions (
    id              BIGSERIAL PRIMARY KEY,
    profile_id      BIGINT NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    plan_id         BIGINT NOT NULL REFERENCES subscription_plans(id),
    start_date      TIMESTAMPTZ NOT NULL,
    end_date        TIMESTAMPTZ NOT NULL,
    auto_renew      BOOLEAN DEFAULT false,
    status          VARCHAR(20) DEFAULT 'ACTIVE',
    -- status: ACTIVE, EXPIRED, CANCELLED
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE transactions (
    id              BIGSERIAL PRIMARY KEY,
    subscription_id BIGINT REFERENCES user_subscriptions(id),
    profile_id      BIGINT NOT NULL REFERENCES profiles(id),
    amount          DECIMAL(10, 2) NOT NULL,
    currency        VARCHAR(3) NOT NULL,
    status          VARCHAR(20) DEFAULT 'pending',
    -- status: pending, completed, failed, refunded
    gateway         VARCHAR(50),
    gateway_ref     VARCHAR(255),
    failure_message TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_transactions_profile ON transactions(profile_id, created_at DESC);
```

## Key Relationship Summary

| Relationship | Type | Foreign Key | Cascade | Purpose |
|-------------|------|-------------|---------|---------|
| User -> Profile | One-to-One | profiles.user_id | CASCADE | Delete profile when user is deleted |
| Profile -> Photo | One-to-Many | photos.profile_id | CASCADE | Delete photos when profile is deleted |
| Profile -> Interest (sent) | One-to-Many | interests.sender_id | CASCADE | Delete sent interests on profile delete |
| Profile -> Interest (received) | One-to-Many | interests.receiver_id | CASCADE | Delete received interests on profile delete |
| Profile -> Shortlist | One-to-Many | shortlists.profile_id | CASCADE | Delete shortlists on profile delete |
| Profile -> Block (blocker) | One-to-Many | blocks.blocker_id | CASCADE | Delete blocks on profile delete |
| Profile -> Conversation | Many-to-Many | conv_participants.profile_id | CASCADE | Remove from conversations on profile delete |
| Conversation -> Message | One-to-Many | messages.conversation_id | CASCADE | Delete messages when conversation is deleted |
| Profile -> Notification | One-to-Many | notifications.profile_id | CASCADE | Delete notifications on profile delete |
| Profile -> Subscription | One-to-Many | user_subscriptions.profile_id | CASCADE | Delete subscriptions on profile delete |
| Plan -> Subscription | One-to-Many | user_subscriptions.plan_id | RESTRICT | Prevent plan deletion with active subscriptions |

## Indexing Strategy

```sql
-- High-volume query indexes
CREATE INDEX idx_matches_feed ON profiles(gender, date_of_birth, last_login DESC)
    WHERE is_active = true;

-- Full-text search for profile search
CREATE INDEX idx_profiles_search ON profiles
    USING GIN(to_tsvector('english', first_name || ' ' || last_name || ' ' || COALESCE(bio, '')));

-- Activity feed counts
CREATE INDEX idx_interests_recent ON interests(receiver_id, created_at DESC);
CREATE INDEX idx_notifications_unread ON notifications(profile_id, created_at DESC)
    WHERE is_read = false;

-- Conversation ordering (most recent first)
CREATE INDEX idx_conversations_updated ON conversation_participants(profile_id, last_read_at DESC);
```

## Common Database Query Patterns

### Matches Feed Query

```sql
-- Simplified matches feed for discover tab
SELECT p.*, 
       EXISTS(SELECT 1 FROM interests WHERE sender_id = $my_id AND receiver_id = p.id) as interest_sent,
       EXISTS(SELECT 1 FROM shortlists WHERE profile_id = $my_id AND target_id = p.id) as is_shortlisted,
       EXISTS(SELECT 1 FROM blocks WHERE blocker_id = $my_id AND blocked_id = p.id) as is_blocked
FROM profiles p
WHERE p.id != $my_id
  AND p.gender = $preferred_gender
  AND p.date_of_birth BETWEEN $age_min AND $age_max
  AND NOT EXISTS(SELECT 1 FROM blocks WHERE blocker_id = p.id AND blocked_id = $my_id)
ORDER BY p.last_login DESC
LIMIT 20;
```

### Unread Notification Count

```sql
SELECT COUNT(*) as unread_count
FROM notifications
WHERE profile_id = $profile_id
  AND is_read = false;
```

## Where To Go Next

- [API Design](./01-api-design.md) -- The REST API that exposes this schema
- [Data Security](../12-security/01-data-security.md) -- How this data is protected
- [Backend Architecture](../../developer-doc/13-backend/) -- Full backend documentation
