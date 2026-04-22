# PharmAlign: PPP Rule Engine

**Version:** 1.3 (Promoted to Approved for Development)
**Component:** Core Logic Engine (Layer 2)
**Status:** Approved for Development
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Executive Summary

The **PPP (Pharmacy Process Policy) Rule Engine** is the deterministic "brain" of the PharmAlign platform. Unlike the "generative" AI used for reading prescriptions (OCR), the Rule Engine is strictly **non-generative**. It is responsible for enforcing clinical safety, regulatory compliance, and operational workflows with 100% predictability.

Its primary mandate is **"Zero Hallucinations."** In a clinical environment, the system must never "guess" a drug interaction or "invent" a billing rule. Instead, it executes a pre-validated, immutable set of logic gates derived from federal and provincial regulations.

---

## 2. Core Philosophy: The Teacher-Student Model

To balance the power of modern AI with the safety requirements of healthcare, the Rule Engine operates on a **Teacher-Student Architecture**.

### 2.1 The Teacher (Offline Cloud AI)

* **Who:** Advanced Frontier Models (e.g., Gemini 1.5 Pro, Claude 3.5).
* **Role:** The "Legislator."
* **Process:**
  1. Ingests massive regulatory documents (e.g., *Ontario Drug Benefit Manual*, *FDA Advisories*).
  2. Translates complex legal text into precise, logical code (e.g., *"If Drug is Limited Use, Form 'LU-123' is mandatory"*).
  3. **Result:** Generates a candidate Rule Set (JSON/Python).
* **Safety:** This happens **offline**. Only redacted or synthetic data is used for training and logic validation. No real Patient Health Information (PHI) is ever exposed to the Teacher.

### 2.2 The Student (Local Rule Engine)

* **Who:** The PharmAlign Runtime (Local Python Application on Node A).
* **Role:** The "Enforcer."
* **Process:**
  1. Receives the signed, compiled Rule Set from the cloud.
  2. Executes the rules deterministically against live, local patient data ingested via the local OCR model.
  3. **Result:** Pass (Allow Transaction) or Fail (Block Transaction).
* **Safety:** The Student executes on-premise. It is strictly deterministic and follows the instructions provided by the Teacher and validated by human experts.

---

## 3. Technical Architecture

### 3.1 Location in Stack

The Rule Engine resides in **Layer 2 (Application Layer)**. It sits between the **Data Ingestion** layer (Input) and the **User Interface** (Output).

### 3.2 Input Sources

The Engine accepts normalized data objects from two primary sources:

1. **Ingestion Engine:** Structured data from the OCR process (scanned faxes/scripts).
2. **PMS Observer:** Real-time data scraped from the active Pharmacy Management System window (draft prescriptions).

### 3.3 Storage

Rules are stored locally in the **SQLite3** database in the `ppp_rules` table. This allows for:

* **Versioning:** Easy rollback to previous rule sets if a new regulation causes issues.
* **Speed:** Microsecond-level query times for real-time blocking.

---

## 4. Functional Logic (The Rules)

The Rule Engine enforces three distinct categories of policies:

### 4.1 Compliance & Financial Rules (The "Clawback Shield")

* **Goal:** Prevent administrative errors that lead to audit failures and financial deductions.

* **Example Logic:**

```python
IF (Payer == 'ODB' OR Payer == 'BlueCross')
AND (Drug_Type == 'Brand')
AND (DAW_Code is NULL OR DAW_Code == 0)
THEN
    Action = BLOCK_SUBMIT
    Message = "High Risk: Brand drug selected without DAW code. Audit Clawback likely."
```

* **Impact:** Ensures 100% adherence to payer contracts before the claim is even submitted.

### 4.2 Clinical & Hygiene Rules (The "Safety Net")

* **Goal:** Maintain accurate patient profiles and prevent conflicting therapies.

* **Drug Replacement Logic:**
  * **Trigger:** New prescription entry.
  * **Check:** Does the patient have an *active* prescription in the same **Therapeutic Class**?
  * **Action:** If Yes, prompt the user: *"Is this replacing [Old Drug]? If yes, Inactivate immediately."*
  * **Source:** Derived from the *PharmAlign Flow to Features* analysis.

* **Discontinuation Logic:**
  * **Action:** Enforce mandatory documentation of *Reason for Stopping* (e.g., "Allergy", "Ineffective") before allowing the new fill.

### 4.3 Operational & Licensing Rules (The "Gatekeeper")

* **Goal:** Enforce software subscription tiers and operational constraints.

* **Example Logic:**

```python
IF (Module_Request == 'Local_OCR_DeepSeek')
AND (License_Tier == 'Starter')
THEN
    Action = DENY_ACCESS
    Message = "Upgrade to Enterprise Plan to use Local AI Ingestion."
```

---

## 5. Integration & Enforcement Mechanisms

The Rule Engine is not passive; it actively intervenes in the user's workflow via the **Orchestrator**.

### 5.1 The "Blocker" (Input Listener)

When a **High-Severity Rule** fails (e.g., Safety Warning):

1. The Engine signals the **Input Listener** (Layer 2).
2. The Listener intercepts "Submit" keystrokes (e.g., Enter, F12) at the OS level.
3. The keystroke is consumed (ignored), physically preventing the user from bypassing the check.

### 5.2 The "Overlay" (UI Feedback)

Simultaneously, the Engine triggers the **Overlay Manager** (Layer 1):

1. A transparent red overlay or modal dialog is rendered **TopMost** over the PMS screen.
2. It displays the specific PPP violation message (e.g., *"Missing Documentation for Limited Use Code"*).
3. The overlay remains until the data satisfies the rule conditions.

---

## 6. Updates & Security

### 6.1 Secure Distribution

Rules are updated independently of the core software application.

1. **Signed Packages:** Rule sets are compiled into binary blobs (`.bin`) and cryptographically signed by PharmAlign HQ.
2. **Hot-Swapping:** The local system downloads and applies new rules instantly without requiring a system reboot or software re-installation.

### 6.2 Anti-Tamper

* **Binary Compilation:** The Python logic handling rule execution is compiled via **Nuitka**, preventing local users from modifying the logic to bypass safety checks.
* **Audit Trail:** Every rule execution — whether Pass or Fail — is logged in the `audit_log` table, creating an immutable record of compliance.

---

## 7. Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | — | FC | Initial document. Teacher-Student architecture defined. Three rule categories specified (Compliance/Financial, Clinical/Hygiene, Operational/Licensing). |
| 1.1 | — | FC | Internal revision. |
| 1.2 | 2026-04-08 | FC | PPP governance model aligned with TDD V1.5. `Local_OCR_DeepSeek` used in operational rule examples. Rule Engine confirmed as strictly deterministic — no generative AI at runtime. |
| 1.3 | 2026-04-08 | FC | Phase 1e. Status promoted from `Draft` to `Approved for Development`. Change Log section added. Pre-condition for promotion: TDD V1.9 (which governs the runtime environment) is approved and all `findings.md` Section 4 items are resolved. |
