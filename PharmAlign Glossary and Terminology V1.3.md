# PharmAlign Glossary and Terminology

**Version:** 1.3
**Status:** Working Draft
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## Purpose

This document is the single authoritative source for all domain terms, acronyms, proper nouns, and system-component names used across the PharmAlign corpus. Every document in the corpus must use the definitions recorded here. Where a term is used differently in an older document, this glossary takes precedence and a correction to that document should be logged in `findings.md`.

This is a **living document**. Terms are added as new documents are created. Version is incremented on each substantive addition or correction.

---

## How to Use This Glossary

- Terms are listed **alphabetically** within lettered sections.
- Each entry follows the format: **Term** *(abbreviated form if any)* — Definition. *[Document cross-reference if applicable.]*
- Where a term has a specific technical meaning that differs from its general English meaning, the technical meaning is given first.
- **Bold** cross-references point to other entries in this document.

---

## A

**Action Card** — A single alert unit displayed inside the **Command Center** **Alert Hub**. Each Action Card represents one unresolved **PPP Rule** violation for a specific prescription. An Action Card contains: a severity indicator (coloured left border), a type icon, a short title, a **Data Pairing**, instructional text, a **Ghost Auto-Fix Button**, and an **Index Number** matching the corresponding **Precision Anchor** on the **PMS** screen. *[UI Design Master V2.1, Section 3.3.]*

**Alert Hub** — Zone 2 of the **Command Center**. The main canvas that displays all active **Action Cards** sorted by severity. The Alert Hub header shows a live count of unresolved alerts drawn from the **`wip_state`** table and, where applicable, an **SLA** countdown timer. *[UI Design Master V2.1, Section 3.3.]*

**ATC Level 3** *(Anatomical Therapeutic Chemical Classification, Level 3)* — A WHO drug classification code that identifies the pharmacological subgroup of a drug. Used in the `patient_history.drug_class` column to enable therapeutic duplication detection in the **File Hygiene (Clean-Up) Engine**. Example: `C09A` = ACE Inhibitors, `C10AA` = HMG-CoA Reductase Inhibitors (statins). At Level 3, drugs in the same class are candidates for a Drug Replacement prompt when a new fill is entered. *[DSD V1.0, Section 4.5.]*

**Anchor** — See **Precision Anchor**.

**Audit Log** — See **`audit_log`** (table).

**`audit_log`** *(table)* — An SQLite3 table on **Node A** that records every significant system event with a timestamp, session user, and event type. Mandatory entries include: all **Blocking Overlay** activations, all **Precision Anchor** events, all **Auto-Fix** actions, all **Emergency Bypass** uses, and all **PPP Rule** evaluation results. *[TDD V1.9, Section 4; SAD V1.4.]*

**Auto-Dismiss** — The behaviour by which an **Action Card** is automatically removed from the **Alert Hub** when the **PMS Observer Engine** detects that the underlying **PMS** field has been corrected by the user without the user clicking the **Ghost Auto-Fix Button**. Detection latency target: under 200ms. *[UI Design Master V2.1, Section 6.4.]*

**Auto-Fix** — See **Ghost Auto-Fix Button**.

---

## B

**Blocking Overlay** *(Component D)* — A semi-transparent red overlay rendered TopMost over the entire **PMS** input area when a **Critical** severity **PPP Rule** violation is detected. Accompanied by a solid red **Modal Error Banner** and a continuously pulsing **Precision Anchor** on the offending field. The **Submit Keystroke** is intercepted by **pynput** for the duration of the block. The **Command Center** auto-opens simultaneously. Cannot be user-invoked — activates automatically. *[UI Design Master V2.1, Section 5; SAD V1.4, Section 3.2.]*

**Block Result** — The output of the **PPP Rule Engine** when a prescription field contains a **Critical** severity violation. A Block Result triggers **pynput** keystroke interception, **Blocking Overlay** activation, and **Command Center** auto-open. Contrast with **Warning Result** and **Pass Result**. *[PPP Rule Engine V1.3.]*

---

## C

**Clawback** — A retroactive financial deduction applied by a payer (**ODB** or a **Third-Party Payer**) when a dispensed prescription is found during audit to have violated a **PPP Rule**. The payer recovers previously paid dispensing fees or drug costs. Clawback risk is the primary clinical and financial risk that PharmAlign is designed to prevent. *[PDD V1.4.]*

**CLHIA** *(Canadian Life and Health Insurance Association)* — The national trade association representing Canada's life and health insurance companies. Member plans adjudicate private drug benefits under the `CLHIA` payer code in PharmAlign. CLHIA benefit policies vary by member carrier but generally follow similar DAW code and formulary requirements to **BlueCross** and **Sun Life**. *[PPP Rule Catalog V1.0, Appendix A.]*

**Command Center** *(Component B)* — The primary interactive interface of PharmAlign. A frosted-glass panel that slides in from the right edge of the screen. It is composed of three zones: the **Navigation Rail** (Zone 1), the **Alert Hub** (Zone 2), and the **Action Card** detail area (Zone 3). Opened by single left-click on the **System Tray Resident** or automatically on medium/high severity violation. *[UI Design Master V2.1, Section 3.]*

**Confidence Threshold** — The composite score (`0.0–1.0`) assigned to each field extracted by the **PMS Observer Engine** via the UIA primary path. Fields scoring below **`0.72`** are considered insufficiently reliable and trigger the **DeepSeek** Vision fallback. The score is computed from three checks: Value Presence (max 0.4), Format Validity (max 0.4), and PMS Roundtrip stability (max 0.2). Applied per-field, not per-record. *[TDD V1.9, Section 4.4.1.]*

**CPSO** *(College of Physicians and Surgeons of Ontario)* — The licensing body for physicians in Ontario. A prescriber's CPSO number is their unique 5–6 digit registration identifier. Stored in `prescriptions_wip.prescriber_id` and `patient_history.prescriber_id`. Used by the PII Scrubber regex to detect and redact prescriber IDs in outbound payloads. *[DSD V1.0, Sections 4.1 and 4.5; TDD V1.9, Section 7.3.]*

**Critical** *(severity level)* — The highest alert severity level in PharmAlign. A Critical violation triggers a **Block Result**: the **Submit Keystroke** is intercepted, the **Blocking Overlay** fires, and the **Command Center** auto-opens. Anchor colour: Red `#FF0000`. Card border: Red `#EF4444`. *[UI Design Master V2.1, Section 4.1; PPP Rule Engine V1.3.]*

---

## D

**Data Pairing** — A two-row display element within an **Action Card** that shows the conflict explicitly: one row for the expected or calculated value, one row for the value actually entered in the **PMS**. Designed for minimum reading time. *Example: "Calculated: 45 days | Entered: 100."* *[UI Design Master V2.1, Section 3.3.]*

**DAW Code** *(Dispense As Written)* — A mandatory single-digit code on a prescription that specifies whether a **brand-name** drug must be dispensed exactly as written by the prescriber (values 1–9) or whether a generic substitution is permitted (value 0). The DAW code standard is defined by **NCPDP**. Missing or invalid DAW codes on brand-name drugs are a primary source of **ODB** audit **clawback**. *[PPP Rule Engine V1.3; PDD V1.4; PPP Rule Catalog V1.0, Rules PPP-ODB-DAW-001 and PPP-ODB-DAW-002.]*

**DeepSeek** — The secondary AI language model used by PharmAlign as a fallback when the primary **Local Ingestion Engine** returns a result below the **Confidence Threshold**. Accessed via an **Ollama**-managed API on **Node A**. *[TDD V1.9, Section 4.4; SAD V1.4.]*

**DIN** *(Drug Identification Number)* — An 8-digit number assigned by Health Canada to every pharmaceutical product sold in Canada. Used by **PMS** systems to uniquely identify a dispensed drug. *[PPP Rule Engine V1.3.]*

**DSD** *(Database Schema Document)* — `PharmAlign Database Schema Document (DSD) V1.0.md`. The corpus document that defines the complete SQLite3 database schema: all table DDL, column specifications, CHECK constraints, indexes, FK relationships, migration framework, and ERD. Phase 2b of the Roadmap. *Status: Draft.*

---

## E

**EHR** *(Electronic Health Record)* — A patient's longitudinal digital health record. In the McKesson **Propel** **PMS**, the EHR integration allows pharmacy staff to access condition history and allergy information from within the **Rx** entry workflow.

**Emergency Bypass** — The global hotkey `Ctrl + Alt + F12` that instantly terminates the **Blocking Overlay**, releases all **pynput** input hooks, and restores full control to the **PMS**. Every bypass is logged to **`audit_log`**. The **Action Card** for the bypassed violation remains in the **Alert Hub**. *[UI Design Master V2.1, Section 5.4.]*

---

## F

**Focus-Aware Logic** — The behavioural rule that governs **Precision Anchor** and **Action Card** visibility based on which application window is in the foreground. When the **PMS** window associated with an alert is in focus, its anchors and cards are set to Active (100% opacity). When a different window is in focus, anchors are hidden (opacity 0%) and cards are ghosted (60% opacity). Implemented via `uiautomation` window handle (**HWND**) detection. *[UI Design Master V2.1, Section 4.3.]*

**Frosted Glass** — The visual aesthetic applied to the **Command Center** panel. Implemented in PySide6 using `Qt.WA_TranslucentBackground` and `QGraphicsBlurEffect` to simulate the Acrylic/Mica material style. *[UI Design Master V2.1, Section 3.2.]*

---

## G

**Ghost Auto-Fix Button** — A button rendered on each **Action Card** using a transparent fill with a coloured border. Turns solid on hover. When clicked, it dispatches a **Win32** macro (via `pywin32`) that types the correction directly into the target **PMS** field. Disabled (Gray `#94A3B8`) when the **Action Card** is in Inactive state. *[UI Design Master V2.1, Section 3.3.]*

**Ghosted** — The visual state of an **Action Card** or **Precision Anchor** when the associated **PMS** window is not in the foreground. Defined as 60% global opacity, gray border, and disabled **Ghost Auto-Fix Button**. *[UI Design Master V2.1, Section 3.4.]*

**GreenShield** *(GreenShield Canada)* — A Canadian not-for-profit health and dental benefits carrier. GreenShield plans are listed under the `GREENSHIELD` payer code in PharmAlign. GreenShield adjudicates private drug claims under its own formulary and benefit rules. *[PPP Rule Catalog V1.0, Appendix A.]*

---

## H

**HWND** *(Window Handle)* — A Win32 API identifier for a specific application window instance. Used by the **PMS Observer Engine** to track which **PMS** window is in the foreground, allowing **Focus-Aware Logic** to show or hide **Precision Anchors** and activate or ghost **Action Cards** on a per-window basis. *[SAD V1.4; TDD V1.9.]*

---

## I

**Index Number** — An integer badge (1, 2, 3…) displayed at the centre of a **Precision Anchor** circle and in the top-right corner of the corresponding **Action Card**. Creates a visual mapping between the anchor on a **PMS** field and the card in the **Command Center**. *[UI Design Master V2.1, Section 3.3 and 4.1.]*

**Input Listener** — The PharmAlign software component responsible for registering OS-level keyboard hooks via **pynput** and consuming the **Submit Keystroke** when a **Block Result** is issued. Released by the **Emergency Bypass** hotkey. *[SAD V1.4, Section 3.2; UI Design Master V2.1, Section 5.1.]*

---

## L

**Laser Pointer Mode** — See **Precision Anchor**, Mode 1 (Hover).

**Local Ingestion Engine** — The primary AI inference component running on **Node A** that processes prescription data against the **PPP Rule** library. Uses a locally hosted model (accessed via **Ollama**). Falls back to **DeepSeek** when the result confidence score falls below the **Confidence Threshold**. *[TDD V1.9, Section 4.4; SAD V1.4.]*

**LU Code** *(Limited Use Code)* — A mandatory code required by **ODB** for certain drugs designated as "limited use." The LU code must be included on the prescription to justify the clinical indication. Missing LU codes are a primary source of **ODB** audit **clawback** and a **Critical**-severity **PPP Rule** category. *[PPP Rule Engine V1.3; PDD V1.4; PPP Rule Catalog V1.0, Rules PPP-ODB-LU-001 and PPP-ODB-LU-002.]*

---

## M

**McKesson Propel** — The primary target **PMS** system for PharmAlign integration. A Windows desktop pharmacy management application. PharmAlign's **PMS Observer Engine** is designed and tested against Propel first. *[SAD V1.4; TDD V1.9.]*

**Modal Error Banner** — A solid red banner displayed at the top of the **PMS** window when the **Blocking Overlay** is active. Contains the specific **PPP Rule** violation message and the action required to clear the block. *[UI Design Master V2.1, Section 5.2.]*

---

## N

**Navigation Rail** *(Zone 1)* — The narrow left-side icon rail within the **Command Center**. Contains three navigation icons: **Alert Hub** (🔔, default), **Clinical Chatbot** (💬), and **Productivity and Reporting** (📈). *[UI Design Master V2.1, Section 3.3.]*

**NCPDP** *(National Council for Prescription Drug Programs)* — The US and Canadian standards body that defines the DAW (Dispense As Written) code schema and electronic prescription data interchange standards used in North American pharmacy systems. PharmAlign's DAW code validation rules (PPP-ODB-DAW-001, PPP-ODB-DAW-002) are based on the NCPDP DAW code standard (values 0–9). *[PPP Rule Catalog V1.0, Rule PPP-ODB-DAW-002, Source Citation.]*

**Node A** — The pharmacy's back-office workstation (GPU-capable). Hosts the **Ollama** AI server, the **Local Ingestion Engine**, the **DeepSeek** fallback model, and the master **SQLite3** database. All **PPP Rule** evaluation occurs on Node A. *[SAD V1.4, Section 5.]*

**Node B** — A pharmacy dispensary workstation (pharmacist-facing). Runs the PharmAlign client that hosts the **PMS Observer Engine**, **Command Center**, **Precision Anchors**, **Blocking Overlay**, and **System Tray Resident**. Communicates with **Node A** exclusively via the internal REST API. *[SAD V1.4, Section 5.]*

**Node C** — An additional dispensary workstation. Functionally identical to **Node B** but represents a second concurrent user session. Communicates with **Node A** exclusively via the internal REST API. *[SAD V1.4, Section 5.]*

**Nuitka** — The Python-to-binary compiler used to distribute PharmAlign as a standalone `.exe`. Obfuscates source code and enables license key enforcement. *[TDD V1.9; SAD V1.4.]*

---

## O

**ODB** *(Ontario Drug Benefit)* — Ontario's provincial public drug benefit program. ODB adjudicates drug claims for eligible patients (seniors, social assistance recipients, etc.) and conducts retrospective audits that can result in **clawback** of dispensing fees and drug costs. ODB policies are the primary source of **PPP Rules**. *[PDD V1.4; PPP Rule Engine V1.3.]*

**Ollama** — An open-source local AI model runner used by PharmAlign to host the primary **Local Ingestion Engine** model and the **DeepSeek** fallback model on **Node A**. Provides a localhost HTTP API consumed by the Rule Engine. *[SAD V1.4; TDD V1.9.]*

**Overlay Manager** — The PharmAlign software component responsible for creating, positioning, and dismissing **Precision Anchor** overlays and the **Blocking Overlay**. Uses PySide6 with `Qt.WindowStaysOnTopHint` and `Qt.WindowTransparentForInput`. *[SAD V1.4; UI Design Master V2.1.]*

---

## P

**Pass Result** — The output of the **PPP Rule Engine** when prescription data satisfies a rule condition. No action is taken. Contrast with **Warning Result** and **Block Result**. *[PPP Rule Engine V1.3.]*

**PharmaClik Rx** — The secondary target **PMS** system for PharmAlign integration, used by a smaller portion of the pharmacy market. Integration effort is lower priority than **McKesson Propel**. *[SAD V1.4; TDD V1.9.]*

**PharmAlign** — The product. A Windows-resident pharmacy compliance assistant that monitors the **PMS** in real time, evaluates prescription data against **PPP Rules**, and surfaces violations to the pharmacist via the **System Tray Resident**, **Command Center**, **Precision Anchors**, and **Blocking Overlay**. All data processing is local — no cloud calls. *[PDD V1.4.]*

**PHI** *(Personal Health Information)* — Any information relating to an identifiable individual's health, healthcare history, or healthcare payments. In PharmAlign, PHI is subject to **PIPEDA** and **PHIPA** obligations. The **PII Scrubber** strips PHI before any data leaves **Node A**. *[TDD V1.9; SAD V1.4.]*

**PHIPA** *(Personal Health Information Protection Act)* — Ontario provincial legislation (2004) governing the collection, use, and disclosure of **PHI** by health information custodians. PharmAlign must comply with PHIPA as it processes patient prescription data. *[PDD V1.4.]*

**PII Scrubber** — A pre-flight filter applied on **Node A** at the output boundary before any string payload is written to an outbound channel (telemetry, audit log exports, diagnostic payloads). Operates by position on structured dict fields (direct identifiers: patient names, DOB, HCN, address, phone, prescriber name/ID, Rx number) and by regex on unstructured strings (HCN, DOB, phone, postal code, Rx number, prescriber ID patterns). Name fields are scrubbed by key position, not regex, to avoid false positives on drug or place names. On scrubber failure, the payload is dropped, the event is logged to **`audit_log`**, and a Warning **Action Card** is raised. *[TDD V1.9, Section 7.3.]*

**PIPEDA** *(Personal Information Protection and Electronic Documents Act)* — Federal Canadian privacy legislation governing the collection, use, and disclosure of personal information in commercial activities. Applicable to PharmAlign's data handling practices at the national level. *[PDD V1.4.]*

**PMS** *(Pharmacy Management System)* — The legacy Windows desktop software used by the pharmacy to process prescriptions. PharmAlign overlays on top of the PMS without modifying it. Primary supported PMS: **McKesson Propel**. Secondary: **PharmaClik Rx**. *[SAD V1.4; PDD V1.4.]*

**PMS Observer Engine** — The PharmAlign software component running on **Node B/C** that monitors the active **PMS** window using `uiautomation` and `pywin32`. Detects field changes, window focus transitions, and submission events. Triggers **PPP Rule** evaluations and **Auto-Dismiss** behaviour. *[SAD V1.4; TDD V1.9; UI Design Master V2.1.]*

**PPP** *(Pharmacy Process Policy)* — The body of rules, regulations, and payer-specific billing policies that govern how a prescription must be processed to be adjudicated without audit risk. PPP rules are drawn from **ODB** guidelines, **Third-Party Payer** contracts, and provincial formulary requirements. *[PDD V1.4; PPP Rule Engine V1.3.]*

**PPP Rule** — A single, enumerated compliance rule derived from **PPP** source regulations. Each rule has a unique Rule ID, a severity level (**Critical** or **Warning**), a logic definition, applicable payer(s), a source citation, a user-facing alert message, and an expected system action. The full catalog is defined in the **PPP Rule Catalog** (Phase 2c of the Roadmap). *[PPP Rule Engine V1.3; PPP Rule Catalog V1.0.]*

**PPP Rule Engine** — The PharmAlign core logic component that evaluates prescription data fields against the **PPP Rule** library and returns a **Pass Result**, **Warning Result**, or **Block Result**. Runs on **Node A** using the **Local Ingestion Engine** (with **DeepSeek** fallback). *[PPP Rule Engine V1.3; SAD V1.4, Section 3.2.]*

**PPP Teacher** — The process by which the **Local Ingestion Engine** is trained or updated with new **PPP Rules** derived from regulatory documents. The input regulatory sources are catalogued in the **Regulatory Source Index** (Phase 3a of the Roadmap). *[SAD V1.4; TDD V1.9.]*

**`ppp_rules`** *(table)* — An SQLite3 table on **Node A** that stores the active **PPP Rule** library. Each row represents one enumerated rule with its ID, logic, severity, payer, and message text. Seeded from the **PPP Rule Catalog**. *[DSD V1.0, Section 4.2; TDD V1.9.]*

**Precision Anchor** *(Component C)* — A 24px diameter coloured circle rendered directly on the **PMS** window surface via a PySide6 overlay, using `Qt.WindowTransparentForInput` to allow click-through. Positioned at the top-right corner of the target **PMS** field. Displays the **Index Number** matching its **Action Card**. Operates in two modes: **Mode 1 (Hover/Laser Pointer)** and **Mode 2 (Persistent)**. *[UI Design Master V2.1, Section 4.]*

**`prescriptions_wip`** *(table)* — An SQLite3 table on **Node A** that stores in-progress prescription data extracted from the **PMS** by the **PMS Observer Engine**. Used by the **PPP Rule Engine** as the primary input for rule evaluation. "WIP" = Work In Progress. *[DSD V1.0, Section 4.1; TDD V1.9.]*

**Propel** — See **McKesson Propel**.

**`patient_history`** *(table)* — An SQLite3 table on **Node A** that caches each patient's historical medication profile, imported from the **PMS** via the one-time and incremental sync process. Contains drug name, **DIN**, **ATC Level 3** drug class, fill date, prescriber ID, and therapy status (`active`, `inactive`, `discontinued`). Used exclusively by the **File Hygiene (Clean-Up) Engine** to detect duplicate therapy classes and trigger Drug Replacement prompts when a new prescription is entered. *[DSD V1.0, Section 4.5; TDD V1.9.]*

**pywin32** — A Python library providing bindings to the Windows Win32 API. Used by PharmAlign's **Ghost Auto-Fix Button** to dispatch synthetic keystrokes into the target **PMS** field. *[TDD V1.9.]*

**pynput** — A Python library for monitoring and controlling global keyboard and mouse input at the OS level. Used by the **Input Listener** to intercept **Submit Keystrokes** during a **Block Result**. *[TDD V1.9; UI Design Master V2.1, Section 5.1.]*

---

## R

**RAG** *(Retrieval-Augmented Generation)* — An AI architecture pattern where a language model's output is grounded by retrieving relevant documents from a local knowledge base before generating a response. Used by the PharmAlign **Clinical Chatbot** to answer pharmacist policy queries. *[PDD V1.4; SAD V1.4.]*

**Regulatory Source Index** — The catalogued inventory of all external regulatory and payer documents that form the training corpus for the **PPP Teacher** process. A required Phase 3a corpus document. *[PharmAlign Roadmap V1.10.]*

**Rx** — Abbreviation for "prescription." Used throughout this corpus to refer to an individual dispensing transaction being processed in the **PMS**.

---

## S

**`schema_migrations`** *(table)* — An SQLite3 table on **Node A** that tracks which schema migration versions have been applied to the database. Contains an integer `version` primary key, a description, and an `applied_at` timestamp. The `PharmAlign_Orchestrator` checks this table at startup and applies any pending migrations before opening connections. This ensures the running software and the database schema are always in sync. *[DSD V1.0, Section 4.6.]*

**SLA** *(Service Level Agreement)* — In the PharmAlign context, a defined time limit within which a pharmacist must resolve a pending alert before a dispensing transaction is considered at risk. The **Alert Hub** header displays a live SLA countdown timer where applicable. *[UI Design Master V2.1, Section 3.3.]*

**SQLCipher** — An open-source extension to SQLite3 that provides transparent AES-256-CBC encryption of the entire database file. Used by PharmAlign to encrypt the **Node A** database at rest. Key derivation uses PBKDF2-HMAC-SHA512 (256,000 iterations, SQLCipher 4 default). The encryption key is injected at runtime via OS environment variable and provisioned through the Windows Credential Manager — never written to disk. *[SAD V1.4, Section 6.3; TDD V1.9, Section 7.1.]*

**SQLite3** — The embedded relational database engine used for all local data storage in PharmAlign (**Node A**). Key tables: **`prescriptions_wip`**, **`ppp_rules`**, **`audit_log`**, **`wip_state`**, **`patient_history`**. Operated in **WAL Mode** to allow concurrent reads from **Node B/C** client connections via the REST API. *[SAD V1.4; TDD V1.9; DSD V1.0.]*

**Submit Keystroke** — The keyboard action (Enter, F12, or equivalent **PMS**-specific key) that submits a prescription to the adjudication system. The **Input Listener** intercepts and consumes this keystroke when a **Block Result** is active, preventing submission until the violation is resolved. *[UI Design Master V2.1, Section 5.1.]*

**System Tray Resident** *(Component A)* — The always-visible PharmAlign icon in the Windows system tray. Displays a coloured status dot indicating the current system state: Green (clear), Orange (alerts pending), Yellow (standby), Red (error/block). Single left-click opens the **Command Center**. Managed by `watchdog.exe`. *[UI Design Master V2.1, Section 2; SAD V1.4, Section 8.1.]*

---

## T

**TDD** *(Technical Design Document)* — `PharmAlign Technical Design Document (TDD) V1.9.md`. The corpus document that defines the internal software architecture, data flows, module specifications, and technical implementation details of PharmAlign. *Status: Approved for Development.*

**Third-Party Payer** — A private insurance carrier (e.g., Sun Life, BlueCross, Manulife) that adjudicates drug claims for insured patients. Each payer has its own formulary, coverage rules, and **PPP Rule** requirements that overlap with but are distinct from **ODB** rules. *[PPP Rule Engine V1.3; PDD V1.4.]*

**Trillium** *(Trillium Drug Program)* — An Ontario government program that provides **ODB**-equivalent drug coverage to residents who spend a significant portion of household income on prescription drugs and do not qualify for standard ODB coverage. Trillium claims are adjudicated under the `TRILLIUM` payer code in PharmAlign. Trillium-specific PPP rules (if distinct from standard ODB rules) will be specified in Phase 3a. *[PPP Rule Catalog V1.0, Appendix A.]*

---

## U

**`uiautomation`** — A Python library wrapping the Microsoft UI Automation API. Used by the **PMS Observer Engine** to inspect and traverse the accessibility tree of the active **PMS** window, extract field values, and detect window focus changes. *[TDD V1.9; SAD V1.4.]*

**UUID4** *(Universally Unique Identifier, Version 4)* — A randomly generated 128-bit unique identifier. Used as the primary key format for all PharmAlign database records (`rx_id`, `log_id`, `session_id`, `history_id`). UUID4 is generated by the `PharmAlign_Orchestrator` application at record creation time and stored as a TEXT string (e.g., `"550e8400-e29b-41d4-a716-446655440000"`). UUID4 is chosen over auto-increment integers to ensure uniqueness across distributed systems and safe data export/import without ID collisions. *[DSD V1.0, Section 3.3.]*

---

## W

**WAL Mode** *(Write-Ahead Logging)* — An **SQLite3** journal mode that allows multiple concurrent readers while a single writer is active. Required by PharmAlign because **Node B** and **Node C** must read the database while **Node A** is writing evaluation results. *[SAD V1.4; TDD V1.9.]*

**Warning** *(severity level)* — The lower alert severity level in PharmAlign. A Warning violation triggers a **Warning Result**: an **Action Card** is added to the **Alert Hub**, the **System Tray** dot turns Orange, but the **Submit Keystroke** is not intercepted and the pharmacist can proceed. Anchor colour: Orange `#FF8C00`. Card border: Orange `#F97316`. *[UI Design Master V2.1, Section 4.1; PPP Rule Engine V1.3.]*

**Warning Result** — The output of the **PPP Rule Engine** when a prescription field contains a non-critical policy concern. A Warning Result adds an **Action Card** to the **Alert Hub** and sets the **System Tray** dot to Orange. Contrast with **Block Result** and **Pass Result**. *[PPP Rule Engine V1.3.]*

**watchdog.exe** — The compiled PharmAlign watchdog process (Nuitka binary) that runs at Windows startup, manages the **System Tray Resident**, monitors the health of the main PharmAlign process, and restarts it on crash. *[SAD V1.4, Section 8.1; UI Design Master V2.1, Section 2.]*

**WHD** *(Wait-Had-Dispensed)* — A dispensing workflow mode in which a prescription was previously filled but the patient did not pick it up. When re-dispensed, specific **PPP Rules** apply. *(Note: Definition to be confirmed against ODB policy documentation in the Regulatory Source Index, Phase 3a.)*

**Win32** — The core Windows API used by PharmAlign (via `pywin32`) to dispatch synthetic keyboard and mouse events into the **PMS** window for **Auto-Fix** operations. *[TDD V1.9.]*

**`wip_state`** *(table)* — An SQLite3 table on **Node A** that stores the current alert state for each active prescription session (keyed by **HWND** or session identifier). The **System Tray Resident** reads this table live to determine the alert count displayed in its Orange state tooltip. *[DSD V1.0, Section 4.4; TDD V1.9; UI Design Master V2.1, Section 2.1.]*

---

## Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-04-08 | FC | Initial working draft. All terms sourced from PDD V1.4, SAD V1.3, TDD V1.5, PPP Rule Engine V1.2, and UI Design Master V2.1. Sections A–W populated. WHD definition flagged for confirmation against regulatory source in Phase 3a. Confidence Threshold and PII Scrubber definitions flagged as pending TDD update (Phase 1c). |
| 1.1 | 2026-04-08 | FC | Phase 1c complete. **Confidence Threshold** updated: value defined as `0.72`, composite scoring method documented, pending flag removed. **PII Scrubber** updated: fields, regex strategy, named-entity position-scrubbing, fail-safe, and audit logging documented, pending flag removed. **TDD** entry updated to reference V1.6. |
| 1.2 | 2026-04-08 | FC | Phase 2b complete. 6 new terms added from DSD V1.0: **ATC Level 3**, **CPSO**, **DSD**, **`patient_history`**, **`schema_migrations`**, **UUID4**. TDD entry updated to V1.9 `Approved for Development`. |
| 1.3 | 2026-04-09 | FC | Phase 2c complete. 4 new terms added from PPP Rule Catalog V1.0: **CLHIA**, **GreenShield**, **NCPDP**, **Trillium**. All internal cross-references updated from deprecated SAD V1.3/TDD V1.5 to current SAD V1.4/TDD V1.9. DAW Code entry updated to reference NCPDP standard and PPP Rule Catalog. LU Code entry updated to reference PPP Rule Catalog. |
