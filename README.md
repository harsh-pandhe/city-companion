<div align="center">

# City Companion — Privacy-First Urban Mobility & Telemetry Platform

**Hyper-local commuter hazard assistant paired with consented, home/work-stripped trajectory analytics for urban planners.**

<p>
  <img src="https://img.shields.io/badge/Domain-Privacy--Preserving_Smart_Mobility-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Phase_4_%C2%B7_Flutter_Launch_Plan_Ready-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `city-companion`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `city-companion-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Municipal traffic planners desperately need origin-destination and hazard telemetry, yet naive GPS tracking apps expose citizens' home and workplace addresses.

### The Solution
**City Companion** runs a deliberate **double life**: commuters get real-time hazard, closure, and construction alerts with rewards, while **home/work zones are stripped before storage** so urban planners only ever see anonymized, server-validated movement analytics and Gemini-assisted commuter surveys.

### Key Capabilities
- **Deliberate Double-Life Architecture**: Delivers live hyper-local hazard/closure alerts to commuters while generating aggregated origin-destination insights for planners.
- **Privacy as a Hard Gate**: Home and work zones are stripped at collection, trajectories are validated server-side, and planners receive only aggregated metrics.
- **AI Survey & Field-Verified Telemetry**: Gemini-assisted commuter surveys and high-fidelity GPS trace collection verified in field drives.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Privacy Gate** | `Home/work zone stripping` | Sensitive endpoints stripped on collection; server-side trajectory validation |
| **Field Validation** | `Drive-tested E2E` | High-fidelity GPS traces and Gemini 2.5 Flash surveys verified in field drives |
| **Compliance** | `GDPR-ready flows` | Consent, export, and deletion endpoints built into Express + Prisma API |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Commuter["Mobile Commuter App (Consent + Hazard Alerts)"] --> Filter["Home/Work Stripping & Privacy Gate"]
  Filter --> Store["Express + Prisma Telemetry Store"]
  Store --> Planner["Aggregated Urban Planner Analytics & AI Surveys"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant App as Commuter Mobile App
  participant Gate as Privacy & Home/Work Stripper
  participant API as Express + Prisma API
  participant Planner as Urban Planner Dashboard
  App->>Gate: Consented trip trace + hazard report
  Gate->>API: Forward anonymized trajectory (no home/work)
  API-->>App: Live hazard alerts & reward points
  Planner->>API: Query aggregated corridor heatmaps & AI surveys
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Consented: User Enables Mobility Sharing
  Consented --> Stripped: Remove Home/Work Polygons
  Stripped --> Validated: Server-Side Speed/Noise Check
  Validated --> Aggregated: Exposed Only in Planner Aggregates
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Commuter Assistant** | Expo / React Native | Live hazard map, incident reporting, rewards, and AI survey cards. |
| **Privacy Anonymizer** | Hard Gate Pipeline | Strips home/work coordinates and enforces minimum aggregation thresholds. |
| **Planner Console** | Analytics & AI Surveys | Aggregated corridor flows, repair backlog tracking, and Gemini survey synthesis. |

### Technology Stack
`TypeScript` `Expo / React Native` `Express` `Prisma` `PostgreSQL` `Gemini 2.5 Flash`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Phase 4 Field-Drive E2E & GDPR Flows** | `Completed` | Verified high-fidelity GPS traces, planner analytics, and Gemini 2.5 Flash surveys. |
| **Flutter Rewrite & Play Store Launch** | `Planned` | Detailed multi-doc Flutter launch plan prepared. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Opened public product showcase and privacy architecture overview; source code stays private.

### Phase 4 & Field Verification (2026-09-15)
- Completed field-drive E2E verification, GDPR flows, planner analytics suite, and multi-doc Flutter Play Store launch plan.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Can urban planners identify individual commuters?</strong></summary>

No — home/work zones are stripped and planner views only expose aggregated corridor analytics.

</details>

<details>
<summary><strong>Where is the private repo?</strong></summary>

Maintained privately in `city-companion-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

