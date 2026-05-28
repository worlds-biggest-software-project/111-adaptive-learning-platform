# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Adaptive Learning Platform · Created: 2026-05-19

## Philosophy

This model treats every learner interaction, mastery change, content delivery decision, and system action as an immutable event appended to an event store. The event stream is the single source of truth. Current state (learner mastery levels, knowledge graph structure, session analytics) is derived by replaying or projecting events into materialised read models. Command handlers validate and write events; query handlers read from pre-computed projections.

This approach is directly inspired by how xAPI was designed: actor-verb-object statements that never change once stored. The entire adaptive learning domain maps naturally to events — "learner answered question", "system adapted difficulty", "instructor updated prerequisite", "AI generated micro-lesson". An event-sourced architecture makes the audit trail inherent rather than bolted on, which is critical for FERPA compliance, COPPA data retention requirements, and the EU AI Act's explainability mandates for high-risk AI systems in education.

Real-world precedent includes financial trading systems (every trade is an immutable event), healthcare EHR systems with full audit trails, and analytics pipelines like the Caliper Analytics sensor model which emits structured events. For an adaptive learning platform where understanding "why did the system recommend this content?" is a regulatory requirement, event sourcing provides the complete causal chain.

**Best for:** Platforms where full audit trail is mandatory (FERPA, COPPA, GDPR, EU AI Act), where temporal queries ("what was this learner's mastery on March 15?") are common, and where AI model training benefits from complete event histories.

**Trade-offs:**
- (+) Complete, tamper-evident audit trail built into the architecture — not a separate logging layer
- (+) Temporal queries are trivial: replay events up to any timestamp to reconstruct state
- (+) AI/ML training pipelines can consume the event stream directly
- (+) Event replay enables A/B testing of different adaptation algorithms against the same event history
- (+) Natural fit for xAPI — event store IS the Learning Record Store
- (-) Higher storage requirements — events are never deleted (append-only)
- (-) Read model consistency is eventually consistent (not immediately consistent after writes)
- (-) More complex to implement than a simple CRUD model — requires event handlers, projectors, and snapshot management
- (-) Schema evolution of events requires careful versioning (upcasting)
- (-) Simple queries require maintaining separate read-optimised projections

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| xAPI | The event store IS the LRS — every learning event is stored as an xAPI-compatible statement. No separate LRS needed. |
| Caliper Analytics 1.2 | Event types map directly to Caliper metric profiles (AssessmentEvent, NavigationEvent, SessionEvent). Events follow actor-action-object structure. |
| IEEE P2247 | Student Model, Domain Model, and Pedagogical Model are each materialised read projections derived from the event stream |
| IMS QTI 3.0 | Assessment item metadata stored as "ItemCreated" / "ItemUpdated" events; portable QTI XML generated from event-derived item projections |
| FERPA / COPPA | Immutable event log provides complete audit trail; COPPA data deletion handled by cryptographic erasure (encryption key deletion) rather than event deletion |
| GDPR Article 17 | Right to erasure implemented via "crypto-shredding" — learner-specific encryption keys are destroyed, rendering events unreadable while preserving aggregate analytics |
| EU AI Act | Full decision chain for every AI-driven adaptation is preserved in the event log, enabling the explainability required for high-risk AI systems in education |
| FSRS | Review scheduling state derived from review event projections; FSRS parameters recalculated from the complete review history |

---

## Event Store

```sql
-- The single source of truth: append-only event log
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,          -- aggregate root ID (user, concept, course, etc.)
    stream_type     VARCHAR(100) NOT NULL,  -- 'Learner', 'Concept', 'Course', 'Assessment', 'Session'
    event_type      VARCHAR(200) NOT NULL,  -- e.g. 'LearnerAnsweredItem', 'MasteryLevelChanged', 'ConceptPrerequisiteAdded'
    event_version   SMALLINT NOT NULL,      -- schema version for upcasting
    sequence_number BIGINT NOT NULL,        -- per-stream ordering
    occurred_at     TIMESTAMPTZ NOT NULL,   -- when the event actually happened
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when it was stored
    actor_id        UUID,                   -- who/what caused the event
    actor_type      VARCHAR(50),            -- 'learner', 'instructor', 'system', 'ai_engine'
    tenant_id       UUID NOT NULL,
    payload         JSONB NOT NULL,         -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',  -- correlation IDs, causation chain, IP, user agent
    encryption_key_id UUID,                 -- for crypto-shredding (GDPR erasure)
    UNIQUE (stream_id, sequence_number)
);

-- Partitioned by month for performance (events are append-only, time-series-like)
-- In production, use PostgreSQL declarative partitioning:
-- CREATE TABLE events (...) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_events_stream ON events (stream_id, sequence_number);
CREATE INDEX idx_events_type ON events (event_type, occurred_at);
CREATE INDEX idx_events_tenant ON events (tenant_id, occurred_at);
CREATE INDEX idx_events_actor ON events (actor_id, occurred_at);
CREATE INDEX idx_events_occurred ON events (occurred_at);

-- Snapshots for projection rebuild performance
CREATE TABLE event_snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,
    snapshot_version BIGINT NOT NULL,       -- sequence_number at snapshot time
    state           JSONB NOT NULL,         -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);

-- Projection checkpoints (track how far each projection has consumed)
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(200) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Event Type Catalogue

```
-- Learner Stream Events
LearnerRegistered           { tenant_id, email, display_name, role, date_of_birth }
LearnerConsentGranted       { consent_type, granted_by, evidence }
LearnerConsentRevoked       { consent_type }
LearnerEnrolledInCourse     { course_id, role }
LearnerSessionStarted       { session_id, course_id }
LearnerSessionEnded         { session_id, duration_seconds, items_attempted, items_correct }
LearnerAnsweredItem         { session_id, item_id, concept_id, response, is_correct, score, time_spent_ms, hints_used }
LearnerMasteryChanged       { concept_id, old_level, new_level, old_status, new_status, reason }
LearnerReviewScheduled      { concept_id, item_id, due_at, fsrs_difficulty, fsrs_stability }
LearnerReviewCompleted      { card_id, rating, new_difficulty, new_stability, new_due_at }
LearnerAffectiveStateDetected { session_id, state, confidence, signals, intervention }
LearnerAtRiskFlagged        { course_id, risk_score, risk_factors }
LearnerPathGenerated        { course_id, path_steps: [{concept_id, order, reason}] }
LearnerCryptoKeyDeleted     { reason: 'gdpr_erasure' }  -- crypto-shredding event

-- Domain Stream Events (Knowledge Graph)
ConceptCreated              { subject_id, code, name, description, bloom_level }
ConceptUpdated              { fields_changed }
ConceptPrerequisiteAdded    { prerequisite_id, strength, relationship_type, inferred_by_ai, confidence }
ConceptPrerequisiteRemoved  { prerequisite_id }
SubjectCreated              { name, code, grade_band }

-- Content Stream Events
ContentItemCreated          { title, content_type, media_url, language, is_ai_generated }
ContentMappedToConcept      { concept_id, relevance }
AssessmentItemCreated       { identifier, interaction_type, prompt_html, response_schema, difficulty }
AssessmentItemCalibrated    { new_difficulty, new_discrimination, sample_size }
HintSequenceUpdated         { item_id, hints: [{order, html, level}] }

-- Course Stream Events
CourseCreated               { tenant_id, title, subject_id, instructor_id, proficiency_threshold }
CourseUpdated               { fields_changed }

-- AI Stream Events
AIContentGenerated          { generation_type, concept_id, user_id, model_id, output_content }
AIContentRated              { generation_id, quality_score, was_helpful }
AIKnowledgeGraphInferred    { edges_added: [{from, to, strength, confidence}] }

-- Integration Stream Events
LTIRegistrationCreated      { issuer, client_id, platform_name }
LTILaunchReceived           { registration_id, user_id, resource_link_id, claims }
LTIGradeSubmitted           { launch_id, user_id, score, max_score }
LTIGradeSyncCompleted       { submission_id, status }
```

---

## Read Model Projections

### Learner Mastery Projection

```sql
-- Materialised read model: current mastery state per learner-concept
CREATE TABLE rm_learner_mastery (
    user_id         UUID NOT NULL,
    concept_id      UUID NOT NULL,
    mastery_level   NUMERIC(5,4) NOT NULL DEFAULT 0.0000,
    status          VARCHAR(50) NOT NULL DEFAULT 'not_started',
    attempts_count  INTEGER NOT NULL DEFAULT 0,
    last_attempt_at TIMESTAMPTZ,
    mastered_at     TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, concept_id)
);

CREATE INDEX idx_rm_mastery_user ON rm_learner_mastery (user_id);
CREATE INDEX idx_rm_mastery_status ON rm_learner_mastery (status);
```

**Projection logic (pseudocode):**
```
on LearnerMasteryChanged:
    UPSERT rm_learner_mastery SET
        mastery_level = event.new_level,
        status = event.new_status,
        updated_at = event.occurred_at
    WHERE user_id = event.stream_id AND concept_id = event.concept_id

on LearnerAnsweredItem:
    UPDATE rm_learner_mastery SET
        attempts_count = attempts_count + 1,
        last_attempt_at = event.occurred_at
    WHERE user_id = event.stream_id AND concept_id = event.concept_id
```

### Review Schedule Projection

```sql
-- Materialised read model: current FSRS review schedule
CREATE TABLE rm_review_schedule (
    user_id         UUID NOT NULL,
    concept_id      UUID NOT NULL,
    item_id         UUID,
    difficulty      NUMERIC(5,4) NOT NULL,
    stability       NUMERIC(10,4) NOT NULL,
    state           VARCHAR(20) NOT NULL,
    due_at          TIMESTAMPTZ NOT NULL,
    last_review_at  TIMESTAMPTZ,
    review_count    INTEGER NOT NULL DEFAULT 0,
    lapse_count     INTEGER NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, concept_id, COALESCE(item_id, '00000000-0000-0000-0000-000000000000'))
);

CREATE INDEX idx_rm_review_due ON rm_review_schedule (user_id, due_at);
```

### Knowledge Graph Projection

```sql
-- Materialised read model: current knowledge graph state
CREATE TABLE rm_concepts (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    subject_id      UUID NOT NULL,
    code            VARCHAR(100),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    bloom_level     VARCHAR(50),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE rm_concept_prerequisites (
    concept_id      UUID NOT NULL,
    prerequisite_id UUID NOT NULL,
    strength        NUMERIC(3,2) NOT NULL,
    relationship_type VARCHAR(50) NOT NULL,
    inferred_by_ai  BOOLEAN NOT NULL DEFAULT false,
    confidence      NUMERIC(3,2),
    PRIMARY KEY (concept_id, prerequisite_id)
);

CREATE INDEX idx_rm_prereqs_prereq ON rm_concept_prerequisites (prerequisite_id);
```

### Course & Enrollment Projection

```sql
CREATE TABLE rm_courses (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    title           VARCHAR(500) NOT NULL,
    subject_id      UUID,
    instructor_id   UUID,
    proficiency_threshold NUMERIC(3,2) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE rm_enrollments (
    user_id         UUID NOT NULL,
    course_id       UUID NOT NULL,
    role            VARCHAR(50) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    enrolled_at     TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    PRIMARY KEY (user_id, course_id)
);

CREATE INDEX idx_rm_enroll_course ON rm_enrollments (course_id);
```

### Risk Analytics Projection

```sql
CREATE TABLE rm_risk_scores (
    user_id         UUID NOT NULL,
    course_id       UUID NOT NULL,
    risk_score      NUMERIC(3,2) NOT NULL,
    risk_factors    JSONB NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    alert_sent      BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (user_id, course_id)
);

CREATE INDEX idx_rm_risk_high ON rm_risk_scores (risk_score DESC) WHERE risk_score > 0.70;
```

### xAPI Statement Projection (LRS View)

```sql
-- Materialised read model: xAPI-compatible statement view
CREATE TABLE rm_xapi_statements (
    statement_id    UUID PRIMARY KEY,
    actor_id        UUID NOT NULL,
    verb_id         VARCHAR(255) NOT NULL,
    verb_display    VARCHAR(100),
    object_type     VARCHAR(100) NOT NULL,
    object_id       VARCHAR(500) NOT NULL,
    result_score    JSONB,
    result_success  BOOLEAN,
    context         JSONB,
    timestamp       TIMESTAMPTZ NOT NULL,
    stored_at       TIMESTAMPTZ NOT NULL,
    full_statement  JSONB NOT NULL
);

CREATE INDEX idx_rm_xapi_actor ON rm_xapi_statements (actor_id);
CREATE INDEX idx_rm_xapi_verb ON rm_xapi_statements (verb_id);
CREATE INDEX idx_rm_xapi_ts ON rm_xapi_statements (timestamp);
```

---

## Temporal Query Examples

```sql
-- Q: What was learner X's mastery of concept Y on March 15, 2027?
-- Replay mastery-change events up to that date:
SELECT payload->>'new_level' AS mastery_level,
       payload->>'new_status' AS status,
       occurred_at
FROM events
WHERE stream_id = :learner_id
  AND event_type = 'LearnerMasteryChanged'
  AND payload->>'concept_id' = :concept_id::text
  AND occurred_at <= '2027-03-15T23:59:59Z'
ORDER BY occurred_at DESC
LIMIT 1;

-- Q: How many items did learner X attempt per week over the past 3 months?
SELECT date_trunc('week', occurred_at) AS week,
       COUNT(*) AS items_attempted,
       COUNT(*) FILTER (WHERE (payload->>'is_correct')::boolean) AS items_correct
FROM events
WHERE stream_id = :learner_id
  AND event_type = 'LearnerAnsweredItem'
  AND occurred_at >= now() - INTERVAL '3 months'
GROUP BY 1
ORDER BY 1;

-- Q: What adaptation decisions did the AI make for learner X in session Y?
SELECT event_type, occurred_at, payload
FROM events
WHERE stream_id = :learner_id
  AND metadata->>'session_id' = :session_id::text
  AND actor_type = 'ai_engine'
ORDER BY occurred_at;

-- Q: Reconstruct the complete learning path evolution for a learner
SELECT occurred_at,
       payload->'path_steps' AS steps
FROM events
WHERE stream_id = :learner_id
  AND event_type = 'LearnerPathGenerated'
ORDER BY occurred_at;
```

---

## Crypto-Shredding for GDPR Erasure

```sql
-- Encryption keys per learner (for crypto-shredding)
CREATE TABLE learner_encryption_keys (
    user_id         UUID PRIMARY KEY,
    encryption_key  BYTEA NOT NULL,         -- AES-256 key
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    destroyed_at    TIMESTAMPTZ            -- NULL = active; set when GDPR erasure requested
);

-- To erase a learner's data:
-- 1. Record a LearnerCryptoKeyDeleted event
-- 2. DELETE FROM learner_encryption_keys WHERE user_id = :user_id
-- 3. All events with that encryption_key_id become unreadable
-- 4. Aggregate analytics (projection data without PII) can optionally be preserved
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 3 | events, event_snapshots, projection_checkpoints |
| Read Model: Learner | 2 | rm_learner_mastery, rm_review_schedule |
| Read Model: Domain | 2 | rm_concepts, rm_concept_prerequisites |
| Read Model: Course | 2 | rm_courses, rm_enrollments |
| Read Model: Analytics | 2 | rm_risk_scores, rm_xapi_statements |
| Security | 1 | learner_encryption_keys |
| **Total** | **12** | Plus any additional read model projections as needed |

---

## Key Design Decisions

1. **Single event table with stream partitioning** — all events live in one table, partitioned by `recorded_at` for time-range query performance. The `stream_id` + `sequence_number` unique constraint ensures per-aggregate ordering. This is simpler than per-stream-type tables and allows cross-stream queries.

2. **Events are the LRS** — rather than maintaining a separate xAPI Learning Record Store, the event store itself contains all learner activity data in a format that can be projected into xAPI statements. The `rm_xapi_statements` projection provides the standard xAPI query interface.

3. **Read models are disposable** — every `rm_*` table can be dropped and rebuilt from the event stream. This means the read schema can evolve freely without data migration — just update the projector and rebuild.

4. **FSRS state derived from events** — instead of mutating review card records, every review action is an event (`LearnerReviewCompleted`). The FSRS parameters in the read model are derived state. This means you can retroactively apply a newer FSRS algorithm version to historical review data by replaying events.

5. **Crypto-shredding for GDPR** — events are encrypted with per-learner keys. To honour a right-to-erasure request, the encryption key is destroyed, making the learner's events cryptographically unreadable while preserving the event stream's integrity and aggregate analytics.

6. **Event versioning** — `event_version` on each event enables schema evolution. When the payload structure of an event type changes, the version increments and projectors include upcasting logic to transform old versions to the current schema.

7. **Causation chain in metadata** — the `metadata` JSONB field stores `correlation_id` and `causation_id`, enabling full causal tracing: "this mastery change was caused by this item response, which was part of this session, which was launched via this LTI link." This satisfies EU AI Act explainability requirements.

8. **Snapshots for performance** — for aggregates with thousands of events (e.g., an active learner over a school year), snapshots capture state at intervals so rebuilding does not require replaying the entire history from event zero.
