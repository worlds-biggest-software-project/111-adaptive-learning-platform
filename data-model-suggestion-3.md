# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Adaptive Learning Platform · Created: 2026-05-19

## Philosophy

This model keeps the core relational skeleton lean — a small number of tables with typed columns for the fields that are queried, joined, and indexed most often — while pushing variable, jurisdiction-specific, content-type-specific, and rapidly evolving fields into JSONB columns. The result is a schema that is far smaller than the fully normalised approach (Model 1) but retains the ability to do relational joins, foreign key enforcement, and indexed lookups on the fields that matter most.

PostgreSQL's JSONB support (GIN indexes, containment operators, jsonpath queries) makes this practical at scale. The pattern is widely used in modern SaaS platforms like Shopify (flexible product attributes), Stripe (metadata fields on every resource), and GitHub (issue/PR labels and custom properties). For an adaptive learning platform, the variability comes from: different assessment interaction types with different response schemas, different jurisdictions with different compliance fields, different content types with different metadata, and AI features whose signal schemas evolve rapidly during development.

This is the pragmatic "startup-speed" architecture that can ship an MVP quickly while remaining extensible. The JSONB columns provide schema-on-write flexibility (validate at the application layer with JSON Schema) without sacrificing the relational core that makes cross-entity analytics possible.

**Best for:** Teams building an MVP rapidly, platforms that must support multiple jurisdictions and content types with varying metadata, and projects where the AI feature set is evolving quickly and the schema must not be a bottleneck.

**Trade-offs:**
- (+) Far fewer tables than a fully normalised model — faster to build, migrate, and understand
- (+) JSONB columns absorb domain variability without schema changes
- (+) GIN indexes on JSONB provide fast containment and existence queries
- (+) JSON Schema validation at the application layer provides flexibility with safety
- (+) Easy to promote frequently-queried JSONB fields to typed columns as usage patterns emerge
- (-) JSONB fields are not foreign-key-constrained — referential integrity must be enforced in application code
- (-) Complex queries into deeply nested JSONB can be slower than typed columns
- (-) Reporting tools and BI connectors may struggle with JSONB fields
- (-) Application-layer validation adds complexity compared to database-enforced constraints

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IEEE P2247 | Student model, domain model, and pedagogical model are represented as lean relational tables with JSONB extension points for model-specific parameters |
| xAPI | `activity_log` stores xAPI-compatible events with `statement` JSONB column holding the full xAPI payload |
| IMS QTI 3.0 | `assessment_items.response_schema` JSONB holds QTI interaction-type-specific response definitions; portable QTI XML stored in `qti_data` JSONB |
| IMS LTI 1.3 | `integrations` table with `config` JSONB stores LTI registration details, JWT claims, and platform-specific settings |
| IMS OneRoster 1.2 | Core roster entities (users, courses, enrollments) are relational; OneRoster-specific extension fields in `metadata` JSONB |
| Caliper Analytics 1.2 | Activity log entries follow Caliper's actor-action-object pattern with profile-specific data in JSONB |
| FSRS | Review state stored in `review_schedule` with typed FSRS columns (difficulty, stability) and algorithm-version-specific config in JSONB |
| FERPA / COPPA / GDPR | Consent and compliance data in relational columns; jurisdiction-specific requirements in `compliance_config` JSONB |
| IEEE 1484.12.1 (LOM) | Content metadata stored as JSONB conforming to LOM field structure |

---

## Core Tables

```sql
-- Tenants (institutions, districts, organisations)
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    type            VARCHAR(50) NOT NULL,   -- 'k12_district', 'higher_ed', 'corporate', etc.
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "timezone": "America/New_York",
    --   "locale": "en-US",
    --   "compliance": { "ferpa": true, "coppa": true, "gdpr": false },
    --   "proficiency_threshold": 0.80,
    --   "branding": { "logo_url": "...", "primary_color": "#1a73e8" },
    --   "features": { "ai_tutor": true, "spaced_repetition": true, "affective_detection": false }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Users (all roles in one table)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     VARCHAR(255),
    email           VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example (learner):
    -- {
    --   "date_of_birth": "2015-03-22",
    --   "grade_level": 6,
    --   "language": "en",
    --   "accessibility": { "screen_reader": false, "high_contrast": true, "font_size": "large" },
    --   "consent": {
    --     "coppa_parental": { "granted_at": "2026-09-01", "granted_by": "parent-uuid", "evidence": "signed_form_url" },
    --     "ai_profiling": { "granted_at": "2026-09-01" }
    --   },
    --   "sis_data": { "student_number": "STU-2026-4421", "homeroom": "6B" }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_role ON users (tenant_id, role);
CREATE INDEX idx_users_profile ON users USING GIN (profile);
```

---

## Knowledge Graph

```sql
-- Concepts / skill nodes
CREATE TABLE concepts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    subject         VARCHAR(100) NOT NULL,   -- 'math', 'ela', 'science', 'compliance_training'
    code            VARCHAR(100),            -- standards code
    name            VARCHAR(255) NOT NULL,
    bloom_level     VARCHAR(50),
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example:
    -- {
    --   "description": "Understanding equivalent fractions...",
    --   "grade_band": "3-5",
    --   "estimated_minutes": 45,
    --   "standards_alignment": [
    --     { "framework": "CCSS", "code": "CCSS.MATH.4.NF.A.1", "level": "exact" },
    --     { "framework": "TEKS", "code": "4.3.C", "level": "partial" }
    --   ],
    --   "tags": ["fractions", "number_sense", "visual_models"],
    --   "ai_inferred_difficulty": 0.42
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_concepts_tenant ON concepts (tenant_id);
CREATE INDEX idx_concepts_subject ON concepts (tenant_id, subject);
CREATE INDEX idx_concepts_code ON concepts (code);
CREATE INDEX idx_concepts_props ON concepts USING GIN (properties);

-- Concept relationships (prerequisites, co-requisites, cross-subject transfers)
CREATE TABLE concept_edges (
    source_id       UUID NOT NULL REFERENCES concepts(id),
    target_id       UUID NOT NULL REFERENCES concepts(id),
    edge_type       VARCHAR(50) NOT NULL,    -- 'prerequisite', 'corequisite', 'transfer', 'related'
    strength        NUMERIC(3,2) NOT NULL DEFAULT 1.00,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "inferred_by_ai": true,
    --   "confidence": 0.87,
    --   "evidence_count": 1420,
    --   "algorithm_version": "kg-inference-v3"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (source_id, target_id, edge_type),
    CHECK (source_id != target_id)
);

CREATE INDEX idx_edges_target ON concept_edges (target_id);
CREATE INDEX idx_edges_type ON concept_edges (edge_type);
```

---

## Content & Assessment

```sql
-- Content items (all types in one table, type-specific data in JSONB)
CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    content_type    VARCHAR(50) NOT NULL,    -- 'video', 'reading', 'simulation', 'worked_example', 'interactive'
    title           VARCHAR(500) NOT NULL,
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    concept_ids     UUID[] NOT NULL DEFAULT '{}',  -- concepts this content teaches
    difficulty      NUMERIC(3,2),
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    content_data    JSONB NOT NULL,
    -- content_data example (video):
    -- {
    --   "media_url": "https://cdn.example.com/videos/fractions-101.mp4",
    --   "duration_seconds": 420,
    --   "transcript_url": "...",
    --   "captions": { "en": "...", "es": "..." },
    --   "chapters": [{ "title": "Introduction", "start_seconds": 0 }],
    --   "lom_metadata": { "interactivity_type": "expositive", "learning_resource_type": "narrative text" }
    -- }
    -- content_data example (simulation):
    -- {
    --   "simulation_url": "https://cdn.example.com/sims/fraction-wall.html",
    --   "parameters": { "max_denominator": 12, "show_labels": true },
    --   "accessibility": { "keyboard_navigable": true, "screen_reader_compatible": true }
    -- }
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_content_tenant ON content_items (tenant_id);
CREATE INDEX idx_content_type ON content_items (content_type);
CREATE INDEX idx_content_concepts ON content_items USING GIN (concept_ids);
CREATE INDEX idx_content_data ON content_items USING GIN (content_data);

-- Assessment items (questions — all interaction types via JSONB)
CREATE TABLE assessment_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    concept_ids     UUID[] NOT NULL,         -- concepts assessed
    interaction_type VARCHAR(50) NOT NULL,    -- QTI interaction type
    difficulty      NUMERIC(3,2),            -- IRT difficulty
    discrimination  NUMERIC(3,2),            -- IRT discrimination
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    item_data       JSONB NOT NULL,
    -- item_data example (multiple choice):
    -- {
    --   "identifier": "item-frac-eq-001",
    --   "prompt_html": "<p>Which fraction is equivalent to 2/4?</p>",
    --   "choices": [
    --     { "id": "A", "html": "1/2", "is_correct": true },
    --     { "id": "B", "html": "3/4", "is_correct": false },
    --     { "id": "C", "html": "2/3", "is_correct": false }
    --   ],
    --   "max_score": 1.0,
    --   "hints": [
    --     { "level": "broad", "html": "Think about simplifying..." },
    --     { "level": "specific", "html": "Divide both numerator and denominator by 2." }
    --   ],
    --   "feedback": { "correct": "That's right!", "incorrect": "Try simplifying 2/4..." },
    --   "qti_xml": "<qti-assessment-item>...</qti-assessment-item>"
    -- }
    -- item_data example (text entry):
    -- {
    --   "identifier": "item-algebra-001",
    --   "prompt_html": "<p>Solve for x: 2x + 5 = 15</p>",
    --   "correct_responses": ["5", "x=5", "x = 5"],
    --   "scoring": { "exact_match": true, "case_sensitive": false },
    --   "max_score": 1.0,
    --   "worked_solution_html": "<p>Step 1: Subtract 5 from both sides...</p>"
    -- }
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_items_tenant ON assessment_items (tenant_id);
CREATE INDEX idx_items_concepts ON assessment_items USING GIN (concept_ids);
CREATE INDEX idx_items_type ON assessment_items (interaction_type);
CREATE INDEX idx_items_difficulty ON assessment_items (difficulty);
```

---

## Learner Model & Adaptive Engine

```sql
-- Learner mastery state (one row per learner-concept pair)
CREATE TABLE learner_mastery (
    user_id         UUID NOT NULL REFERENCES users(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    mastery_level   NUMERIC(5,4) NOT NULL DEFAULT 0.0000,
    status          VARCHAR(50) NOT NULL DEFAULT 'not_started',
    attempts_count  INTEGER NOT NULL DEFAULT 0,
    correct_count   INTEGER NOT NULL DEFAULT 0,
    last_attempt_at TIMESTAMPTZ,
    mastered_at     TIMESTAMPTZ,
    model_params    JSONB NOT NULL DEFAULT '{}',
    -- model_params example:
    -- {
    --   "bayesian_knowledge_tracing": { "p_know": 0.72, "p_slip": 0.05, "p_guess": 0.25, "p_transit": 0.10 },
    --   "response_time_avg_ms": 8500,
    --   "error_pattern": "denominator_confusion",
    --   "last_5_responses": [true, false, true, true, true]
    -- }
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, concept_id)
);

CREATE INDEX idx_mastery_user ON learner_mastery (user_id);
CREATE INDEX idx_mastery_status ON learner_mastery (status);

-- Item responses (append-only interaction log)
CREATE TABLE item_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    session_id      UUID NOT NULL,
    is_correct      BOOLEAN,
    score           NUMERIC(6,2),
    time_spent_ms   INTEGER,
    response_data   JSONB NOT NULL,
    -- response_data example:
    -- {
    --   "selected_choice": "A",
    --   "hints_viewed": 1,
    --   "attempt_number": 1,
    --   "keystrokes": 0,
    --   "interaction_signals": { "hesitation_ms": 3200, "changed_answer": false }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_responses_user ON item_responses (user_id, created_at);
CREATE INDEX idx_responses_item ON item_responses (item_id);
CREATE INDEX idx_responses_session ON item_responses (session_id);

-- Review schedule (FSRS-based spaced repetition)
CREATE TABLE review_schedule (
    user_id         UUID NOT NULL REFERENCES users(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    difficulty      NUMERIC(5,4) NOT NULL DEFAULT 0.3000,
    stability       NUMERIC(10,4) NOT NULL DEFAULT 1.0000,
    state           VARCHAR(20) NOT NULL DEFAULT 'new',
    due_at          TIMESTAMPTZ NOT NULL,
    last_review_at  TIMESTAMPTZ,
    review_count    INTEGER NOT NULL DEFAULT 0,
    lapse_count     INTEGER NOT NULL DEFAULT 0,
    algo_config     JSONB NOT NULL DEFAULT '{}',
    -- algo_config example:
    -- {
    --   "algorithm": "fsrs_v6",
    --   "desired_retention": 0.90,
    --   "weights": [0.40, 0.60, 2.40, 5.80, 4.93, 0.94, 0.86, 0.01, 1.49, 0.14, 0.94, 2.18, 0.05, 0.34, 1.26, 0.29, 2.61]
    -- }
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, concept_id)
);

CREATE INDEX idx_review_due ON review_schedule (user_id, due_at);
```

---

## Courses, Sessions & Paths

```sql
-- Courses
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    title           VARCHAR(500) NOT NULL,
    subject         VARCHAR(100),
    instructor_id   UUID REFERENCES users(id),
    concept_ids     UUID[] NOT NULL DEFAULT '{}',  -- concepts covered
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "proficiency_threshold": 0.80,
    --   "allow_skip_mastered": true,
    --   "spaced_review_enabled": true,
    --   "ai_tutor_enabled": true,
    --   "grading": { "weight_mastery": 0.6, "weight_participation": 0.2, "weight_review": 0.2 }
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_courses_tenant ON courses (tenant_id);

-- Enrollments
CREATE TABLE enrollments (
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    role            VARCHAR(50) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- { "lti_context_id": "ctx-123", "section": "Period 3", "accommodations": ["extended_time_1.5x"] }
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    PRIMARY KEY (user_id, course_id)
);

CREATE INDEX idx_enrollments_course ON enrollments (course_id);

-- Learning sessions
CREATE TABLE learning_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID REFERENCES courses(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    summary         JSONB NOT NULL DEFAULT '{}',
    -- summary example (populated on session end):
    -- {
    --   "duration_seconds": 1800,
    --   "items_attempted": 24,
    --   "items_correct": 19,
    --   "concepts_touched": ["uuid-1", "uuid-2"],
    --   "mastery_changes": [{ "concept_id": "uuid-1", "from": 0.65, "to": 0.78 }],
    --   "affective_states": [
    --     { "state": "engaged", "at": "2027-01-15T10:05:00Z", "confidence": 0.92 },
    --     { "state": "frustrated", "at": "2027-01-15T10:22:00Z", "confidence": 0.78, "intervention": "difficulty_decreased" }
    --   ],
    --   "engagement_score": 0.85
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_user ON learning_sessions (user_id, started_at);

-- Learning paths (current adaptive path per learner-course)
CREATE TABLE learning_paths (
    user_id         UUID NOT NULL,
    course_id       UUID NOT NULL,
    steps           JSONB NOT NULL,
    -- steps example:
    -- [
    --   { "concept_id": "uuid-1", "order": 1, "status": "completed", "reason": "diagnostic_gap" },
    --   { "concept_id": "uuid-2", "order": 2, "status": "in_progress", "reason": "prerequisite_met" },
    --   { "concept_id": "uuid-3", "order": 3, "status": "pending", "reason": "next_in_sequence" }
    -- ]
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, course_id)
);
```

---

## Activity Log & Analytics

```sql
-- Unified activity log (serves as embedded LRS for xAPI + Caliper)
CREATE TABLE activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    actor_id        UUID NOT NULL REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,   -- 'answered', 'completed', 'started', 'navigated', 'generated'
    object_type     VARCHAR(100) NOT NULL,   -- 'assessment_item', 'content_item', 'concept', 'session', 'course'
    object_id       UUID NOT NULL,
    statement       JSONB NOT NULL,          -- full xAPI statement JSON
    occurred_at     TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

-- Create monthly partitions (example)
CREATE TABLE activity_log_2026_09 PARTITION OF activity_log
    FOR VALUES FROM ('2026-09-01') TO ('2026-10-01');
CREATE TABLE activity_log_2026_10 PARTITION OF activity_log
    FOR VALUES FROM ('2026-10-01') TO ('2026-11-01');

CREATE INDEX idx_activity_actor ON activity_log (actor_id, occurred_at);
CREATE INDEX idx_activity_action ON activity_log (action, occurred_at);
CREATE INDEX idx_activity_object ON activity_log (object_type, object_id);
CREATE INDEX idx_activity_tenant ON activity_log (tenant_id, occurred_at);

-- Risk predictions
CREATE TABLE risk_predictions (
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    risk_score      NUMERIC(3,2) NOT NULL,
    details         JSONB NOT NULL,
    -- details example:
    -- {
    --   "factors": { "low_engagement": 0.7, "declining_mastery": 0.4, "session_frequency_drop": 0.6 },
    --   "model_version": "risk-v2",
    --   "recommended_interventions": ["teacher_alert", "difficulty_adjustment"]
    -- }
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    alert_sent      BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (user_id, course_id)
);

CREATE INDEX idx_risk_high ON risk_predictions (risk_score DESC) WHERE risk_score > 0.70;
```

---

## Integrations

```sql
-- All external integrations in one table (LTI, SSO, SIS, etc.)
CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    type            VARCHAR(50) NOT NULL,    -- 'lti_1_3', 'saml_sso', 'oneroster', 'google_classroom', 'scorm'
    name            VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    config          JSONB NOT NULL,
    -- config example (LTI 1.3):
    -- {
    --   "issuer": "https://canvas.instructure.com",
    --   "client_id": "10000000000001",
    --   "deployment_id": "dep-001",
    --   "auth_login_url": "https://canvas.instructure.com/api/lti/authorize_redirect",
    --   "auth_token_url": "https://canvas.instructure.com/login/oauth2/token",
    --   "jwks_url": "https://canvas.instructure.com/api/lti/security/jwks",
    --   "platform_name": "Canvas LMS"
    -- }
    -- config example (OneRoster):
    -- {
    --   "base_url": "https://district.oneroster.com/ims/oneroster/v1p2",
    --   "client_id": "...",
    --   "client_secret_encrypted": "...",
    --   "sync_schedule": "daily_2am",
    --   "last_sync_at": "2026-10-14T02:15:00Z"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_integrations_tenant ON integrations (tenant_id, type);
```

---

## JSONB Query Examples

```sql
-- Find all concepts aligned to a specific CCSS standard:
SELECT id, name, code
FROM concepts
WHERE properties @> '{"standards_alignment": [{"framework": "CCSS", "code": "CCSS.MATH.4.NF.A.1"}]}';

-- Find learners with COPPA consent granted:
SELECT id, display_name
FROM users
WHERE profile @> '{"consent": {"coppa_parental": {}}}' 
  AND profile->'consent'->'coppa_parental'->>'granted_at' IS NOT NULL
  AND tenant_id = :tenant_id;

-- Find all video content items longer than 5 minutes:
SELECT id, title, content_data->'duration_seconds' AS duration
FROM content_items
WHERE content_type = 'video'
  AND (content_data->>'duration_seconds')::int > 300;

-- Get learners with frustration signals in recent sessions:
SELECT ls.user_id, u.display_name, 
       jsonb_array_elements(ls.summary->'affective_states') AS detection
FROM learning_sessions ls
JOIN users u ON u.id = ls.user_id
WHERE ls.summary->'affective_states' @> '[{"state": "frustrated"}]'
  AND ls.started_at > now() - INTERVAL '7 days';

-- Aggregate: average mastery by concept for a course
SELECT lm.concept_id, c.name, 
       AVG(lm.mastery_level) AS avg_mastery,
       COUNT(*) FILTER (WHERE lm.status = 'mastered') AS mastered_count
FROM learner_mastery lm
JOIN concepts c ON c.id = lm.concept_id
JOIN enrollments e ON e.user_id = lm.user_id AND e.course_id = :course_id
GROUP BY lm.concept_id, c.name
ORDER BY avg_mastery;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Identity | 2 | tenants, users |
| Knowledge Graph | 2 | concepts, concept_edges |
| Content & Assessment | 2 | content_items, assessment_items |
| Learner Model | 3 | learner_mastery, item_responses, review_schedule |
| Courses & Sessions | 4 | courses, enrollments, learning_sessions, learning_paths |
| Analytics | 2 | activity_log (partitioned), risk_predictions |
| Integrations | 1 | integrations |
| **Total** | **16** | Nearly half the table count of Model 1 |

---

## Key Design Decisions

1. **16 tables instead of 31** — by pushing variable fields into JSONB, we eliminate junction tables (content_concept_map, item_concept_map, standard_alignments), configuration tables (standards_frameworks), and per-type tables (item_hints, lti_registrations, lti_launches). This dramatically reduces migration complexity and join chains.

2. **UUID arrays for concept references** — `content_items.concept_ids` and `assessment_items.concept_ids` use PostgreSQL UUID arrays with GIN indexes instead of junction tables. This is simpler for reads and writes when the relationship doesn't carry additional metadata.

3. **JSONB for type-specific data** — a video content item and a simulation have very different metadata, but they share the same relational columns (title, language, difficulty, tenant). The `content_data` JSONB absorbs the type-specific fields. Same pattern for assessment items: multiple-choice and text-entry items have different response schemas but share the relational skeleton.

4. **Profile-as-JSONB for users** — consent records, accessibility preferences, SIS-specific fields, and jurisdiction-specific data all live in the `profile` JSONB. This avoids a separate consent_records table and handles the reality that different districts/institutions require different user fields.

5. **Activity log as partitioned embedded LRS** — monthly partitioning on `occurred_at` ensures the activity log scales with high-volume xAPI statement ingest without impacting query performance on recent data.

6. **Learner model parameters in JSONB** — `learner_mastery.model_params` holds algorithm-specific state (Bayesian Knowledge Tracing parameters, response time averages, error patterns). When the adaptation algorithm evolves, the JSONB structure evolves without a migration.

7. **Single integrations table** — LTI registrations, SAML SSO configs, OneRoster connections, and Google Classroom links all share the same table with `type` discrimination and `config` JSONB. Adding a new integration type requires zero schema changes.

8. **Promote-on-demand strategy** — when a JSONB field is queried so frequently it warrants a dedicated column and index, it can be promoted to a typed column via `ALTER TABLE ADD COLUMN` and backfilled. This gives the team a clear migration path from JSONB flexibility to typed-column performance as usage patterns stabilise.
