# Adaptive Learning Platform -- Development Plan

> Project: Adaptive Learning Platform (Candidate #111)
> Created: 2026-05-25
> Status: Phased development plan

---

## Technology Decisions

### Decision 1: Data Model -- Hybrid Relational + JSONB (Model 3) as Foundation

**Choice:** Data Model Suggestion 3 (Hybrid Relational + JSONB), augmented selectively with elements from Model 1 (normalised consent/compliance tables) and Model 4 (graph layer for knowledge graph at scale).

**Rationale:**
- Model 3's 16-table schema enables rapid MVP delivery with ~50% fewer tables than the fully normalised Model 1 (31 tables), reducing migration burden and initial development time.
- JSONB columns absorb the substantial domain variability -- different QTI interaction types, jurisdiction-specific compliance fields, evolving AI feature schemas -- without requiring schema migrations for each variation.
- PostgreSQL GIN indexes on JSONB provide adequate query performance for the knowledge graph at MVP scale (hundreds to low-thousands of concepts). The graph layer (Model 4 / Apache AGE) can be introduced in a later phase when the prerequisite graph exceeds ~10,000 concepts and recursive CTE performance degrades.
- Model 2 (event-sourced CQRS) adds significant architectural complexity (event handlers, projectors, snapshot management, eventual consistency) that is not justified until the platform reaches a scale where full audit replay and AI model retraining from event streams become primary requirements. Event-sourced patterns can be introduced incrementally in later phases for the activity log and AI pipeline.
- Model 1's explicit `consent_records` table is adopted instead of embedding consent in user profile JSONB, because consent is a compliance-critical entity requiring its own audit trail, timestamps, and revocation tracking under COPPA/FERPA/GDPR.
- The "promote-on-demand" strategy (moving frequently-queried JSONB fields to typed columns as usage patterns emerge) gives a clear migration path from MVP flexibility to production performance.

### Decision 2: Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Language** | Python 3.12+ | Dominant in ML/AI ecosystem; strong library support for IRT, BKT, FSRS algorithms; FastAPI for high-performance async APIs |
| **Web Framework** | FastAPI | Async-first, automatic OpenAPI 3.1 spec generation (standards requirement), Pydantic validation for JSONB schema enforcement |
| **Database** | PostgreSQL 16+ | JSONB, GIN indexes, Row-Level Security for multi-tenancy, recursive CTEs for knowledge graph, partitioning for activity log; Apache AGE available as extension for future graph layer |
| **Cache / Queue** | Redis + Celery | Session caching, real-time mastery state caching, background task queue for AI content generation, risk prediction batch jobs, spaced-repetition scheduling |
| **Search** | PostgreSQL full-text (MVP) | Adequate for content/concept search at MVP scale; Elasticsearch can be introduced later for faceted search across large content libraries |
| **Frontend** | React 19 + TypeScript | Component ecosystem, accessibility tooling (react-aria for WCAG 2.2), server-side rendering for LTI launch contexts |
| **AI/ML** | Python (scikit-learn, PyTorch) | BKT parameter estimation, IRT calibration, FSRS scheduling, affective state classification, content generation via LLM API |
| **Object Storage** | S3-compatible (MinIO for self-hosted) | Video, simulation, and document content storage |
| **CI/CD** | GitHub Actions | Automated testing, linting, accessibility checks, database migration validation |
| **Containerisation** | Docker + Docker Compose (dev), Kubernetes (production) | Self-hosted deployment target; managed cloud via Helm charts |

### Decision 3: Authentication and Authorisation

**Choice:** OAuth 2.0 / OpenID Connect as primary, with SAML 2.0 federation support for institutional SSO.

**Rationale:** LTI 1.3 mandates OIDC for user identity assertion. Higher-ed and enterprise buyers require SAML 2.0 for institutional IdP federation. JWT-based access tokens align with LTI 1.3, xAPI LRS authentication, and stateless API design. RBAC with tenant-scoped roles enforced via PostgreSQL Row-Level Security.

### Decision 4: Standards Priority Order

1. **LTI 1.3 + LTI Advantage** -- primary LMS integration path; required for market viability
2. **xAPI + cmi5** -- primary activity tracking standard; activity log doubles as embedded LRS
3. **IMS OneRoster 1.2** -- roster sync with district SIS; critical for K-12 market
4. **IMS QTI 3.0** -- assessment item portability; enables content ecosystem
5. **SCORM 1.2/2004** -- legacy import/export compatibility layer
6. **IEEE P2247** -- architecture aligned with reference model; monitor for formal specification release
7. **Caliper Analytics 1.2** -- secondary analytics standard; supported via activity log projection

### Decision 5: Adaptive Algorithm Stack

| Algorithm | Purpose | Phase |
|-----------|---------|-------|
| Bayesian Knowledge Tracing (BKT) | Per-concept mastery estimation from response sequences | Phase 2 |
| Item Response Theory (2PL) | Item difficulty and discrimination calibration | Phase 3 |
| FSRS v6 | Spaced-repetition review scheduling | Phase 4 |
| Multi-Armed Bandit (Thompson Sampling) | Real-time item selection optimisation | Phase 5 |
| Gradient-boosted classifier | At-risk prediction from engagement signals | Phase 6 |
| LLM-based generation | On-demand micro-content for knowledge gaps | Phase 7 |

---

## Project Structure

```
adaptive-learning-platform/
├── docker-compose.yml
├── Makefile
├── pyproject.toml
├── alembic/                           # Database migrations
│   ├── alembic.ini
│   └── versions/
├── backend/
│   ├── main.py                        # FastAPI application entry
│   ├── config.py                      # Settings, env vars
│   ├── core/
│   │   ├── auth/                      # OAuth2, OIDC, SAML, JWT
│   │   ├── tenancy/                   # Multi-tenant middleware, RLS
│   │   └── permissions/               # RBAC engine
│   ├── domain/
│   │   ├── knowledge_graph/           # Concepts, prerequisites, standards alignment
│   │   ├── content/                   # Content items, QTI import/export
│   │   ├── assessment/                # Assessment items, item selection
│   │   ├── learner_model/             # Mastery tracking, BKT, response logging
│   │   ├── adaptation/                # Adaptive engine, path generation
│   │   ├── review/                    # FSRS spaced-repetition scheduler
│   │   └── courses/                   # Courses, enrollments, learning paths
│   ├── integrations/
│   │   ├── lti/                       # LTI 1.3 launch, grade passback
│   │   ├── oneroster/                 # OneRoster 1.2 roster sync
│   │   ├── xapi/                      # xAPI statement store (embedded LRS)
│   │   ├── scorm/                     # SCORM import/export
│   │   └── sso/                       # SAML 2.0, institutional SSO
│   ├── ai/
│   │   ├── risk_prediction/           # At-risk scoring pipeline
│   │   ├── affective_detection/       # Frustration/boredom detection
│   │   ├── content_generation/        # LLM micro-content generation
│   │   └── graph_inference/           # AI-driven prerequisite inference
│   ├── api/
│   │   ├── v1/                        # REST API routes (OpenAPI 3.1)
│   │   └── webhooks/                  # Event webhooks for LMS
│   └── tasks/
│       ├── review_scheduler.py        # Celery tasks for review reminders
│       ├── risk_scorer.py             # Batch risk prediction
│       └── irt_calibrator.py          # Periodic IRT recalibration
├── frontend/
│   ├── src/
│   │   ├── learner/                   # Learner-facing adaptive UI
│   │   ├── instructor/                # Instructor dashboard
│   │   ├── admin/                     # Tenant admin panel
│   │   ├── shared/                    # Shared components, accessibility
│   │   └── lti/                       # LTI launch handler UI
│   ├── public/
│   └── package.json
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/
└── docs/
    ├── api/                           # Auto-generated OpenAPI docs
    └── architecture/
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    │
    ├──> Phase 2: Knowledge Graph & Mastery Core
    │        │
    │        ├──> Phase 3: Assessment Engine & Item Selection
    │        │        │
    │        │        ├──> Phase 4: Spaced Repetition & Review Scheduling
    │        │        │        │
    │        │        │        └──> Phase 7: AI Content Generation & Tutoring
    │        │        │
    │        │        └──> Phase 5: Adaptive Paths & Real-Time Adaptation
    │        │                 │
    │        │                 └──> Phase 6: Analytics, Risk Prediction & Dashboards
    │        │                          │
    │        │                          └──> Phase 8: Affective Detection & Cross-Subject Transfer
    │        │
    │        └──> Phase 9: LMS Integration (LTI, OneRoster, SCORM)
    │
    └──> Phase 10: Instructor & Admin Tooling
             │
             └──> Phase 11: Accessibility, Localisation & Compliance Hardening
                      │
                      └──> Phase 12: Production Hardening & Deployment
```

**Critical path:** Phases 1 -> 2 -> 3 -> 5 -> 6 -> 12

**Parallelisation opportunities:**
- Phase 4 (Spaced Repetition) and Phase 5 (Adaptive Paths) can proceed in parallel once Phase 3 is complete
- Phase 9 (LMS Integration) can start once Phase 2 is complete (needs knowledge graph and mastery model)
- Phase 10 (Instructor Tooling) can start once Phase 1 is complete (needs auth and multi-tenancy)
- Phase 7 (AI Content Generation) can start once Phase 4 is complete

---

## Phase 1: Foundation (Multi-Tenancy, Auth, Core Schema)

**Duration estimate:** 3-4 weeks

**Goal:** Establish the database schema, multi-tenant infrastructure, authentication/authorisation, and API skeleton so all subsequent phases build on a solid operational base.

### Task 1.1: Database Schema -- Core Identity and Multi-Tenancy

**What:** Create the foundational database tables for tenants, users, consent tracking, and RBAC. Set up Alembic migrations, PostgreSQL Row-Level Security policies, and database connection pooling.

**Design:**

```sql
-- alembic/versions/001_core_identity.sql

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    type            VARCHAR(50) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     VARCHAR(255),
    email           VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (email);

-- Consent records as a first-class table (not JSONB) for audit compliance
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

-- Row-Level Security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation_users ON users
    USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

```python
# backend/core/tenancy/models.py

from dataclasses import dataclass, field
from datetime import datetime
from uuid import UUID, uuid4
from typing import Any

@dataclass
class Tenant:
    id: UUID = field(default_factory=uuid4)
    name: str = ""
    slug: str = ""
    type: str = ""  # 'k12_district', 'higher_ed', 'corporate', 'independent'
    config: dict[str, Any] = field(default_factory=dict)
    created_at: datetime = field(default_factory=datetime.now)
    updated_at: datetime = field(default_factory=datetime.now)

@dataclass
class User:
    id: UUID = field(default_factory=uuid4)
    tenant_id: UUID = field(default_factory=uuid4)
    external_id: str | None = None
    email: str | None = None
    display_name: str = ""
    role: str = ""  # 'learner', 'instructor', 'admin', 'parent', 'observer'
    is_active: bool = True
    profile: dict[str, Any] = field(default_factory=dict)
    created_at: datetime = field(default_factory=datetime.now)
    updated_at: datetime = field(default_factory=datetime.now)

@dataclass
class ConsentRecord:
    id: UUID = field(default_factory=uuid4)
    user_id: UUID = field(default_factory=uuid4)
    consent_type: str = ""  # 'coppa_parental', 'ferpa_directory', 'data_processing', 'ai_profiling'
    granted_by: UUID | None = None
    granted_at: datetime | None = None
    revoked_at: datetime | None = None
    evidence: str | None = None
    created_at: datetime = field(default_factory=datetime.now)
```

**Testing:**
- Unit: Tenant CRUD -- create tenant, verify slug uniqueness constraint, verify config JSONB serialisation
- Unit: User CRUD -- create user with profile JSONB, verify tenant_id foreign key constraint, verify external_id uniqueness within tenant
- Unit: ConsentRecord lifecycle -- grant consent, verify `granted_at` is set; revoke consent, verify `revoked_at` is set and `granted_at` is preserved
- Integration: RLS enforcement -- set `app.current_tenant_id` to tenant A, attempt to read user from tenant B, verify empty result set
- Integration: Alembic migration -- run `alembic upgrade head` on empty database, verify all tables and indexes exist; run `alembic downgrade -1`, verify clean rollback
- Unit: COPPA age-gating -- create user with `date_of_birth` making them under 13, verify consent_required flag is set in application logic

### Task 1.2: Authentication and Authorisation

**What:** Implement OAuth 2.0 / OIDC authentication with JWT token issuance, RBAC permission checking middleware, and the COPPA parental consent verification workflow.

**Design:**

```python
# backend/core/auth/schemas.py

from pydantic import BaseModel
from uuid import UUID
from datetime import datetime

class TokenPayload(BaseModel):
    sub: UUID              # user_id
    tenant_id: UUID
    role: str
    permissions: list[str]
    exp: datetime
    iat: datetime

class LoginRequest(BaseModel):
    email: str
    password: str
    tenant_slug: str

class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"
    expires_in: int
    refresh_token: str

# backend/core/auth/service.py

from abc import ABC, abstractmethod

class AuthService(ABC):
    @abstractmethod
    async def authenticate(self, email: str, password: str, tenant_slug: str) -> TokenResponse: ...

    @abstractmethod
    async def refresh_token(self, refresh_token: str) -> TokenResponse: ...

    @abstractmethod
    async def verify_token(self, token: str) -> TokenPayload: ...

    @abstractmethod
    async def check_permission(self, user_id: UUID, permission: str, scope_type: str | None = None, scope_id: UUID | None = None) -> bool: ...

# backend/core/auth/middleware.py

from fastapi import Request, HTTPException, Depends
from fastapi.security import HTTPBearer

security = HTTPBearer()

async def require_auth(request: Request, token = Depends(security)) -> TokenPayload:
    """Middleware that validates JWT and sets tenant context."""
    ...

def require_permission(permission: str):
    """Dependency factory for permission-gated endpoints."""
    async def checker(payload: TokenPayload = Depends(require_auth)) -> TokenPayload:
        if permission not in payload.permissions:
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return payload
    return checker
```

**Testing:**
- Unit: JWT creation and verification -- create token with known claims, verify round-trip; expired token raises 401; tampered token raises 401
- Unit: RBAC -- user with `learner` role cannot access `manage_courses` permission; user with `instructor` role can
- Unit: Tenant isolation in token -- token for tenant A cannot authorise requests scoped to tenant B
- Integration: Login flow -- POST /auth/login with valid credentials returns token pair; invalid credentials return 401
- Integration: Refresh flow -- use refresh token to obtain new access token; expired refresh token returns 401
- Unit: COPPA consent check -- user under 13 without `coppa_parental` consent record is blocked from creating a learning session

### Task 1.3: FastAPI Application Skeleton and API Conventions

**What:** Set up the FastAPI application with health check, OpenAPI configuration, error handling, request logging, CORS, and the `/api/v1/` route prefix structure.

**Design:**

```python
# backend/main.py

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: DB pool, Redis connection, Celery broker
    yield
    # Shutdown: close pools

app = FastAPI(
    title="Adaptive Learning Platform",
    version="0.1.0",
    lifespan=lifespan,
    docs_url="/api/docs",
    openapi_url="/api/v1/openapi.json",
)

app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

# Route registration
from backend.api.v1 import tenants, users, auth
app.include_router(auth.router, prefix="/api/v1/auth", tags=["auth"])
app.include_router(tenants.router, prefix="/api/v1/tenants", tags=["tenants"])
app.include_router(users.router, prefix="/api/v1/users", tags=["users"])

@app.get("/health")
async def health_check():
    return {"status": "ok", "version": "0.1.0"}
```

```python
# backend/api/v1/tenants.py

from fastapi import APIRouter, Depends
from uuid import UUID
from backend.core.auth.middleware import require_permission

router = APIRouter()

@router.post("/", status_code=201)
async def create_tenant(payload: TenantCreate, _=Depends(require_permission("manage_tenants"))):
    ...

@router.get("/{tenant_id}")
async def get_tenant(tenant_id: UUID, _=Depends(require_permission("view_tenant"))):
    ...
```

**Testing:**
- Integration: GET /health returns 200 with `{"status": "ok"}`
- Integration: GET /api/v1/openapi.json returns valid OpenAPI 3.1 spec
- Integration: Unauthenticated request to /api/v1/tenants returns 401
- Integration: Request with invalid JSON body returns 422 with Pydantic validation errors
- Unit: CORS middleware allows specified origins
- Integration: Docker Compose `docker compose up` starts API, PostgreSQL, and Redis; health check passes within 30 seconds

### Definition of Done -- Phase 1
- [ ] PostgreSQL database with tenants, users, consent_records tables and RLS policies
- [ ] Alembic migrations run cleanly up and down
- [ ] OAuth 2.0 login/refresh/verify flow operational
- [ ] RBAC middleware enforces permission checks on all endpoints
- [ ] FastAPI serves OpenAPI 3.1 spec at /api/v1/openapi.json
- [ ] Docker Compose starts full stack (API + PostgreSQL + Redis)
- [ ] 90%+ unit test coverage on auth and tenancy modules
- [ ] CI pipeline (GitHub Actions) runs tests, linting, and migration checks on every PR

---

## Phase 2: Knowledge Graph and Mastery Core

**Duration estimate:** 3-4 weeks

**Goal:** Implement the concept/skill knowledge graph with prerequisite relationships, standards alignment, the per-learner mastery model using Bayesian Knowledge Tracing, and the foundational course/enrollment structures.

### Task 2.1: Knowledge Graph Schema and API

**What:** Create the concepts, concept_edges, and standards alignment data structures. Implement CRUD APIs for concepts and prerequisite relationships, including recursive prerequisite chain queries.

**Design:**

```sql
-- alembic/versions/002_knowledge_graph.sql

CREATE TABLE concepts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    subject         VARCHAR(100) NOT NULL,
    code            VARCHAR(100),
    name            VARCHAR(255) NOT NULL,
    bloom_level     VARCHAR(50),
    properties      JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_concepts_tenant ON concepts (tenant_id);
CREATE INDEX idx_concepts_subject ON concepts (tenant_id, subject);
CREATE INDEX idx_concepts_code ON concepts (code);
CREATE INDEX idx_concepts_props ON concepts USING GIN (properties);

ALTER TABLE concepts ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation_concepts ON concepts
    USING (tenant_id = current_setting('app.current_tenant_id')::uuid);

CREATE TABLE concept_edges (
    source_id       UUID NOT NULL REFERENCES concepts(id),
    target_id       UUID NOT NULL REFERENCES concepts(id),
    edge_type       VARCHAR(50) NOT NULL,
    strength        NUMERIC(3,2) NOT NULL DEFAULT 1.00,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (source_id, target_id, edge_type),
    CHECK (source_id != target_id)
);

CREATE INDEX idx_edges_target ON concept_edges (target_id);
```

```python
# backend/domain/knowledge_graph/service.py

from uuid import UUID
from dataclasses import dataclass

@dataclass
class ConceptNode:
    id: UUID
    tenant_id: UUID
    subject: str
    code: str | None
    name: str
    bloom_level: str | None
    properties: dict

@dataclass
class ConceptEdge:
    source_id: UUID
    target_id: UUID
    edge_type: str        # 'prerequisite', 'corequisite', 'transfer', 'related'
    strength: float       # 0.00-1.00
    metadata: dict        # { inferred_by_ai, confidence, algorithm_version, ... }

class KnowledgeGraphService:
    async def create_concept(self, tenant_id: UUID, name: str, subject: str, **kwargs) -> ConceptNode: ...
    async def get_concept(self, concept_id: UUID) -> ConceptNode: ...
    async def list_concepts(self, tenant_id: UUID, subject: str | None = None, page: int = 1, size: int = 50) -> list[ConceptNode]: ...
    async def add_prerequisite(self, concept_id: UUID, prerequisite_id: UUID, strength: float = 1.0, edge_type: str = "prerequisite") -> ConceptEdge: ...
    async def remove_prerequisite(self, concept_id: UUID, prerequisite_id: UUID) -> None: ...
    async def get_prerequisite_chain(self, concept_id: UUID, max_depth: int = 20) -> list[tuple[ConceptNode, int]]: ...
    async def detect_cycles(self, tenant_id: UUID) -> list[list[UUID]]: ...
    async def get_ready_concepts(self, learner_id: UUID, tenant_id: UUID) -> list[ConceptNode]: ...
```

```sql
-- Recursive prerequisite chain query
WITH RECURSIVE prereq_chain AS (
    SELECT target_id AS prerequisite_id, 1 AS depth
    FROM concept_edges
    WHERE source_id = :concept_id
      AND edge_type IN ('prerequisite', 'corequisite')

    UNION ALL

    SELECT ce.target_id, pc.depth + 1
    FROM concept_edges ce
    JOIN prereq_chain pc ON ce.source_id = pc.prerequisite_id
    WHERE pc.depth < :max_depth
      AND ce.edge_type IN ('prerequisite', 'corequisite')
)
SELECT DISTINCT c.id, c.name, c.code, pc.depth
FROM prereq_chain pc
JOIN concepts c ON c.id = pc.prerequisite_id
ORDER BY pc.depth;
```

**Testing:**
- Unit: Create concept, verify all fields persisted including JSONB properties
- Unit: Add prerequisite edge, verify foreign key integrity; attempt self-referencing edge, verify CHECK constraint rejects it
- Unit: Recursive prerequisite chain -- create chain A->B->C->D, query from A, verify returns B(depth=1), C(depth=2), D(depth=3)
- Unit: Cycle detection -- create A->B->C->A cycle, verify `detect_cycles` returns the cycle
- Unit: `get_ready_concepts` -- learner has mastered A and B; concept C requires A and B; concept D requires C; verify C is returned but D is not
- Integration: POST /api/v1/concepts creates concept and returns 201; GET /api/v1/concepts lists concepts filtered by subject
- Integration: Standards alignment -- create concept with CCSS alignment in properties JSONB, query with GIN containment operator, verify concept returned

### Task 2.2: Learner Mastery Model with Bayesian Knowledge Tracing

**What:** Implement the per-learner, per-concept mastery tracking table and the Bayesian Knowledge Tracing (BKT) algorithm for updating mastery estimates after each item response.

**Design:**

```sql
-- alembic/versions/003_learner_mastery.sql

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
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, concept_id)
);

CREATE INDEX idx_mastery_user ON learner_mastery (user_id);
CREATE INDEX idx_mastery_status ON learner_mastery (status);
```

```python
# backend/domain/learner_model/bkt.py

from dataclasses import dataclass

@dataclass
class BKTParams:
    """Bayesian Knowledge Tracing parameters per learner-concept pair."""
    p_know: float = 0.0     # P(L_0): prior probability of knowing
    p_transit: float = 0.1  # P(T): probability of learning on each opportunity
    p_slip: float = 0.05    # P(S): probability of incorrect response when known
    p_guess: float = 0.25   # P(G): probability of correct response when unknown

    def update(self, is_correct: bool) -> float:
        """Update P(know) given an observed response. Returns new P(know)."""
        if is_correct:
            # P(know | correct) = P(correct | know) * P(know) / P(correct)
            p_correct_given_know = 1.0 - self.p_slip
            p_correct_given_not_know = self.p_guess
            p_correct = p_correct_given_know * self.p_know + p_correct_given_not_know * (1 - self.p_know)
            p_know_given_correct = (p_correct_given_know * self.p_know) / p_correct
        else:
            # P(know | incorrect) = P(incorrect | know) * P(know) / P(incorrect)
            p_incorrect_given_know = self.p_slip
            p_incorrect_given_not_know = 1.0 - self.p_guess
            p_incorrect = p_incorrect_given_know * self.p_know + p_incorrect_given_not_know * (1 - self.p_know)
            p_know_given_correct = (p_incorrect_given_know * self.p_know) / p_incorrect

        # Apply learning transition
        self.p_know = p_know_given_correct + (1 - p_know_given_correct) * self.p_transit
        return self.p_know

def mastery_status(mastery_level: float, threshold: float = 0.80) -> str:
    """Map mastery level to status label."""
    if mastery_level == 0.0:
        return "not_started"
    elif mastery_level < 0.40:
        return "in_progress"
    elif mastery_level < threshold:
        return "approaching"
    elif mastery_level < 0.95:
        return "proficient"
    else:
        return "mastered"
```

```python
# backend/domain/learner_model/service.py

from uuid import UUID

class LearnerModelService:
    async def get_mastery(self, user_id: UUID, concept_id: UUID) -> LearnerMastery: ...
    async def get_all_mastery(self, user_id: UUID) -> list[LearnerMastery]: ...
    async def update_mastery(self, user_id: UUID, concept_id: UUID, is_correct: bool) -> LearnerMastery:
        """Apply BKT update after an item response."""
        ...
    async def get_mastery_summary(self, user_id: UUID, course_id: UUID) -> MasterySummary: ...
```

**Testing:**
- Unit: BKT update -- initial P(know)=0.0, 5 consecutive correct answers, verify P(know) rises monotonically toward 1.0
- Unit: BKT update -- initial P(know)=0.8, 3 consecutive incorrect answers, verify P(know) decreases
- Unit: BKT round-trip -- known params, known response sequence [T,F,T,T,T], verify final P(know) matches hand-calculated value
- Unit: `mastery_status` mapping -- 0.0 -> not_started, 0.35 -> in_progress, 0.65 -> approaching, 0.85 -> proficient, 0.97 -> mastered
- Integration: Record 10 item responses, verify mastery level updates after each, verify status transitions from not_started through to proficient
- Unit: Model params JSONB -- verify BKT params are serialised to and deserialised from model_params JSONB correctly

### Task 2.3: Courses and Enrollments

**What:** Create the course and enrollment tables and APIs, including OneRoster-compatible fields for future roster sync integration.

**Design:**

```sql
-- alembic/versions/004_courses_enrollments.sql

CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    title           VARCHAR(500) NOT NULL,
    subject         VARCHAR(100),
    instructor_id   UUID REFERENCES users(id),
    concept_ids     UUID[] NOT NULL DEFAULT '{}',
    config          JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_courses_tenant ON courses (tenant_id);
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;

CREATE TABLE enrollments (
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    role            VARCHAR(50) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    metadata        JSONB NOT NULL DEFAULT '{}',
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    PRIMARY KEY (user_id, course_id)
);

CREATE INDEX idx_enrollments_course ON enrollments (course_id);
```

```python
# backend/api/v1/courses.py

from fastapi import APIRouter

router = APIRouter()

@router.post("/", status_code=201)
async def create_course(payload: CourseCreate) -> CourseResponse: ...

@router.get("/{course_id}")
async def get_course(course_id: UUID) -> CourseResponse: ...

@router.post("/{course_id}/enrollments", status_code=201)
async def enroll_user(course_id: UUID, payload: EnrollmentCreate) -> EnrollmentResponse: ...

@router.get("/{course_id}/enrollments")
async def list_enrollments(course_id: UUID) -> list[EnrollmentResponse]: ...

@router.get("/{course_id}/mastery-summary")
async def course_mastery_summary(course_id: UUID) -> CourseMasterySummary: ...
```

**Testing:**
- Unit: Create course with concept_ids array, verify stored correctly
- Unit: Enroll user, verify enrollment status is `active`; attempt duplicate enrollment, verify unique constraint
- Unit: Withdraw enrollment, verify status changes to `withdrawn`
- Integration: List enrollments for a course, verify only active enrollments returned by default
- Integration: Course mastery summary -- enroll 3 learners, record responses, verify summary aggregates mastery across all enrolled learners

### Definition of Done -- Phase 2
- [ ] Concepts table with JSONB properties and GIN index operational
- [ ] Prerequisite edges with recursive CTE chain query returning correct depths
- [ ] Cycle detection query identifies circular prerequisites
- [ ] BKT algorithm produces correct mastery updates for known response sequences
- [ ] Mastery status transitions follow defined thresholds
- [ ] Course and enrollment CRUD with RLS enforcement
- [ ] API endpoints for concepts, prerequisites, mastery, courses, and enrollments documented in OpenAPI spec
- [ ] 90%+ test coverage on knowledge_graph and learner_model modules

---

## Phase 3: Assessment Engine and Item Selection

**Duration estimate:** 3-4 weeks

**Goal:** Build the assessment item bank, item response logging, QTI 3.0 compatible item structure, Item Response Theory calibration, and the adaptive item selection algorithm.

### Task 3.1: Assessment Item Bank

**What:** Create the assessment items table supporting all QTI 3.0 interaction types, with item-concept mapping, hints, and import/export capability.

**Design:**

```sql
-- alembic/versions/005_assessment_items.sql

CREATE TABLE assessment_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    concept_ids     UUID[] NOT NULL,
    interaction_type VARCHAR(50) NOT NULL,
    difficulty      NUMERIC(3,2),
    discrimination  NUMERIC(3,2),
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    item_data       JSONB NOT NULL,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_items_tenant ON assessment_items (tenant_id);
CREATE INDEX idx_items_concepts ON assessment_items USING GIN (concept_ids);
CREATE INDEX idx_items_type ON assessment_items (interaction_type);
CREATE INDEX idx_items_difficulty ON assessment_items (difficulty);

CREATE TABLE item_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    session_id      UUID NOT NULL,
    is_correct      BOOLEAN,
    score           NUMERIC(6,2),
    time_spent_ms   INTEGER,
    response_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_responses_user ON item_responses (user_id, created_at);
CREATE INDEX idx_responses_item ON item_responses (item_id);
CREATE INDEX idx_responses_session ON item_responses (session_id);
```

```python
# backend/domain/assessment/schemas.py

from pydantic import BaseModel
from uuid import UUID

class AssessmentItemCreate(BaseModel):
    concept_ids: list[UUID]
    interaction_type: str  # 'choice', 'multiple_choice', 'text_entry', 'match', 'order', ...
    language: str = "en"
    item_data: dict
    """
    item_data structure varies by interaction_type. Examples:
    
    choice: { prompt_html, choices: [{id, html, is_correct}], max_score, hints: [{level, html}], feedback }
    text_entry: { prompt_html, correct_responses: [str], scoring: {exact_match, case_sensitive}, max_score }
    match: { prompt_html, source_items: [{id, html}], target_items: [{id, html}], correct_matches: {source_id: target_id} }
    order: { prompt_html, items: [{id, html}], correct_order: [id], max_score }
    """

class ItemResponseCreate(BaseModel):
    item_id: UUID
    session_id: UUID
    response_data: dict   # { selected_choice, text_response, matches, ordering, ... }
    time_spent_ms: int | None = None
```

**Testing:**
- Unit: Create choice item with hints and feedback, verify JSONB structure round-trips
- Unit: Create text_entry item, verify correct_responses list stored
- Unit: Score choice response -- correct choice returns is_correct=True, score=1.0; incorrect returns is_correct=False, score=0.0
- Unit: Score text_entry response -- match "5", "x=5", "x = 5" all return correct
- Unit: QTI interaction type validation -- reject unknown interaction types
- Integration: Submit item response, verify mastery update triggered via BKT; verify item_responses row persisted
- Integration: Query items by concept_id using GIN index, verify correct items returned

### Task 3.2: Item Response Theory (2PL) Calibration

**What:** Implement a 2-parameter logistic IRT model for calibrating item difficulty and discrimination from accumulated response data. Run as a periodic batch job.

**Design:**

```python
# backend/domain/assessment/irt.py

import numpy as np
from dataclasses import dataclass

@dataclass
class IRTItem:
    item_id: str
    difficulty: float       # b parameter (-3 to +3, mapped to 0-1 for storage)
    discrimination: float   # a parameter (0 to 3+)

@dataclass
class IRTLearner:
    user_id: str
    ability: float          # theta parameter

def probability_correct(ability: float, difficulty: float, discrimination: float) -> float:
    """2PL IRT model: P(correct | theta, a, b) = 1 / (1 + exp(-a * (theta - b)))"""
    return 1.0 / (1.0 + np.exp(-discrimination * (ability - difficulty)))

class IRTCalibrator:
    """Batch calibrator using joint maximum likelihood estimation (JMLE)."""

    def calibrate(self, response_matrix: np.ndarray, max_iterations: int = 100, tolerance: float = 0.001) -> tuple[list[IRTItem], list[IRTLearner]]:
        """
        response_matrix: (n_learners x n_items) matrix of 0/1 responses (NaN for missing)
        Returns calibrated item parameters and learner abilities.
        """
        ...

    def update_item_params(self, item_id: UUID, new_difficulty: float, new_discrimination: float, sample_size: int) -> None:
        """Write updated IRT parameters back to assessment_items table."""
        ...
```

**Testing:**
- Unit: `probability_correct` -- ability=0, difficulty=0, discrimination=1 returns 0.5; ability >> difficulty returns ~1.0; ability << difficulty returns ~0.0
- Unit: Calibration with synthetic data -- generate 500 learners x 50 items with known parameters, run JMLE, verify recovered parameters are within 0.15 of true values
- Unit: Edge case -- item answered correctly by all learners has high difficulty estimate only if discrimination is also estimated
- Integration: Celery task runs IRT calibration, updates assessment_items difficulty and discrimination columns, logs sample_size

### Task 3.3: Adaptive Item Selection

**What:** Implement the item selection algorithm that chooses the next assessment item for a learner based on their current mastery level, the concept being assessed, and item difficulty/discrimination parameters.

**Design:**

```python
# backend/domain/assessment/item_selector.py

from uuid import UUID
from dataclasses import dataclass
from enum import Enum

class SelectionStrategy(str, Enum):
    MAX_INFO = "max_information"      # IRT: maximise Fisher information at learner's ability
    ZONE_OF_PROXIMAL = "zpd"          # Select items at mastery_level +/- delta
    RANDOM_FROM_ZONE = "random_zpd"   # Random from ZPD pool (reduces predictability)

@dataclass
class ItemRecommendation:
    item_id: UUID
    concept_id: UUID
    predicted_p_correct: float
    selection_reason: str

class AdaptiveItemSelector:
    async def select_next_item(
        self,
        user_id: UUID,
        concept_id: UUID,
        strategy: SelectionStrategy = SelectionStrategy.ZONE_OF_PROXIMAL,
        exclude_item_ids: list[UUID] | None = None,
        count: int = 1
    ) -> list[ItemRecommendation]:
        """
        Select the next item(s) for a learner on a given concept.
        
        ZPD strategy: select items where predicted P(correct) is between 0.50 and 0.85
        (challenging but achievable -- Vygotsky's zone of proximal development).
        
        MAX_INFO strategy: select the item that maximises Fisher information
        at the learner's current estimated ability (IRT-optimal).
        """
        ...

    def fisher_information(self, ability: float, difficulty: float, discrimination: float) -> float:
        """I(theta) = a^2 * P(theta) * (1 - P(theta))"""
        p = probability_correct(ability, difficulty, discrimination)
        return discrimination ** 2 * p * (1 - p)
```

**Testing:**
- Unit: ZPD strategy -- learner at mastery 0.6, 10 items with difficulties ranging 0.1-1.0; verify selected items have predicted P(correct) between 0.50 and 0.85
- Unit: MAX_INFO strategy -- verify the item with maximum Fisher information at the learner's ability is selected
- Unit: Exclusion -- previously seen items excluded from selection
- Unit: Empty pool -- no items match criteria, verify graceful fallback (return closest available item)
- Integration: Full item selection loop -- create learner, concepts, items; simulate 20 adaptive item selections with response recording and mastery updates; verify mastery converges

### Definition of Done -- Phase 3
- [ ] Assessment items support all primary QTI interaction types (choice, text_entry, match, order, multiple_choice)
- [ ] Item responses persisted with timing data and response details
- [ ] BKT mastery update triggered on each item response
- [ ] IRT 2PL calibration produces valid difficulty/discrimination from synthetic response data
- [ ] Adaptive item selector implements ZPD and MAX_INFO strategies
- [ ] Item selection avoids recently shown items
- [ ] API endpoints: POST /items, POST /items/{id}/respond, GET /items/next (adaptive selection)
- [ ] 90%+ test coverage on assessment and item_selector modules

---

## Phase 4: Spaced Repetition and Review Scheduling

**Duration estimate:** 2-3 weeks

**Goal:** Implement FSRS-based spaced repetition review scheduling so that previously mastered concepts are periodically reviewed to prevent knowledge decay.

### Task 4.1: FSRS Algorithm Implementation

**What:** Implement the Free Spaced Repetition Scheduler (FSRS v6) algorithm for computing optimal review intervals based on individual forgetting curves.

**Design:**

```python
# backend/domain/review/fsrs.py

from dataclasses import dataclass
from datetime import datetime, timedelta
from enum import IntEnum
import math

class Rating(IntEnum):
    AGAIN = 1   # Complete blackout
    HARD = 2    # Significant difficulty
    GOOD = 3    # Correct with some effort
    EASY = 4    # Effortless recall

@dataclass
class ReviewCard:
    user_id: str
    concept_id: str
    difficulty: float = 0.3       # D: difficulty [0, 1]
    stability: float = 1.0        # S: stability in days
    state: str = "new"            # 'new', 'learning', 'review', 'relearning'
    due_at: datetime = None
    last_review_at: datetime = None
    review_count: int = 0
    lapse_count: int = 0

class FSRSScheduler:
    """FSRS v6 scheduler."""

    DECAY: float = -0.5
    FACTOR: float = 19 / 81       # 0.9 ^ (1/DECAY) - 1

    def __init__(self, desired_retention: float = 0.90, weights: list[float] | None = None):
        self.desired_retention = desired_retention
        self.w = weights or [
            0.40, 0.60, 2.40, 5.80,  # initial stability for each rating
            4.93, 0.94, 0.86, 0.01,
            1.49, 0.14, 0.94, 2.18,
            0.05, 0.34, 1.26, 0.29, 2.61
        ]

    def retrievability(self, stability: float, elapsed_days: float) -> float:
        """R(t, S) = (1 + FACTOR * t/S) ^ DECAY"""
        return (1 + self.FACTOR * elapsed_days / stability) ** self.DECAY

    def next_interval(self, stability: float) -> float:
        """Compute interval (days) to reach desired_retention."""
        return (stability / self.FACTOR) * (self.desired_retention ** (1 / self.DECAY) - 1)

    def review(self, card: ReviewCard, rating: Rating, review_time: datetime) -> ReviewCard:
        """Process a review and return updated card state."""
        ...
```

```sql
-- alembic/versions/006_review_schedule.sql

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
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, concept_id)
);

CREATE INDEX idx_review_due ON review_schedule (user_id, due_at);
```

**Testing:**
- Unit: Retrievability -- stability=10, elapsed=10 days, desired_retention=0.9: verify R is approximately 0.9
- Unit: `next_interval` -- stability=10, desired_retention=0.9: verify interval is approximately 10 days
- Unit: Review with GOOD rating -- new card, verify stability increases, state transitions from 'new' to 'learning' then 'review'
- Unit: Review with AGAIN rating -- review card, verify lapse_count increments, state transitions to 'relearning', stability decreases
- Unit: Full lifecycle -- simulate 30 reviews over 6 months with GOOD ratings, verify intervals grow progressively longer
- Integration: GET /api/v1/reviews/due?user_id=X returns cards where due_at <= now(), ordered by due_at ASC

### Task 4.2: Review Session Flow

**What:** Build the review session endpoint that presents due review items and processes review ratings, integrating with the mastery model.

**Design:**

```python
# backend/domain/review/service.py

from uuid import UUID
from datetime import datetime

class ReviewService:
    async def get_due_reviews(self, user_id: UUID, limit: int = 20) -> list[ReviewCard]: ...

    async def submit_review(self, user_id: UUID, concept_id: UUID, rating: Rating) -> ReviewResult:
        """Process a review rating: update FSRS card, update mastery model if lapsed."""
        ...

    async def create_review_card(self, user_id: UUID, concept_id: UUID) -> ReviewCard:
        """Create a review card when a concept reaches mastery threshold."""
        ...

@dataclass
class ReviewResult:
    card: ReviewCard
    next_due_at: datetime
    retrievability_before: float
    new_stability: float
    mastery_updated: bool
```

```python
# backend/api/v1/reviews.py

router = APIRouter()

@router.get("/due")
async def get_due_reviews(user_id: UUID, limit: int = 20) -> list[ReviewCardResponse]: ...

@router.post("/{concept_id}/rate")
async def submit_review_rating(concept_id: UUID, payload: ReviewRatingRequest) -> ReviewResultResponse: ...
```

**Testing:**
- Unit: Review card auto-creation -- when mastery crosses proficiency threshold, verify review card is created with state='new'
- Unit: Submit AGAIN rating -- verify mastery status regresses from 'mastered' to 'relearning'
- Integration: Full review session -- get due reviews, submit ratings for each, verify due dates updated and no cards remain immediately due
- Unit: No due reviews -- user with no cards due returns empty list

### Definition of Done -- Phase 4
- [ ] FSRS v6 algorithm produces correct stability/difficulty updates for all 4 ratings
- [ ] Retrievability calculation matches expected values for known parameters
- [ ] Review cards auto-created when concepts reach mastery threshold
- [ ] Due review query returns cards ordered by urgency
- [ ] Review submission updates FSRS state and triggers mastery regression on lapses
- [ ] Celery task sends daily review reminders for users with due cards
- [ ] 95%+ test coverage on FSRS module (correctness-critical algorithm)

---

## Phase 5: Adaptive Learning Paths and Real-Time Adaptation

**Duration estimate:** 3-4 weeks

**Goal:** Implement the adaptive path generation engine that creates personalised concept sequences for each learner, and the real-time session-level adaptation that adjusts difficulty and content selection within a learning session.

### Task 5.1: Learning Path Generator

**What:** Build the algorithm that generates an ordered sequence of concepts for a learner in a course, based on their current mastery state, the knowledge graph prerequisites, and the course's concept list.

**Design:**

```python
# backend/domain/adaptation/path_generator.py

from uuid import UUID
from dataclasses import dataclass

@dataclass
class PathStep:
    concept_id: UUID
    order: int
    status: str             # 'pending', 'in_progress', 'completed', 'skipped'
    reason: str             # 'diagnostic_gap', 'prerequisite_unmet', 'next_in_sequence', 'review_needed'
    estimated_minutes: int | None = None

class LearningPathGenerator:
    async def generate_path(self, user_id: UUID, course_id: UUID) -> list[PathStep]:
        """
        Generate a personalised learning path:
        1. Topological sort of course concepts using prerequisite graph
        2. Prune concepts already mastered
        3. Inject prerequisite remediation steps for concepts with unmet prerequisites
        4. Order by prerequisite depth (shallowest prerequisites first)
        5. Store path in learning_paths table
        """
        ...

    async def regenerate_path(self, user_id: UUID, course_id: UUID) -> list[PathStep]:
        """Regenerate path after significant mastery changes."""
        ...

    async def get_next_step(self, user_id: UUID, course_id: UUID) -> PathStep | None:
        """Get the next uncompleted step in the learner's path."""
        ...

    async def complete_step(self, user_id: UUID, course_id: UUID, concept_id: UUID) -> PathStep:
        """Mark a step as completed and potentially advance the path."""
        ...
```

```sql
-- alembic/versions/007_learning_paths.sql

CREATE TABLE learning_paths (
    user_id         UUID NOT NULL,
    course_id       UUID NOT NULL,
    steps           JSONB NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, course_id)
);
```

**Testing:**
- Unit: Topological sort -- concepts A(no prereqs), B(requires A), C(requires A,B), D(requires C): verify order A, B, C, D
- Unit: Mastery pruning -- learner has mastered A and B, path for course {A,B,C,D} returns only C, D
- Unit: Prerequisite injection -- course contains D but not its prerequisite C; verify C is injected as a remediation step
- Unit: Path regeneration -- learner masters concept mid-path, regenerated path removes it and reorders remaining
- Integration: Enroll learner in course, generate path, verify GET /api/v1/paths/{course_id}/next returns first step; complete step, verify next step advances

### Task 5.2: Learning Session Manager

**What:** Implement learning session lifecycle management -- starting sessions, tracking per-session metrics, managing the real-time adaptive loop (select item -> present -> record response -> update mastery -> select next item).

**Design:**

```python
# backend/domain/adaptation/session_manager.py

from uuid import UUID
from dataclasses import dataclass
from datetime import datetime

@dataclass
class LearningSession:
    id: UUID
    user_id: UUID
    course_id: UUID | None
    started_at: datetime
    ended_at: datetime | None
    summary: dict

class SessionManager:
    async def start_session(self, user_id: UUID, course_id: UUID | None = None) -> LearningSession: ...

    async def get_next_activity(self, session_id: UUID) -> Activity:
        """
        Determine the next activity for the learner in the current session:
        1. Check if there are due review cards -> present review
        2. Get next concept from learning path
        3. Select adaptive item for that concept
        4. Return activity (item presentation or content recommendation)
        """
        ...

    async def record_response(self, session_id: UUID, item_id: UUID, response_data: dict, time_spent_ms: int) -> ResponseResult:
        """
        Record response and trigger all downstream updates:
        1. Score the response
        2. Update BKT mastery
        3. Update FSRS if applicable
        4. Log item_response
        5. Check for concept mastery threshold crossing
        6. Compute engagement signals
        """
        ...

    async def end_session(self, session_id: UUID) -> LearningSession:
        """End session, compute summary statistics, persist."""
        ...

@dataclass
class Activity:
    type: str               # 'assessment', 'content', 'review'
    item_id: UUID | None
    content_id: UUID | None
    concept_id: UUID
    concept_name: str
    predicted_difficulty: float

@dataclass
class ResponseResult:
    is_correct: bool
    score: float
    mastery_before: float
    mastery_after: float
    status_changed: bool
    new_status: str | None
    next_activity: Activity
```

**Testing:**
- Unit: Start session, verify session record created with started_at
- Unit: `get_next_activity` with due reviews -- verify review items presented before new content
- Unit: `record_response` -- correct response, verify mastery increases; verify item_response persisted; verify next_activity returned
- Unit: Concept mastery crossing threshold mid-session -- verify status changes and review card created
- Unit: End session -- verify summary computed (duration, items_attempted, items_correct, engagement_score)
- Integration: Full session loop -- start session, complete 15 adaptive items, end session; verify all mastery updates, session summary, and activity log entries

### Task 5.3: Content Item Management

**What:** Create the content items table and basic content delivery capability, mapping content to concepts for remediation delivery.

**Design:**

```sql
-- alembic/versions/008_content_items.sql

CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    content_type    VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    concept_ids     UUID[] NOT NULL DEFAULT '{}',
    difficulty      NUMERIC(3,2),
    is_ai_generated BOOLEAN NOT NULL DEFAULT false,
    content_data    JSONB NOT NULL,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_content_tenant ON content_items (tenant_id);
CREATE INDEX idx_content_type ON content_items (content_type);
CREATE INDEX idx_content_concepts ON content_items USING GIN (concept_ids);
```

**Testing:**
- Unit: Create video content item with duration, captions, and LOM metadata in content_data JSONB
- Unit: Query content by concept_id, verify GIN index returns matching items
- Integration: Session manager delivers content item as remediation when learner fails items on a concept

### Definition of Done -- Phase 5
- [ ] Learning path generator produces correct topological ordering respecting prerequisites
- [ ] Mastered concepts are pruned from paths
- [ ] Missing prerequisite concepts are injected as remediation steps
- [ ] Session manager runs a complete adaptive loop: start -> select -> present -> respond -> update -> select -> ... -> end
- [ ] Session summary statistics computed and persisted on session end
- [ ] Content items mapped to concepts and delivered as remediation
- [ ] API endpoints: POST /sessions, GET /sessions/{id}/next, POST /sessions/{id}/respond, POST /sessions/{id}/end

---

## Phase 6: Analytics, Risk Prediction, and Instructor Dashboard

**Duration estimate:** 3-4 weeks

**Goal:** Build the activity logging infrastructure (embedded xAPI LRS), the at-risk prediction model, and the instructor-facing dashboard API with per-student mastery views, cohort analytics, and alert management.

### Task 6.1: Activity Log and Embedded xAPI LRS

**What:** Implement the partitioned activity log table that stores xAPI-compatible statements for every learning event, serving as an embedded Learning Record Store.

**Design:**

```sql
-- alembic/versions/009_activity_log.sql

CREATE TABLE activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    actor_id        UUID NOT NULL REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,
    object_type     VARCHAR(100) NOT NULL,
    object_id       UUID NOT NULL,
    statement       JSONB NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_activity_actor ON activity_log (actor_id, occurred_at);
CREATE INDEX idx_activity_action ON activity_log (action, occurred_at);
CREATE INDEX idx_activity_object ON activity_log (object_type, object_id);
```

```python
# backend/integrations/xapi/statement_builder.py

from uuid import UUID

class XAPIStatementBuilder:
    def build_answered_statement(self, actor_id: UUID, item_id: UUID, is_correct: bool, score: float, duration_ms: int) -> dict:
        """Build an xAPI statement for an item response."""
        return {
            "actor": {"objectType": "Agent", "account": {"homePage": "https://alp.example.com", "name": str(actor_id)}},
            "verb": {"id": "http://adlnet.gov/expapi/verbs/answered", "display": {"en-US": "answered"}},
            "object": {"objectType": "Activity", "id": f"https://alp.example.com/items/{item_id}"},
            "result": {"success": is_correct, "score": {"scaled": score}, "duration": f"PT{duration_ms/1000:.1f}S"},
            "timestamp": datetime.utcnow().isoformat() + "Z"
        }

    def build_completed_statement(self, actor_id: UUID, concept_id: UUID, mastery_level: float) -> dict: ...
    def build_progressed_statement(self, actor_id: UUID, course_id: UUID, progress: float) -> dict: ...

# backend/integrations/xapi/lrs.py

class EmbeddedLRS:
    async def store_statement(self, statement: dict) -> UUID: ...
    async def query_statements(self, actor_id: UUID | None, verb_id: str | None, since: datetime | None, until: datetime | None, limit: int = 100) -> list[dict]: ...
    async def void_statement(self, statement_id: UUID) -> None: ...
```

**Testing:**
- Unit: Build answered statement, verify xAPI JSON structure matches spec (actor, verb, object, result, timestamp)
- Unit: Build completed statement with mastery score
- Integration: Store 100 statements, query by actor_id, verify chronological ordering; query by verb_id, verify filter works
- Integration: Partition creation -- verify activity_log partitions are created for current and next month

### Task 6.2: At-Risk Prediction Model

**What:** Build a gradient-boosted classifier that scores each learner's risk of falling behind, based on engagement signals, mastery trajectory, and session patterns.

**Design:**

```python
# backend/ai/risk_prediction/model.py

from dataclasses import dataclass
from uuid import UUID

@dataclass
class RiskFactors:
    session_frequency_7d: float       # sessions per week (recent)
    session_frequency_trend: float    # change vs prior 2 weeks
    avg_mastery_change_7d: float      # average mastery delta over last 7 days
    items_attempted_7d: int
    accuracy_7d: float                # correct / attempted ratio
    time_on_task_7d_minutes: float
    concepts_behind_schedule: int     # concepts where path step is overdue
    lapse_count_7d: int               # FSRS lapses in last 7 days
    days_since_last_session: int

@dataclass
class RiskPrediction:
    user_id: UUID
    course_id: UUID
    risk_score: float                 # 0.0 (low risk) to 1.0 (high risk)
    risk_factors: dict                # { factor_name: contribution_score }
    recommended_interventions: list[str]

class RiskPredictor:
    async def extract_features(self, user_id: UUID, course_id: UUID) -> RiskFactors: ...

    async def predict(self, user_id: UUID, course_id: UUID) -> RiskPrediction: ...

    async def batch_predict(self, course_id: UUID) -> list[RiskPrediction]:
        """Score all enrolled learners in a course."""
        ...

    async def train(self, training_data: list[tuple[RiskFactors, bool]]) -> None:
        """Train/retrain the risk model from labelled outcomes."""
        ...
```

```sql
-- alembic/versions/010_risk_predictions.sql

CREATE TABLE risk_predictions (
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    risk_score      NUMERIC(3,2) NOT NULL,
    details         JSONB NOT NULL,
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    alert_sent      BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (user_id, course_id)
);

CREATE INDEX idx_risk_high ON risk_predictions (risk_score DESC) WHERE risk_score > 0.70;
```

**Testing:**
- Unit: Feature extraction -- learner with 5 sessions in 7 days, all correct, verify low risk factors
- Unit: Feature extraction -- learner with 0 sessions in 7 days, declining mastery, verify high risk factors
- Unit: Prediction -- high-risk features produce score > 0.7; low-risk features produce score < 0.3
- Unit: Recommended interventions -- risk_score > 0.8 includes 'teacher_alert'; risk_score > 0.5 includes 'difficulty_adjustment'
- Integration: Batch prediction -- course with 30 learners, verify predictions generated for all; verify Celery task triggers nightly

### Task 6.3: Instructor Dashboard API

**What:** Build the API endpoints that power the instructor dashboard: per-student mastery grids, cohort-level analytics, at-risk learner lists, and alert management.

**Design:**

```python
# backend/api/v1/instructor.py

from fastapi import APIRouter
from uuid import UUID

router = APIRouter()

@router.get("/{course_id}/mastery-grid")
async def get_mastery_grid(course_id: UUID) -> MasteryGridResponse:
    """
    Returns a matrix of learner x concept mastery levels for all enrolled learners.
    Response shape: { learners: [{id, name, concepts: [{concept_id, mastery_level, status}]}] }
    """
    ...

@router.get("/{course_id}/at-risk")
async def get_at_risk_learners(course_id: UUID, threshold: float = 0.70) -> list[AtRiskLearnerResponse]:
    """List learners with risk_score above threshold, sorted by risk_score descending."""
    ...

@router.get("/{course_id}/concept-analytics")
async def get_concept_analytics(course_id: UUID) -> list[ConceptAnalyticsResponse]:
    """
    Per-concept analytics: avg mastery, % mastered, avg time-on-task, common error patterns.
    Identifies bottleneck concepts (high dependent count, low avg mastery).
    """
    ...

@router.post("/{course_id}/alerts/{user_id}/acknowledge")
async def acknowledge_alert(course_id: UUID, user_id: UUID) -> None:
    """Instructor acknowledges an at-risk alert."""
    ...

@router.get("/{course_id}/engagement")
async def get_engagement_summary(course_id: UUID, period_days: int = 7) -> EngagementSummaryResponse:
    """
    Cohort engagement: avg sessions/week, avg time-on-task, active vs inactive learners.
    """
    ...
```

**Testing:**
- Unit: Mastery grid -- course with 5 learners and 10 concepts, verify 5x10 matrix returned with correct mastery values
- Unit: At-risk list -- 2 learners above threshold, 3 below, verify only 2 returned sorted by risk_score desc
- Unit: Concept analytics -- concept with 20 learners, avg mastery 0.45, verify returned with 'bottleneck' flag
- Integration: Acknowledge alert -- verify alert_sent updated, risk prediction not regenerated until next batch run
- Integration: Engagement summary -- 10 learners with varying session counts, verify correct averages

### Definition of Done -- Phase 6
- [ ] Activity log stores xAPI-compatible statements in partitioned table
- [ ] xAPI query API supports filtering by actor, verb, time range
- [ ] Risk prediction model scores all enrolled learners nightly via Celery
- [ ] Instructor mastery grid API returns correct learner x concept matrix
- [ ] At-risk learner list sorted by risk score with threshold filtering
- [ ] Concept analytics identify bottleneck concepts
- [ ] Alert acknowledgment flow works end-to-end
- [ ] API endpoints documented in OpenAPI spec

---

## Phase 7: AI Content Generation and Socratic Tutoring

**Duration estimate:** 3-4 weeks

**Goal:** Implement LLM-based on-demand micro-content generation for knowledge gaps and a Socratic tutoring chat companion that guides learners through problems without giving direct answers.

### Task 7.1: Micro-Content Generator

**What:** Build an LLM-powered service that generates worked examples, practice items, and explanations on demand when the adaptive engine identifies a knowledge gap with insufficient authored content.

**Design:**

```python
# backend/ai/content_generation/generator.py

from uuid import UUID
from dataclasses import dataclass
from enum import Enum

class GenerationType(str, Enum):
    WORKED_EXAMPLE = "worked_example"
    PRACTICE_ITEM = "practice_item"
    EXPLANATION = "explanation"
    HINT = "hint"

@dataclass
class GeneratedContent:
    id: UUID
    generation_type: GenerationType
    concept_id: UUID
    content_html: str
    quality_score: float | None     # automated quality check score
    model_id: str                   # which LLM model was used
    prompt_used: str

class ContentGenerator:
    async def generate(
        self,
        concept_id: UUID,
        generation_type: GenerationType,
        learner_context: dict | None = None,
        difficulty_target: float = 0.5
    ) -> GeneratedContent:
        """
        Generate micro-content for a concept.
        
        learner_context includes: current mastery level, recent error patterns,
        preferred content modality, language.
        """
        ...

    async def validate_generated_item(self, content: GeneratedContent) -> float:
        """
        Automated quality validation:
        - Factual accuracy check (LLM-as-judge)
        - Difficulty alignment check
        - Accessibility check (alt text, reading level)
        Returns quality_score 0.0-1.0.
        """
        ...

    async def record_feedback(self, generation_id: UUID, was_helpful: bool) -> None:
        """Record learner feedback on generated content."""
        ...
```

**Testing:**
- Unit: Generate worked example for "equivalent fractions" concept, verify HTML output contains step-by-step structure
- Unit: Generate practice item, verify response_schema is valid for automated scoring
- Unit: Quality validation -- well-formed content scores > 0.7; gibberish content scores < 0.3
- Unit: Difficulty targeting -- generated item at difficulty_target=0.8 is harder than at difficulty_target=0.3 (validated by LLM judge)
- Integration: Gap detection triggers generation -- learner fails 3 items on concept with 0 content items, verify generator invoked and content delivered
- Integration: Feedback recording -- learner marks generated content as helpful/unhelpful, verify persisted for model fine-tuning

### Task 7.2: Socratic Tutoring Chat

**What:** Build an AI tutoring chat interface that uses Socratic questioning to guide learners through problems rather than providing direct answers. Includes safety guardrails and session context awareness.

**Design:**

```python
# backend/ai/tutoring/socratic_tutor.py

from uuid import UUID
from dataclasses import dataclass

@dataclass
class TutorMessage:
    role: str           # 'tutor', 'learner'
    content: str
    concept_id: UUID | None
    item_id: UUID | None

@dataclass
class TutoringSession:
    id: UUID
    user_id: UUID
    messages: list[TutorMessage]
    current_concept_id: UUID | None
    current_item_id: UUID | None

class SocraticTutor:
    SYSTEM_PROMPT = """You are a Socratic tutor for an adaptive learning platform. 
    Your role is to help learners understand concepts by asking guiding questions, 
    never giving direct answers. Use the learner's current mastery level and recent 
    errors to calibrate your questions. Keep responses concise (2-3 sentences). 
    Never solve the problem for the learner. If the learner is frustrated, 
    acknowledge their effort and simplify your question."""

    async def respond(
        self,
        session: TutoringSession,
        learner_message: str,
        learner_mastery: float,
        current_item_context: dict | None = None
    ) -> TutorMessage:
        """Generate a Socratic response based on conversation history and learner context."""
        ...

    async def detect_answer_request(self, message: str) -> bool:
        """Detect if the learner is asking for the direct answer."""
        ...

    async def generate_hint(self, item_id: UUID, hint_level: int) -> str:
        """Generate a contextual hint at the specified scaffold level."""
        ...
```

```python
# backend/api/v1/tutor.py

router = APIRouter()

@router.post("/sessions/{session_id}/chat")
async def send_tutor_message(session_id: UUID, payload: TutorChatRequest) -> TutorChatResponse:
    """Send a message to the Socratic tutor and receive a response."""
    ...
```

**Testing:**
- Unit: Learner asks "what's the answer?" -- tutor detects answer request, responds with guiding question instead
- Unit: Learner expresses frustration ("I don't get this") -- tutor acknowledges effort, simplifies approach
- Unit: Tutor calibrates to mastery level -- low mastery gets simpler questions; high mastery gets deeper probing
- Unit: Safety guardrail -- off-topic or inappropriate input receives redirection to learning content
- Integration: Full chat session -- 10 message exchange, verify conversation stays on-topic and progresses toward understanding
- Unit: Response length -- verify tutor messages are under 500 characters (concise)

### Definition of Done -- Phase 7
- [ ] Content generator produces worked examples, practice items, and explanations for any concept
- [ ] Generated items pass automated quality validation (score > 0.7)
- [ ] Gap-triggered generation: when no authored content exists for a failed concept, generated content is delivered
- [ ] Socratic tutor maintains conversation context across messages
- [ ] Tutor never provides direct answers; always uses guiding questions
- [ ] Learner feedback on generated content is recorded
- [ ] Safety guardrails prevent off-topic, inappropriate, or answer-giving responses

---

## Phase 8: Affective Detection and Cross-Subject Transfer

**Duration estimate:** 3-4 weeks

**Goal:** Implement affective state detection from interaction signals (frustration, boredom, disengagement) with configurable intervention triggers, and cross-subject mastery transfer modelling.

### Task 8.1: Affective State Detection

**What:** Build a classifier that infers learner emotional state from behavioural signals captured during learning sessions, and triggers appropriate interventions.

**Design:**

```python
# backend/ai/affective_detection/detector.py

from dataclasses import dataclass
from enum import Enum

class AffectiveState(str, Enum):
    ENGAGED = "engaged"
    FLOW = "flow"
    CONFUSED = "confused"
    FRUSTRATED = "frustrated"
    BORED = "bored"

@dataclass
class AffectiveSignals:
    response_latency_ms: int          # time to respond
    response_latency_trend: float     # increasing = slowing down
    error_streak: int                 # consecutive incorrect responses
    rapid_guessing: bool              # response < 3 seconds
    rapid_guess_streak: int
    session_duration_minutes: float
    hint_request_rate: float          # hints per item
    answer_changes: int               # changed answer before submitting
    idle_periods: int                 # periods > 60s with no interaction

@dataclass
class AffectiveDetection:
    state: AffectiveState
    confidence: float
    signals: dict
    intervention: str | None          # 'difficulty_decrease', 'encouragement', 'break_suggestion', 'teacher_alert'

class AffectiveDetector:
    async def detect(self, signals: AffectiveSignals) -> AffectiveDetection:
        """Classify affective state from behavioural signals."""
        ...

    async def should_intervene(self, detection: AffectiveDetection, session_context: dict) -> bool:
        """Determine if an intervention should be triggered (avoid over-triggering)."""
        ...

class InterventionEngine:
    async def apply_intervention(self, user_id: UUID, session_id: UUID, intervention_type: str) -> InterventionResult:
        """
        Apply an intervention:
        - difficulty_decrease: reduce target difficulty by 0.1 for next 3 items
        - encouragement: inject encouraging message into session
        - break_suggestion: suggest a 5-minute break
        - teacher_alert: send notification to instructor
        - content_switch: switch from assessment to content delivery
        """
        ...
```

**Testing:**
- Unit: Error streak >= 5 + increasing latency -> FRUSTRATED with confidence > 0.7
- Unit: Rapid guessing (< 3s) for 3+ items -> BORED with confidence > 0.6
- Unit: Consistent correct answers at moderate pace -> ENGAGED
- Unit: Intervention throttling -- no more than 1 intervention per 10-minute window
- Unit: Teacher alert -- FRUSTRATED with confidence > 0.8 triggers teacher notification
- Integration: Simulate a session with declining performance, verify affective state transitions from ENGAGED to CONFUSED to FRUSTRATED, verify intervention triggered

### Task 8.2: Cross-Subject Transfer Modelling

**What:** Build the AI pipeline that detects when mastery in one subject domain predicts readiness in another, creating cross-subject transfer edges in the knowledge graph.

**Design:**

```python
# backend/ai/graph_inference/transfer_detector.py

from uuid import UUID
from dataclasses import dataclass

@dataclass
class TransferLink:
    source_concept_id: UUID
    target_concept_id: UUID
    source_subject: str
    target_subject: str
    strength: float         # correlation strength
    confidence: float       # statistical confidence
    evidence_count: int     # number of learners in the sample
    transfer_type: str      # 'readiness_signal', 'skill_overlap', 'cognitive_prerequisite'

class TransferDetector:
    async def detect_transfers(self, tenant_id: UUID, min_evidence: int = 100, min_correlation: float = 0.3) -> list[TransferLink]:
        """
        Analyse cross-subject mastery correlations across the learner population.
        
        For each pair of concepts in different subjects, compute the correlation between
        mastery levels across all learners who have engaged with both. Pairs with
        statistically significant positive correlation above min_correlation become
        candidate transfer links.
        """
        ...

    async def apply_transfers(self, transfers: list[TransferLink]) -> int:
        """Write validated transfer links as 'transfer' edges in concept_edges table."""
        ...
```

**Testing:**
- Unit: Synthetic data -- 200 learners, fraction mastery perfectly correlates with ratio mastery, verify transfer detected with strength > 0.8
- Unit: No spurious transfers -- uncorrelated concepts produce no transfer links
- Unit: Minimum evidence threshold -- correlations from < 100 learners are excluded
- Integration: Transfer edges appear in knowledge graph; `get_ready_concepts` considers transfer links when recommending next concepts

### Definition of Done -- Phase 8
- [ ] Affective detector classifies 5 states from behavioural signals with >70% accuracy on test set
- [ ] Intervention engine applies difficulty decrease, encouragement, break suggestion, and teacher alert
- [ ] Intervention throttling prevents over-triggering
- [ ] Cross-subject transfer detection finds statistically significant correlations
- [ ] Transfer links persisted as graph edges with confidence metadata
- [ ] Adaptive path generator considers transfer links in recommendations

---

## Phase 9: LMS Integration (LTI 1.3, OneRoster, SCORM)

**Duration estimate:** 4-5 weeks

**Goal:** Implement the three critical integration standards: LTI 1.3 for LMS launch and grade passback, OneRoster 1.2 for roster sync, and SCORM import/export for legacy content compatibility.

### Task 9.1: LTI 1.3 Provider Implementation

**What:** Implement the LTI 1.3 tool provider (our platform is the tool launched from an LMS), including OIDC login initiation, resource link launch, deep linking, and Assignment and Grade Services (AGS) for grade passback.

**Design:**

```python
# backend/integrations/lti/provider.py

from uuid import UUID
from dataclasses import dataclass

@dataclass
class LTIRegistration:
    id: UUID
    tenant_id: UUID
    issuer: str
    client_id: str
    deployment_id: str | None
    auth_login_url: str
    auth_token_url: str
    jwks_url: str
    platform_name: str

@dataclass
class LTILaunch:
    registration_id: UUID
    user_id: UUID
    course_id: UUID | None
    resource_link_id: str | None
    claims: dict

class LTIProvider:
    async def handle_oidc_login(self, request_params: dict) -> str:
        """Handle OIDC login initiation, return redirect URL with auth request."""
        ...

    async def handle_launch(self, id_token: str) -> LTILaunch:
        """
        Validate JWT id_token, extract claims, provision user if needed,
        map to course/resource, return launch context.
        """
        ...

    async def submit_grade(self, launch_id: UUID, user_id: UUID, score: float, max_score: float) -> bool:
        """Submit grade back to LMS via AGS lineitem endpoint."""
        ...

    async def handle_deep_link(self, request: dict) -> dict:
        """Handle deep linking request, return content items for LMS to embed."""
        ...
```

```python
# backend/api/v1/lti.py

router = APIRouter()

@router.get("/login")
async def lti_oidc_login(iss: str, login_hint: str, target_link_uri: str, lti_message_hint: str | None = None):
    """OIDC login initiation endpoint."""
    ...

@router.post("/launch")
async def lti_launch(request: Request):
    """LTI 1.3 resource link launch endpoint."""
    ...

@router.post("/deep-link")
async def lti_deep_link(request: Request):
    """LTI 1.3 deep linking response endpoint."""
    ...

@router.post("/grade-passback")
async def grade_passback(launch_id: UUID, payload: GradeSubmission):
    """Manual grade submission trigger."""
    ...
```

**Testing:**
- Unit: OIDC login -- valid parameters produce correct redirect URL with nonce, state, and scope
- Unit: JWT validation -- valid LTI 1.3 JWT with correct issuer, audience, and nonce passes; expired JWT fails; wrong issuer fails
- Unit: User provisioning -- LTI launch with unknown user creates user record linked to LTI identity
- Unit: Grade passback -- construct AGS score submission, verify correct HTTP request to LMS lineitem endpoint
- Integration: Full LTI launch flow with Canvas test instance (or mock): OIDC login -> JWT exchange -> user provisioned -> adaptive session started
- Integration: Deep linking -- return list of available courses/concepts for LMS to embed

### Task 9.2: OneRoster 1.2 Roster Sync

**What:** Implement OneRoster 1.2 REST client for pulling roster data (orgs, users, courses, classes, enrollments) from a district SIS and syncing to the platform's user and enrollment tables.

**Design:**

```python
# backend/integrations/oneroster/client.py

from dataclasses import dataclass

@dataclass
class OneRosterConfig:
    base_url: str
    client_id: str
    client_secret: str
    sync_schedule: str          # 'daily_2am', 'hourly', 'manual'
    last_sync_at: datetime | None

class OneRosterClient:
    async def authenticate(self) -> str:
        """OAuth 2.0 client credentials flow, return access token."""
        ...

    async def get_orgs(self) -> list[dict]: ...
    async def get_users(self, role: str | None = None) -> list[dict]: ...
    async def get_courses(self) -> list[dict]: ...
    async def get_classes(self) -> list[dict]: ...
    async def get_enrollments(self) -> list[dict]: ...

class OneRosterSyncService:
    async def full_sync(self, tenant_id: UUID) -> SyncResult:
        """Pull all roster data and upsert into local tables."""
        ...

    async def delta_sync(self, tenant_id: UUID, since: datetime) -> SyncResult:
        """Pull only changes since last sync using OneRoster delta endpoints."""
        ...

@dataclass
class SyncResult:
    users_created: int
    users_updated: int
    enrollments_created: int
    enrollments_removed: int
    errors: list[str]
```

**Testing:**
- Unit: Parse OneRoster user JSON, map to platform User model correctly (external_id, display_name, role, email)
- Unit: Parse OneRoster enrollment JSON, map to platform Enrollment model
- Unit: Delta sync -- only changed records since last_sync_at are processed
- Integration: Full sync with mock OneRoster server -- 500 users, 20 courses, 2000 enrollments, verify all persisted; re-sync with 5 changes, verify only 5 updates
- Unit: Error handling -- invalid user record logged but does not block sync of remaining records

### Task 9.3: SCORM Import/Export

**What:** Implement SCORM 1.2 and SCORM 2004 content package import (unzipping, manifest parsing, content registration) and export of adaptive module progress as SCORM-compatible data.

**Design:**

```python
# backend/integrations/scorm/importer.py

from uuid import UUID
from dataclasses import dataclass

@dataclass
class SCORMPackage:
    id: UUID
    title: str
    version: str          # '1.2' or '2004'
    manifest: dict        # parsed imsmanifest.xml
    items: list[dict]     # SCOs and assets

class SCORMImporter:
    async def import_package(self, tenant_id: UUID, zip_file: bytes) -> SCORMPackage:
        """
        Import a SCORM zip package:
        1. Unzip to temp directory
        2. Parse imsmanifest.xml
        3. Register SCOs as content_items
        4. Store assets in object storage
        5. Map SCOs to concepts if metadata allows
        """
        ...

class SCORMExporter:
    async def export_progress(self, user_id: UUID, course_id: UUID) -> dict:
        """Export learner progress as SCORM-compatible cmi data model."""
        ...
```

**Testing:**
- Unit: Parse imsmanifest.xml from a valid SCORM 1.2 package, verify title, SCO count, and resource paths extracted
- Unit: Parse SCORM 2004 manifest with sequencing rules
- Unit: Export progress -- learner with 60% mastery exports as cmi.core.score.raw=60 (SCORM 1.2 format)
- Integration: Import SCORM zip, verify content_items created, assets stored in object storage

### Definition of Done -- Phase 9
- [ ] LTI 1.3 OIDC login and resource link launch work end-to-end
- [ ] LTI user provisioning creates platform users from LTI claims
- [ ] Grade passback submits scores to LMS via AGS
- [ ] Deep linking returns course/concept selection for LMS embedding
- [ ] OneRoster full and delta sync import users, courses, and enrollments
- [ ] SCORM 1.2 and 2004 package import parses manifests and registers content
- [ ] All integration endpoints documented in OpenAPI spec
- [ ] Integration tests pass against mock LMS, OneRoster, and SCORM fixtures

---

## Phase 10: Instructor and Admin Tooling

**Duration estimate:** 3-4 weeks

**Goal:** Build the instructor-facing frontend dashboard and the tenant admin panel for managing concepts, content, courses, and platform configuration.

### Task 10.1: Instructor Dashboard Frontend

**What:** Build the React-based instructor dashboard with mastery grid visualisation, at-risk learner alerts, concept analytics, and course management.

**Design:**

```typescript
// frontend/src/instructor/types.ts

interface MasteryCell {
    concept_id: string;
    mastery_level: number;    // 0.0-1.0
    status: 'not_started' | 'in_progress' | 'approaching' | 'proficient' | 'mastered';
}

interface LearnerMasteryRow {
    user_id: string;
    display_name: string;
    risk_score: number | null;
    concepts: MasteryCell[];
}

interface MasteryGridProps {
    courseId: string;
    learners: LearnerMasteryRow[];
    concepts: { id: string; name: string; code: string }[];
    onLearnerClick: (userId: string) => void;
    onConceptClick: (conceptId: string) => void;
}

// Key components:
// - MasteryGrid: heatmap of learner x concept mastery
// - AtRiskPanel: sorted list of at-risk learners with risk factors
// - ConceptAnalytics: per-concept performance charts (avg mastery, time-on-task)
// - CourseEngagement: session frequency, active learner count, completion rate
// - AlertManager: acknowledge/dismiss at-risk alerts
```

**Testing:**
- Unit (React Testing Library): MasteryGrid renders correct number of rows and columns; cells have correct colour coding (red < 0.4, yellow 0.4-0.8, green > 0.8)
- Unit: AtRiskPanel sorts learners by risk_score descending; shows risk factors for each learner
- Unit: ConceptAnalytics displays bar chart of average mastery per concept
- E2E (Playwright): Load instructor dashboard, verify mastery grid renders, click on a learner, verify detail panel opens
- Accessibility: All dashboard components pass axe-core automated accessibility checks (WCAG 2.2 AA)

### Task 10.2: Knowledge Graph Editor

**What:** Build a visual editor for instructors to create, edit, and connect concepts in the knowledge graph, define prerequisite relationships, and align concepts to standards.

**Design:**

```typescript
// frontend/src/instructor/KnowledgeGraphEditor.tsx

interface GraphEditorProps {
    tenantId: string;
    subjectFilter: string | null;
    onConceptCreate: (concept: ConceptCreate) -> void;
    onEdgeCreate: (source: string, target: string, edgeType: string) -> void;
    onEdgeDelete: (source: string, target: string) -> void;
}

// Visual: interactive node-link diagram using react-flow or d3-force
// Nodes: concepts (colour-coded by subject)
// Edges: prerequisite (solid arrow), corequisite (dashed), transfer (dotted, cross-colour)
// Interactions: drag to reposition, click to edit, drag between nodes to create edge
// Validation: cycle detection runs on edge creation, warns instructor if cycle would be introduced
```

**Testing:**
- Unit: Create concept node, verify API call and node appears in graph
- Unit: Create prerequisite edge, verify directed arrow appears
- Unit: Attempt to create cycle -- verify warning dialog shown and edge not created
- E2E: Create 5 concepts, connect them with prerequisites, verify graph layout renders correctly

### Task 10.3: Tenant Admin Panel

**What:** Build the admin panel for tenant-level configuration: user management, integration setup, compliance settings, and feature toggles.

**Design:**

```typescript
// frontend/src/admin/TenantSettings.tsx

interface TenantConfig {
    timezone: string;
    locale: string;
    compliance: { ferpa: boolean; coppa: boolean; gdpr: boolean };
    proficiency_threshold: number;
    branding: { logo_url: string; primary_color: string };
    features: {
        ai_tutor: boolean;
        spaced_repetition: boolean;
        affective_detection: boolean;
        content_generation: boolean;
    };
}

// Pages:
// - TenantSettings: edit config JSONB fields
// - UserManagement: list/create/deactivate users, assign roles, manage consent records
// - IntegrationSetup: configure LTI registrations, OneRoster connections, SSO
// - ComplianceDashboard: consent status summary, data retention policy, export/delete user data
```

**Testing:**
- Unit: Update proficiency threshold, verify API call and config JSONB updated
- Unit: Toggle AI features, verify config saved
- E2E: Create a user, assign instructor role, verify user appears in user list with correct role
- Unit: COPPA compliance view -- list users under 13 without parental consent, verify count matches

### Definition of Done -- Phase 10
- [ ] Instructor dashboard renders mastery grid, at-risk alerts, and concept analytics
- [ ] Knowledge graph editor supports create/edit/delete for concepts and edges with cycle detection
- [ ] Tenant admin panel manages users, integrations, compliance, and feature toggles
- [ ] All instructor/admin pages pass WCAG 2.2 AA accessibility checks
- [ ] Responsive design works on tablet (1024px) and desktop (1440px+)
- [ ] Frontend test coverage > 80% (unit + integration)

---

## Phase 11: Accessibility, Localisation, and Compliance Hardening

**Duration estimate:** 2-3 weeks

**Goal:** Achieve WCAG 2.2 AA conformance across all learner-facing interfaces, implement the multi-language localisation framework, and harden FERPA/COPPA/GDPR compliance mechanisms.

### Task 11.1: WCAG 2.2 AA Conformance

**What:** Audit and remediate all frontend components for WCAG 2.2 AA conformance, including keyboard navigation, screen reader compatibility, colour contrast, focus management, and ARIA attributes.

**Design:**

```typescript
// frontend/src/shared/accessibility/index.ts

// Accessibility utilities used across all components:
// - useFocusTrap: trap focus within modal dialogs
// - useAnnounce: ARIA live region announcements for dynamic content
// - useReducedMotion: respect prefers-reduced-motion
// - SkipLink: skip-to-main-content link
// - VisuallyHidden: screen-reader-only text

// Assessment item accessibility requirements:
// - All images have descriptive alt text
// - Math equations rendered with MathML (screen-reader accessible)
// - Interactive items (drag-drop, hotspot) have keyboard alternatives
// - Timer warnings announced to screen readers
// - Colour is never the sole means of conveying information (mastery status uses icons + colour)
```

**Testing:**
- Automated: axe-core scan of every page/component, zero violations at AA level
- Manual: VoiceOver (macOS) screen reader walkthrough of learner session flow
- Manual: Keyboard-only navigation of full learning session (no mouse)
- Unit: Colour contrast ratios for all text/background combinations meet 4.5:1 minimum
- Unit: Focus management -- after item response, focus moves to next item or feedback; after modal close, focus returns to trigger element

### Task 11.2: Multi-Language Localisation

**What:** Implement the i18n framework for learner and instructor interfaces, supporting RTL languages, locale-specific number/date formatting, and community translation workflows.

**Design:**

```typescript
// frontend/src/shared/i18n/config.ts

// Using react-intl (FormatJS) for ICU MessageFormat support
// Translation files: frontend/src/shared/i18n/messages/{locale}.json

// Supported locales (initial): en-US, es-ES, fr-FR, ar-SA (RTL), zh-CN
// Translation workflow:
// 1. Developers write English strings with ICU MessageFormat
// 2. Strings extracted to en-US.json via formatjs extract
// 3. Community translators submit PRs with locale JSON files
// 4. RTL layout handled via CSS logical properties (margin-inline-start, etc.)
```

**Testing:**
- Unit: All UI strings are externalised (no hardcoded text in components)
- Unit: ICU MessageFormat pluralisation works (e.g., "{count, plural, one {# item} other {# items}}")
- Unit: RTL layout renders correctly for ar-SA (text alignment, icon positions, navigation order)
- Unit: Date formatting respects locale (MM/DD/YYYY for en-US, DD/MM/YYYY for fr-FR)
- Integration: Switch language mid-session, verify all UI text updates without page reload

### Task 11.3: FERPA/COPPA/GDPR Compliance Hardening

**What:** Implement data export (right of access), data deletion (right to erasure), consent management UI, data retention policies, and audit logging for all PII access.

**Design:**

```python
# backend/core/compliance/service.py

from uuid import UUID

class ComplianceService:
    async def export_user_data(self, user_id: UUID) -> dict:
        """
        GDPR Article 15 / FERPA right of access:
        Export all data associated with a user in machine-readable JSON format.
        Includes: profile, mastery records, item responses, session history, consent records.
        Excludes: aggregated analytics, AI model weights.
        """
        ...

    async def delete_user_data(self, user_id: UUID, reason: str) -> DeletionResult:
        """
        GDPR Article 17 / right to erasure:
        Delete all PII for a user. Preserve anonymised aggregate data.
        Steps: 1. Anonymise item_responses. 2. Delete user record. 3. Delete consent_records.
        4. Remove from activity_log or anonymise actor_id. 5. Log deletion event.
        """
        ...

    async def verify_coppa_consent(self, user_id: UUID) -> bool:
        """Verify that a user under 13 has valid parental consent on file."""
        ...

    async def apply_retention_policy(self, tenant_id: UUID) -> RetentionResult:
        """
        Delete data older than tenant's configured retention period.
        Activity log: default 3 years. Item responses: default 5 years. Sessions: default 2 years.
        """
        ...
```

**Testing:**
- Unit: Data export -- create user with mastery, responses, and sessions; export returns all data in JSON; verify no data from other users included
- Unit: Data deletion -- delete user, verify user record gone, item_responses anonymised (user_id replaced with NULL or placeholder), consent_records deleted
- Unit: COPPA verification -- user born 2015, no consent record, verify returns False; add consent record, verify returns True
- Unit: Retention policy -- create activity log entries older than 3 years, run retention, verify deleted; entries within 3 years preserved
- Integration: Admin triggers data export from UI, receives downloadable JSON file within 30 seconds

### Definition of Done -- Phase 11
- [ ] All learner-facing pages pass WCAG 2.2 AA automated and manual accessibility checks
- [ ] Keyboard-only navigation works for full learning session flow
- [ ] Screen reader compatibility verified with VoiceOver
- [ ] 5 language locales functional with correct RTL support
- [ ] Data export produces complete user data package in < 30 seconds
- [ ] Data deletion anonymises all PII while preserving aggregate analytics
- [ ] COPPA consent verification blocks sessions for unconsented minors
- [ ] Retention policy Celery task runs weekly and deletes expired data

---

## Phase 12: Production Hardening and Deployment

**Duration estimate:** 3-4 weeks

**Goal:** Prepare the platform for production deployment with performance optimisation, security hardening, monitoring, documentation, and deployment automation.

### Task 12.1: Performance Optimisation

**What:** Load test the platform, identify bottlenecks, and optimise query performance, caching strategy, and API response times.

**Design:**

```
Performance targets:
- Adaptive item selection: < 200ms p95
- Item response recording + mastery update: < 300ms p95
- Instructor mastery grid (30 learners, 50 concepts): < 500ms p95
- Session start: < 150ms p95
- Activity log write: < 50ms p95
- Concurrent users: 1000 simultaneous learners

Optimisation strategies:
- Redis caching for learner mastery state (TTL 60s, invalidated on update)
- Connection pooling (asyncpg with pool_size=20)
- Database query plan analysis for all critical queries
- Activity log partitioning verified for query plan efficiency
- Content item CDN caching headers
- API response compression (gzip/brotli)
```

**Testing:**
- Load test: Locust script simulating 1000 concurrent learners each completing 10-item adaptive sessions
- Verify all p95 targets met under load
- Database: EXPLAIN ANALYZE for prerequisite chain query with 5000 concepts
- Memory: API server memory usage stable under sustained load (no leaks over 1-hour test)

### Task 12.2: Security Hardening

**What:** Apply OWASP Top 10 mitigations, implement rate limiting, audit all API endpoints for authorisation enforcement, and configure security headers.

**Design:**

```python
# Security checklist:
# - SQL injection: parameterised queries everywhere (enforced by ORM)
# - XSS: HTML content sanitised before storage; Content-Security-Policy header
# - CSRF: SameSite cookies; CSRF tokens for non-API forms
# - Rate limiting: 100 req/min per user; 10 req/min for auth endpoints
# - Input validation: Pydantic models on all API endpoints
# - Secrets management: all secrets from environment variables, never committed
# - HTTPS-only: HSTS header, secure cookie flags
# - Dependency scanning: GitHub Dependabot + pip-audit in CI
```

**Testing:**
- Security: OWASP ZAP automated scan against all API endpoints, zero high/medium findings
- Unit: Rate limiter blocks requests exceeding threshold, returns 429
- Unit: Auth endpoints reject after 5 failed login attempts (30-minute lockout)
- Unit: Verify no API endpoint is accessible without authentication (except /health and /lti/login)
- Audit: Review all endpoints for correct permission checks (manual code review checklist)

### Task 12.3: Monitoring, Logging, and Deployment

**What:** Set up structured logging, application metrics (Prometheus), error tracking (Sentry), health checks, and Kubernetes deployment manifests.

**Design:**

```yaml
# Monitoring stack:
# - Structured JSON logging (structlog)
# - Prometheus metrics: request latency, error rates, mastery updates/sec, active sessions
# - Grafana dashboards: API performance, database connections, learner activity
# - Sentry: error tracking with release tagging
# - Health checks: /health (basic), /health/ready (DB + Redis + Celery)

# Kubernetes deployment:
# - API: 3 replicas, HPA (CPU 70% target)
# - Celery workers: 2 replicas (review scheduler, risk prediction, IRT calibration)
# - PostgreSQL: managed service (RDS/Cloud SQL) or StatefulSet with PgBouncer
# - Redis: managed service (ElastiCache) or StatefulSet
# - Ingress: nginx with TLS termination
# - ConfigMap/Secret for environment configuration
```

```yaml
# k8s/deployment.yaml (API)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: alp-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: alp-api
  template:
    spec:
      containers:
        - name: api
          image: alp/api:latest
          ports:
            - containerPort: 8000
          resources:
            requests: { cpu: "250m", memory: "512Mi" }
            limits: { cpu: "1000m", memory: "1Gi" }
          readinessProbe:
            httpGet: { path: /health/ready, port: 8000 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 8000 }
            periodSeconds: 30
          env:
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: alp-secrets, key: database-url } }
```

**Testing:**
- Integration: Prometheus /metrics endpoint returns request latency, error rate, and custom metrics
- Integration: Structured log output includes request_id, user_id, tenant_id, and duration for every request
- Integration: Health check /health/ready returns 503 when database is unreachable
- Deployment: Helm install on kind (local Kubernetes), verify all pods start, health checks pass, API accessible via ingress
- Load test: Kubernetes HPA scales from 3 to 6 pods under load; scales back down after load decreases

### Definition of Done -- Phase 12
- [ ] All p95 performance targets met under 1000 concurrent user load
- [ ] OWASP ZAP scan shows zero high/medium findings
- [ ] Rate limiting active on all endpoints
- [ ] Prometheus metrics and Grafana dashboards operational
- [ ] Sentry error tracking captures and alerts on unhandled exceptions
- [ ] Kubernetes manifests deploy successfully on fresh cluster
- [ ] CI/CD pipeline: push to main triggers test -> build -> deploy to staging
- [ ] API documentation (OpenAPI 3.1) is complete and published
- [ ] Runbook for common operational tasks (backup, restore, scaling, incident response)
- [ ] Load test report published with p50/p95/p99 latencies for all critical paths

---

## Summary

| Phase | Name | Duration | Dependencies | Parallelisable With |
|-------|------|----------|-------------|-------------------|
| 1 | Foundation (Multi-Tenancy, Auth, Core Schema) | 3-4 weeks | None | -- |
| 2 | Knowledge Graph and Mastery Core | 3-4 weeks | Phase 1 | -- |
| 3 | Assessment Engine and Item Selection | 3-4 weeks | Phase 2 | -- |
| 4 | Spaced Repetition and Review Scheduling | 2-3 weeks | Phase 3 | Phase 5 |
| 5 | Adaptive Learning Paths and Real-Time Adaptation | 3-4 weeks | Phase 3 | Phase 4 |
| 6 | Analytics, Risk Prediction, and Dashboards | 3-4 weeks | Phase 5 | Phase 7 |
| 7 | AI Content Generation and Socratic Tutoring | 3-4 weeks | Phase 4 | Phase 6 |
| 8 | Affective Detection and Cross-Subject Transfer | 3-4 weeks | Phase 6 | -- |
| 9 | LMS Integration (LTI, OneRoster, SCORM) | 4-5 weeks | Phase 2 | Phases 3-8 |
| 10 | Instructor and Admin Tooling | 3-4 weeks | Phase 1 | Phases 2-9 |
| 11 | Accessibility, Localisation, and Compliance Hardening | 2-3 weeks | Phase 10 | -- |
| 12 | Production Hardening and Deployment | 3-4 weeks | Phase 11 | -- |

**Total estimated duration (serial):** ~38-48 weeks
**Total estimated duration (with parallelisation):** ~28-35 weeks

**MVP (Phases 1-5):** A functional adaptive learning platform with knowledge graph, mastery tracking, adaptive item selection, spaced repetition, and personalised learning paths. Estimated 15-19 weeks.
