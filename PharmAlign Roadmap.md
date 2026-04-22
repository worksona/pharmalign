# PharmAlign Roadmap

**Version:** 1.10
**Status:** Active
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Purpose

This document is the master development roadmap for the **PharmAlign documentation corpus**. Its singular governing principle is: **build the corpus before building the code.** Every document produced under this roadmap removes ambiguity, eliminates developer guesswork, and reduces costly rework later in the project lifecycle.

The roadmap is organized into five sequential phases. Each phase must be substantially complete before the next begins. All items are tracked as checkboxes so progress is visible at a glance. When an item is completed, its checkbox is marked and the document version is incremented.

This document does not govern code. It governs the **written knowledge base** — architecture, logic, schema, rules, compliance posture, and operational procedures — that the code will eventually be derived from.

---

## 2. Corpus Inventory

The following documents form the PharmAlign corpus as of the initial roadmap date. Status reflects the state at the time of the first corpus review (2026-04-08).

| Document | Version | Status | Type |
| :--- | :---: | :--- | :--- |
| `PharmAlign Product Description Document (PDD) V1.4.md` | 1.4 | Approved for Development | Vision & Strategy |
| `PharmAlign Software Architecture Document (SAD) V1.4.md` | 1.4 | Approved for Development | Architecture |
| `PharmAlign Technical Design Document (TDD) V1.9.md` | 1.9 | Approved for Development | Technical Design |
| `PharmAlign PPP (Pharmacy Process Policy) Rule Engine V1.3.md` | 1.3 | Approved for Development | Domain Logic |
| `PharmAlign UI Design Master V2.1.md` | 2.1 | Draft | UI Design |
| `PharmAlign Glossary and Terminology V1.3.md` | 1.3 | Working Draft | Terminology & Definitions |
| `PharmAlign Database Schema Document (DSD) V1.0.md` | 1.0 | Draft | Database Schema |
| `PharmAlign PPP Rule Catalog V1.0.md` | 1.0 | Draft | PPP Rule Logic |
| `findings.md` | — | Active (Pending Items) | Living Review Log |
| `rules/COMMENTING_RULES.md` | 1.0 | Active | Authoring Governance |
| `rules/IMAGE_RULES.md` | 1.0 | Active | Authoring Governance |
| `rules/MARKDOWN_STANDARDS.md` | 1.0 | Active | Authoring Governance |
| `rules/README.md` | 1.0 | Active | Authoring Governance |
| `deprecated/PharmAlign UI Design_ Anchors & Alerts.md` | 1.0 | Deprecated | UI Design (Superseded) |
| `deprecated/PharmAlign UI Design_ System Tray & Command Center.md` | 1.0 | Deprecated | UI Design (Superseded) |
| `deprecated/README.md` | — | Active | Deprecated Archive Index |

---

## 3. Gap Analysis Summary

The following categories of documents are absent from the corpus. Each gap maps to one or more phases in Section 4 through 8.

| Gap | Risk if Absent | Phase |
| :--- | :--- | :---: |
| Unified UI Design Document | Developer cannot determine which UI pattern to build | 1 |
| ~~Glossary & Terminology~~ | ~~Inconsistent terminology drifts across all documents~~ | ~~2~~ ✅ |
| ~~Database Schema Document (DSD)~~ | ~~Developer has no authoritative table/column definitions~~ | ~~2~~ ✅ |
| ~~PPP Rule Catalog~~ | ~~Rule Engine has no enumerated payload to enforce~~ | ~~2~~ ✅ |
| API Specification Document | Client-server boundary is undefined and uncontracted | 2 |
| Regulatory Source Index | No defined input syllabus for the PPP Teacher process | 3 |
| PMS Integration Specification | Highest technical fragility point has no written definition | 3 |
| Security & Compliance Document | PIPEDA/PHIPA posture and threat model are undocumented | 3 |
| Test Plan & QA Strategy | Clinical system has no acceptance criteria before coding begins | 4 |
| Installation & Deployment Guide | No documented procedure for standing up the system | 4 |
| Master Document Registry | Growing corpus has no authoritative index | 5 |
| `/images/` directory with diagrams | Architecture and UI described in prose only, no visual artefacts | 5 |

---

## 4. Phase 1 — Housekeeping: Close Open Items in Existing Documents

Resolve all known inconsistencies and open items in the existing corpus before adding new documents. All open items are sourced from `findings.md`.

- [x] **1a. Resolve UI Design conflict** — `PharmAlign UI Design Master V2.0.md` produced. Four-component architecture formalised (Tray, Command Center, Precision Anchors, Blocking Overlay). Both V1.0 UI documents deprecated. `findings.md` item 1.3 closed. ✅
- [x] **1b. Begin Glossary working draft** — `PharmAlign Glossary and Terminology V1.0.md` created. All terms sourced from PDD V1.4, SAD V1.3, TDD V1.5, PPP Rule Engine V1.2, and UI Design Master V2.1. Sections A–W populated. WHD, Confidence Threshold, and PII Scrubber flagged as pending. ✅
- [x] **1c. Add PII-Scrubber spec and confidence threshold to TDD** — TDD updated to V1.6. PII Scrubber specified in Section 7.3 (10 PHI fields, 6 regex patterns, position-scrubbing for names, fail-safe, audit logging). Confidence Threshold defined at `0.72` in Section 4.4.1 (composite score: Presence 0.4 + Format 0.4 + Roundtrip 0.2). Glossary updated to V1.1, both pending flags removed. `findings.md` item 4.2 closed. ✅
- [x] **1d. Standardise Node B/C connection method** — SAD updated to V1.4: Section 5.1 `(shared folder access)` removed; Section 5.4 added with full REST API specification (governing rule, characteristics table, 6 endpoint categories, Degraded Mode). TDD updated to V1.7: Section 2.1 rewritten with explicit REST-API-only rule and prohibition on direct SQLite access. `findings.md` item 4.3 closed. ✅
- [x] **1e. Promote TDD and PPP Rule Engine to Approved** — TDD updated to V1.9: status `Approved for Development`. PPP Rule Engine updated to V1.3: status `Approved for Development`, Change Log section added. All Phase 1 housekeeping items are now complete. ✅

---

## 5. Phase 2 — Foundation Documents

These four documents are the minimum viable corpus required before handing the project to a developer. No code should be written until all four exist in a reviewed draft state.

- [ ] **2a. Glossary & Terminology Document** — Single authoritative definitions for every domain term, acronym, and proper noun used across the corpus. Covers: PPP, DAW code, ODB, PMS, WHD, Clawback, Local Ingestion Engine, PMS Observer, Overlay Manager, Node A/B/C, WAL mode, PIPEDA, PHIPA, and all other recurring terms.
- [x] **2b. Database Schema Document (DSD)** — `PharmAlign Database Schema Document (DSD) V1.0.md` created. 6 tables defined: `prescriptions_wip` (24 cols, lifecycle enum), `ppp_rules` (15 cols, Rule ID convention, rule logic payload), `audit_log` (11 cols, 19 event types, immutability spec), `wip_state` (12 cols, Degraded Mode flag), `patient_history` (13 cols, ATC drug class), `schema_migrations` (migration versioning). 13 indexes, FK summary, schema migration framework, and Mermaid ERD included. ✅
- [x] **2c. PPP Rule Catalog** — `PharmAlign PPP Rule Catalog V1.0.md` created. 11 rules defined across 6 categories: DAW (2), LU (2), QTY (2), DUP (2), OP (2), LIC (1). Each rule includes Rule ID, severity, payer scope, system action, pseudocode trigger, alert message, source citation, and validation status. 7 pending rules identified (requires Phase 3a Regulatory Source Index). Payer code reference table and Teacher AI logic-type notes in appendices. ✅
- [ ] **2d. API Specification Document** — Formal interface specification for: (a) the internal PharmAlign REST API between Node B/C and Node A (all endpoints, request/response schemas, error codes, authentication), and (b) the Ollama/DeepSeek API interface (prompt templates, request payload format, response schema, failover and timeout behaviour).

---

## 6. Phase 3 — Domain Depth Documents

These documents eliminate the highest-risk technical and compliance unknowns. They should be drafted before integration work begins.

- [ ] **3a. Regulatory Source Index** — A catalogued, versioned inventory of all external regulatory and payer documents used as input to the PPP Teacher process. Each entry must include: document title, issuing authority, document version, effective date, jurisdiction, and file storage location. Defines the formal "syllabus" for PPP rule generation.
- [ ] **3b. PMS Integration Specification** — Detailed per-PMS integration design for McKesson Propel (primary) and PharmaClik Rx (secondary). Must cover: window title detection patterns, `uiautomation` field identifiers and tree paths, injection macro targets, known fragile or version-sensitive hooks, fallback strategies, and a test matrix.
- [ ] **3c. Security & Compliance Document** — Comprehensive security posture document covering: PIPEDA and PHIPA compliance mapping, data classification tiers (PHI vs operational vs telemetry), threat model, PII-Scrubber regex specification, license key structure and cryptographic signing process, SQLCipher key management, Nuitka binary signing, and the telemetry sanitisation pipeline.

---

## 7. Phase 4 — Quality and Operations Documents

These documents must exist before the system enters any testing or deployment phase.

- [ ] **4a. Test Plan & QA Strategy** — Defines test types (unit, integration, system, and clinical UAT), coverage requirements per module, acceptance criteria for clinical safety rules, regression suite structure, and formal sign-off authorities per test tier. Must address the unique requirements of a system that intercepts keystrokes and blocks clinical transactions.
- [ ] **4b. Installation & Deployment Guide** — Step-by-step operational procedures for: Node A setup (GPU drivers, Ollama installation and model download, SQLite initialisation, Nuitka binary deployment), Node B/C client installation, license key provisioning, `watchdog.exe` configuration, and the rule set update procedure.

---

## 8. Phase 5 — Corpus Governance

These items formalise the corpus as a managed, discoverable, and maintainable artefact set.

- [ ] **5a. Master Document Registry** — A new file `DOCUMENT_REGISTRY.md` in the `/rules/` folder that lists every corpus document with its filename, version, status, owner, last-reviewed date, and any documents it directly depends on. The registry must be updated whenever a document is created, revised, or deprecated.
- [ ] **5b. `/images/` directory and diagram artefacts** — Create the directory structure defined in `rules/IMAGE_RULES.md`. Produce the following minimum diagram set: Node A/B/C deployment topology (SAD Section 5), 6-layer logical architecture stack (SAD Section 3), PPP rule evaluation flow (PPP Rule Engine Section 4), UI wireframes for the resolved design pattern (Phase 1a), and the database entity-relationship diagram (Phase 2b).
- [ ] **5c. `findings.md` close-out and rename** — Once Phase 1 through 4 items are complete, update `findings.md` to reflect all resolved items, archive any remaining open points as new tracking entries, and rename the file to `REVIEW_LOG.md` to signal its permanent role as the project's living decision and issue log.

---

## 9. Authoring Priority Order

When only one document can be worked on at a time, use this ranked sequence:

1. **UI Design Decision** (Phase 1a) — unblocks all visual development and closes the most visible current ambiguity.
2. **Glossary** (Phase 2a) — anchors consistent language across every document that follows.
3. **Database Schema Document** (Phase 2b) — the first question any developer will ask.
4. **PPP Rule Catalog** (Phase 2c) — the domain-critical logic payload the entire system is built to enforce.
5. **API Specification** (Phase 2d) — defines the client-server contract before any network code is written.
6. **PMS Integration Specification** (Phase 3b) — the highest technical risk item in the build.
7. **Security & Compliance Document** (Phase 3c) — closes multiple open `findings.md` items and is required for any client-facing review.
8. **Regulatory Source Index** (Phase 3a) — validates and formalises the PPP Teacher's inputs.
9. **Test Plan & QA Strategy** (Phase 4a) — required before any module handoff.
10. **Installation & Deployment Guide** (Phase 4b) — required before any customer pilot.
11. **Master Document Registry** (Phase 5a) — formalises corpus management.
12. **`/images/` diagrams** (Phase 5b) — visual artefacts to accompany the approved written corpus.
13. **`findings.md` close-out** (Phase 5c) — final governance step.

---

## 10. Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-04-08 | FC | Initial roadmap created from corpus gap analysis. All phases defined. |
| 1.1 | 2026-04-08 | FC | Phase 1a complete. UI Design Master V2.0 created. Both V1.0 UI docs deprecated. Corpus inventory updated. Gap row for Unified UI Design marked resolved. |
| 1.2 | 2026-04-08 | FC | `deprecated/` folder created. Both deprecated UI docs moved to `deprecated/`. `deprecated/README.md` added as archive index. Corpus inventory paths updated. |
| 1.3 | 2026-04-08 | FC | Phase 1b complete. `PharmAlign Glossary and Terminology V1.0.md` created (Working Draft). UI Design Master updated to V2.1 with 6 SVG diagrams and Diagram Index. Glossary gap row struck through. Corpus inventory updated. |
| 1.4 | 2026-04-08 | FC | Phase 1c complete. TDD updated to V1.6: PII Scrubber (Section 7.3) and Confidence Threshold (Section 4.4.1, value `0.72`) fully specified. Glossary updated to V1.1: both pending flags removed. `findings.md` item 4.2 closed. Corpus inventory updated. |
| 1.5 | 2026-04-08 | FC | Phase 1d complete. SAD updated to V1.4: `(shared folder access)` removed from Section 5.1; Section 5.4 added (REST API governing rule, characteristics, 6 endpoint categories, Degraded Mode). TDD updated to V1.7: Section 2.1 REST API-only rule explicit. `findings.md` item 4.3 closed. All Section 4 findings items now resolved. Corpus inventory updated. |
| 1.6 | 2026-04-08 | FC | SQLCipher gap closed. TDD updated to V1.8: Section 7.1 fully specified — SQLCipher named, AES-256-CBC, PBKDF2-HMAC-SHA512 (256k iterations), key via OS env var + Windows Credential Manager, key governance deferred to Phase 3c. Corpus inventory updated. |
| 1.7 | 2026-04-08 | FC | Phase 1e complete. TDD promoted to V1.9 `Approved for Development`. PPP Rule Engine promoted to V1.3 `Approved for Development` (Change Log section added). All Phase 1 items are now ✅. Four corpus documents at Approved status. Corpus inventory updated. |
| 1.8 | 2026-04-08 | FC | File renames: 5 documents renamed to match internal version numbers. SAD V1.3→V1.4, TDD V1.5→V1.9, PPP Rule Engine V1.2→V1.3, UI Design Master V2.0→V2.1, Glossary V1.0→V1.1. Corpus inventory, findings.md, and Glossary TDD entry updated to reflect new filenames. |
| 1.9 | 2026-04-08 | FC | Phase 2b complete. `PharmAlign Database Schema Document (DSD) V1.0.md` created. 6 tables fully specified with SQL DDL, column reference tables, CHECK constraints, and 13 indexes. FK summary, migration framework (schema_migrations), Mermaid ERD, and 19 mandatory audit_log event types. Gap Analysis DSD row struck through. Corpus inventory updated. Glossary updated to V1.2 with DSD-sourced terms. |
| 1.10 | 2026-04-08 | FC | Phase 2c complete. `PharmAlign PPP Rule Catalog V1.0.md` created. 11 rules across 6 categories (DAW, LU, QTY, DUP, OP, LIC). Each rule: Rule ID, severity, payer scope, system action, pseudocode logic, alert message, source citation, validation status. 7 pending rules catalogued for Phase 3a. Payer reference table (7 payers) and Teacher AI logic-type notes included. Gap Analysis PPP Rule Catalog row struck. Corpus inventory updated. Glossary updated to V1.3 with 4 new terms (TRILLIUM, GREENSHIELD, CLHIA, NCPDP). |
