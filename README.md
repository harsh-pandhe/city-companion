<div align="center">

# City Companion — Privacy-First Urban Mobility & Telemetry Platform

**Hyper-local commuter hazard assistant paired with consented, home/work-stripped trajectory analytics for urban planners.**

<p>
  <img src="https://img.shields.io/badge/Status-Phase_4_%C2%B7_Flutter_Launch_Plan_Ready-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `city-companion`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `city-companion-core`.

## Overview

City Companion: privacy-first urban mobility assistant and consented anonymized trip-trajectory analytics platform for city planners (TypeScript, Expo, Express, Prisma). Public docs & updates.

## Key Capabilities

- **Deliberate Double-Life Architecture**: Delivers live hyper-local hazard/closure alerts to commuters while generating aggregated origin-destination insights for planners.
- **Privacy as a Hard Gate**: Home and work zones are stripped at collection, trajectories are validated server-side, and planners receive only aggregated metrics.
- **AI Survey & Field-Verified Telemetry**: Gemini-assisted commuter surveys and high-fidelity GPS trace collection verified in field drives.

## High-Level Architecture

```mermaid
flowchart LR
  Commuter["Mobile Commuter App (Consent + Hazard Alerts)"] --> Filter["Home/Work Stripping & Privacy Gate"]
  Filter --> Store["Express + Prisma Telemetry Store"]
  Store --> Planner["Aggregated Urban Planner Analytics & AI Surveys"]
```

## Technology Stack

| Component / Technology |
|---|
| `TypeScript` |
| `Expo / React Native` |
| `Express` |
| `Prisma` |
| `PostgreSQL` |
| `Gemini 2.5 Flash` |

## Latest Updates

### Phase 4 & Field Verification (2026-09-15)
- Completed field-drive E2E verification, GDPR flows, planner analytics suite, and multi-doc Flutter Play Store launch plan.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
