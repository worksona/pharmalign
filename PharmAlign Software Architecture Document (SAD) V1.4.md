# PharmAlign: Software Architecture Document (SAD)

**Version:** 1.4 (Node B/C REST API Boundary Standardised)
**Status:** Approved for Development
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Introduction

### 1.1 Purpose

This document provides the comprehensive architectural blueprint for **PharmAlign**, an intelligent automation platform for pharmacy operations. It defines the system's structure, component interactions, and security mechanisms, serving as the primary roadmap for engineering, deployment, and compliance auditing.

### 1.2 Scope

PharmAlign is architected as a **"System of Intelligence"** that overlays existing **Pharmacy Management Systems (PMS)**. It does not replace the PMS but augments it with:

* **Automated Ingestion:** Digitizing paper/fax workflows using local AI models (Ollama/DeepSeek).
* **Real-Time Compliance:** Enforcing deterministic Pharmacy Process Policies (PPP).
* **Clinical Opportunity Management:** Managing billable services via automated triage.

### 1.3 Architectural Style

The system follows a **Local Edge-First Architecture**:

* **Edge Execution:** Deterministic business logic (Rule Engine), state management (SQLite), and UI rendering occur locally on pharmacy hardware.
* **Local Intelligence (Inference):** High-compute AI tasks (OCR/Ingestion) are performed on the local pharmacy host (Node A) via a self-hosted Ollama instance.
* **Overlay:** The application runs as a "Side-Car" alongside the legacy PMS, interacting via OS-level hooks.

---

## 2. Architectural Goals & Constraints

| Goal/Constraint | Description |
| :--- | :--- |
| **Zero Hallucinations** | Clinical decision logic must be deterministic. Generative AI is restricted to *Ingestion* (OCR/Extraction) and *Offline Rule Generation*; Runtime *Execution* is governed by static, validated PPP rules. |
| **Data Privacy (PIPEDA)** | Live Patient Health Information (PHI) processed for OCR/Ingestion never leaves the pharmacy's local network. All inference is performed on the on-premise Host (Node A) via a local Ollama instance. |
| **Non-Invasive Integration** | The system must not modify the PMS source code or database schema directly, preserving software warranties. |
| **High Availability** | The system must function in a networked environment (LAN) where multiple users access shared state simultaneously. |

---

## 3. Logical View (Layered Architecture)

The system is organized into six distinct logical layers to separate concerns between the user interface, business logic, AI processing, data persistence, and offline policy generation.

### 3.1 Layer 1: Presentation (GUI)

* **Framework:** **PySide6 (Qt for Python)**.
* **Responsibility:** Renders the application interface and manages user interaction.
* **Components:**
  * **Overlay Manager:** Manages "Always-on-Top" transparency and window positioning relative to the PMS.
  * **Role-Based Views:** Renders distinct dashboards for Technicians (Data Entry focus) vs. Pharmacists (Verification/Clinical focus).

### 3.2 Layer 2: Application (The Orchestrator)

* **Responsibility:** Coordinates data flow between the UI, the AI engine, and the PMS.
* **Components:**
  * **PMS Observer Engine:** A background service using `pywin32` and `uiautomation` to monitor the active PMS window context (e.g., "Rx Entry Screen") and scrape draft data.
  * **PPP Rule Engine:** The deterministic core that validates data against the **Pharmacy Process Policies** (e.g., "Check DAW code against Payer rules").
  * **Input Listener:** Intercepts keyboard/mouse events (via `pynput`) to block "Submit" actions if a compliance violation is detected.

### 3.3 Layer 3: Intelligence (Local Edge AI)

* **Responsibility:** Provides cognitive services for unstructured data using a local Vision-Language Model (VLM).
* **Components:**
  * **Local Ingestion Client:** A Python API client that sends prescription images to the **Local Ollama Inference Server** (hosting DeepSeek) running on **Node A (Host)**.
    * *Communication:* Internal LAN traffic (Node-to-Node).
  * **Hygiene Logic:** Local algorithms that detect drug duplications or replacements to prompt "File Clean-Up" actions.

### 3.4 Layer 4: Data (Persistence)

* **Responsibility:** Manages state and history.
* **Components:**
  * **Central Database:** **SQLite3** (WAL Mode) hosting the `wip_state`, `patient_history`, and `audit_log` tables.
  * **File System:** Secure local storage for temporary prescription images (purged after 30 days).

### 3.5 Layer 5: The Policy Factory (Offline Development Environment)

* **Responsibility:** To digest complex regulatory documentation and convert it into the deterministic **Pharmacy Process Policies (PPP)** used by the local Rule Engine.
* **Workflow:**
  1. **Input:** Regulatory artifacts (e.g., *Ontario Drug Benefit Manual*) are collected.
  2. **Processing (The "Teacher"):** Advanced Frontier Models (e.g., **Gemini 1.5 Pro, Claude 3.5 Sonnet**) analyze these texts.
  3. **Generation:** Models generate specific Python/JSON logic required to enforce regulations.
  4. **Validation (Human-in-the-Loop):** PharmAlign clinical experts review and sign off on the rules.
  5. **Deployment:** The validated rule set is compiled into a signed binary package.
* **Security Note:** **Zero Patient Data** is involved in this layer.

### 3.6 Layer 6: Secure Distribution & Licensing (The Courier & Gatekeeper)

* **Responsibility:** Securely delivers compiled PPP rule sets, software binaries, and cryptographic **License Entitlements**.
* **Components:**
  * **Update Agent:** Polls the central repo for new versions.
  * **License Manager:** Manages the local `license.key` file (cryptographically signed JSON defining entitlements).
* **Workflow:**
  1. **Entitlement Packaging:** Cloud Authority generates a signed License File (e.g., `Tier="Enterprise"`).
  2. **Delivery:** Update Agent downloads the License File.
  3. **Enforcement:** Layer 2 reads the License File at startup and locks/unlocks modules (e.g., Local AI Ingestion) based on the tier.

---

## 4. Process View (Key Workflows)

### 4.1 Workflow: Automated Order Entry (Ingest -> Validate)

1. **Trigger:** Watcher Service detects a new fax image.
2. **Ingest:** **Local Ingestion Client** sends the image to the **Inference Server** on Node A.
3. **Structure:** The local DeepSeek model processes the image and returns a JSON object (Patient, Drug, DIN, Sig).
4. **Normalize:** Application Layer converts JSON to standard internal objects.
5. **Clean-Up:** **Hygiene Logic** checks `patient_history`. If a duplicate therapy class is found, a "Discontinuation Prompt" is flagged.
6. **Validate:** **PPP Rule Engine** runs static checks (e.g., "Is DIN valid?" "Does quantity match duration?").
7. **Persist:** Record saved to `prescriptions_wip` with status `needs_review`.

### 4.2 Workflow: Real-Time Shadow Monitoring

1. **Monitor:** **PMS Observer Engine** polls active window title.
2. **Scrape:** When "Rx Detail" detected, `uiautomation` extracts text from fields.
3. **Evaluate:** Extracted data passed to **PPP Rule Engine**.
4. **Intervene:**
   * *Pass:* No action.
   * *Fail:* **Overlay Manager** renders blocking alert over "Submit". **Input Listener** disables "Enter" key.

---

## 5. Deployment View (Physical Topology)

The system is deployed on a **Local Area Network (LAN)** topology with a secure link to the PharmAlign Cloud.

### 5.1 Node A: The Host (Server)

* **Hardware:** Standard Pharmacy PC (Intel Core i5/i7, 16GB+ RAM, **NVIDIA GTX 1660+ GPU**).
* **Role:**
  * Hosts **Master SQLite3 Database** (accessed exclusively by Nodes B/C via the internal REST API — see Section 5.4). **No direct SQLite file access is permitted from client workstations.**
  * Runs **Local Inference Server** (Ollama + DeepSeek).
  * Runs `PharmAlign_Orchestrator` service.
  * Acts as the **Secure Gateway** for all outbound API traffic to the PharmAlign Cloud (Single IP whitelist).

### 5.2 Node B/C: The Clients (Workstations)

* **Hardware:** Standard Pharmacy PCs (Intel Core i5, 8GB+ RAM).
* **Role:**
  * Runs `PharmAlign_Client` executable.
  * Connects to Node A via internal REST API.
  * Performs UI rendering and Screen Scraping.

### 5.3 PharmAlign Cloud (Central Infrastructure)

* **Hosting:** Secure Cloud Provider (AWS/Azure Canada Region).
* **Services:**
  * **Update Repo:** S3 bucket for signed binaries and rule sets.
  * **API Gateway:** Manages license authentication, rate limiting, and telemetry collection.
  * **Teacher AI (Offline):** Secure environment for analyzing regulations and generating PPP rules (Non-PHI data only).

---

### 5.4 Internal REST API (Node A ↔ Node B/C Communication Boundary)

**Governing Rule:** Nodes B and C **must not** access the SQLite3 database file directly (no file share, no mapped drive, no SQLite client library connecting to Node A's file path). All data exchange between client workstations and Node A is mediated exclusively by the `PharmAlign_Orchestrator` REST API running on Node A.

**Rationale:**
- Direct SQLite file access from multiple workstations creates write-lock contention and bypasses the WAL-mode concurrency design.
- The REST API boundary is the correct control point for PII Scrubber application, audit logging, session authentication, and rate limiting.
- Eliminating direct DB access from clients removes a class of data integrity bugs caused by client-side SQLite driver version mismatches.

**API Characteristics:**

| Property | Value |
| :--- | :--- |
| Protocol | HTTP/1.1 (internal LAN only) |
| Transport Security | TLS 1.3 (self-signed certificate; pinned on client) |
| Authentication | Session token issued at client login; included in `Authorization: Bearer <token>` header on every request |
| Base URL | `https://192.168.x.x:8765/api/v1/` (Node A LAN IP; port 8765 reserved for PharmAlign Orchestrator) |
| Format | JSON (request and response bodies) |
| Timeout | 3 seconds (client-side). On timeout: client enters degraded mode — display last known `wip_state` from local cache; log timeout to `audit_log` via retry queue |

**Endpoint Categories (high-level; full specification in API Spec Document, Phase 2d):**

| Category | Method | Purpose |
| :--- | :---: | :--- |
| `/wip_state/{session_id}` | GET / PUT | Read and write current prescription WIP state for a session |
| `/ppp_rules` | GET | Fetch active PPP rule library (read-only; rules may not be modified by clients) |
| `/audit_log` | POST | Client submits audit events; Node A writes to database after PII Scrubber pass |
| `/ocr/submit` | POST | Submit prescription image (Base64) for DeepSeek processing; returns structured JSON |
| `/alerts/{session_id}` | GET | Fetch active alert list for the current session |
| `/health` | GET | Node A health check (Orchestrator alive, DB reachable, Ollama responsive) |

**Degraded Mode (Node A Unreachable):** If Node A is unreachable for more than 3 consecutive health-check failures (polled every 5 seconds), the client transitions to **Degraded Mode**:
- PPP rule evaluation is suspended.
- The System Tray dot turns Yellow (Standby state).
- A non-blocking banner in the Command Center reads: *"PharmAlign Server Unreachable — Compliance monitoring paused. Contact IT."*
- All pending audit events are queued locally and replayed when connectivity is restored.

---

## 6. Data View (Schema & Security)

### 6.1 Data Separation Strategy

* **PMS Database:** Authoritative source for billing/legal history.
* **PharmAlign Database:** Stores operational state (WIP queues) and cached history.
* **Local Inference (In-Memory):** Images sent for OCR are processed in memory on Node A and discarded immediately after the JSON response is sent. **No PHI is sent to the Cloud.**

### 6.2 Key Entities (SQLite3)

* **`prescriptions_wip`:** Tracks script lifecycle ("Scanned" to "Injected").
* **`ppp_rules`:** Stores versioned, agnostic policy definitions.
* **`audit_log`:** Immutable record of user actions/interventions.

### 6.3 Security Measures

* **Encryption:** Database encrypted at rest (SQLCipher). API traffic encrypted in transit (TLS 1.3).
* **Code Protection:** Application compiled to binary using **Nuitka**.

---

## 7. Technology Stack Summary

| Tier | Technology | Justification |
| :--- | :--- | :--- |
| **Language** | Python 3.10+ | Rich ecosystem for AI and Win32 interop. |
| **GUI** | PySide6 (Qt) | Native overlay capabilities, LGPL licensing. |
| **Local AI (Live)** | DeepSeek (via Ollama) | Self-hosted on Node A for secure, on-premise OCR. |
| **Cloud AI (Teacher)** | Gemini / Claude | Offline models used with non-PHI data to generate PPP rules. |
| **Database** | SQLite3 | Serverless, high-performance local SQL. |
| **Packaging** | Nuitka | Compiles to C++ for performance/IP protection. |
| **Integration** | pywin32, uiautomation | Robust OS-level hooking. |

---

## 8. Operational Resilience & Safety

### 8.1 Emergency Bypass (Kill Switch)

* **Goal:** Ensure PharmAlign never prevents critical dispensing during failure.
* **Mechanism:**
  * **Watchdog:** `watchdog.exe` polls main app every 500ms. If heartbeat fails, `PharmAlign.exe` is terminated.
  * **Input Override:** Global hotkey (Ctrl+Alt+F12) registered at OS level to force-close Overlay.

### 8.2 Telemetry (The Pulse)

* **Goal:** Remote diagnosis without violating privacy.
* **Mechanism:**
  * **Sanitization:** Logs pass through PII-Scrubber (Regex filter) before leaving LAN.
  * **Transmission:** Encrypted HTTPS payloads sent to Cloud containing only Error Codes and Performance Counters.

### 8.3 Fast-User Switching

* **Goal:** Support rapid role changes at shared terminals.
* **Mechanism:**
  * **Badge Integration:** Application listens for barcode scanner input. If "User Badge" regex detected, session role updates instantly.

---

## 9. Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | — | FC | Initial architecture document. |
| 1.1 | — | FC | Version/title alignment corrections. |
| 1.2 | — | FC | GPU requirement added to Section 5.1 (NVIDIA GTX 1660+ for Node A). |
| 1.3 | 2026-04-08 | FC | Local Edge-First Architecture standardised. Ollama confirmed on Node A. TDD/PPP sync. |
| 1.4 | 2026-04-08 | FC | Phase 1d. Section 5.1: `(shared folder access)` removed; replaced with REST API-only statement. Section 5.4 added: Internal REST API governing rule, rationale, API characteristics, endpoint categories, and Degraded Mode behaviour. Closes `findings.md` item 4.3. |
