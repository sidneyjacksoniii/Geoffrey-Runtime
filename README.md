# Geoffrey Runtime

> A deployed local-first automation project demonstrating systems integration, governed execution, and human-centered reliability.

Geoffrey Runtime is the customer-facing software project by **Sidney Jackson III (Jack)**. It explores how web experiences, Apple Shortcuts, native apps, household devices, and optional AI assistance can be connected without treating probabilistic AI output as trusted execution.

**Live project:** https://geoffreyruntime.com/  
**Product contact:** jack@geoffreyruntime.com  
**Architecture / professional portfolio:** https://jacksonwest.io/

---

**[Jackson-West and Geoffrey Runtime roadmap](docs/jackson-west/roadmap.md)** · What works today, the order of planned updates, and what each release needs to prove.

## Start with the shipped work

### Radio V1 — retired launcher, historical case study

Radio V1 runs on the listener’s iPhone. The Radio shortcut handles station selection. When the listener chooses **This Device**, it launches the installed station shortcut, which plays its Apple Music playlist, and then stops the Radio shortcut before it enters the remote request path. The public Jack Danielles Radio station shortcut has one action: Play Music.

```mermaid
flowchart LR
  R["Radio V1: choose a station"] --> T["This Device"]
  T --> S["Installed station shortcut"]
  S --> M["Apple Music on the same iPhone"]
```

**Availability:** The Radio V1 launcher is no longer offered here for new installs. [Jack Danielles Radio](https://www.icloud.com/shortcuts/f1b423b41e624e9d89fb290ad94674b7) remains available separately. Apple Music access may be required.

**Why separate the shortcuts?** A compatible station can be added without rewriting playback in the launcher. A station needs an installed shortcut whose name matches the launcher’s station entry; a menu entry alone doesn’t install a station. Future playback on a separately configured device is a different path: Geoffrey Runtime can integrate with Jackson-West for authorized routing to a registered executor. Installing Radio V1 grants no remote access. Multi-device and speaker routing are not part of the public V1 release.

**Verified scope:** A fresh install played locally on a second iPhone without Jackson-West. That check does not establish playback for every station, device, or account.

### Estelle’s Kitchen — deployed systems-integration case study

[Estelle’s Kitchen](docs/estelles-kitchen/README.md) is a live household meal-planning and grocery workflow connecting a published web experience to Apple Shortcuts and Apple Reminders.

The project demonstrates:

- requirements and integration design
- explicit system boundaries
- failure-state design
- browser → native-app handoff
- acceptance testing on a real device
- transparent known limitations
- AI-assisted implementation with human-owned architecture, verification, and release decisions

**Best engineering entry points:**

- [Project overview](docs/estelles-kitchen/README.md)
- [Engineering case study](docs/estelles-kitchen/engineering-case-study.md)
- [Architecture](docs/estelles-kitchen/architecture.md)
- [Live experience](https://geoffreyruntime.com/estelles-kitchen/)
- **[Runtime architecture and evidence map](docs/jackson-west/architecture.md)** — The current public-safe map of local, remote, distributed, messaging, scheduling, AI-fallback, and receipt boundaries, with implemented, staged, and unverified status.
- **[Jackson-West: Engineering a Governed Distributed Execution Platform](docs/jackson-west/governed-distributed-execution-platform.md)** — A sanitized case study of authenticated intake, deterministic policy, registered-executor routing, receipt-gated state, heartbeat availability, and Apple Shortcuts integration. Private Jackson-West source, identifiers, endpoints, credentials, and production logs remain excluded.
- **[Shared Information and Governed Execution](docs/jackson-west/shared-information-and-governed-execution-v0.2.md)** — Version 0.2 distinguishes direct local use from governed requests, documents the public Kitchen information contract, and narrows what software receipts and private household demonstrations establish.

### One historical cross-system acceptance test

On October 5, 2026, an earlier grocery-helper version was exercised from the live Today recipe flow through Apple Shortcuts to a selected Apple Reminders list. All seven ingredient reminders in that test arrived successfully.

That result is intentionally scoped: it is historical evidence of one real end-to-end acceptance run, not a claim of universal compatibility or production-scale reliability. The current public helper is narrower: it exports only today's meal and writes to the fixed list name **Estelle Groceries**.

---

## What Geoffrey Runtime is

Geoffrey Runtime is a local-first automation architecture built around a simple rule:

> **AI may interpret a request, but deterministic software decides whether and how it can execute.**

The system separates request intake, validation, policy, execution, device interaction, and evidence/receipt handling.

```mermaid
flowchart LR
  A[Voice, buttons, schedules, messages, web] --> B{Validated path}
  B -->|direct local control| L[Local Shortcut or capability]
  B -->|governed command| I[Authenticated intake]
  I --> V[Schema, freshness, identity, and replay checks]
  V --> P{Deterministic policy}
  P -->|deny| X[Denied or failed]
  P -->|known route| R[Registered executor route]
  P -->|unresolved and eligible| AI[Optional AI interpretation]
  AI --> V2[Structured candidate revalidation]
  V2 --> P
  R --> E[Shortcut or registered local executor]
  E --> C[Separately correlated software result]

  B -->|validated state report| SI[State validation]
  SI --> SC[Atomic canonical state commit]
  SC --> M[Durable mirror intent]
  M --> H[Mirror handoff]
  H --> MA[Confirmed application only when proved]
  SC --> Q{Eligible configured rule?}
  Q -->|no| N[State remains committed]
  Q -->|yes and authorized| R

  C -. physical outcome needs separate evidence .-> O[Observed physical effect]
```

These paths are intentionally distinct. Direct local control does not require Jackson-West. A governed command is authorized before execution. A validated state report can commit canonical state before any mirror or later rule-driven action finishes; mirror handoff, confirmed application, software completion, and physical evidence are separate claims.

When deterministic routing cannot resolve an eligible request, an AI model may return a structured candidate. The candidate re-enters validation and policy before execution.

**AI never directly controls devices.** Jackson-West authorizes governed requests; Apple Shortcuts and registered executors communicate or act; receipts establish the software result without automatically proving the physical-world state.

See [Runtime architecture and evidence map](docs/jackson-west/architecture.md) for responsibility boundaries, messaging and cloud paths, scheduling, household isolation, and current verification status.

---

## Engineering themes demonstrated

### Systems integration

Geoffrey Runtime connects browser experiences, Apple Shortcuts, Apple Reminders, personal devices, and automation services while documenting where one system stops being able to verify another.

### Reliability and failure semantics

The project distinguishes:

- request accepted vs. action executed
- app handoff vs. verified completion
- local execution vs. governed execution
- current data vs. unavailable data
- observed test results vs. broader reliability claims

### Governance and execution boundaries

Customer-editable local automation is not treated as a security boundary. Optional Jackson-West services enforce their own authentication and authorization independently.

### Product and customer communication

Failure states, retry behavior, permissions, known limitations, and unsupported behavior are documented as part of the product contract rather than hidden behind success-path demos.

---

## Selected capabilities

- **Estelle’s Kitchen:** published meals, recipe browsing, today's ingredient review, fixed-list Apple Shortcuts → Reminders handoff
- **Radio V1:** [historical local playback case study](#radio-v1--retired-launcher-historical-case-study)
- **Runtime request model:** request IDs, validation, policy checks, execution, receipts/status
- **Home automation concepts:** scenes, announcements, device coordination, state and runtime locks
- **Vehicle-control concepts:** bounded Tesla control flows and simulated public demos
- **AI orchestration:** optional structured interpretation followed by deterministic validation

Some production implementation, credentials, household data, and private Jackson-West services are intentionally not published in this repository.

---

## Repository map

```text
docs/       Engineering documentation and case studies
examples/   Public examples and traces
runtime/    Public runtime-related implementation, where included
schemas/    Request / contract schemas
shortcuts/  Public Shortcut-related materials
```

For the strongest example of shipped engineering work, start with:

**[docs/estelles-kitchen/engineering-case-study.md](docs/estelles-kitchen/engineering-case-study.md)**

For a safe public example of the governed execution contract, see:

**[examples/public-execution-trace.md](examples/public-execution-trace.md)** — a synthetic request → validation → policy → execution → receipt trace with fictitious identifiers and no private endpoints, credentials, household identifiers, or internal policy rules.

### Public front door, private execution

The website can accept a request without giving it authority to control a device. In the V2 design, the Mac initiates the connection to collect queued work; the website does not need to initiate a connection to the Mac. Deterministic policy decides whether a request can be sent to a registered executor. Unmatched requests go to review; AI does not execute them. A wake signal and an execution receipt are different things.

**Synthetic example:** A demo button asks for the state of a fictitious lamp. “Queued” means the request was accepted for processing, not that the lamp was read. If the executor returns no matching receipt, the outcome remains unknown. A read-only receipt can report the observed state; it cannot prove the system changed it.

This repository publishes selected documentation and demonstrations, not Jackson-West Core, live credentials, private endpoints, or household records.

---

## Current project status

Geoffrey Runtime is an actively developed personal-automation product and architecture. Some experiences are deployed today; others are prototypes, architecture references, or works in progress.

- **Working or live-evidenced in bounded scopes:** the public project and Kitchen experience; selected local Shortcuts; selected governed paths already described in the dated case studies.
- **Installed legs, not a verified end-to-end gateway:** inbound and outbound customer-message components have been inspected independently, but no full gateway round trip or live multi-customer isolation result is established.
- **Staged and disabled:** relay-gateway and phone-executor hardening candidates, plus a three-level AI fallback candidate. Their isolated test results are not production evidence.
- **Isolated-tested, not deployed:** an extended weekday morning-rule window and a separate weekend Awake-triggered Morning Lights rule.
- **V2, partial live evidence:** a test request reached the Mac through the hosted intake, and a test message started a read-only Shortcut on an unlocked phone. These were separate checks. They do not establish a verified device receipt, unattended locked-phone operation, a physical state change, or a production cutover.
- **Planned or unresolved:** universal receiver-side enforcement, unique physical-device identity, live multi-household isolation proof, and a verified background AI wake.

The public site and cloud projection are separate from the Mac control plane and from optional AI reasoning. Website availability does not prove that a household command can execute, and a Mac-offline execution test has not been completed.

The repository deliberately avoids claiming scale, uptime, compatibility, or enterprise readiness that has not been measured. The Radio V1 section above documents the public local installer. Configured Radio features have separate availability and are not implied by the V1 download.

---

## Development approach

The project is owner-directed across:

- problem definition
- requirements
- architecture
- integration choices
- acceptance criteria
- testing and review
- release decisions

Implementation is AI-assisted. Generated work is treated as untrusted until inspected or tested against the relevant system boundary.

This distinction is important to the project: AI assistance accelerates implementation, but responsibility for requirements, verification, and release remains human-owned.

---

## Product and service boundary

**Geoffrey Runtime** is the customer-facing software and public project.

**Jackson-West** is the private service boundary used for selected governed capabilities. It is not required for every local capability, and editing a local Shortcut does not grant Jackson-West authorization.

Geoffrey Runtime LLC owns the customer-facing project. Sidney Jackson III (Jack) is the founder and developer.

---

## Licensing

This repository contains source-available material as well as public documentation. See [LICENSE](LICENSE) for the current terms.

Private Jackson-West technology, credentials, personal household records, and non-public production implementation remain outside this repository.

For Geoffrey Runtime product inquiries: **jack@geoffreyruntime.com**

For architecture, professional work, and hiring information: **https://jacksonwest.io/**
