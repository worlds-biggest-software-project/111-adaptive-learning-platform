# Adaptive Learning Platform — Feature & Functionality Survey

> Candidate #111 · Researched: 2026-05-01

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Knewton Alta (Wiley) | Adaptive courseware (embedded) | Commercial (proprietary) | alta.wiley.com |
| DreamBox Learning (Discovery Education) | K-8 adaptive math + literacy | Commercial SaaS | dreambox.com |
| Carnegie Learning MATHia | Adaptive math tutor (grades 6–12) | Commercial SaaS | carnegielearning.com/products/software-platform/math-software |
| Area9 Rhapsode | Enterprise adaptive learning platform | Commercial SaaS | area9learning.com |
| Cerego | Spaced-repetition adaptive review | Commercial SaaS | cerego.com |
| Smart Sparrow (Pearson) | Adaptive courseware authoring | Commercial (embedded) | smartsparrow.com |
| Realizeit | AI-driven adaptive learning (higher-ed + corporate) | Commercial SaaS | realizeit.com |
| D2L Brightspace | LMS with integrated adaptive engine | Commercial SaaS | d2l.com/brightspace |
| Khan Academy / Khanmigo | Free K-12 adaptive mastery + AI tutor | Freemium / nonprofit | khanacademy.org |
| Cogbooks (Cengage) | Adaptive higher-ed platform (embedded) | Commercial (embedded) | cengage.com |

## Feature Analysis by Solution

### Knewton Alta (Wiley)

**Core features**
- Adaptive homework and practice linked to Wiley courseware across STEM and business subjects
- Knowledge-graph-based prerequisite tracking that remediates skill gaps before advancing learners
- Automated, on-the-fly question selection based on learner performance history
- LMS grade passback via IMS LTI 1.3 (Canvas, Blackboard, Moodle, D2L)
- Instructor dashboard showing class-wide and individual learner mastery heatmaps

**Differentiating features**
- Deep integration with Wiley eTextbooks — adaptive practice is embedded in reading flow
- Adaptive re-assessment: learners can re-attempt questions after remediation to demonstrate improved mastery
- Predictive analytics for at-risk identification based on engagement and performance trends

**UX patterns**
- Student experience: browser-based practice interface with immediate, targeted feedback
- Instructor experience: assignment creation wizard linked to textbook learning objectives
- Mobile-responsive but primarily designed for desktop use

**Integration points**
- LTI 1.3 launch from any major LMS
- IMS OneRoster for roster import
- LMS grade book synchronisation for gradable assignments

**Known gaps**
- Content locked to Wiley catalogue — cannot use with non-Wiley materials
- No standalone student app; requires LMS context
- Limited corporate / professional training use cases

**Licence / IP notes**
- Proprietary Wiley commercial product; content and adaptive engine are not available independently

---

### DreamBox Learning (Discovery Education)

**Core features**
- Real-time adaptive math instruction for K-8 using cognitive models that adjust problem sequencing
- Intelligent Adaptive Learning (IAL) engine that analyses 48,000+ data points per student per hour
- Lesson path branching: students are routed to different concept sequences based on demonstrated understanding
- PreK-5 adaptive literacy expansion (launched June 2025)
- Teacher dashboard: progress-by-standard, time-on-task, and lesson-completion reports

**Differentiating features**
- Proprietary IAL engine is one of the most analytically dense in K-8 market (48K data points/student/hr claim)
- Game-like virtual manipulative environment engages elementary learners without explicit gamification gimmicks
- Strong research base: multiple independent efficacy studies cited in state curriculum approvals

**UX patterns**
- Student experience: immersive game environment with math embedded in problem-solving scenarios
- Teacher experience: standards-aligned dashboard with actionable intervention suggestions
- Classroom mode: teacher-directed whole-class instruction using DreamBox content

**Integration points**
- IMS OneRoster for district roster import
- LTI 1.3 for LMS launch
- State assessment data import for baseline calibration

**Known gaps**
- Limited to math (and now early literacy) — no science, social studies, or secondary academic subjects
- Primarily K-8; secondary math coverage is thin
- Per-student pricing is relatively high for budget-constrained districts

**Licence / IP notes**
- Proprietary Discovery Education commercial SaaS; content library is fully closed

---

### Carnegie Learning MATHia

**Core features**
- One-on-one AI math tutoring for grades 6–12 using ACT-R cognitive architecture
- Step-by-step problem solving with contextual hints that guide without giving away answers
- Mastery-based progression: students advance only when demonstrating consistent proficiency
- LiveLab teacher workspace: real-time class snapshot showing each student's current skill and struggle
- Adaptive formative assessment aligned to CCSS and state standards

**Differentiating features**
- Built on 30+ years of CMU cognitive tutor research — deepest pedagogical foundation in the market
- Cognitive model tracks 400+ fine-grained math skills; most granular skill model in K-12 math
- Blended model: MATHia is designed to work alongside Carnegie Learning's print curriculum (not replace it)

**UX patterns**
- Student experience: text-based problem sets with scaffolded hint sequences and worked examples
- LiveLab: teacher dashboard showing individual student skill mastery and current activity in real time
- Automated report generation for parent/guardian communications

**Integration points**
- LTI 1.3 for LMS integration with grade passback
- IMS OneRoster for roster management
- District SIS import for student demographic data

**Known gaps**
- Text-heavy interface less engaging for younger or reluctant learners compared to game-based competitors
- Focused exclusively on mathematics — no cross-subject capability
- Implementation requires significant teacher professional development investment

**Licence / IP notes**
- Proprietary commercial SaaS; cognitive model and content are not licensed separately

---

### Area9 Rhapsode

**Core features**
- Proficiency-based adaptive learning engine targeting corporate and professional training audiences
- Four-quadrant competency model: identifies conscious/unconscious competence and incompetence
- Micro-adaptive item selection that updates learner model with every response
- Authoring tool for subject-matter experts to build adaptive content without instructional design expertise
- Enterprise analytics: time-to-proficiency, knowledge decay, and team competency benchmarks

**Differentiating features**
- Unique "unconscious incompetence" detection — identifies what learners think they know but don't
- Spaced-repetition review scheduling driven by individual forgetting curves
- Strong focus on corporate compliance, medical education, and professional certification use cases

**UX patterns**
- Clean, minimalist learner interface focused on question-and-feedback loops
- Authoring interface usable by non-technical subject-matter experts
- Manager/L&D dashboard for team-level proficiency tracking

**Integration points**
- SCORM and xAPI for LMS integration
- LTI 1.3 for embedded launch
- HR system integration for employee roster and role-based assignment

**Known gaps**
- Not designed for K-12 audiences; limited curriculum alignment features
- Video content integration is available but not a core strength
- Limited gamification or engagement mechanics for consumer-facing use cases

**Licence / IP notes**
- Proprietary commercial SaaS; enterprise contract pricing with no public per-seat list price

---

### Cerego

**Core features**
- Memory-science-based adaptive review scheduling (spaced repetition with individual forgetting curves)
- Multi-format item types: image-text associations, audio, video, and text-only
- Study sets (item collections) created by instructors or imported from CSV/Excel
- Team analytics: knowledge retention rates, study adherence, and item-level difficulty
- Mobile app with offline study support

**Differentiating features**
- Most rigorous spaced-repetition algorithm of reviewed platforms — based on published memory science
- Strong corporate onboarding, product training, and language-learning use cases
- Lightweight authoring with rapid content import from existing materials

**UX patterns**
- Daily review sessions surfacing due items based on predicted forgetting
- Progress visualisation showing memory strength per item over time
- Mobile-first design; daily study reminders via push notifications

**Integration points**
- SCORM export for LMS compatibility
- LTI 1.3 for LMS launch
- API for programmatic content creation and analytics retrieval

**Known gaps**
- Spaced repetition is effective for factual recall but less suited to procedural or conceptual learning
- No adaptive assessment or branching lesson paths — only review scheduling is adaptive
- Limited support for complex question types (math equations, coding, simulations)

**Licence / IP notes**
- Proprietary commercial SaaS; per-seat annual subscription

---

### Realizeit

**Core features**
- Knowledge-graph-driven adaptive learning for higher education and corporate training
- Mastery-based progression with dynamic re-ordering of content nodes based on learner performance
- Instructor-facing analytics: individual and cohort mastery maps, time-on-task, and completion forecasts
- White-label option for institutional deployment under custom branding
- Adaptive assessments embedded within learning paths (not separate from instruction)

**Differentiating features**
- Knowledge graph is fully configurable by instructors — more flexible than competitor pre-built prerequisite maps
- Predictive analytics for identifying students at risk of failing before end-of-term assessments
- Used by major nursing and allied health programmes for board exam preparation

**UX patterns**
- Student experience: linear-appearing interface that hides adaptive branching complexity
- Instructor authoring: graphical knowledge graph editor for content sequencing
- Institutional reporting: cohort-level analytics exportable to institutional data warehouses

**Integration points**
- LTI 1.3 with grade passback
- xAPI for detailed learner activity data
- IMS OneRoster for roster management

**Known gaps**
- Higher implementation cost and configuration time than simpler platforms
- Smaller market presence and brand recognition than Carnegie Learning or DreamBox
- Content authoring is powerful but has a steeper learning curve for non-technical instructors

**Licence / IP notes**
- Proprietary commercial SaaS; enterprise contract pricing

---

### D2L Brightspace

**Core features**
- Full-featured LMS with integrated adaptive learning engine (Brightspace Adaptive Learning)
- Intelligent Agents: automated rules that trigger messages, grade adjustments, or content releases based on learner behaviour
- Brightspace Insights: predictive analytics dashboard identifying at-risk learners
- Competency framework: mastery-based progression tied to institutional learning outcomes
- Video assignment and annotation tools with AI transcription

**Differentiating features**
- Adaptive features embedded within a full LMS — single platform for content delivery, assessment, and adaptive routing
- Creator+ AI content generation tool for instructors (launched 2024) — AI-assisted lesson and quiz creation
- Strong accessibility compliance (WCAG 2.2) across the full platform

**UX patterns**
- Standard LMS course view with adaptive content appearing as standard activities
- Insights dashboard uses predictive risk scores with drill-down to individual learners
- Mobile app with offline content access

**Integration points**
- IMS LTI 1.3 for third-party tool embedding
- IMS OneRoster for SIS roster sync
- xAPI and SCORM for packaged content

**Known gaps**
- Adaptive engine less sophisticated than purpose-built platforms like MATHia or DreamBox
- Analytics depth is LMS-level (completion, grades) rather than cognitive-model-level
- Per-student pricing at enterprise scale can be high relative to standalone adaptive tools

**Licence / IP notes**
- Proprietary commercial SaaS; per-student annual pricing

---

### Khan Academy / Khanmigo

**Core features**
- Mastery-based exercise sequences for K-12 math, science, computing, humanities, and SAT prep
- Adaptive hint system: multiple hint levels from broad guidance to specific procedural steps
- Khanmigo: GPT-4-powered AI tutor that uses Socratic questioning rather than answer-giving
- Teacher dashboard: assignment creation, progress tracking, and class-wide mastery reports
- Free to all learners; district partnerships for premium teacher tools

**Differentiating features**
- Largest free adaptive K-12 platform globally — 135M+ registered users
- Khanmigo is the first at-scale Socratic AI tutor at no cost to learners
- Evidence base: $42M federal grant validates platform's equity and efficacy credentials
- Multi-language support expanding to 50+ languages

**UX patterns**
- Student experience: video-first with follow-on practice exercises; mastery stars as progress indicators
- Khanmigo chat interface: conversational, question-posing AI with safety guardrails
- Teacher experience: mission-driven assignment tool linked to grade-level standards

**Integration points**
- LTI integration for district LMS embedding
- IMS OneRoster for roster import
- Google Classroom integration for assignment sync

**Known gaps**
- Adaptive engine is less sophisticated than commercial cognitive tutors (MATHia) — primarily mastery gating rather than fine-grained skill modelling
- Khanmigo AI tutor has safety filters that limit depth of response for sensitive topics
- Limited corporate or professional training applicability

**Licence / IP notes**
- Platform is proprietary but content is Creative Commons (CC BY-NC-SA 4.0); Khanmigo is a proprietary AI product

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Mastery-based progression gating — advancing learners only when demonstrating proficiency
- Standards alignment (CCSS, state standards, learning objectives)
- LTI 1.3 integration with LMS grade passback
- Teacher/instructor dashboard showing individual and cohort progress
- IMS OneRoster roster import from district SIS
- FERPA and COPPA compliance for student data handling
- Mobile-responsive learner interface

### Differentiating Features
- Cognitive architecture-based skill modelling (ACT-R in MATHia) — far more granular than simple mastery tracking
- Real-time item-level adaptation (adjusting next question within a session) versus session-level pathway adjustment
- Unconscious incompetence detection (Area9) — identifying false confidence before it causes errors
- Integrated Socratic AI tutor (Khanmigo) as learning companion rather than answer-giver
- Predictive at-risk identification before end-of-term (Realizeit, Brightspace Insights, Knewton)
- 48,000+ data-points-per-hour learner analytics density (DreamBox IAL)

### Underserved Areas / Opportunities
- Cross-subject adaptive paths that transfer mastery insights between domains (e.g., fractions readiness predicting algebra readiness)
- Dynamic content generation to fill remediation gaps when no pre-authored material exists
- Affective state detection and intervention when learners show frustration or disengagement signals
- Continuously self-updating knowledge graphs that evolve without manual expert curation
- Adult and workforce learner journeys that span months/years across multiple credentials
- Low-cost, open-standards adaptive engine usable by independent content creators (not locked to publisher catalogues)

### AI-Augmentation Candidates
- Real-time knowledge graph inference from learner response patterns (without expert pre-authoring)
- Multi-modal cognitive load integration — combining response latency, error patterns, and session timing for richer difficulty calibration
- On-demand micro-content generation for identified skill gaps (worked examples, practice items)
- Affective state modelling from interaction signals to trigger timely human interventions
- Longitudinal cross-subject transfer modelling for genuinely cross-curricular adaptive paths

---

## Legal & IP Summary

- **Content licences:** Nearly all reviewed adaptive platforms lock content within proprietary publisher catalogues (Wiley, Pearson, Cengage, Discovery Education); a new platform must build or license its own content corpus or partner with open-content sources
- **Khan Academy content (CC BY-NC-SA 4.0):** Usable freely for non-commercial purposes; commercial integration requires separate arrangement with Khan Academy
- **FERPA compliance:** Any platform storing US K-12 student performance data must operate under a FERPA-compliant data governance model; school official exception applies when districts sign a compliant agreement
- **COPPA (2025 amendments):** Stricter opt-in consent and data retention limits for users under 13; platforms must implement verifiable parental consent workflows
- **IEEE P2247:** Emerging adaptive instructional systems standard; not yet widely mandated but will shape procurement requirements in coming years
- **WCAG 2.2:** Increasingly required in US and EU public procurement; all new adaptive platforms should target AA conformance at minimum

---

## Recommended Feature Scope

**Must-have (MVP)**:
- Mastery-based progression with configurable proficiency thresholds per skill node
- Standards-aligned knowledge graph (CCSS / custom learning objectives) with prerequisite mapping
- Adaptive item selection engine selecting next question based on learner performance model
- LTI 1.3 integration with LMS grade passback and IMS OneRoster roster import
- Instructor dashboard: per-student mastery status, time-on-task, and at-risk flags
- FERPA / COPPA compliant data model with parental consent workflow for under-13 users

**Should-have (v1.1)**:
- AI-powered Socratic tutoring chat as a learning companion within adaptive sessions
- Predictive at-risk identification model with automated teacher alerts
- Spaced-repetition review scheduling for previously mastered content to counter knowledge decay
- Affective state signal detection (response latency, rapid guessing) with configurable intervention triggers
- Multi-language learner interface (localisation framework with community translation support)

**Nice-to-have (backlog)**:
- AI-generated micro-content (worked examples, practice items) for identified knowledge gaps where no authored content exists
- Cross-subject transfer modelling to surface readiness signals across curriculum areas
- Real-time knowledge graph refinement from aggregate learner response patterns
- Parent/guardian portal with progress summaries and session activity notifications
- Adaptive learning path export in IMS Common Cartridge format for platform portability
