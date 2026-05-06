# Standards & API Reference

> Project: Adaptive Learning Platform · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 40180:2017 — Quality for Learning, Education and Training: Fundamentals and Reference Framework**
- URL: https://www.iso.org/standard/62825.html
- Provides the Quality Reference Framework (QRF) for e-learning, harmonising concepts, specifications, and quality metrics across IT-enhanced education. Directly relevant for defining quality benchmarks in an adaptive platform's content pipeline and learner outcomes measurement.

**ISO 29994:2021 — Education and Learning Services: Requirements for Distance Learning**
- URL: https://www.iso.org/standard/54663.html
- Specifies requirements for distance learning service providers, covering learner support, feedback mechanisms, and quality assurance. Relevant to the asynchronous and self-paced delivery modes common in adaptive platforms.

**ISO/IEC TR 20748-1:2016 — Learning Analytics Interoperability: Part 1 Reference Model**
- URL: https://www.iso.org/standard/68976.html
- Defines the reference model for learning analytics interoperability across platforms. Directly applicable to adaptive systems that collect fine-grained learner activity data and generate personalised recommendations.

**ISO/IEC 24751:2008 — Individualised Adaptability and Accessibility in E-Learning, Education and Training**
- URL: https://www.iso.org/standard/41521.html
- Specifies frameworks for adapting content and interfaces to individual learner needs and accessibility requirements. Forms the standards basis for adaptive content delivery and accessibility compliance.

---

### W3C Standards

**WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/
- Published October 2023 (updated December 2024). Defines three conformance levels (A, AA, AAA) for web accessibility. ADA Title II compliance requires WCAG 2.1 Level AA by April 2026 for US public educational institutions; WCAG 2.2 AA is now the recommended baseline for new EdTech development. The European Accessibility Act (EAA) mandates compliance for software sold in the EU from June 2025.

**W3C Verifiable Credentials 2.0**
- URL: https://www.w3.org/press-releases/2025/verifiable-credentials-2-0/
- Published as a W3C Standard in 2025. Relevant for issuing tamper-proof digital credentials, certificates, and badges upon course completion — an emerging expectation for adaptive platforms in both corporate training and higher education.

**W3C CC/PP (Composite Capabilities/Preferences Profile)**
- URL: https://www.w3.org/TR/CCPP-struct-vocab/
- Vocabulary for profiling device capabilities and user preferences. Historically relevant to personalised content delivery and adaptive rendering for different devices and accessibility needs.

---

### 1EdTech (IMS Global) Standards

**LTI 1.3 — Learning Tools Interoperability Core Specification**
- URL: https://www.imsglobal.org/spec/lti/v1p3
- The current LTI standard for securely launching external tools within an LMS. Uses OAuth 2.0, OpenID Connect, and JSON Web Tokens (JWT) for authentication. LTI Advantage adds three extensions: Names and Role Provisioning Services, Deep Linking, and Assignment and Grade Services. Enables adaptive tools to plug into Canvas, Moodle, Blackboard, D2L, and other platforms with minimal integration overhead.

**Caliper Analytics 1.2**
- URL: https://www.imsglobal.org/spec/caliper/v1p2
- Defines a sensor API and data model for collecting learning activity events using semantic triples (actor–action–object). Provides 11+ metric profiles (e.g., Reading, Assessment, Media). Integrates with LTI and xAPI to give educators and adaptive engines a rich picture of learner engagement. Critical for training AI recommendation models.

**QTI 3.0 — Question and Test Interoperability**
- URL: https://www.imsglobal.org/spec/qti/v3p0/oview
- Standard for portable, interoperable assessment items and tests. Version 3.0 (updated September 2024) natively supports Computer Adaptive Testing (CAT), branching logic, HTML5 content, Portable Custom Interactions (PCI), and accessibility features. Enables adaptive platforms to import/export questions from any QTI-compliant authoring tool or item bank.

**OneRoster 1.2**
- URL: https://www.imsglobal.org/spec/oneroster/v1p2
- Standard for rostering and grade synchronisation between Student Information Systems (SIS) and learning platforms. Reduces integration overhead when deploying adaptive platforms across districts or institutions. REST-based with CSV and JSON formats.

**IMS Common Cartridge**
- URL: https://www.imsglobal.org/cc/index.html
- Packaging standard for portable course content and assessments. Enables adaptive platforms to import structured content from publishers and other LMS environments.

---

### xAPI / ADL Standards

**xAPI (Experience API / Tin Can API)**
- URL: https://xapi.com/
- Specification: https://github.com/adlnet/xAPI-Spec
- Defines a RESTful API and JSON data model for tracking any learning experience (online, mobile, simulation, blended). Statements follow the actor–verb–object pattern and are stored in a Learning Record Store (LRS). The foundation for rich behavioural data collection needed to train and run adaptive recommendation engines.

**cmi5 — An xAPI Profile for LMS Systems**
- URL: https://aicc.github.io/CMI-5_Spec_Current/
- GitHub: https://github.com/AICC/CMI-5_Spec_Current
- Defines rules for how adaptive content is imported, launched, and tracked within an LMS using xAPI. Supports adaptive completion behaviours and multi-language metadata. Effectively replaces SCORM for modern deployments while maintaining LMS integration compatibility.

**SCORM 1.2 / 2004**
- URL: https://scorm.com/scorm-explained/
- Legacy content packaging and run-time communication standard still required for compatibility with many enterprise LMS deployments. Adaptive platforms should support SCORM import/export as a backward compatibility requirement even if xAPI/cmi5 is the preferred modern standard.

---

### IEEE Standards

**IEEE P2247 — Adaptive Instructional Systems**
- URL: https://sagroups.ieee.org/ltsc/
- Emerging IEEE standard defining reference architectures, data models, and interfaces for Adaptive Instructional Systems (AIS). Developed by IEEE LTSC. Provides a framework for how student models, domain models, and pedagogical models interact in a standards-compliant adaptive system.

**IEEE 1484.12.1 — Learning Object Metadata (LOM)**
- URL: https://www.imsglobal.org/metadata/mdv1p3/imsmd_bestv1p3.html
- Standard for describing learning objects with structured metadata (title, description, educational level, interactivity type, etc.). Enables content discovery, reuse, and adaptive sequencing across repositories.

**IEEE 2881 — Learning Metadata Terms (LMT)**
- URL: https://www.computer.org/publications/tech-news/trends/standard-2881-learning-metadata-terms
- Recent IEEE standard enabling expression of both learning resources and learning events in graph format, allowing machine-readable crawling regardless of origin. Designed to support AI-age learning personalisation and knowledge graph construction.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://api7.ai/learning-center/api-101/openapi-specification
- Language-agnostic format for describing RESTful APIs in YAML or JSON. Recommended for all externally consumed adaptive platform REST APIs; enables automatic code generation, Swagger UI documentation, and Postman testing. Canvas LMS provides an OpenAPI 3.0 spec for its API.

**JSON Schema**
- URL: https://json-schema.org/
- Standard for validating JSON data structures. Used by OpenAPI and xAPI to define data types and validate learning event payloads, user profile schemas, and adaptive recommendation responses.

**JWT — JSON Web Tokens (RFC 7519)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Standard token format used by LTI 1.3, OAuth 2.0, and OpenID Connect for secure, stateless authentication across adaptive tool integrations.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749)**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Authorization framework used by LTI 1.3, Canvas, Blackboard, Docebo, and Cornerstone APIs. The authorization code flow is the standard pattern for UI-based integrations; client credentials flow is used for server-to-server API access.

**OpenID Connect 1.0**
- URL: https://openid.net/developers/how-connect-works/
- Identity layer built on OAuth 2.0. Required by LTI 1.3 for user identity assertion. Supported by all major LMS platforms (Canvas, Absorb, Blackboard) for single sign-on (SSO). Access tokens typically valid 4 hours with refresh token support.

**SAML 2.0**
- URL: https://www.oasis-open.org/standards#samlv2.0
- Enterprise SSO standard widely used in higher education and corporate IT. Most adaptive platforms deployed in institutional settings must support SAML 2.0 federation in addition to OAuth/OIDC.

**FERPA — Family Educational Rights and Privacy Act**
- URL: https://studentprivacy.ed.gov/ferpa
- US federal law governing the privacy of student education records at federally funded institutions. Adaptive platforms collecting behavioural data must obtain institutional agreements and comply with purpose limitation, data minimisation, and 45-day response requirements for data access requests.

**COPPA — Children's Online Privacy Protection Act (Revised 2025)**
- URL: https://www.ftc.gov/legal-library/browse/rules/childrens-online-privacy-protection-rule-coppa
- US law protecting children under 13. Revised rules effective June 2025 require verifiable parental consent before sharing data with third parties. Full compliance deadline April 22, 2026. Adaptive platforms targeting K-12 must implement age-gating and consent workflows.

**GDPR — General Data Protection Regulation**
- URL: https://gdpr.eu/
- EU regulation applying to any platform processing data of EU residents. Stricter than US laws: 30-day response to data access requests, right to erasure, data portability, and purpose limitation. Adaptive learning platforms operating in the EU must appoint a DPO and conduct DPIAs for high-risk processing (AI-based profiling of learners).

**OWASP Top 10**
- URL: https://owasp.org/www-project-top-ten/
- Industry-standard checklist of critical web application security risks. Relevant for securing learner data APIs, preventing injection attacks, and ensuring secure authentication in the platform.

---

## Similar Products — Developer Documentation & APIs

### Canvas LMS (Instructure)

- **Description:** Open-source LMS widely used in higher education and K-12. Provides a comprehensive REST API for managing courses, users, grades, modules, and analytics.
- **API Documentation:** https://www.canvas.instructure.com/doc/api/ (redirecting to Developer Portal after July 2026)
- **Developer Portal:** https://developerdocs.instructure.com/services/canvas
- **Getting Started:** https://developerdocs.instructure.com/get_started
- **SDKs/Libraries:** Canvas Ruby gem (official); community Python, Node.js wrappers
- **Standards:** REST/JSON; OpenAPI 3.0 spec provided; LTI 1.3 provider and consumer
- **Authentication:** OAuth 2.0 (authorization code flow); Developer Keys with scoped API tokens

---

### Moodle LMS

- **Description:** World's most widely deployed open-source LMS. Web Services API exposes REST, SOAP, and XML-RPC protocols; supports plugins for adaptive learning extensions.
- **API Documentation:** https://moodledev.io/docs/5.0/apis
- **Web Services Reference:** https://docs.moodle.org/dev/Web_service_API_functions
- **Developer Guide:** https://moodledev.io/docs/5.0/apis/subsystems/external
- **SDKs/Libraries:** Moodle Mobile App SDK; PHP plugin framework; community Python/Node REST wrappers
- **Standards:** REST/JSON (not strictly RESTful — token-based function calls); LTI 1.3; xAPI via MoodleNet and H5P
- **Authentication:** Token-based (wstoken parameter); OAuth 2.0 for external services

---

### Open edX Platform

- **Description:** Open-source MOOC and LMS platform powering edX, Coursera-adjacent deployments, and thousands of custom instances. REST API for course structure, enrollments, grades, and user data.
- **API Documentation:** https://docs.openedx.org/projects/edx-platform/en/latest/references/lms_apis.html
- **Course Catalog API Guide:** https://course-catalog-api-guide.readthedocs.io/en/latest/intro_edx_apis.html
- **Developer Portal:** https://openedx.atlassian.net/wiki/spaces/AC/
- **SDKs/Libraries:** Python (native); JavaScript (edx-ui-toolkit); community wrappers
- **Standards:** REST/JSON; OAuth 2.0; LTI 1.3 (as consumer and provider); xAPI integration available
- **Authentication:** OAuth 2.0 (JWT-based access tokens)

---

### Docebo LMS

- **Description:** Commercial cloud LMS with AI-driven learning recommendations, xAPI/LRS support, and a comprehensive REST API. Used by enterprise and mid-market organisations.
- **API Documentation:** https://help.docebo.com/hc/en-us/sections/360005441800-APIs
- **Developer Community:** https://community.docebo.com/integrations-apis-45
- **Standards:** REST/JSON; OpenAPI; xAPI (internal LRS endpoint: `yourplatform.docebosaas.com/tcapi/`); LTI 1.3
- **Authentication:** OAuth 2.0 (authorization code flow); OpenID Connect SSO

---

### Cornerstone OnDemand

- **Description:** Enterprise talent and learning management platform with adaptive learning paths, compliance training, and a RESTful API for integrations.
- **API Documentation:** https://csod.dev/guides/getting-started/
- **Developer Portal:** https://csod.dev/
- **Standards:** REST/JSON; XML support on select endpoints; LTI 1.3
- **Authentication:** OAuth 2.0; SAML 2.0 for SSO

---

### Knewton (Wiley Adaptive Engine)

- **Description:** Adaptive learning engine (acquired by Wiley) that powers personalised content recommendations, knowledge-gap identification, and adaptive sequencing. Partner-facing API for embedding adaptive capabilities in third-party products.
- **API Documentation:** https://dev.knewton.com/implementation/api-overview/
- **Implementation Guide:** https://dev.knewton.com/implementation/
- **Content API:** https://dev.knewton.com/content/
- **Standards:** REST/JSON; proprietary knowledge graph model
- **Authentication:** Client ID and secret (per-partner credentials)

---

### D2L Brightspace

- **Description:** Commercial LMS with integrated adaptive learning capabilities, learning analytics (Brightspace Insights), and a comprehensive REST API (Valence). Strong presence in higher education and K-12.
- **API Documentation:** https://docs.valence.desire2learn.com/
- **Developer Portal:** https://www.d2l.com/developers/
- **SDKs/Libraries:** Official .NET, Python SDKs; community JavaScript wrapper
- **Standards:** REST/JSON; LTI 1.3; xAPI; OpenAPI descriptions available
- **Authentication:** OAuth 2.0 (Brightspace OAuth 2.0 framework); SAML 2.0 SSO

---

### Absorb LMS

- **Description:** Cloud LMS with REST API and xAPI support, OAuth 2.0 (authorization code) and OpenID Connect authentication. Targets corporate training and compliance use cases.
- **API Documentation:** https://docs.myabsorb.com/docs/integration-api/
- **Authentication Guide:** https://docs.myabsorb.com/docs/integration-api/authentication/oauth
- **Standards:** REST/JSON; OpenAPI; xAPI; LTI 1.3
- **Authentication:** OpenID Connect (authorization code flow); access tokens valid 4 hours; refresh tokens supported

---

### Blackboard Learn (Anthology)

- **Description:** Enterprise LMS widely used in higher education. REST API allows creating users, pulling assessments, grade data, calendar management, and LTI tool registration.
- **API Documentation:** https://blackboard-faq.com/blackboard-developer-api
- **Developer Portal:** https://developer.anthology.com/
- **LTI Implementation Guide:** https://blackboard.github.io/lti/tutorials/implementation-guide
- **Standards:** REST/JSON; LTI 1.3 (provider and consumer); xAPI; SAML 2.0
- **Authentication:** OAuth 2.0 (client credentials and authorization code flows)

---

## Notes

**Evolving standards to watch:**

- **IEEE P2247** (Adaptive Instructional Systems) is still maturing. Monitor the IEEE LTSC active working groups (https://sagroups.ieee.org/ltsc/workgroups/) for finalised interoperability interfaces that will define how open-source adaptive platforms describe student models and domain models.

- **1EdTech Comprehensive Learner Record (CLR) 2.0** is emerging as the standard for portable achievement and credential records across institutions — relevant if the platform issues competency badges or certificates.

- **AI Transparency and Explainability**: There is currently no formal standard for explaining AI-driven adaptive recommendations to learners. This is an active gap; GDPR Article 22 and emerging EU AI Act requirements (for high-risk AI systems in education) will increasingly require explainable decision logic in adaptive recommendation engines. The EU AI Act classifies AI systems used in education as high-risk under Annex III.

- **SCORM deprecation timeline**: While SCORM 1.2 remains widely deployed, most new enterprise and higher-education procurement specifications now require xAPI/cmi5 and LTI 1.3 as primary standards. A new open-source adaptive platform should treat xAPI + cmi5 as the primary runtime standard and offer SCORM import as a legacy compatibility layer.
