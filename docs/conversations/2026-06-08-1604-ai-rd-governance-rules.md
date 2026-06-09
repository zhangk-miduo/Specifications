# Conversation Record: AI-Era R&D Governance Specification

## Session Context

- Date: 2026-06-08
- Project: Specifications / 研发规范
- Topic: Build an up-to-date software R&D governance outline, calibrated by large-company practices, AI trends, and CMMI 3.0.

## Conversation Content

### 1. Initial R&D Specification Outline

The user asked what a software R&D specification should contain.

The response proposed a broad outline covering:

- General principles
- R&D process
- Requirements management
- Technical design
- Coding standards
- Code management
- Testing
- Build and release
- Operations and monitoring
- Security
- Documentation
- Quality management
- Collaboration
- Appendix templates and checklists

### 2. Review as an Internet Company Technical Director

The user asked to review and correct the outline from the perspective of a technical director at an internet company.

The response challenged the outline with questions about:

- Company stage and team size
- Objectives of the specification
- Differentiated processes for different project types
- Role ownership and supervision
- Quality gates
- Online stability
- Data security and privacy compliance
- R&D efficiency
- Technical debt governance
- Continuous updates to the specification

The outline was corrected to emphasize:

- Full lifecycle governance
- Role responsibilities
- Requirement and design review
- System stability
- Security and compliance
- Technical debt
- Quality gates
- Continuous improvement

### 3. Review from Large-Company R&D Leadership Perspectives

The user asked to simulate perspectives from well-known companies such as Fxiaoke, Youzan, Tencent Cloud, and Alibaba Cloud.

The response analyzed different concerns:

- Enterprise SaaS: standard product vs. customization, multi-tenant isolation, customer success feedback loops
- Merchant SaaS: transaction continuity, payment and order safety, high-concurrency campaigns, compensation mechanisms
- Cloud services: SLA/SLO, multi-region and multi-AZ design, resource scheduling, product lifecycle
- Large-scale platform engineering: automated gates, unified platforms, technology red lines, architecture governance

The revised outline added:

- System classification and quality gates
- SaaS and multi-tenant governance
- Business continuity
- High-concurrency and capacity protection
- Cloud service lifecycle
- Platform engineering
- Technical debt and architecture governance
- R&D efficiency and quality metrics

### 4. Expert Review Against AI Development Trends

The user asked whether the specification should be redefined according to AI trends and requested an expert review to avoid an outdated standard.

The response concluded that a traditional "requirements-design-development-test-release" specification is no longer sufficient.

Key AI-era additions included:

- AI-assisted R&D governance
- AI-generated code governance
- AI Agent usage rules
- AI application development standards
- Prompt engineering standards
- RAG knowledge base standards
- Model evaluation and model governance
- AI safety, cost, and performance governance
- Intelligent R&D platform capabilities

Important principles were defined:

- AI first, engineering safeguards
- Human accountability, AI assistance
- Traceability and auditability
- Data security first
- Evaluation-driven AI application delivery

### 5. Reverse Calibration by CMMI 3.0

The user asked to reverse-calibrate the specification using CMMI 3.0.

The response assessed that the previous version was rich in content but needed stronger process institutionalization.

CMMI-inspired gaps and corrections included:

- Governance mechanisms
- Organizational process asset management
- R&D planning and estimation
- Project monitoring and deviation control
- Requirements traceability
- Technical decision records
- Verification vs. validation distinction
- Configuration and baseline management
- Process quality assurance
- Measurement and quantitative management
- Risk and opportunity management
- Supplier and third-party dependency management
- Root cause analysis and continuous improvement

The final positioning became:

> A software R&D capability maturity governance system for the AI era.

### 6. Project Rule and Documentation Request

The user requested:

- Generate a Markdown document.
- For every new window dialogue, create a new document to record the conversation content and key summarized conclusions.
- Write this rule into the project's global rules.

Implementation performed in this session:

- Added project-level Cursor rule file:
  - `.cursor/rules/global.mdc`
- Added this conversation record:
  - `docs/conversations/2026-06-08-1604-ai-rd-governance-rules.md`

## Key Conclusions

1. The project should not maintain a traditional software R&D specification only.
2. The specification should evolve into an AI-era software R&D and intelligent engineering governance system.
3. The system should combine:
   - Internet company engineering practices
   - SaaS and cloud product governance
   - AI-assisted R&D governance
   - AI application development governance
   - CMMI 3.0-style process capability management
4. Future conversations must be recorded as Markdown files under `docs/conversations/`.
5. Each record should include chronological conversation content and key summarized conclusions.

## Follow-Up Actions

- Continue expanding the formal R&D specification document based on the final AI-era and CMMI-calibrated outline.
- When opening a new Cursor dialogue window, create a new Markdown record before or during the work.
- Keep project rules updated if the documentation process changes.

### 7. Consolidated R&D Specification Document

The user requested a consolidated Markdown document named `软件研发规范.md` that summarizes all discussion results from the conversation.

Implementation performed:

- Added `软件研发规范.md` at the repository root.
- Consolidated the earlier conclusions into a single general specification document.
- The document covers:
  - AI-era software R&D governance positioning
  - Document system design using a general specification plus specialized standards
  - Internet company, SaaS, and cloud product governance concerns
  - AI-assisted development and AI application governance
  - CMMI 3.0 reverse calibration
  - Roles, processes, quality gates, security, stability, measurement, and continuous improvement

