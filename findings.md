# PharmAlign Documentation Review: Findings & Recommendations (UPDATED)

## 1. Major Architectural Inconsistencies (RESOLVED)

### 1.1 AI Processing: Cloud vs. Local (RESOLVED)

* **Resolution:** All documents (SAD, TDD, PDD, PPP) have been standardized to a **Local Edge-First Architecture**. Ingestion (OCR/Screen Grabs) is performed locally on **Node A** using **Ollama/DeepSeek**. No PHI is sent to the cloud.

### 1.2 Ollama Deployment Location (RESOLVED)

* **Resolution:** Confirmed that Ollama instance resides on **Node A (Host/Server)** within the pharmacy's LAN.

### 1.3 UI Design Strategy: Sidebar vs. Command Center

* **Status:** RESOLVED ✅
* **Resolution:** The Command Center model supersedes the persistent Sidebar (Action Panel). A unified master document `PharmAlign UI Design Master V2.1.md` has been produced, formalising a four-component architecture: System Tray Resident, Command Center (which contains the Alert Hub — the functional successor to the Action Panel), Precision Anchors, and Blocking Overlay. Both `PharmAlign UI Design_ Anchors & Alerts.md` and `PharmAlign UI Design_ System Tray & Command Center.md` have been updated to `Status: Deprecated` and point to the master document.

> **[FC | 2026-04-08]** [RESOLVED] UI design conflict resolved. Master document V2.1 created. Both V1.0 documents deprecated. Notable enhancement: tray icon orange state now displays a live pending alert count in the tooltip hover text. ✅

---

## 2. Versioning & Document Metadata (RESOLVED)

| Document | Filename Version | Header Version | Status/Action |
| :--- | :--- | :--- | :--- |
| **SAD** | V1.1 | 1.2 | **Resolved.** Version and title updated. |
| **TDD** | V1.4 | 1.4 | Consistent. |
| **PDD** | V1.3 | 1.3 | Consistent. |
| **PPP Rule Engine** | V1.0 | 1.0 | Consistent. |

---

## 3. Technical Corrections & Typos (RESOLVED)

### 3.1 Hardware Requirements (RESOLVED)

* **Resolution:** SAD Section 5.1 updated to include **NVIDIA GTX 1660+ GPU** requirement for Node A.

### 3.2 Layering Consistency (RESOLVED)

* **Resolution:** PPP doc updated to use `Local_OCR_DeepSeek` in examples.

---

## 4. Suggested Improvements (PENDING)

### 4.1 Terminology Standardization (PENDING)

* **Status:** In progress. Need to ensure "Local Ingestion Engine" and "Local Database" are used consistently.

### 4.2 Security Detail (RESOLVED ✅)

* **Resolution:** TDD updated to V1.6. **PII Scrubber** fully specified in Section 7.3: field classification table (10 PHI fields), regex patterns for HCN/DOB/phone/postal/Rx/CPSO ID, named-entity position-scrubbing strategy for patient and prescriber names, fail-safe drop behaviour, and `audit_log` schema. **Confidence Threshold** defined at `0.72` in Section 4.4.1: composite score from Value Presence (0.4) + Format Validity (0.4) + PMS Roundtrip (0.2), applied per-field. Glossary V1.1 updated with both resolved definitions.

> **[FC | 2026-04-08]** [RESOLVED] PII Scrubber spec and Confidence Threshold defined in TDD V1.6, Sections 7.3 and 4.4.1 respectively. Glossary V1.1 pending flags removed. ✅

### 4.3 Deployment View (RESOLVED ✅)

* **Resolution:** Connection method standardised to REST API exclusively. SAD updated to V1.4: Section 5.1 `(shared folder access)` removed; Section 5.4 added specifying the `PharmAlign_Orchestrator` REST API (`https://<NodeA_IP>:8765/api/v1/`) as the sole communication boundary for Nodes B/C, with governing rule, rationale, API characteristics, endpoint categories, Degraded Mode behaviour, and explicit prohibition on direct SQLite file access. TDD updated to V1.7: Section 2.1 strengthened with REST API URL and explicit `NO DIRECT SQLITE` rule.

> **[FC | 2026-04-08]** [RESOLVED] SAD V1.4 (Section 5.4) and TDD V1.7 (Section 2.1) are now consistent. REST API is the sole client-server data boundary. Direct SQLite access from Nodes B/C is explicitly prohibited in both documents. ✅
