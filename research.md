# Adaptive Learning Platform

> Candidate #111 · Researched: 2026-05-01

## Existing Products and Software Packages

| Name | Description | Model | Pricing |
|------|-------------|-------|---------|
| Knewton (Wiley) | Adaptive learning engine acquired by Wiley; powers personalised content recommendations and knowledge-gap identification; embedded in Wiley courseware | Commercial (embedded) | Bundled with Wiley courseware |
| DreamBox Learning (Discovery Education) | K-8 adaptive math and reading platform; uses cognitive models to adjust problem sequencing in real time; 2025 expanded to full PreK-5 literacy | SaaS | Per-student/yr; district licensing |
| Carnegie Learning MATHia | AI-driven adaptive math tutor for grades 6–12; built on cognitive tutor research from CMU; $75M Series D (Sep 2025) for international expansion | SaaS | Per-student/yr (~$20–30/student) |
| Smart Sparrow (Pearson) | Adaptive courseware builder acquired by Pearson; authoring tool for branching, personalised learning paths | Commercial (embedded) | Bundled with Pearson content |
| Cerego | Spaced-repetition and memory-science platform for corporate and higher-ed; adaptive review scheduling based on individual forgetting curves | SaaS | Per-seat/yr |
| Cogbooks (Cengage) | Adaptive learning platform acquired by Cengage; real-time content adaptation for higher education | Commercial (embedded) | Bundled with Cengage content |
| Area9 Rhapsode | Enterprise adaptive learning platform focusing on proficiency-based outcomes and identifying unconscious incompetence | SaaS | Per-seat enterprise pricing |
| D2L Brightspace | LMS with integrated adaptive learning tools (Brightspace Insights, Adaptive Learning engine); strong in higher education and K-12 | SaaS | Per-student/yr; tiered |
| Realizeit | AI-driven adaptive learning platform for higher education and corporate training; uses knowledge graphs and mastery-based progression | SaaS | Enterprise contract |
| Khan Academy (Khanmigo + adaptive exercises) | Free K-12 platform with mastery-based progression, adaptive hints, and Khanmigo AI tutor; 135M+ registered users | Freemium / nonprofit | Free (learner); district/school partnerships |

## Relevant Industry Standards or Protocols

| Standard | Relevance |
|----------|-----------|
| xAPI (Experience API / TinCan) | Fine-grained learner activity tracking across any environment; enables adaptive platforms to collect rich behavioural data beyond LMS completion records |
| cmi5 | xAPI packaging specification for LMS-delivered content; standardises how adaptive modules communicate with host platforms |
| SCORM 1.2 / 2004 | Legacy content packaging and run-time communication standard; still required for compatibility with many LMS deployments |
| IMS LTI 1.3 (Learning Tools Interoperability) | Standard for securely launching adaptive tools inside an LMS with grade passback; enables plug-and-play integration |
| IMS QTI 3.0 (Question and Test Interoperability) | Standard for portable assessment items and tests; underpins adaptive assessment engines that need cross-platform question portability |
| IMS OneRoster 1.2 | Standard for rostering and grade sync between SIS and LMS/adaptive platforms; reduces integration overhead |
| IEEE P2247 (Adaptive Instructional Systems) | Emerging IEEE standard defining reference architectures and interfaces for adaptive instructional systems |
| WCAG 2.2 (Web Content Accessibility Guidelines) | Accessibility standard; increasingly required by US and EU public procurement for educational software |
| FERPA (Family Educational Rights and Privacy Act) | US federal law governing student data privacy; adaptive platforms collecting behavioural data must comply |
| COPPA (Children's Online Privacy Protection Act) | Applies to platforms used by children under 13; requires parental consent and data minimisation |

## Available Research Materials

| Citation | Type |
|----------|------|
| Bloom, B. S. (1984). "The 2 Sigma Problem: The Search for Methods of Group Instruction as Effective as One-to-One Tutoring." *Educational Researcher*, 13(6), 4–16. | Foundational empirical study |
| VanLehn, K. (2011). "The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems." *Educational Psychologist*, 46(4), 197–221. | Meta-analysis |
| Pane, J. F., Steiner, E. D., Baird, M. D., & Hamilton, L. S. (2015). *Continued Progress: Promising Evidence on Personalized Learning*. RAND Corporation. | Policy research report |
| Frontiers in Computer Science. (2025). "AI-powered adaptive learning interfaces: a user experience study in education platforms." *Frontiers in Computer Science*, 7, 1672081. https://doi.org/10.3389/fcomp.2025.1672081 | Peer-reviewed journal article |
| SNS Insider. (2024, November 27). *Adaptive Learning Market to Reach USD 22.33 Billion by 2032*. GlobeNewswire. | Market research report |
| MDPI Electronics. (2024). "Leveraging AI in E-Learning: Personalized Learning and Adaptive Assessment through Cognitive Neuropsychology — A Systematic Analysis." *Electronics*, 13(18), 3762. | Systematic review |
| ScienceDirect / Computers and Education: Artificial Intelligence. (2025). "Artificial intelligence-enabled adaptive learning platforms: A review." | Peer-reviewed review article |
| Frontiers in Medicine. (2025). "Evaluation of the impact of AI-driven personalized learning platform on medical students' learning performance." *Frontiers in Medicine*, 12, 1610012. | Randomised controlled study |

## Market Research

**Market Size:** The global adaptive learning market was valued at approximately $5.13 billion in 2025 and is projected to grow at a CAGR of ~19.8% to reach $12.66 billion by 2030 (MarketsandMarkets). A competing estimate from SNS Insider projects $22.33 billion by 2032.

**Pricing Landscape:**

| Tier | Profile | Typical Cost |
|------|---------|-------------|
| Free / nonprofit | Khan Academy, open courseware | Free to learner |
| Consumer subscription | Cerego, Duolingo-style apps | $5–$20/month |
| K-12 per-student (SaaS) | DreamBox, MATHia, Imagine Learning | $15–$50/student/yr |
| Higher-ed / corporate per-seat | Area9, Realizeit, D2L | $50–$200/seat/yr |
| Publisher-bundled | Knewton (Wiley), Smart Sparrow (Pearson), Cogbooks (Cengage) | Bundled with textbook access codes |

**Key Buyer Personas:**
- K-12 curriculum directors seeking evidence-based math/literacy interventions with measurable outcomes
- Higher-education provosts and instructional designers targeting course completion and pass-rate improvement
- Corporate L&D leaders measuring time-to-proficiency and compliance training completion
- Publishers (Wiley, Pearson, Cengage, McGraw-Hill) embedding adaptive engines in digital courseware to differentiate from competitors
- Government education departments funding large-scale personalised learning initiatives

**Notable Funding / Acquisitions:**
- Carnegie Learning raised $75 million Series D (September 2025, led by Owl Ventures) for MATHia international expansion
- McGraw-Hill completed a $537 million IPO (July 2025) to fund AI-platform expansion
- Discovery Education expanded DreamBox Reading to PreK-5 (June 2025)
- Google announced a collaboration with McGraw-Hill to scale adaptive digital content (February 2025)
- IBM partnered with Carnegie Learning on Watson-powered adaptive capabilities for a US state education department (July 2024)

## AI-Native Opportunity

- **Real-time knowledge graph construction:** Current platforms use pre-authored concept maps; an AI system could dynamically infer prerequisite relationships from learner response patterns across millions of users, producing more accurate and continuously updated knowledge graphs without expert curation.
- **Multi-modal difficulty calibration:** Existing spaced-repetition algorithms (SM-2, FSRS) are one-dimensional; AI could integrate cognitive load signals (response latency, error patterns, session timing) to calibrate review schedules across modalities — text, video, practice problems — simultaneously.
- **Automated content generation for gaps:** When an adaptive engine identifies a knowledge gap, AI could generate targeted micro-lessons, worked examples, or practice items on demand rather than relying on a fixed content library, eliminating dead-ends where no suitable remediation content exists.
- **Affective state detection:** AI models trained on interaction patterns (hesitation, rapid guessing, session abandonment) could infer frustration or boredom and trigger interventions — encouraging messages, difficulty adjustments, or human teacher alerts — before a learner disengages.
- **Longitudinal cross-subject transfer modelling:** AI could detect when mastery in one domain (e.g., fractions) predicts readiness in another (e.g., algebra), enabling genuinely cross-curricular adaptive paths that current siloed platforms cannot offer.
