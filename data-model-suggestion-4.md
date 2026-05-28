# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Adaptive Learning Platform · Created: 2026-05-19

## Philosophy

This model recognises that the heart of an adaptive learning platform is a graph problem: concepts have prerequisite chains, learners have mastery relationships with concepts, content maps to concepts, and cross-subject transfer links form a rich web of relationships. Rather than forcing graph traversals into recursive CTEs on relational adjacency lists, this model uses PostgreSQL's Apache AGE extension (or an equivalent property graph layer) for the knowledge graph and learner-concept relationships, while keeping operational CRUD data (users, courses, enrollments, sessions, item responses) in standard relational tables.

The graph layer handles: prerequisite chain traversal, shortest-path-to-mastery calculations, cross-subject transfer discovery, learner similarity for collaborative filtering, and "what should this learner study next?" recommendations. The relational layer handles: authentication, multi-tenancy, course management, xAPI storage, LTI integration, and everything that is better suited to tabular, transactional data.

This architecture mirrors how products like Realizeit (configurable knowledge graphs for adaptive sequencing) and Knewton (knowledge-graph-based prerequisite tracking) work internally. Neo4j and Apache AGE are used in production education platforms for exactly these use cases. The key advantage is that graph queries that would require expensive multi-level recursive CTEs in pure SQL become simple, fast Cypher traversals.

**Best for:** Platforms where knowledge graph traversal is the performance bottleneck, where cross-subject transfer modelling is a priority, where the prerequisite graph is deep (10+ levels) and wide (10,000+ concepts), and where AI-driven knowledge graph inference produces a continuously evolving graph topology.

**Trade-offs:**
- (+) Prerequisite chain traversal, path finding, and graph analytics are orders of magnitude faster than recursive CTEs
- (+) Natural representation for knowledge graphs — nodes and edges are first-class citizens, not simulated via junction tables
- (+) Learner similarity and collaborative filtering queries are native graph operations
- (+) AI-inferred edges integrate seamlessly — just add new edges to the graph
- (+) Cross-subject transfer links are a natural graph feature
- (-) Requires Apache AGE extension or a separate Neo4j instance — additional infrastructure
- (-) Team must learn Cypher query language in addition to SQL
- (-) Transactional consistency across graph and relational stores requires careful design
- (-) Fewer off-the-shelf ORM and reporting tool integrations for graph data
- (-) Backup and disaster recovery must cover both relational and graph stores

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IEEE P2247 | Domain Model is the graph itself (concept nodes and prerequisite/transfer edges); Student Model is the learner-concept mastery edges; Pedagogical Model queries the graph for next-step recommendations |
| IEEE 2881 (LMT) | Learning Metadata Terms standard is designed for graph-format expression of learning resources and events — direct alignment with the graph layer |
| xAPI | Stored in relational `xapi_statements` table; graph queries inform which xAPI statements to generate |
| IMS QTI 3.0 | Assessment item metadata in relational tables; item-concept mappings are graph edges |
| Caliper Analytics 1.2 | Event data in relational layer; graph analytics power Caliper-compatible metric computations |
| FSRS | Spaced repetition state stored as properties on learner-concept mastery edges in the graph |
| FERPA / COPPA | User PII and consent in relational tables with RLS; graph stores only UUIDs, not PII |

---

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│           Application Layer                  │
│  (API, Adaptation Engine, AI Pipeline)       │
├──────────────────────┬──────────────────────┤
│   Relational Layer   │    Graph Layer        │
│   (PostgreSQL)       │    (Apache AGE /      │
│                      │     PostgreSQL)        │
│  - users             │                       │
│  - tenants           │  - Concept nodes      │
│  - courses           │  - Prerequisite edges │
│  - enrollments       │  - Transfer edges     │
│  - item_responses    │  - Learner-Concept    │
│  - xapi_statements   │    mastery edges      │
│  - learning_sessions │  - Content-Concept    │
│  - integrations      │    mapping edges      │
│  - review_schedule   │  - Learner similarity │
│                      │    edges              │
└──────────────────────┴──────────────────────┘
```

---

## Relational Layer (PostgreSQL)

```sql
-- Tenants
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    type            VARCHAR(50) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Users (all PII lives here, not in graph)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     VARCHAR(255),
    email           VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL,
    date_of_birth   DATE,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (email);

-- Consent records (COPPA, FERPA, GDPR)
CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    consent_type    VARCHAR(50) NOT NULL,
    granted_by      UUID REFERENCES users(id),
    granted_at      TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    evidence        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_user ON consent_records (user_id);

-- Courses
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    title           VARCHAR(500) NOT NULL,
    subject         VARCHAR(100),
    instructor_id   UUID REFERENCES users(id),
    proficiency_threshold NUMERIC(3,2) NOT NULL DEFAULT 0.80,
    config          JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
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
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    PRIMARY KEY (user_id, course_id)
);

-- Assessment item metadata (relational for QTI export, transactional updates)
CREATE TABLE assessment_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    identifier      VARCHAR(255) NOT NULL,
    interaction_type VARCHAR(50) NOT NULL,
    prompt_html     TEXT NOT NULL,
    response_schema JSONB NOT NULL,
    difficulty      NUMERIC(3,2),
    discrimination  NUMERIC(3,2),
    max_score       NUMERIC(6,2) NOT NULL DEFAULT 1.00,
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    hints           JSONB,
    qti_xml         TEXT,
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_items_tenant ON assessment_items (tenant_id);
CREATE INDEX idx_items_difficulty ON assessment_items (difficulty);

-- Content items
CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    title           VARCHAR(500) NOT NULL,
    content_type    VARCHAR(50) NOT NULL,
    media_url       TEXT,
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    difficulty      NUMERIC(3,2),
    metadata        JSONB NOT NULL DEFAULT '{}',
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_content_tenant ON content_items (tenant_id);

-- Item responses (high-volume transactional data)
CREATE TABLE item_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    session_id      UUID NOT NULL,
    is_correct      BOOLEAN,
    score           NUMERIC(6,2),
    time_spent_ms   INTEGER,
    hints_used      SMALLINT NOT NULL DEFAULT 0,
    response_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_responses_user ON item_responses (user_id, created_at);
CREATE INDEX idx_responses_session ON item_responses (session_id);

-- Learning sessions
CREATE TABLE learning_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID REFERENCES courses(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    summary         JSONB NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_sessions_user ON learning_sessions (user_id, started_at);

-- xAPI statement store (embedded LRS)
CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,
    actor_id        UUID NOT NULL REFERENCES users(id),
    verb_id         VARCHAR(255) NOT NULL,
    object_id       VARCHAR(500) NOT NULL,
    result_success  BOOLEAN,
    timestamp       TIMESTAMPTZ NOT NULL,
    full_statement  JSONB NOT NULL,
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_xapi_actor ON xapi_statements (actor_id, timestamp);
CREATE INDEX idx_xapi_verb ON xapi_statements (verb_id, timestamp);

-- Integrations (LTI, SSO, OneRoster)
CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    type            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_integrations_tenant ON integrations (tenant_id, type);
```

---

## Graph Layer (Apache AGE / Cypher)

```sql
-- Enable Apache AGE extension
CREATE EXTENSION IF NOT EXISTS age;
LOAD 'age';
SET search_path = ag_catalog, "$user", public;

-- Create the knowledge graph
SELECT create_graph('learning_graph');
```

### Node Types

```cypher
// Concept nodes (knowledge graph vertices)
// Properties: id (UUID), tenant_id, subject, code, name, bloom_level, difficulty, estimated_minutes, is_active
CREATE (:Concept {
    id: 'uuid-concept-1',
    tenant_id: 'uuid-tenant-1',
    subject: 'math',
    code: 'CCSS.MATH.4.NF.A.1',
    name: 'Equivalent Fractions',
    bloom_level: 'understand',
    difficulty: 0.42,
    estimated_minutes: 45,
    is_active: true
})

// Subject nodes (high-level curriculum areas)
CREATE (:Subject {
    id: 'uuid-subject-1',
    tenant_id: 'uuid-tenant-1',
    name: 'Mathematics',
    code: 'MATH',
    grade_band: '3-5'
})

// Standard nodes (curriculum standards)
CREATE (:Standard {
    id: 'uuid-standard-1',
    framework: 'CCSS',
    code: 'CCSS.MATH.4.NF.A.1',
    label: 'Explain why a fraction a/b is equivalent to...',
    grade: '4'
})

// Learner nodes (lightweight reference — PII is in relational users table)
CREATE (:Learner {
    id: 'uuid-user-1',        // matches users.id in relational layer
    tenant_id: 'uuid-tenant-1'
})

// ContentItem nodes (reference to relational content_items)
CREATE (:ContentItem {
    id: 'uuid-content-1',
    content_type: 'video',
    difficulty: 0.35
})

// AssessmentItem nodes (reference to relational assessment_items)
CREATE (:AssessmentItem {
    id: 'uuid-item-1',
    interaction_type: 'choice',
    difficulty: 0.40,
    discrimination: 0.72
})
```

### Edge Types

```cypher
// Prerequisite: concept A requires concept B
CREATE (a:Concept)-[:REQUIRES {
    strength: 1.00,
    relationship_type: 'required',
    inferred_by_ai: false
}]->(b:Concept)

// Recommended prerequisite (softer than required)
CREATE (a:Concept)-[:RECOMMENDS {
    strength: 0.60,
    inferred_by_ai: true,
    confidence: 0.87,
    algorithm: 'kg-inference-v3',
    evidence_count: 1420
}]->(b:Concept)

// Cross-subject transfer
CREATE (a:Concept)-[:TRANSFERS_TO {
    strength: 0.45,
    transfer_type: 'readiness_signal',    // fractions readiness -> algebra readiness
    inferred_by_ai: true,
    confidence: 0.72
}]->(b:Concept)

// Concept belongs to subject
CREATE (c:Concept)-[:BELONGS_TO]->(s:Subject)

// Concept aligns to standard
CREATE (c:Concept)-[:ALIGNS_TO {
    alignment_level: 'exact'
}]->(std:Standard)

// Content teaches concept
CREATE (ci:ContentItem)-[:TEACHES {
    relevance: 0.95
}]->(c:Concept)

// Assessment item assesses concept
CREATE (ai:AssessmentItem)-[:ASSESSES {
    is_primary: true
}]->(c:Concept)

// Learner mastery edge (the student model)
CREATE (l:Learner)-[:HAS_MASTERY {
    mastery_level: 0.78,
    status: 'approaching',
    attempts_count: 12,
    correct_count: 9,
    last_attempt_at: '2027-01-15T10:30:00Z',
    mastered_at: null,
    // FSRS spaced repetition state
    fsrs_difficulty: 0.35,
    fsrs_stability: 8.5,
    fsrs_state: 'review',
    review_due_at: '2027-01-23T00:00:00Z',
    review_count: 4,
    lapse_count: 1
}]->(c:Concept)

// Learner similarity (for collaborative filtering)
CREATE (l1:Learner)-[:SIMILAR_TO {
    similarity_score: 0.89,
    algorithm: 'cosine_mastery_vector',
    computed_at: '2027-01-15T04:00:00Z'
}]->(l2:Learner)
```

---

## Graph Queries (Cypher)

### Prerequisite Chain Traversal

```cypher
// Find all prerequisites for a concept (any depth)
MATCH path = (target:Concept {id: $concept_id})<-[:REQUIRES*1..20]-(prereq:Concept)
RETURN prereq.id, prereq.name, prereq.code, length(path) AS depth
ORDER BY depth

// Find prerequisite chain with strength weighting
MATCH path = (target:Concept {id: $concept_id})<-[r:REQUIRES|RECOMMENDS*1..15]-(prereq:Concept)
WITH prereq, path, 
     reduce(s = 1.0, rel IN relationships(path) | s * rel.strength) AS chain_strength
WHERE chain_strength > 0.3
RETURN prereq.id, prereq.name, chain_strength
ORDER BY chain_strength DESC
```

### Adaptive Next-Step Recommendation

```cypher
// Find the next concept a learner should study in a course
// (unmastered concepts whose prerequisites are all mastered)
MATCH (l:Learner {id: $learner_id})-[m:HAS_MASTERY]->(c:Concept)
WHERE m.status = 'mastered'
WITH l, collect(c) AS mastered_concepts

MATCH (target:Concept {tenant_id: $tenant_id})
WHERE NOT target IN mastered_concepts
  AND target.is_active = true
  AND ALL(
    prereq IN [(target)<-[:REQUIRES]-(p) | p]
    WHERE prereq IN mastered_concepts
  )
OPTIONAL MATCH (l)-[m:HAS_MASTERY]->(target)
RETURN target.id, target.name, target.difficulty, 
       COALESCE(m.mastery_level, 0) AS current_mastery
ORDER BY target.difficulty ASC
LIMIT 5
```

### Cross-Subject Transfer Discovery

```cypher
// Find concepts in other subjects that this learner may be ready for
// based on mastery of transfer-linked concepts
MATCH (l:Learner {id: $learner_id})-[m:HAS_MASTERY {status: 'mastered'}]->(source:Concept)
MATCH (source)-[t:TRANSFERS_TO]->(target:Concept)
WHERE source.subject <> target.subject
  AND t.confidence > 0.6
OPTIONAL MATCH (l)-[tm:HAS_MASTERY]->(target)
WHERE tm.status <> 'mastered'
RETURN target.id, target.name, target.subject,
       source.name AS transfer_from,
       t.strength AS transfer_strength,
       COALESCE(tm.mastery_level, 0) AS current_mastery
ORDER BY t.strength DESC
```

### Learner Similarity for Collaborative Filtering

```cypher
// Find learners with similar mastery profiles (for recommendation)
MATCH (l:Learner {id: $learner_id})-[s:SIMILAR_TO]->(similar:Learner)
WHERE s.similarity_score > 0.75
MATCH (similar)-[m:HAS_MASTERY {status: 'mastered'}]->(c:Concept)
WHERE NOT EXISTS((l)-[:HAS_MASTERY {status: 'mastered'}]->(c))
RETURN c.id, c.name, COUNT(similar) AS recommending_peers,
       AVG(m.mastery_level) AS avg_peer_mastery
ORDER BY recommending_peers DESC
LIMIT 10
```

### Knowledge Graph Analytics

```cypher
// Find bottleneck concepts (many dependents, low average mastery)
MATCH (c:Concept)<-[:REQUIRES]-(dependent:Concept)
WITH c, COUNT(dependent) AS dependent_count
WHERE dependent_count > 3
MATCH (l:Learner)-[m:HAS_MASTERY]->(c)
WITH c, dependent_count, AVG(m.mastery_level) AS avg_mastery
WHERE avg_mastery < 0.5
RETURN c.id, c.name, c.code, dependent_count, avg_mastery
ORDER BY dependent_count DESC

// Detect cycles in the prerequisite graph (data quality check)
MATCH path = (c:Concept)-[:REQUIRES*2..10]->(c)
RETURN [n IN nodes(path) | n.name] AS cycle
LIMIT 10
```

---

## Synchronisation Between Layers

```sql
-- Trigger to sync concept creation to graph layer
-- (In practice, this would be an application-layer event handler)

-- When a concept is created in the relational layer:
-- 1. INSERT INTO concepts (relational) 
-- 2. CREATE (:Concept {...}) in graph
-- 3. CREATE (:Concept)-[:BELONGS_TO]->(:Subject) edge

-- When a learner answers an item:
-- 1. INSERT INTO item_responses (relational — transactional, high-volume)
-- 2. UPDATE HAS_MASTERY edge properties in graph (mastery_level, attempts_count, etc.)
-- 3. If mastery threshold crossed, update status on edge
-- 4. INSERT INTO xapi_statements (relational — compliance)

-- Sync strategy: Application writes to BOTH layers within the same request.
-- Graph is eventually consistent for non-critical paths (similarity computation, transfer inference).
-- Relational is authoritative for transactional data (responses, grades, xAPI).
```

---

## Table Count Summary

| Category | Tables (Relational) | Graph Nodes | Graph Edges | Notes |
|----------|-------------------|-------------|-------------|-------|
| Identity & Multi-Tenancy | 3 | 1 (Learner) | 1 (SIMILAR_TO) | PII in relational only |
| Knowledge Graph | 0 | 3 (Concept, Subject, Standard) | 5 (REQUIRES, RECOMMENDS, TRANSFERS_TO, BELONGS_TO, ALIGNS_TO) | Fully in graph layer |
| Content & Assessment | 2 | 2 (ContentItem, AssessmentItem) | 2 (TEACHES, ASSESSES) | Metadata relational, mappings in graph |
| Learner Model | 1 (item_responses) | 0 | 1 (HAS_MASTERY) | Mastery state lives on graph edges |
| Courses & Sessions | 3 | 0 | 0 | Purely relational |
| Analytics & xAPI | 1 | 0 | 0 | Purely relational |
| Integrations | 1 | 0 | 0 | Purely relational |
| **Total** | **11 tables** | **6 node types** | **9 edge types** | |

---

## Key Design Decisions

1. **Graph for relationships, relational for transactions** — the graph layer handles all relationship-heavy queries (prerequisite traversal, path finding, similarity, transfer modelling) while the relational layer handles high-volume transactional writes (item responses, xAPI statements), authentication, and compliance data. This plays to each store's strengths.

2. **No PII in the graph** — learner nodes contain only a UUID reference back to the relational `users` table. This means the graph can be analysed, exported for ML training, or backed up without exposing personally identifiable information — critical for FERPA compliance.

3. **FSRS state on graph edges** — spaced repetition parameters (difficulty, stability, due_at) are stored as properties on `HAS_MASTERY` edges. This means the adaptive engine can query "which concepts is this learner due to review?" as a graph query that also considers prerequisite ordering, rather than a disconnected table scan.

4. **Apache AGE for single-database deployment** — by using Apache AGE (a PostgreSQL extension), both the relational and graph layers live in the same PostgreSQL database. This avoids the operational complexity of running a separate Neo4j cluster while still providing Cypher query capability. For larger deployments, the graph layer can be migrated to standalone Neo4j without changing the query language.

5. **Learner similarity as graph edges** — collaborative filtering ("learners similar to you also mastered these concepts") is computed as a batch job that creates/updates `SIMILAR_TO` edges. This pre-computation means recommendation queries are fast edge traversals rather than expensive real-time vector comparisons.

6. **Cross-subject transfer as first-class edges** — the `TRANSFERS_TO` edge type directly models the AI-native opportunity identified in the project research: detecting when mastery in one domain predicts readiness in another. In a relational model, this would be another row in a junction table with no query advantage; in a graph, it participates naturally in path-finding and recommendation queries.

7. **Dual-write with relational authority** — the application writes to both layers, but the relational layer is authoritative for compliance-critical data (xAPI statements, consent records, grades). The graph can be rebuilt from relational data if needed, though in normal operation both layers are kept in sync.

8. **Cycle detection built in** — prerequisite graphs must be acyclic. The Cypher query for cycle detection is a simple pattern match, far more elegant than detecting cycles in an adjacency list with recursive CTEs. This is a data quality feature that runs as a background check.
