# PharmAlign: PPP Rule Catalog

**Version:** 1.0 (Starter Catalog — Phase 2c)
**Status:** Draft
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Purpose

This document is the authoritative enumeration of all **Pharmacy Process Policy (PPP) Rules** enforced by the PharmAlign Rule Engine at runtime. Each rule entry constitutes a complete, self-contained specification: the **Rule ID**, rule name, trigger condition (pseudocode), severity, payer scope, system action, user-facing alert message, and regulatory source citation.

**Governing principle:** No rule may be enforced by the Rule Engine unless it is defined in this catalog. No rule may be added to this catalog without a source citation. The Rule Engine's `ppp_rules` database table is seeded from this document.

---

## 2. Catalog Status

| Category | Code | Rules Defined | Rules Pending |
| :--- | :---: | :---: | :--- |
| Dispense As Written | `DAW` | 2 | More ODB brand tiers pending Regulatory Source Index (Phase 3a) |
| Limited Use | `LU` | 2 | Full ODB LU code list (800+) deferred to Phase 3a |
| Quantity & Duration | `QTY` | 2 | Per-DIN max supply table deferred to Phase 3a |
| Drug Duplication | `DUP` | 2 | WHD refill timing rules pending Phase 3a |
| Operational Completeness | `OP` | 2 | Payer-specific required field sets deferred to Phase 3a |
| Licensing & Access | `LIC` | 1 | Additional tier tiers deferred to Phase 4a |
| **Total** | | **11** | |

This is the **Starter Catalog**. The full production rule set will be developed in conjunction with the **Regulatory Source Index** (Phase 3a) and validated by PharmAlign clinical experts before deployment. Each rule in this catalog is marked with its validation status.

---

## 3. Catalog Conventions

### 3.1 Rule ID Format

From DSD V1.0, Section 4.2:

```
PPP-{PAYER}-{CATEGORY}-{NNN}
```

| Segment | Values |
| :--- | :--- |
| `{PAYER}` | `ODB` — Ontario Drug Benefit; `BC` — BlueCross; `SL` — Sun Life; `ALL` — all payers |
| `{CATEGORY}` | `DAW`, `LU`, `QTY`, `DUP`, `OP`, `LIC` |
| `{NNN}` | Zero-padded 3-digit sequence within the category (e.g., `001`) |

### 3.2 Severity

| Level | Value in DB | Trigger Behaviour | Reference |
| :--- | :--- | :--- | :--- |
| **Critical** | `critical` | Block Result: Submit Keystroke intercepted, Blocking Overlay activated, Command Center auto-opened | PPP Rule Engine V1.3, Section 5.1 |
| **Warning** | `warning` | Warning Result: Action Card added to Alert Hub, tray dot turns Orange; submission is NOT blocked | PPP Rule Engine V1.3, Section 5.2 |

### 3.3 System Actions

| Action Code | Meaning |
| :--- | :--- |
| `block_submit` | Engine signals Input Listener to intercept Submit Keystroke and signals Overlay Manager to activate Blocking Overlay |
| `show_warning` | Action Card displayed in Alert Hub; submission allowed |
| `prompt_user` | Modal dialog or prominent Action Card requires user to make an explicit choice before continuing |

### 3.4 Pseudocode Format

Each rule's trigger condition is expressed in Python-like pseudocode. Field names map directly to `prescriptions_wip` or `patient_history` column names from DSD V1.0. The Teacher AI (Gemini / Claude) will convert these pseudocode definitions into the `logic_body` payload (Python callable or JSON condition tree) stored in the `ppp_rules` table.

```
# Standard rule pseudocode structure:
IF <condition>
THEN
    severity = "<critical|warning>"
    action   = "<block_submit|show_warning|prompt_user>"
    message  = "<alert message>"
```

### 3.5 Validation Status Key

| Status | Meaning |
| :--- | :--- |
| 🟡 Draft | Logic defined; not yet reviewed by clinical expert |
| 🟢 Validated | Reviewed and signed off by PharmAlign clinical lead |

All rules in V1.0 of this catalog are **🟡 Draft** status.

---

## 4. Rule Catalog

---

### 4.1 Category: DAW — Dispense As Written

---

#### Rule PPP-ODB-DAW-001

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-DAW-001` |
| **Rule Name** | ODB Brand Drug — DAW Code Absent |
| **Category** | DAW |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ODB"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | Ontario Drug Benefit Formulary/Comparative Drug Index, General Information Section — Generic Substitution Rules; ODB Policy §4.2 (Brand Drug DAW Requirements) |

**Trigger Condition (Pseudocode):**

```python
IF payer_code == 'ODB'
AND drug_type == 'brand'          # drug_type derived from DIN lookup against ODB formulary
AND (daw_code IS NULL OR daw_code == 0)
THEN
    severity = "critical"
    action   = "block_submit"
    message  = "ODB Brand Drug: DAW code is missing or set to 0 (generic). A brand drug "\
               "requires DAW 1–9. Audit clawback risk. Correct DAW code before submitting."
```

**Alert Message (as displayed in Action Card):**
> **ODB Brand Drug — DAW Code Required**
> Entered: DAW `{daw_code}` | Expected: `1–9`
> A brand-name drug on an ODB claim requires a valid DAW code (1–9). Submitting with DAW 0 or missing will result in audit clawback. Correct the DAW code or switch to the generic.

**Developer Notes:** `drug_type` is not stored in `prescriptions_wip`. The Rule Engine must look up the DIN against the ODB formulary reference table (to be specified in Phase 3a) to determine brand vs. generic status.

---

#### Rule PPP-ODB-DAW-002

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-DAW-002` |
| **Rule Name** | ODB DAW Code — Value Out of Range |
| **Category** | DAW |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ODB"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | NCPDP DAW Code Standard; ODB Claim Submission Guide Section 3.1 |

**Trigger Condition (Pseudocode):**

```python
IF payer_code == 'ODB'
AND daw_code IS NOT NULL
AND daw_code NOT BETWEEN 0 AND 9     # valid range per NCPDP standard
THEN
    severity = "critical"
    action   = "block_submit"
    message  = "DAW code value is out of range. Valid values are 0–9."
```

**Alert Message (as displayed in Action Card):**
> **DAW Code Invalid**
> Entered: `{daw_code}` | Valid Range: `0–9`
> The DAW code entered is not a recognised value. Correct to a value between 0 and 9 before submitting.

---

### 4.2 Category: LU — Limited Use

---

#### Rule PPP-ODB-LU-001

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-LU-001` |
| **Rule Name** | ODB Limited Use Drug — LU Code Absent |
| **Category** | LU |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ODB"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | ODB Formulary — Limited Use Section, General Benefit Conditions; ODB Policy §6.1 (LU Drugs Require Benefit Code) |

**Trigger Condition (Pseudocode):**

```python
IF payer_code == 'ODB'
AND din_is_limited_use(din) == True  # LU flag from ODB formulary reference table
AND lu_code IS NULL
THEN
    severity = "critical"
    action   = "block_submit"
    message  = "ODB Limited Use drug requires a valid LU benefit code. "\
               "Claim will be rejected without it."
```

**Alert Message (as displayed in Action Card):**
> **ODB Limited Use — Benefit Code Required**
> DIN `{din}` (`{drug_name}`) is a Limited Use drug.
> An LU benefit code must be entered to justify the clinical indication. The claim will be rejected without it. Enter the LU code or contact the prescriber.

**Developer Notes:** `din_is_limited_use()` requires a lookup against the ODB formulary LU drug list. This reference table will be specified and delivered as part of Phase 3a (Regulatory Source Index).

---

#### Rule PPP-ODB-LU-002

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-LU-002` |
| **Rule Name** | ODB LU Code — Not Valid for Dispensed DIN |
| **Category** | LU |
| **Severity** | 🟠 **Warning** |
| **Payer Scope** | `["ODB"]` |
| **System Action** | `show_warning` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | ODB Formulary — Limited Use Benefit Conditions per drug and LU code combination |

**Trigger Condition (Pseudocode):**

```python
IF payer_code == 'ODB'
AND lu_code IS NOT NULL
AND lu_code_valid_for_din(lu_code, din) == False  # pair is not in ODB LU eligibility table
THEN
    severity = "warning"
    action   = "show_warning"
    message  = "The entered LU code may not be valid for this DIN. "\
               "Verify against the ODB formulary before submitting."
```

**Alert Message (as displayed in Action Card):**
> **LU Code / DIN Mismatch — Verify Before Submitting**
> LU Code `{lu_code}` | DIN `{din}` (`{drug_name}`)
> This LU code may not cover the dispensed drug for this patient. Confirm the LU code matches the approved indication in the ODB formulary. Submission is permitted but audit risk is elevated.

---

### 4.3 Category: QTY — Quantity and Duration

---

#### Rule PPP-ODB-QTY-001

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-QTY-001` |
| **Rule Name** | ODB Days Supply Exceeds Maximum Per-Fill Limit |
| **Category** | QTY |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ODB"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | ODB Formulary — General Benefit Conditions §3.1 (Days Supply Limits); ODB Policy on Maximum Reimbursable Supply |

**Trigger Condition (Pseudocode):**

```python
IF payer_code == 'ODB'
AND days_supply IS NOT NULL
AND days_supply > odb_max_days_supply(din)  # per-DIN maximum from ODB formulary
THEN
    severity = "critical"
    action   = "block_submit"
    message  = f"Days supply of {days_supply} exceeds the ODB maximum of "\
               f"{odb_max_days_supply(din)} days for this DIN. Adjust days supply."
```

**Alert Message (as displayed in Action Card):**
> **Days Supply Exceeds ODB Limit**
> Entered: `{days_supply}` days | ODB Maximum: `{odb_max_days_supply}` days
> The entered days supply exceeds the ODB reimbursement limit for `{drug_name}`. Reduce to the permitted maximum or obtain prior authorization.

**Developer Notes:** `odb_max_days_supply()` requires per-DIN lookup. The standard ODB maximum is 100 days for most maintenance drugs and 30 days for narcotics/controlled substances. The exact per-DIN table will be specified in Phase 3a. As an interim approximation, the Rule Engine may use a tiered default (100-day general cap, 30-day for controlled substance DINs) until the full table is available.

---

#### Rule PPP-ODB-QTY-002

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-QTY-002` |
| **Rule Name** | Quantity-to-Sig Ratio Inconsistent with Days Supply |
| **Category** | QTY |
| **Severity** | 🟠 **Warning** |
| **Payer Scope** | `["ODB", "BLUECROSS", "SUNLIFE", "PRIVATE"]` |
| **System Action** | `show_warning` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | General dispensing accuracy standard; ODB Quantity Accuracy Policy |

**Trigger Condition (Pseudocode):**

```python
IF days_supply IS NOT NULL
AND quantity IS NOT NULL
AND sig IS NOT NULL
AND calculated_daily_dose = extract_daily_dose_from_sig(sig)   # NLP/regex extraction
AND calculated_quantity = calculated_daily_dose * days_supply
AND abs(calculated_quantity - quantity) / calculated_quantity > 0.05  # >5% tolerance band
THEN
    severity = "warning"
    action   = "show_warning"
    message  = f"Quantity ({quantity}) may not match the sig × days supply "\
               f"calculation ({calculated_quantity:.1f}). Verify before submitting."
```

**Alert Message (as displayed in Action Card):**
> **Quantity / Days Supply Mismatch — Verify**
> Entered Qty: `{quantity}` | Calculated: `{calculated_quantity}` (Sig × `{days_supply}` days)
> The dispensed quantity appears inconsistent with the directions and days supply. This may indicate a transcription error. Submission is permitted but verification is strongly recommended.

**Developer Notes:** `extract_daily_dose_from_sig()` is a Rule Engine function that parses common Sig patterns (e.g., "1 tab TID", "2 tabs BID") into a numeric daily dose. Ambiguous or non-standard Sigs return `None`; if `None`, this rule is skipped (non-evaluable). The 5% tolerance band accounts for rounding in weight-based dosing.

---

### 4.4 Category: DUP — Drug Duplication

---

#### Rule PPP-ALL-DUP-001

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ALL-DUP-001` |
| **Rule Name** | Exact DIN Duplicate — Same Drug Already Active in Patient History |
| **Category** | DUP |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ODB", "BLUECROSS", "SUNLIFE", "PRIVATE"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | Pharmacy Act (Ontario) §25 — Standards of Practice, Dispensing Accuracy; OCP Professional Practice Policy PP-2016-01 |

**Trigger Condition (Pseudocode):**

```python
existing = patient_history.query(
    patient_id = prescriptions_wip.patient_id,
    din        = prescriptions_wip.din,
    status     = 'active'
)
IF len(existing) > 0
THEN
    severity = "critical"
    action   = "block_submit"
    message  = f"Patient already has an active prescription for "\
               f"{drug_name} (DIN {din}). Duplicate dispensing is not permitted."
```

**Alert Message (as displayed in Action Card):**
> **Duplicate Active Prescription Detected**
> `{drug_name}` (DIN `{din}`) | Status: Active since `{fill_date}`
> This patient already holds an active prescription for this exact drug. Mark the existing prescription as **Inactive** before dispensing a new fill, or confirm this is a new therapeutic course with the prescriber.

---

#### Rule PPP-ALL-DUP-002

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ALL-DUP-002` |
| **Rule Name** | Therapeutic Class Duplicate — Same ATC Level 3 Class Active in History |
| **Category** | DUP |
| **Severity** | 🟠 **Warning** |
| **Payer Scope** | `["ODB", "BLUECROSS", "SUNLIFE", "PRIVATE"]` |
| **System Action** | `prompt_user` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | OCP Professional Practice Policy PP-2016-01 — Drug Therapy Management; Pharmacy Act (Ontario) Standard 22 (Drug Therapy Review) |

**Trigger Condition (Pseudocode):**

```python
new_drug_class = atc_level3_lookup(prescriptions_wip.din)

existing = patient_history.query(
    patient_id      = prescriptions_wip.patient_id,
    drug_class      = new_drug_class,
    status          = 'active'
)
IF len(existing) > 0
AND prescriptions_wip.din NOT IN [r.din for r in existing]  # not exact duplicate (DUP-001 handles that)
THEN
    severity = "warning"
    action   = "prompt_user"
    message  = f"Patient has an active drug in the same therapeutic class "\
               f"({new_drug_class}). Review for potential replacement or interaction."
```

**Alert Message (as displayed in Action Card):**
> **Therapeutic Duplicate — Review Required**
> New: `{drug_name}` (`{drug_class}`) | Active: `{existing_drug_name}` (`{existing_fill_date}`)
> This patient has an active prescription in the same therapeutic class. Is this drug **replacing** `{existing_drug_name}`? If yes, mark the existing prescription as **Discontinued** with a reason. If no, confirm dual therapy is intended.

**Prompt Options:** `[Replace — Inactivate existing]` | `[Dual therapy — Continue]` | `[Cancel]`

---

### 4.5 Category: OP — Operational Completeness

---

#### Rule PPP-ODB-OP-001

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-OP-001` |
| **Rule Name** | DIN Missing or Invalid Format on ODB Claim |
| **Category** | OP |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ODB"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | ODB Claim Submission Guide §2.1 — Mandatory Fields; Health Canada DIN Registration |

**Trigger Condition (Pseudocode):**

```python
IF payer_code == 'ODB'
AND (
    din IS NULL
    OR len(din) != 8
    OR NOT din.isdigit()
)
THEN
    severity = "critical"
    action   = "block_submit"
    message  = "DIN is missing or not a valid 8-digit number. "\
               "ODB claims require a valid DIN."
```

**Alert Message (as displayed in Action Card):**
> **DIN Required — ODB Claim Cannot Proceed**
> Entered: `{din or "empty"}` | Required: 8-digit numeric DIN
> ODB requires a valid 8-digit Drug Identification Number (DIN) for all claims. The DIN cannot be empty, contain letters, or be fewer or more than 8 digits. Correct or scan the prescription again.

---

#### Rule PPP-ODB-OP-002

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ODB-OP-002` |
| **Rule Name** | Payer Code Missing or Unrecognised |
| **Category** | OP |
| **Severity** | 🔴 **Critical** |
| **Payer Scope** | `["ALL"]` |
| **System Action** | `block_submit` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | PharmAlign internal policy — mandatory payer identification at point of entry |

**Trigger Condition (Pseudocode):**

```python
VALID_PAYER_CODES = ['ODB', 'BLUECROSS', 'SUNLIFE', 'PRIVATE', 'TRILLIUM', 'CLHIA','GREENSHIELD']

IF payer_code IS NULL
OR payer_code NOT IN VALID_PAYER_CODES
THEN
    severity = "critical"
    action   = "block_submit"
    message  = "Payer code is missing or not recognised. Identify the payer before proceeding."
```

**Alert Message (as displayed in Action Card):**
> **Payer Code Missing or Unrecognised**
> Entered: `{payer_code or "empty"}` | Valid: ODB, BLUECROSS, SUNLIFE, PRIVATE, TRILLIUM, CLHIA, GREENSHIELD
> The payer must be identified before compliance rules can be evaluated. Select or enter the correct payer code.

**Developer Notes:** The valid payer code list will expand as payer-specific rule sets are added. The master payer code table will be specified in Phase 3a (Regulatory Source Index).

---

### 4.6 Category: LIC — Licensing and Access Control

---

#### Rule PPP-ALL-LIC-001

| Field | Value |
| :--- | :--- |
| **Rule ID** | `PPP-ALL-LIC-001` |
| **Rule Name** | Feature Access Denied — License Tier Insufficient |
| **Category** | LIC |
| **Severity** | 🟠 **Warning** |
| **Payer Scope** | `["ALL"]` |
| **System Action** | `show_warning` |
| **Effective Date** | 2026-04-08 |
| **Expiry Date** | — |
| **Validation Status** | 🟡 Draft |
| **Source Citation** | PharmAlign License Agreement §4 — Feature Entitlements by Tier; SAD V1.4, Section 3.6 |

**Trigger Condition (Pseudocode):**

```python
FEATURE_TIER_MAP = {
    'Local_OCR_DeepSeek':      ['Enterprise'],
    'Clinical_Chatbot':        ['Professional', 'Enterprise'],
    'Productivity_Reporting':  ['Professional', 'Enterprise'],
    'PPP_Rule_Engine':         ['Starter', 'Professional', 'Enterprise'],
}

IF feature_requested NOT IN FEATURE_TIER_MAP.get(license_tier, [])
THEN
    severity = "warning"
    action   = "show_warning"
    message  = f"The '{feature_requested}' feature is not available on your current "\
               f"'{license_tier}' plan. Upgrade to access this feature."
```

**Alert Message (as displayed in Action Card):**
> **Feature Not Available on Current Plan**
> Feature: `{feature_requested}` | Your Plan: `{license_tier}`
> This feature requires a higher subscription tier. Contact PharmAlign to upgrade.

---

## 5. Rules Pending Source Confirmation

The following rules have been identified as necessary from domain analysis but require the **Regulatory Source Index** (Phase 3a) to be documented before they can be formally specified and moved to Section 4.

| Placeholder ID | Rule Name | Source Required | Priority |
| :--- | :--- | :--- | :--- |
| `PPP-ODB-QTY-003` | WHD Prescription — Second Fill Within Minimum Days Supply | ODB WHD Policy | High |
| `PPP-ODB-DAW-003` | Prescriber Written DAW 1 Instruction Not Documented | ODB DAW 1 Documentation Requirement | Medium |
| `PPP-ODB-LU-003` | LU Code Expiry — Renewal Not Documented | ODB LU Code Renewal Rules | Medium |
| `PPP-ODB-OP-003` | Prescriber ID (CPSO) Missing on ODB Claim | ODB Mandatory Prescriber ID Policy | High |
| `PPP-ALL-DUP-003` | WHD — Duplicate Dispensing of Same Rx Within 7 Days | Standard Pharmacy Dispensing Practice | High |
| `PPP-BC-DAW-001` | BlueCross Brand Drug DAW Requirement | BlueCross Benefit Manual | Medium |
| `PPP-ALL-OP-003` | Patient HCN Missing or Invalid Format on ODB Claim | ODB Patient Eligibility Policy | High |

---

## 6. Appendix A — Payer Code Reference

| Code | Payer | Type | Jurisdiction |
| :--- | :--- | :--- | :--- |
| `ODB` | Ontario Drug Benefit | Public (Provincial) | Ontario, Canada |
| `TRILLIUM` | Trillium Drug Program | Public (Provincial) | Ontario, Canada |
| `BLUECROSS` | Canadian Blue Cross | Private (Insurance) | Pan-Canadian |
| `SUNLIFE` | Sun Life Financial | Private (Insurance) | Pan-Canadian |
| `GREENSHIELD` | GreenShield Canada | Private (Insurance) | Pan-Canadian |
| `CLHIA` | CLHIA Member Plans | Private (Coalition) | Pan-Canadian |
| `PRIVATE` | Patient Direct Pay | Private (Out-of-Pocket) | Any |

*Note: The full payer EDI codes (for claim transmission integration) will be specified in the PMS Integration Specification (Phase 3b).*

---

## 7. Appendix B — Logic Type & Teacher AI Notes

The `ppp_rules.logic_type` column in the database is either `python` or `json`. The Teacher AI (Gemini / Claude) is responsible for converting each rule's pseudocode trigger condition (Section 4 of this document) into one of two formats:

**Python format (`logic_type = 'python'`):** A serialised Python callable that accepts a `prescription_context` dict and returns `True` (rule triggered) or `False` (rule not triggered). Used for rules with complex logic (e.g., LU code pair lookups, Sig parsing, history queries).

**JSON format (`logic_type = 'json'`):** A declarative condition tree (e.g., `{"and": [{"field": "payer_code", "eq": "ODB"}, {"field": "daw_code", "is_null": true}]}`). Used for simple field-equality rules where no external lookup is required. Preferred for performance.

**Rule conversion to be performed as part of Phase 1e of the PPP Teacher process. Until Teacher conversion is complete, all rules remain in pseudocode form in this document and are not deployed to the `ppp_rules` table.**

---

## 8. Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-04-08 | FC | Initial Starter Catalog. 11 rules defined across 6 categories (DAW, LU, QTY, DUP, OP, LIC). Each rule includes full spec table, pseudocode trigger condition, alert message, and source citation placeholder. 7 pending rules identified in Section 5 pending Phase 3a (Regulatory Source Index). Teacher AI conversion notes added in Appendix B. Phase 2c of the Roadmap. |
