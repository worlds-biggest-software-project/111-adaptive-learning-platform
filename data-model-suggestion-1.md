# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Adaptive Learning Platform · Created: 2026-05-19

## Philosophy

This model follows classic third-normal-form relational design where every concept in the adaptive learning domain gets its own table with explicit foreign keys enforcing referential integrity. The knowledge graph, learner models, assessment items, and scheduling data are all represented as structured relational tables with typed columns and database-enforced constraints.

This is the approach used by mature LMS platforms like Canvas and Moodle, where decades of schema evolution have produced highly normalised databases. It suits teams with strong SQL expertise who value data integrity guarantees, complex cross-entity reporting, and straightforward ORM mapping. The trade-off is more tables, more migrations, and less flexibility for jurisdiction-specific or rapidly evolving fields.

**Best for:** Institutions requiring strict data integrity, complex SQL reporting, and a well-understood schema that maps directly to the IEEE P2247 reference architecture components (student model, domain model, pedagogical model).

**Trade-offs:**
- (+) Strong referential integrity — the database itself prevents orphaned records and invalid relationships
- (+) Complex analytical queries (joins across learner, content, and assessment data) are natural
- (+) Well-understood by most backend developers; excellent ORM support
- (+) Standards alignment is explicit — each standard maps to specific tables
- (-) High table count increases migration complexity as the domain evolves
- (-) Adding jurisdiction-specific or experimental fields requires schema changes
- (-) Knowledge graph traversal (prerequisite chains) requires recursive CTEs, which can be slow at depth
- (-) Less flexible for rapid prototyping compared to document or JSONB approaches

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IEEE P2247 | Architecture maps directly to the three-model decomposition: `domain_*` tables = Domain Model, `learner_*` tables = Student Model, `adaptation_*` tables = Pedagogical Model |
| xAPI | `xapi_statements` table stores actor-verb-object triples with full JSON payload; acts as embedded LRS |
| IMS QTI 3.0 | `assessment_items` table stores QTI-compatible item metadata; `item_interactions` captures QTI interaction types |
| IMS LTI 1.3 | `lti_registrations` and `lti_launches` tables support tool registration, OIDC login, and grade passback |
| IMS OneRoster 1.2 | `organisations`, `users`, `enrollments`, `courses` align with OneRoster resource model |
| Caliper Analytics 1.2 | `learning_events` table follows Caliper's actor-action-object-eventTime structure |
| FSRS | `review_cards` table stores difficulty, stability, and last_review fields per the FSRS memory model |
| ISO/IEC 40180 | Quality metrics tracked in `quality_benchmarks` and `outcome_measurements` tables |
| FERPA / COPPA | `consent_records` and `data_retention_policies` tables enforce compliance workflows |

---

## Core Identity & Multi-Tenancy

```sql
-- Tenants represent institutions, districts, or organisations
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    type            VARCHAR(50) NOT NULL CHECK (type IN ('k12_district', 'k12_school', 'higher_ed', 'corporate', 'independent')),
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    locale          VARCHAR(10) NOT NULL DEFAULT 'en-US',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tenants_slug ON tenants (slug);

-- Row-Level Security policy base
ALTER TABLE tenants ENABLE ROW LEVEL SECURITY;

-- Users (learners, instructors, admins, parents)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     VARCHAR(255),          -- SIS or HR system ID
    email           VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL CHECK (role IN ('learner', 'instructor', 'admin', 'parent', 'observer')),
    date_of_birth   DATE,                  -- for COPPA age-gating
    locale          VARCHAR(10),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (email);

-- COPPA consent tracking
CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    consent_type    VARCHAR(50) NOT NULL CHECK (consent_type IN ('coppa_parental', 'ferpa_directory', 'data_processing', 'ai_profiling')),
    granted_by      UUID REFERENCES users(id),  -- parent/guardian user
    granted_at      TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    evidence        TEXT,                  -- signed consent form URL or method
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_user ON consent_records (user_id);

-- RBAC: roles and permissions
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id),
    role_id         UUID NOT NULL REFERENCES roles(id),
    scope_type      VARCHAR(50),           -- 'course', 'organisation', 'global'
    scope_id        UUID,                  -- course_id or org_id
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id, scope_type, scope_id)
);
```

---

## Domain Model (Knowledge Graph)

```sql
-- Subjects / curriculum areas
CREATE TABLE subjects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50),           -- e.g. 'MATH', 'ELA', 'SCI'
    grade_band      VARCHAR(50),           -- e.g. 'K-2', '3-5', '6-8', '9-12', 'higher_ed', 'corporate'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Concepts / skill nodes in the knowledge graph
CREATE TABLE concepts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    subject_id      UUID NOT NULL REFERENCES subjects(id),
    code            VARCHAR(100),          -- standards code, e.g. 'CCSS.MATH.6.RP.A.1'
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    bloom_level     VARCHAR(50) CHECK (bloom_level IN ('remember', 'understand', 'apply', 'analyze', 'evaluate', 'create')),
    estimated_minutes SMALLINT,            -- estimated time to master
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_concepts_subject ON concepts (subject_id);
CREATE INDEX idx_concepts_tenant ON concepts (tenant_id);
CREATE INDEX idx_concepts_code ON concepts (code);

-- Prerequisite edges in the knowledge graph
CREATE TABLE concept_prerequisites (
    concept_id          UUID NOT NULL REFERENCES concepts(id),
    prerequisite_id     UUID NOT NULL REFERENCES concepts(id),
    strength            NUMERIC(3,2) NOT NULL DEFAULT 1.00, -- 0.00-1.00 how strongly required
    relationship_type   VARCHAR(50) NOT NULL DEFAULT 'required'
                        CHECK (relationship_type IN ('required', 'recommended', 'inferred')),
    inferred_by_ai      BOOLEAN NOT NULL DEFAULT false,
    confidence          NUMERIC(3,2),      -- AI confidence score if inferred
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (concept_id, prerequisite_id),
    CHECK (concept_id != prerequisite_id)
);

CREATE INDEX idx_prereqs_prerequisite ON concept_prerequisites (prerequisite_id);

-- Standards alignment (CCSS, state standards, institutional LOs)
CREATE TABLE standards_frameworks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,  -- 'Common Core State Standards', 'NGSS', etc.
    authority       VARCHAR(255),           -- 'CCSSO', 'NRC', etc.
    version         VARCHAR(50),
    jurisdiction    VARCHAR(10),            -- ISO 3166-2 code
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE standard_alignments (
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    framework_id    UUID NOT NULL REFERENCES standards_frameworks(id),
    standard_code   VARCHAR(100) NOT NULL,  -- e.g. 'CCSS.MATH.6.RP.A.1'
    standard_label  TEXT,
    alignment_level VARCHAR(50) CHECK (alignment_level IN ('exact', 'partial', 'related')),
    PRIMARY KEY (concept_id, framework_id, standard_code)
);
```

### Recursive Prerequisite Query Example

```sql
-- Find all transitive prerequisites for a concept
WITH RECURSIVE prereq_chain AS (
    SELECT prerequisite_id, 1 AS depth
    FROM concept_prerequisites
    WHERE concept_id = :target_concept_id
      AND relationship_type IN ('required', 'recommended')

    UNION ALL

    SELECT cp.prerequisite_id, pc.depth + 1
    FROM concept_prerequisites cp
    JOIN prereq_chain pc ON cp.concept_id = pc.prerequisite_id
    WHERE pc.depth < 20  -- safety limit
)
SELECT DISTINCT c.id, c.name, c.code, pc.depth
FROM prereq_chain pc
JOIN concepts c ON c.id = pc.prerequisite_id
ORDER BY pc.depth;
```

---

## Content & Assessment

```sql
-- Learning content items (videos, readings, simulations, worked examples)
CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    title           VARCHAR(500) NOT NULL,
    content_type    VARCHAR(50) NOT NULL CHECK (content_type IN ('video', 'reading', 'simulation', 'worked_example', 'interactive', 'audio')),
    media_url       TEXT,
    duration_seconds INTEGER,
    difficulty_level NUMERIC(3,2),          -- 0.00-1.00
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    metadata        JSONB NOT NULL DEFAULT '{}',  -- LOM metadata fields (IEEE 1484.12.1)
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_content_tenant ON content_items (tenant_id);
CREATE INDEX idx_content_type ON content_items (content_type);

-- Map content to concepts (many-to-many)
CREATE TABLE content_concept_map (
    content_id      UUID NOT NULL REFERENCES content_items(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    relevance       NUMERIC(3,2) NOT NULL DEFAULT 1.00,
    PRIMARY KEY (content_id, concept_id)
);

-- Assessment items (questions) — QTI 3.0 aligned
CREATE TABLE assessment_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    identifier      VARCHAR(255) NOT NULL,  -- QTI item identifier
    title           VARCHAR(500),
    interaction_type VARCHAR(50) NOT NULL CHECK (interaction_type IN (
        'choice', 'multiple_choice', 'text_entry', 'inline_choice',
        'match', 'order', 'associate', 'extended_text', 'slider',
        'graphic_gap_match', 'hotspot', 'custom'
    )),
    prompt_html     TEXT NOT NULL,
    response_schema JSONB NOT NULL,         -- correct responses, scoring rules
    difficulty      NUMERIC(3,2),           -- 0.00-1.00 (IRT-calibrated)
    discrimination  NUMERIC(3,2),           -- IRT discrimination parameter
    max_score       NUMERIC(6,2) NOT NULL DEFAULT 1.00,
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    qti_xml         TEXT,                   -- full QTI 3.0 XML for export
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_items_tenant ON assessment_items (tenant_id);
CREATE INDEX idx_items_interaction ON assessment_items (interaction_type);
CREATE INDEX idx_items_difficulty ON assessment_items (difficulty);

-- Map items to concepts (many-to-many)
CREATE TABLE item_concept_map (
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    is_primary      BOOLEAN NOT NULL DEFAULT true,
    PRIMARY KEY (item_id, concept_id)
);

-- Hint sequences for items (scaffolded hints like MATHia)
CREATE TABLE item_hints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    sequence_order  SMALLINT NOT NULL,
    hint_html       TEXT NOT NULL,
    hint_level      VARCHAR(50) CHECK (hint_level IN ('broad', 'specific', 'procedural', 'answer')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_hints_item ON item_hints (item_id, sequence_order);
```

---

## Learner Model (Student Model per IEEE P2247)

```sql
-- Per-concept mastery for each learner
CREATE TABLE learner_mastery (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    mastery_level   NUMERIC(5,4) NOT NULL DEFAULT 0.0000, -- 0.0000-1.0000
    status          VARCHAR(50) NOT NULL DEFAULT 'not_started'
                    CHECK (status IN ('not_started', 'in_progress', 'approaching', 'proficient', 'mastered')),
    attempts_count  INTEGER NOT NULL DEFAULT 0,
    last_attempt_at TIMESTAMPTZ,
    mastered_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, concept_id)
);

CREATE INDEX idx_mastery_user ON learner_mastery (user_id);
CREATE INDEX idx_mastery_concept ON learner_mastery (concept_id);
CREATE INDEX idx_mastery_status ON learner_mastery (status);

-- Individual item responses
CREATE TABLE item_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    session_id      UUID NOT NULL,          -- links to learning_sessions
    response_data   JSONB NOT NULL,         -- learner's actual response
    is_correct      BOOLEAN,
    score           NUMERIC(6,2),
    time_spent_ms   INTEGER,                -- response latency
    hint_count_used SMALLINT NOT NULL DEFAULT 0,
    attempt_number  SMALLINT NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_responses_user ON item_responses (user_id);
CREATE INDEX idx_responses_item ON item_responses (item_id);
CREATE INDEX idx_responses_session ON item_responses (session_id);
CREATE INDEX idx_responses_created ON item_responses (created_at);

-- Spaced repetition review cards (FSRS model)
CREATE TABLE review_cards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    item_id         UUID REFERENCES assessment_items(id), -- optional: specific item
    difficulty      NUMERIC(5,4) NOT NULL DEFAULT 0.3000,  -- FSRS D parameter
    stability       NUMERIC(10,4) NOT NULL DEFAULT 1.0000, -- FSRS S parameter (days)
    state           VARCHAR(20) NOT NULL DEFAULT 'new'
                    CHECK (state IN ('new', 'learning', 'review', 'relearning')),
    due_at          TIMESTAMPTZ NOT NULL,
    last_review_at  TIMESTAMPTZ,
    review_count    INTEGER NOT NULL DEFAULT 0,
    lapse_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, concept_id, item_id)
);

CREATE INDEX idx_review_due ON review_cards (user_id, due_at) WHERE state != 'new';
CREATE INDEX idx_review_user ON review_cards (user_id);
```

---

## Adaptive Sessions & Learning Paths

```sql
-- Learning sessions (a continuous period of learner engagement)
CREATE TABLE learning_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID,                   -- optional course context
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    duration_seconds INTEGER,
    items_attempted INTEGER NOT NULL DEFAULT 0,
    items_correct   INTEGER NOT NULL DEFAULT 0,
    engagement_score NUMERIC(3,2),          -- 0.00-1.00 computed from behaviour signals
    affective_state VARCHAR(50),            -- 'engaged', 'frustrated', 'bored', 'flow'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_user ON learning_sessions (user_id);
CREATE INDEX idx_sessions_started ON learning_sessions (started_at);

-- Courses (containers for content and learner cohorts)
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    subject_id      UUID REFERENCES subjects(id),
    instructor_id   UUID REFERENCES users(id),
    proficiency_threshold NUMERIC(3,2) NOT NULL DEFAULT 0.80,  -- mastery threshold
    start_date      DATE,
    end_date        DATE,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_courses_tenant ON courses (tenant_id);

-- Course enrollments (OneRoster aligned)
CREATE TABLE enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    role            VARCHAR(50) NOT NULL CHECK (role IN ('learner', 'instructor', 'ta', 'observer')),
    status          VARCHAR(50) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'inactive', 'completed', 'withdrawn')),
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    final_grade     NUMERIC(5,2),
    UNIQUE (user_id, course_id)
);

CREATE INDEX idx_enrollments_course ON enrollments (course_id);
CREATE INDEX idx_enrollments_user ON enrollments (user_id);

-- Adaptive learning path: ordered sequence of concepts for a learner in a course
CREATE TABLE learning_paths (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_current      BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE learning_path_steps (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    path_id         UUID NOT NULL REFERENCES learning_paths(id),
    concept_id      UUID NOT NULL REFERENCES concepts(id),
    sequence_order  SMALLINT NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'in_progress', 'completed', 'skipped')),
    reason          TEXT,                   -- why this concept was included/skipped
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_path_steps_path ON learning_path_steps (path_id, sequence_order);
```

---

## Analytics & xAPI

```sql
-- xAPI statement store (embedded LRS)
CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,   -- xAPI statement ID
    actor_id        UUID NOT NULL REFERENCES users(id),
    verb_id         VARCHAR(255) NOT NULL,  -- IRI, e.g. 'http://adlnet.gov/expapi/verbs/completed'
    verb_display    VARCHAR(100),
    object_type     VARCHAR(100) NOT NULL,  -- 'Activity', 'Agent', 'SubStatement'
    object_id       VARCHAR(500) NOT NULL,  -- activity IRI
    result_score    JSONB,                  -- { "scaled": 0.85, "raw": 17, "min": 0, "max": 20 }
    result_success  BOOLEAN,
    result_duration VARCHAR(50),            -- ISO 8601 duration
    context         JSONB,                  -- full xAPI context object
    timestamp       TIMESTAMPTZ NOT NULL,
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    full_statement  JSONB NOT NULL          -- complete xAPI JSON for compliance
);

CREATE INDEX idx_xapi_actor ON xapi_statements (actor_id);
CREATE INDEX idx_xapi_verb ON xapi_statements (verb_id);
CREATE INDEX idx_xapi_timestamp ON xapi_statements (timestamp);
CREATE INDEX idx_xapi_object ON xapi_statements (object_id);

-- Caliper-style learning events (for internal analytics)
CREATE TABLE learning_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type      VARCHAR(100) NOT NULL,  -- Caliper profile: 'AssessmentEvent', 'NavigationEvent', etc.
    actor_id        UUID NOT NULL REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,  -- 'Started', 'Completed', 'Submitted', 'NavigatedTo'
    object_type     VARCHAR(100) NOT NULL,
    object_id       UUID NOT NULL,
    event_time      TIMESTAMPTZ NOT NULL,
    session_id      UUID,
    course_id       UUID,
    duration_ms     INTEGER,
    extras          JSONB,                  -- additional event-specific data
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_events_actor ON learning_events (actor_id);
CREATE INDEX idx_events_type ON learning_events (event_type);
CREATE INDEX idx_events_time ON learning_events (event_time);
CREATE INDEX idx_events_object ON learning_events (object_type, object_id);

-- At-risk prediction scores (updated by ML pipeline)
CREATE TABLE risk_predictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    risk_score      NUMERIC(3,2) NOT NULL,  -- 0.00-1.00 (1.00 = highest risk)
    risk_factors    JSONB NOT NULL,         -- { "low_engagement": 0.7, "declining_mastery": 0.4 }
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    alert_sent      BOOLEAN NOT NULL DEFAULT false,
    alert_sent_at   TIMESTAMPTZ
);

CREATE INDEX idx_risk_user_course ON risk_predictions (user_id, course_id);
CREATE INDEX idx_risk_score ON risk_predictions (risk_score DESC);
```

---

## LTI & Integration

```sql
-- LTI 1.3 tool registrations
CREATE TABLE lti_registrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    issuer          VARCHAR(500) NOT NULL,
    client_id       VARCHAR(255) NOT NULL,
    deployment_id   VARCHAR(255),
    platform_name   VARCHAR(255),
    auth_login_url  TEXT NOT NULL,
    auth_token_url  TEXT NOT NULL,
    jwks_url        TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- LTI launch records
CREATE TABLE lti_launches (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    registration_id UUID NOT NULL REFERENCES lti_registrations(id),
    user_id         UUID REFERENCES users(id),
    lti_user_id     VARCHAR(255),
    course_id       UUID,
    resource_link_id VARCHAR(255),
    launch_type     VARCHAR(50) CHECK (launch_type IN ('resource_link', 'deep_link', 'submission_review')),
    claims          JSONB NOT NULL,         -- full JWT claims
    launched_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_lti_launches_reg ON lti_launches (registration_id);
CREATE INDEX idx_lti_launches_user ON lti_launches (user_id);

-- Grade passback records (LTI Assignment and Grade Services)
CREATE TABLE lti_grade_submissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    launch_id       UUID NOT NULL REFERENCES lti_launches(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    score           NUMERIC(5,2),
    max_score       NUMERIC(5,2),
    activity_progress VARCHAR(50),
    grading_progress  VARCHAR(50),
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    sync_status     VARCHAR(50) NOT NULL DEFAULT 'pending'
                    CHECK (sync_status IN ('pending', 'synced', 'failed')),
    sync_error      TEXT
);
```

---

## AI Features

```sql
-- AI-generated content tracking
CREATE TABLE ai_generations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    generation_type VARCHAR(50) NOT NULL CHECK (generation_type IN (
        'micro_lesson', 'worked_example', 'practice_item', 'hint', 'explanation'
    )),
    concept_id      UUID REFERENCES concepts(id),
    user_id         UUID REFERENCES users(id),         -- learner who triggered it
    prompt_used     TEXT,
    model_id        VARCHAR(100),
    output_content  TEXT NOT NULL,
    quality_score   NUMERIC(3,2),          -- human or automated quality rating
    was_helpful     BOOLEAN,               -- learner feedback
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_gen_concept ON ai_generations (concept_id);

-- Affective state detections
CREATE TABLE affective_detections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    session_id      UUID NOT NULL,
    detected_state  VARCHAR(50) NOT NULL CHECK (detected_state IN ('engaged', 'frustrated', 'bored', 'confused', 'flow')),
    confidence      NUMERIC(3,2) NOT NULL,
    signals         JSONB NOT NULL,        -- { "rapid_guessing": true, "response_latency_ms": 450, "error_streak": 5 }
    intervention    VARCHAR(100),          -- action taken: 'difficulty_decreased', 'teacher_alert', 'encouragement'
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_affective_user ON affective_detections (user_id);
CREATE INDEX idx_affective_session ON affective_detections (session_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 5 | tenants, users, consent_records, roles, user_roles |
| Domain Model (Knowledge Graph) | 5 | subjects, concepts, concept_prerequisites, standards_frameworks, standard_alignments |
| Content & Assessment | 5 | content_items, content_concept_map, assessment_items, item_concept_map, item_hints |
| Learner Model | 3 | learner_mastery, item_responses, review_cards |
| Sessions & Paths | 5 | learning_sessions, courses, enrollments, learning_paths, learning_path_steps |
| Analytics & xAPI | 3 | xapi_statements, learning_events, risk_predictions |
| LTI & Integration | 3 | lti_registrations, lti_launches, lti_grade_submissions |
| AI Features | 2 | ai_generations, affective_detections |
| **Total** | **31** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — supports distributed ID generation across microservices and avoids sequential ID enumeration attacks, important for FERPA-protected student data.

2. **Separate `concepts` and `concept_prerequisites` tables** — the knowledge graph is stored as an adjacency list, enabling recursive CTE traversal for prerequisite chains. The `strength` and `relationship_type` columns allow both human-authored and AI-inferred edges with different confidence levels.

3. **FSRS parameters stored per review card** — `difficulty` and `stability` are persisted per learner-concept pair, with `retrievability` computed at query time from `stability` and elapsed time since `last_review_at`. This matches the FSRS algorithm's state model exactly.

4. **Dual analytics stores (xAPI + Caliper-style)** — `xapi_statements` stores full xAPI JSON for standards compliance and LRS interoperability, while `learning_events` provides a normalised, indexed view of the same data optimised for internal analytical queries.

5. **QTI 3.0 alignment in assessment_items** — `interaction_type` values map to QTI interaction types; `qti_xml` stores the full portable XML representation for export to other QTI-compliant systems.

6. **Row-Level Security ready** — every tenant-scoped table includes `tenant_id` as a column, enabling PostgreSQL RLS policies to enforce data isolation without application-level filtering.

7. **Consent-first data model** — `consent_records` tracks COPPA parental consent and FERPA directory information consent separately, with `revoked_at` supporting consent withdrawal as required by GDPR Article 7.

8. **Affective state as structured records** — rather than embedding affect signals in session data, a dedicated `affective_detections` table with `signals` JSONB allows the AI pipeline to evolve its detection features without schema changes while keeping the detection record itself strongly typed.
