# Data Model - Safe Date Platform

## Overview

Safe Date uses a polyglot persistence strategy:
- **PostgreSQL (RDS)**: User accounts, profiles, matches, subscriptions
- **MongoDB (DocumentDB)**: Messages, activity logs, behavioral data
- **Redis (ElastiCache)**: Session management, real-time state, caching
- **Amazon Timestream**: Analytics time-series data
- **S3**: Photo storage, detection model artifacts

## PostgreSQL Schema

### Users Table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255),  -- NULL if OAuth-only
    oauth_provider VARCHAR(50),   -- google, apple, facebook
    oauth_id VARCHAR(255),

    -- Profile
    display_name VARCHAR(50),
    birth_date DATE NOT NULL,
    gender VARCHAR(20),
    bio TEXT,

    -- Location (for proximity search)
    city VARCHAR(100),
    state VARCHAR(100),
    country VARCHAR(100),
    location GEOGRAPHY(POINT),  -- PostGIS for geospatial queries

    -- Status
    tier VARCHAR(20) NOT NULL DEFAULT 'FREE',  -- FREE, PREMIUM
    verified BOOLEAN DEFAULT FALSE,
    email_verified BOOLEAN DEFAULT FALSE,
    phone_verified BOOLEAN DEFAULT FALSE,

    -- Account status
    status VARCHAR(20) DEFAULT 'ACTIVE',  -- ACTIVE, SUSPENDED, BANNED
    suspension_reason TEXT,

    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_active_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,  -- Soft delete

    -- Constraints
    CONSTRAINT users_age_check CHECK (EXTRACT(YEAR FROM AGE(birth_date)) >= 18),
    CONSTRAINT users_tier_check CHECK (tier IN ('FREE', 'PREMIUM'))
);

-- Indexes
CREATE INDEX idx_users_location ON users USING GIST (location);
CREATE INDEX idx_users_tier ON users (tier);
CREATE INDEX idx_users_status ON users (status);
CREATE INDEX idx_users_last_active ON users (last_active_at DESC);
CREATE INDEX idx_users_email ON users (email) WHERE deleted_at IS NULL;
```

### User Preferences
```sql
CREATE TABLE user_preferences (
    user_id UUID PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE,

    -- Discovery preferences
    interested_in TEXT[],  -- ['men', 'women', 'everyone']
    min_age INT DEFAULT 18,
    max_age INT DEFAULT 99,
    max_distance_km INT DEFAULT 25,
    verified_only BOOLEAN DEFAULT FALSE,  -- Premium only

    -- Privacy
    show_distance BOOLEAN DEFAULT TRUE,
    show_age BOOLEAN DEFAULT TRUE,
    show_last_active BOOLEAN DEFAULT FALSE,

    -- Notifications
    notify_new_matches BOOLEAN DEFAULT TRUE,
    notify_new_messages BOOLEAN DEFAULT TRUE,
    notify_safety_alerts BOOLEAN DEFAULT TRUE,
    notify_marketing BOOLEAN DEFAULT FALSE,

    -- Messaging
    read_receipts BOOLEAN DEFAULT TRUE,

    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### User Interests
```sql
CREATE TABLE user_interests (
    user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
    interest VARCHAR(50) NOT NULL,
    PRIMARY KEY (user_id, interest)
);

CREATE INDEX idx_user_interests_interest ON user_interests (interest);
```

### Photos
```sql
CREATE TABLE photos (
    photo_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    s3_bucket VARCHAR(255) NOT NULL,
    s3_key VARCHAR(500) NOT NULL,
    cloudfront_url TEXT NOT NULL,

    is_primary BOOLEAN DEFAULT FALSE,
    display_order INT DEFAULT 0,

    -- Moderation
    moderation_status VARCHAR(20) DEFAULT 'PENDING',  -- PENDING, APPROVED, REJECTED
    moderation_reason TEXT,

    uploaded_at TIMESTAMPTZ DEFAULT NOW(),

    CONSTRAINT photos_user_limit CHECK (
        (SELECT COUNT(*) FROM photos WHERE user_id = photos.user_id) <= 6
    )
);

CREATE INDEX idx_photos_user ON photos (user_id, display_order);
CREATE INDEX idx_photos_moderation ON photos (moderation_status) WHERE moderation_status = 'PENDING';

-- Trigger to ensure only one primary photo per user
CREATE OR REPLACE FUNCTION enforce_single_primary_photo()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.is_primary THEN
        UPDATE photos
        SET is_primary = FALSE
        WHERE user_id = NEW.user_id AND photo_id != NEW.photo_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_single_primary_photo
BEFORE INSERT OR UPDATE ON photos
FOR EACH ROW
WHEN (NEW.is_primary = TRUE)
EXECUTE FUNCTION enforce_single_primary_photo();
```

### Subscriptions
```sql
CREATE TABLE subscriptions (
    subscription_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    -- Stripe integration
    stripe_subscription_id VARCHAR(255) UNIQUE,
    stripe_customer_id VARCHAR(255) NOT NULL,

    plan VARCHAR(20) NOT NULL,  -- monthly, annual
    status VARCHAR(20) NOT NULL,  -- active, cancelled, past_due, expired

    current_period_start TIMESTAMPTZ NOT NULL,
    current_period_end TIMESTAMPTZ NOT NULL,
    cancel_at_period_end BOOLEAN DEFAULT FALSE,
    cancelled_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),

    CONSTRAINT subscriptions_plan_check CHECK (plan IN ('monthly', 'annual')),
    CONSTRAINT subscriptions_status_check CHECK (status IN ('active', 'cancelled', 'past_due', 'expired'))
);

CREATE INDEX idx_subscriptions_user ON subscriptions (user_id);
CREATE INDEX idx_subscriptions_stripe ON subscriptions (stripe_subscription_id);
CREATE INDEX idx_subscriptions_period_end ON subscriptions (current_period_end);

-- Trigger to update user tier when subscription changes
CREATE OR REPLACE FUNCTION update_user_tier_on_subscription()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'active' THEN
        UPDATE users SET tier = 'PREMIUM' WHERE user_id = NEW.user_id;
    ELSIF OLD.status = 'active' AND NEW.status != 'active' THEN
        -- Check if user has other active subscriptions
        IF NOT EXISTS (
            SELECT 1 FROM subscriptions
            WHERE user_id = NEW.user_id
            AND subscription_id != NEW.subscription_id
            AND status = 'active'
        ) THEN
            UPDATE users SET tier = 'FREE' WHERE user_id = NEW.user_id;
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_user_tier
AFTER INSERT OR UPDATE ON subscriptions
FOR EACH ROW
EXECUTE FUNCTION update_user_tier_on_subscription();
```

### Verification
```sql
CREATE TABLE verifications (
    verification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    id_type VARCHAR(20) NOT NULL,  -- drivers_license, passport, national_id

    -- Integration with ID verification service (Onfido, Jumio)
    verification_provider VARCHAR(50),
    provider_verification_id VARCHAR(255),

    status VARCHAR(20) NOT NULL DEFAULT 'SUBMITTED',  -- SUBMITTED, UNDER_REVIEW, APPROVED, REJECTED

    -- Automated checks
    face_match_score DECIMAL(3, 2),  -- 0.00 to 1.00
    ocr_confidence DECIMAL(3, 2),

    -- Review
    reviewed_by UUID,  -- Admin user who reviewed (if manual review)
    rejection_reason TEXT,

    submitted_at TIMESTAMPTZ DEFAULT NOW(),
    reviewed_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,  -- Verification valid for 1 year

    CONSTRAINT verifications_status_check CHECK (
        status IN ('SUBMITTED', 'UNDER_REVIEW', 'APPROVED', 'REJECTED')
    )
);

CREATE INDEX idx_verifications_user ON verifications (user_id);
CREATE INDEX idx_verifications_status ON verifications (status) WHERE status IN ('SUBMITTED', 'UNDER_REVIEW');

-- Trigger to update user verification status
CREATE OR REPLACE FUNCTION update_user_verification()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'APPROVED' THEN
        UPDATE users SET verified = TRUE WHERE user_id = NEW.user_id;
    ELSIF OLD.status = 'APPROVED' AND NEW.status != 'APPROVED' THEN
        UPDATE users SET verified = FALSE WHERE user_id = NEW.user_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_user_verification
AFTER UPDATE ON verifications
FOR EACH ROW
EXECUTE FUNCTION update_user_verification();
```

### Likes & Passes
```sql
CREATE TABLE likes (
    like_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    liker_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    liked_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    super_like BOOLEAN DEFAULT FALSE,  -- Premium feature

    created_at TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (liker_id, liked_id),
    CONSTRAINT likes_no_self_like CHECK (liker_id != liked_id)
);

CREATE INDEX idx_likes_liker ON likes (liker_id, created_at DESC);
CREATE INDEX idx_likes_liked ON likes (liked_id, created_at DESC);

CREATE TABLE passes (
    pass_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    passer_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    passed_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    created_at TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (passer_id, passed_id),
    CONSTRAINT passes_no_self_pass CHECK (passer_id != passed_id)
);

CREATE INDEX idx_passes_passer ON passes (passer_id);
```

### Matches
```sql
CREATE TABLE matches (
    match_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user1_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    user2_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    matched_at TIMESTAMPTZ DEFAULT NOW(),

    -- Soft delete (unmatch)
    deleted_at TIMESTAMPTZ,
    deleted_by UUID REFERENCES users(user_id),

    UNIQUE (user1_id, user2_id),
    CONSTRAINT matches_no_self_match CHECK (user1_id != user2_id),
    CONSTRAINT matches_user_order CHECK (user1_id < user2_id)  -- Canonical ordering
);

CREATE INDEX idx_matches_user1 ON matches (user1_id, matched_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_matches_user2 ON matches (user2_id, matched_at DESC) WHERE deleted_at IS NULL;

-- Function to create match when mutual like exists
CREATE OR REPLACE FUNCTION check_and_create_match()
RETURNS TRIGGER AS $$
DECLARE
    mutual_like BOOLEAN;
    new_match_id UUID;
    user1 UUID;
    user2 UUID;
BEGIN
    -- Check if mutual like exists
    SELECT EXISTS(
        SELECT 1 FROM likes
        WHERE liker_id = NEW.liked_id AND liked_id = NEW.liker_id
    ) INTO mutual_like;

    IF mutual_like THEN
        -- Ensure canonical user ordering
        IF NEW.liker_id < NEW.liked_id THEN
            user1 := NEW.liker_id;
            user2 := NEW.liked_id;
        ELSE
            user1 := NEW.liked_id;
            user2 := NEW.liker_id;
        END IF;

        -- Create match if doesn't exist
        INSERT INTO matches (user1_id, user2_id)
        VALUES (user1, user2)
        ON CONFLICT (user1_id, user2_id) DO NOTHING
        RETURNING match_id INTO new_match_id;

        -- TODO: Send match notification (via application layer)
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_match
AFTER INSERT ON likes
FOR EACH ROW
EXECUTE FUNCTION check_and_create_match();
```

### Reports
```sql
CREATE TABLE reports (
    report_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reporter_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    reported_user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

    report_type VARCHAR(30) NOT NULL,
    -- suspected_scam, harassment, fake_profile, inappropriate_content, bot, other

    description TEXT,
    conversation_id VARCHAR(255),  -- Reference to MongoDB conversation

    status VARCHAR(20) DEFAULT 'RECEIVED',  -- RECEIVED, UNDER_REVIEW, ACTION_TAKEN, DISMISSED

    -- Resolution
    reviewed_by UUID REFERENCES users(user_id),  -- Admin who reviewed
    reviewed_at TIMESTAMPTZ,
    action_taken TEXT,

    created_at TIMESTAMPTZ DEFAULT NOW(),

    CONSTRAINT reports_type_check CHECK (
        report_type IN ('suspected_scam', 'harassment', 'fake_profile',
                       'inappropriate_content', 'bot', 'other')
    ),
    CONSTRAINT reports_status_check CHECK (
        status IN ('RECEIVED', 'UNDER_REVIEW', 'ACTION_TAKEN', 'DISMISSED')
    )
);

CREATE INDEX idx_reports_reporter ON reports (reporter_id);
CREATE INDEX idx_reports_reported ON reports (reported_user_id);
CREATE INDEX idx_reports_status ON reports (status) WHERE status IN ('RECEIVED', 'UNDER_REVIEW');

-- Alert if multiple reports against same user
CREATE OR REPLACE FUNCTION check_multiple_reports()
RETURNS TRIGGER AS $$
DECLARE
    report_count INT;
BEGIN
    SELECT COUNT(*) INTO report_count
    FROM reports
    WHERE reported_user_id = NEW.reported_user_id
    AND status IN ('RECEIVED', 'UNDER_REVIEW')
    AND created_at > NOW() - INTERVAL '7 days';

    IF report_count >= 3 THEN
        -- TODO: Trigger automatic suspension (via application layer)
        -- Flag user for immediate review
        UPDATE users
        SET status = 'SUSPENDED',
            suspension_reason = 'Multiple reports - under investigation'
        WHERE user_id = NEW.reported_user_id
        AND status = 'ACTIVE';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_check_multiple_reports
AFTER INSERT ON reports
FOR EACH ROW
EXECUTE FUNCTION check_multiple_reports();
```

### Detection Scores (Audit Trail)
```sql
CREATE TABLE detection_scores (
    score_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    profile_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    requester_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
    requester_tier VARCHAR(20) NOT NULL,

    -- Scoring
    risk_score DECIMAL(4, 3) NOT NULL,  -- 0.000 to 1.000
    risk_level VARCHAR(10) NOT NULL,    -- LOW, MEDIUM, HIGH
    confidence DECIMAL(4, 3) NOT NULL,

    -- Context
    context_action VARCHAR(20),  -- view, like, message
    message_content TEXT,  -- If scoring a message

    -- Model
    model_version VARCHAR(20) NOT NULL,
    model_type VARCHAR(30) NOT NULL,  -- profile_scorer, message_scorer, pattern_detector

    -- Enforcement
    enforcement_action VARCHAR(10) NOT NULL,  -- ALLOW, FLAG, BLOCK
    blocked BOOLEAN GENERATED ALWAYS AS (enforcement_action = 'BLOCK') STORED,

    -- Factors
    contributing_factors JSONB,
    detected_patterns TEXT[],

    scored_at TIMESTAMPTZ DEFAULT NOW(),

    CONSTRAINT detection_scores_risk_score_check CHECK (risk_score BETWEEN 0 AND 1),
    CONSTRAINT detection_scores_confidence_check CHECK (confidence BETWEEN 0 AND 1)
);

CREATE INDEX idx_detection_scores_profile ON detection_scores (profile_id, scored_at DESC);
CREATE INDEX idx_detection_scores_requester ON detection_scores (requester_id, scored_at DESC);
CREATE INDEX idx_detection_scores_blocked ON detection_scores (blocked, scored_at DESC) WHERE blocked = TRUE;
CREATE INDEX idx_detection_scores_model ON detection_scores (model_version, model_type);

-- Partition by month for performance
CREATE TABLE detection_scores_y2025m10 PARTITION OF detection_scores
    FOR VALUES FROM ('2025-10-01') TO ('2025-11-01');
-- Add more partitions as needed
```

## MongoDB Collections

### Messages
```javascript
// messages collection
{
    _id: ObjectId,
    message_id: "uuid",
    conversation_id: "uuid",
    match_id: "uuid",  // Reference to PostgreSQL matches table

    sender_id: "uuid",
    recipient_id: "uuid",

    content: "encrypted message content",
    content_type: "text | image",
    image_url: "https://...",  // S3 URL if image

    // Risk assessment
    risk_score: 0.12,
    risk_level: "LOW",
    flagged: false,
    detected_patterns: [],

    sent_at: ISODate,
    delivered_at: ISODate,
    read_at: ISODate,

    deleted_at: ISODate,  // Soft delete
    deleted_by: "uuid"
}

// Indexes
db.messages.createIndex({ conversation_id: 1, sent_at: -1 });
db.messages.createIndex({ sender_id: 1, sent_at: -1 });
db.messages.createIndex({ recipient_id: 1, read_at: 1 });
db.messages.createIndex({ match_id: 1 });

// TTL index - delete messages after 90 days of inactivity
db.messages.createIndex(
    { sent_at: 1 },
    { expireAfterSeconds: 7776000 }  // 90 days
);
```

### Activity Logs
```javascript
// activity_logs collection - for behavioral analysis
{
    _id: ObjectId,
    user_id: "uuid",
    activity_type: "profile_view | like | pass | message_sent | match_created",

    target_user_id: "uuid",  // For profile views, likes, etc.
    conversation_id: "uuid",  // For messages

    metadata: {
        // Varies by activity_type
        message_length: 150,
        time_since_match_seconds: 300,
        distance_km: 5.2
    },

    timestamp: ISODate,

    // For behavioral pattern detection
    session_id: "uuid",
    ip_address: "hashed_ip",  // Hashed for privacy
    user_agent: "string"
}

// Indexes
db.activity_logs.createIndex({ user_id: 1, timestamp: -1 });
db.activity_logs.createIndex({ activity_type: 1, timestamp: -1 });
db.activity_logs.createIndex({ target_user_id: 1, timestamp: -1 });

// TTL index - delete logs after 180 days
db.activity_logs.createIndex(
    { timestamp: 1 },
    { expireAfterSeconds: 15552000 }  // 180 days
);
```

### Behavioral Profiles
```javascript
// behavioral_profiles collection - aggregated user behavior for detection
{
    _id: "uuid",  // Same as user_id
    user_id: "uuid",

    // Messaging patterns
    avg_message_length: 125.5,
    avg_time_to_first_message_seconds: 450,
    avg_messages_per_conversation: 12.3,
    conversations_with_financial_keywords: 2,
    conversations_with_off_platform_requests: 1,

    // Engagement patterns
    profile_views_per_day: 50.2,
    likes_per_day: 15.8,
    match_rate: 0.31,  // Matches / likes

    // Temporal patterns
    active_hours: [10, 11, 14, 15, 19, 20, 21],  // Hours of day
    message_times: [/* array of message timestamps for pattern analysis */],

    // Geographic patterns
    location_consistency_score: 0.95,  // Does claimed location match IP location?

    // Red flags
    rapid_escalation_count: 0,
    template_language_detected: false,
    multi_account_indicators: [],

    last_updated: ISODate,

    // Model predictions
    scam_probability: 0.05,
    bot_probability: 0.02
}

// Indexes
db.behavioral_profiles.createIndex({ user_id: 1 });
db.behavioral_profiles.createIndex({ scam_probability: -1 });
db.behavioral_profiles.createIndex({ bot_probability: -1 });
```

## Redis Data Structures

### Session Management
```
Key: session:{user_id}
Type: Hash
TTL: 1 hour (sliding window)
Fields:
  - access_token: JWT token
  - refresh_token: refresh JWT
  - device_id: unique device identifier
  - tier: FREE | PREMIUM
  - verified: true | false
  - last_activity: timestamp
```

### Online Status
```
Key: online:{user_id}
Type: String
TTL: 5 minutes
Value: timestamp of last activity
```

### Conversation State
```
Key: conversation:{conversation_id}:typing
Type: Set
TTL: 10 seconds
Members: user_ids currently typing
```

### Rate Limiting
```
Key: rate_limit:message:{user_id}
Type: String (counter)
TTL: 1 hour
Value: message count in current window
```

### Detection Model Cache
```
Key: detection:model:{model_type}:version
Type: String
Value: S3 URI to model artifacts
```

### Risk Score Cache
```
Key: risk_score:{profile_id}:{requester_id}
Type: Hash
TTL: 5 minutes
Fields:
  - score: 0.123
  - level: LOW | MEDIUM | HIGH
  - enforcement: ALLOW | FLAG | BLOCK
```

## Amazon Timestream Schema

### Detection Performance Metrics
```
Database: safe_date_analytics
Table: detection_performance

Dimensions:
  - model_version: string
  - model_type: string (profile_scorer, message_scorer, pattern_detector)
  - tier: string (FREE, PREMIUM)

Measures:
  - scores_calculated: bigint
  - high_risk_detections: bigint
  - blocks_enforced: bigint
  - flags_raised: bigint
  - true_positives: bigint (confirmed scams)
  - false_positives: bigint (user appeals approved)
  - scoring_latency_ms: double

Time: timestamp
```

### User Engagement Metrics
```
Database: safe_date_analytics
Table: user_engagement

Dimensions:
  - tier: string
  - verified: boolean

Measures:
  - active_users: bigint
  - profile_views: bigint
  - likes: bigint
  - matches: bigint
  - messages_sent: bigint
  - premium_conversions: bigint (FREE ’ PREMIUM)

Time: timestamp (aggregated hourly)
```

### Business Metrics
```
Database: safe_date_analytics
Table: business_kpis

Measures:
  - daily_active_users: bigint
  - monthly_active_users: bigint
  - free_tier_count: bigint
  - premium_tier_count: bigint
  - premium_conversion_rate: double
  - monthly_recurring_revenue: double
  - churn_rate: double
  - avg_session_duration_minutes: double

Time: timestamp (aggregated daily)
```

## S3 Bucket Structure

```
safe-date-photos/
  {user_id}/
    {photo_id}_original.jpg
    {photo_id}_thumbnail.jpg
    {photo_id}_medium.jpg

safe-date-models/
  profile_scorer/
    v2.1.0/
      model.pkl
      metadata.json
  message_scorer/
    v1.5.2/
      model.pkl
      metadata.json

safe-date-backups/
  postgres/
    {date}/
      dump.sql.gz
  mongodb/
    {date}/
      {collection}.json.gz
```

## Data Retention Policies

| Data Type | Retention Period | Reason |
|-----------|------------------|--------|
| User accounts (active) | Indefinite | Core business data |
| User accounts (deleted) | 30 days soft delete, then permanent | GDPR compliance |
| Messages | 90 days since last activity | Privacy, storage costs |
| Activity logs | 180 days | Behavioral analysis window |
| Detection scores | 12 months (partitioned) | Model improvement, audit |
| Photos (deleted) | 7 days | User error recovery |
| Session tokens | 1 hour (access), 30 days (refresh) | Security |
| Analytics (aggregated) | 2 years | Business intelligence |

## Data Privacy & Compliance

### Encryption
- **At Rest**: AES-256 for RDS, DocumentDB, S3
- **In Transit**: TLS 1.3 for all API traffic
- **Field-Level**: Message content encrypted before storage

### GDPR Compliance
- **Right to Access**: API endpoint for user data export
- **Right to Deletion**: 30-day soft delete, then permanent purge
- **Right to Portability**: JSON export of all user data
- **Consent Management**: Explicit opt-in for marketing, data usage

### Access Control
- **Application Layer**: JWT-based authentication, RBAC
- **Database Layer**: Least-privilege IAM roles
- **Admin Access**: MFA required, audit logged

## Backup & Disaster Recovery

### Automated Backups
- **PostgreSQL (RDS)**: Continuous backup, 30-day retention, point-in-time recovery
- **MongoDB (DocumentDB)**: Daily snapshots, 30-day retention
- **Redis**: Persistence disabled (ephemeral data only)

### Replication
- **PostgreSQL**: Multi-AZ deployment with automatic failover
- **MongoDB**: 3-node replica set across AZs
- **S3**: Cross-region replication for photos and model artifacts

### Recovery Objectives
- **RTO (Recovery Time Objective)**: 1 hour
- **RPO (Recovery Point Objective)**: 15 minutes

---

**Version**: 1.0.0
**Last Updated**: 2025-10-23
