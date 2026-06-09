# Conversation Record: Vendor R&D Standards Research

## Session Context

- Date: 2026-06-09
- Project: Specifications / 研发规范
- Topic: Research how major software vendors build R&D standards, engineering governance, DevOps, quality gates, and AI-era development governance.

## User Requests

### 1. Research major software vendors' standards

The user asked in Chinese:

> 请调研各大软件厂商的规范，例如：有赞、纷享销客、腾讯、阿里等知名厂家（其他你可以发挥），他们各自对这块分别怎么建设

The request was interpreted as a research task about how well-known software vendors build software R&D specifications, engineering standards, quality governance, DevOps platforms, and related process mechanisms.

## Assistant Actions and Decisions

### 1. Researched public vendor practices

The research covered publicly available materials from:

- Youzan
- Fxiaoke
- Tencent
- Alibaba
- Meituan
- ByteDance
- Huawei
- Baidu
- JD.com

The research focused on:

- R&D standards and governance systems
- Coding standards
- Code review and branch governance
- CI/CD and DevOps practices
- Quality gates
- Security and compliance checks
- R&D effectiveness measurement
- SaaS / PaaS and multi-tenant governance
- AI-assisted development governance

### 2. Added a dedicated research document

Implementation performed:

- Added `docs/research/vendor-rd-standards-research.md`

The document summarizes:

- Overall trends across major vendors
- Vendor-by-vendor practices
- A horizontal comparison table
- A seven-layer construction model for R&D standards
- Recommendations for the current `软件研发规范.md`
- A staged construction path from documentation to tool-based gates, platformization, measurement, and AI-era governance

## Key Conclusions

1. Major vendors do not treat R&D standards as static documents only.
2. Their practices usually combine:
   - Standards documents
   - Templates and checklists
   - Toolchains
   - DevOps platforms
   - Automated scanning
   - Quality gates
   - Metrics and dashboards
   - Continuous improvement mechanisms
3. Alibaba is a strong reference for rule classification and plugin-based coding guideline enforcement.
4. Tencent, Huawei, Baidu, and JD.com are strong references for one-stop DevOps platforms and quality gates.
5. Youzan is a strong reference for lightweight tool-based standards, templates, CI checks, and project governance.
6. Fxiaoke is a strong reference for SaaS / PaaS, low-code/high-code extension, sandbox, change sets, tenant isolation, and customer environment governance.
7. Meituan and ByteDance are strong references for digitalized engineering effectiveness, platform engineering, and AI-era coding quality governance.
8. The key pattern is:

> R&D standards should be platformized, tool-enforced, quality-gated, data-measured, and continuously iterated.

## Follow-Up Actions

- Use the research document as a reference for refining `软件研发规范.md`.
- Consider splitting the main specification into dedicated standards:
  - Coding standard
  - Code management and review standard
  - Testing and validation standard
  - Release and change management standard
  - Security and privacy compliance standard
  - AI-assisted development standard
  - R&D effectiveness measurement standard
- For each standard rule, define:
  - Rule level
  - Scope
  - Enforcement method
  - Owner
  - Exception process
