# PharmAlign: Product Description Document (PDD)

**Version:** 1.4 (Strategic Framework: Intelligent Overlay & Deterministic AI)
**Status:** Approved for Development
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Product Vision

PharmAlign is an on-premise **Intelligent Pharmacy Automation Platform** designed to act as a high-value "overlay" to existing Pharmacy Management Systems (PMS). Rather than replacing the core system of record, PharmAlign serves as a **System of Intelligence** that operationalizes stagnant data, automates manual workflows, and enforces rigorous compliance standards.

Its architecture is defined by a **"Safety-First" Local Model**: it utilizes Artificial Intelligence strictly for **Local Ingesting and Structuring** of data (converting unstructured inputs like faxes into digital formats) and relies on a deterministic **Rule Engine** to execute validated **Pharmacy Process Policies (PPP)**. This ensures that all clinical and operational actions are predictable, auditable, and free from AI hallucinations.

---

## 2. Technical Architecture

PharmAlign is engineered for local performance, data privacy, and reliability within the pharmacy network.

* **Core Language:** **Python**. Chosen for its extensive libraries in data processing, machine learning integration, and rapid development capabilities.
* **Deployment Model:** **Local Edge-First Computing**. The software runs directly on existing pharmacy PCs, ensuring zero latency and keeping all Personal Health Information (PHI) within the pharmacy's physical firewall.
* **Data Orchestration:** **Centralized SQLite3 Database**. A robust, lightweight SQL database sits on the local network (Node A) to coordinate state across multiple pharmacy workstations. It acts as the "nervous system," ensuring that if a technician updates a file on Station A, the Pharmacist on Station B sees the status change instantly.
* **Dual-Engine Intelligence:**
  1. **AI Ingestion Engine (The "Reader"):** A local **Ollama** instance (hosting **DeepSeek**) uses Computer Vision and NLP models to ingest raw documents (scans, faxes, handwritten notes) and convert them into structured text data entirely on-premise.
  2. **PPP Rule Engine (The "Enforcer"):** A deterministic logic engine that executes **Pharmacy Process Policies (PPP)**. These rules are generated offline by Cloud-based AI (analyzing complex regulations and payer contracts using redacted or synthetic data) but are hard-coded into the local runtime environment to guarantee consistent behavior.

---

## 3. Multi-User Concurrency & Role Definition

To function effectively in a busy pharmacy environment, PharmAlign utilizes its centralized SQLite3 database to manage concurrent workflows across different workstations. The system distinguishes between user roles to tailor the interface and permissions to the specific task at hand.

### 3.1 Centralized State Machine

* **Concurrency Management:** The local SQLite3 database acts as the single source of truth for the "state" of every prescription in the workflow. When a user opens a file on one terminal, the record is momentarily locked or flagged, preventing overwrite conflicts from other terminals.
* **Real-Time Synchronization:** Updates made by a technician (e.g., entering raw data) are immediately visible to the pharmacist (e.g., in the verification queue), allowing for seamless hand-offs without shouting across the counter.

### 3.2 Role-Based Access Control (RBAC)

The Python application renders distinct "Views" based on the logged-in user persona:

* **Pharmacy Technician View (The "Entry Engine"):**
  * **Focus:** Speed and Data Entry.
  * **Capabilities:** Access to the **Automated Order Entry** module. This view prioritizes the ingestion of fax/scan queues, validating OCR results, and handling "File Hygiene" tasks like discontinuing old meds.
  * **Restrictions:** Cannot perform final clinical verification or override high-level safety alerts without authorization.

* **Pharmacist View (The "Clinical Cockpit"):**
  * **Focus:** Verification and Clinical Decision Support.
  * **Capabilities:** Full access to the **Real-Time Compliance** and **Clinical Workflow** modules. This view presents a "verification queue" of pre-checked prescriptions, highlighting safety alerts (interactions, allergies) and billing warnings (clawback risks) for final approval.
  * **Supervisory Control:** Ability to override blocks and modify PPP rule parameters if clinical judgment dictates.

* **Pharmacy Owner/Admin View:**
  * **Focus:** Business Intelligence and Oversight.
  * **Capabilities:** Access to ROI dashboards, staff performance metrics, and audit log reviews.

---

## 4. Core Functional Modules

### 4.1 Automated Order Entry: Local Ingest, Structure, Verify

* **Ingest (Local AI):** The Python-based vision module captures prescription images from scanners or inbound digital faxes and sends them to the local Node A Inference Server.
* **Structure (Local AI):** The on-premise DeepSeek model identifies and extracts key fields: Patient Name, Prescriber, Drug DIN, Quantity, and Sig (directions).
* **Verify (Rule Engine):** Before data touches the PMS, the Rule Engine validates it against PPP rules (e.g., "Is the DIN active?", "Does the quantity match the duration?", "Is the prescriber licensed in this province?").

### 4.2 "File Hygiene" & Maintenance Logic (The Clean-Up Engine)

PharmAlign goes beyond simple data entry by actively maintaining the integrity of the patient profile. This module serves as a "Clean-Up Engine," ensuring that the pharmacy's database accurately reflects the patient's *current* medication regimen, rather than a historical dump of every drug ever dispensed.

* **Drug Replacement & Discontinuation Check:**
  * **Detection:** When a new prescription is ingested, the system queries the patient's history to ask: *"Is this replacing an existing drug?"* (e.g., a dosage change or a switch to a different therapeutic class).
  * **Inactivation Logic:** If the system detects a replacement, it prompts the user to **Inactivate the Discontinued Drug** immediately. This prevents "ghost scripts" from remaining active on the profile, which often leads to accidental double-dosing or confusion during future refills.
* **Clinical Documentation:**
  * **Reasoning:** If a drug is stopped, the system prompts for the reason (e.g., "Side Effects," "Allergy," "Therapy Failure") and logs this in the patient profile for future clinical reference.
  * **Linking:** The system explicitly links the new prescription to the old one (e.g., "New Rx #12345 replaces Rx #12344"), creating a traceable clinical thread.
* **Profile Hygiene:** By automating these "housekeeping" tasks during the entry process, PharmAlign ensures the PMS database remains clean, reducing errors and simplifying medication reviews.

### 4.3 Real-Time Compliance (Shadow Mode)

* **Shadow Monitoring:** The system "watches" transactions in real-time and applies multi-payer PPP rules.
* **Deterministic Logic:** For example, `IF Payer = 'Blue Cross' AND Drug = 'Brand Name' AND DAW Code is Missing THEN Block Transaction`
* **Outcome:** Prevention of errors before adjudication, significantly reducing the risk of audit defenses and clawbacks.

### 4.4 Intelligent Clinical Workflows

* **Data Mining:** The system queries the SQLite3 database to identify patients eligible for billable services based on provincial clinical criteria.
* **Automated Triage:** Automatically generates call lists or sends SMS reminders to patients, scheduling them for appointments.

### 4.5 Pharmacy Tech Assistant (Chatbot)

* **RAG (Retrieval-Augmented Generation):** A chat interface that queries a validated knowledge base of Federal/Provincial policies and Insurance Adjudication Manuals.
* **Safety:** The chatbot is restricted to "retrieval only" based on PPP documentation, ensuring it cites specific regulations rather than generating creative answers.

---

## 5. Data Privacy & Integration Strategy

### 5.1 The "Integrate, Don't Replace" Model

PharmAlign is designed as a **Non-Invasive Overlay**. It does not seek to replace the legacy PMS (e.g., McKesson, Telus).

* **Data Sync:** PharmAlign "splits" necessary data from the PMS workflow into its local SQLite3 database for high-speed analysis, leaving the PMS as the immutable System of Record.
* **Workflow Injection:** Validated data and alerts are overlaid onto the screen or injected via API/macro, enhancing the existing software experience rather than disrupting it.

### 5.2 Security

* **Edge-First:** All processing happens on the pharmacy's local PC network.
* **Compliance:** Fully compliant with PIPEDA and PHIPA requirements, as patient data never leaves the local premise for processing.

---

## 6. Strategic Value Proposition

By combining **Python agility**, **local data sovereignty**, and a **Deterministic Rule Engine**, PharmAlign offers:

1. **Zero Hallucinations:** Clinical rules are hard-coded policies, not AI guesses.
2. **Clean Data:** The "Clean-Up Engine" ensures patient profiles are accurate and clinically safe.
3. **Immediate ROI:** Targets **$60K - $100K** in labor savings per year by automating data entry.
4. **Audit Immunity:** Turns compliance from a reactive panic into a proactive, automated guarantee.
