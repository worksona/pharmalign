# PharmAlign: Database Schema Document (DSD)

**Version:** 1.0
**Status:** Draft
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Purpose

This document is the single authoritative specification for the PharmAlign **SQLite3 database schema**. It defines every table, column, data type, constraint, index, and relationship required by the `PharmAlign_Orchestrator` service running on **Node A**.

No table, column, or index may be created in the PharmAlign production database unless it is defined here first. Any change to the schema must be reflected in a new document version and a corresponding migration entry (Section 7).

---

## 2. Database Overview

| Property | Value |
| :--- | :--- |
| Engine | SQLite3 (version 3.39.0+) |
| Journal Mode | WAL (Write-Ahead Logging) — set at connection time via `PRAGMA journal_mode=WAL;` |
| Encryption | SQLCipher 4 (AES-256-CBC) — see TDD V1.9, Section 7.1 |
| File Location | `C:\ProgramData\PharmAlign\pharmalign.db` (Node A only) |
| Access | Exclusive to `PharmAlign_Orchestrator`. Nodes B/C access via REST API only. |
| Connection String | `sqlite+pysqlcipher://:PHARMALIGN_DB_KEY@/C:/ProgramData/PharmAlign/pharmalign.db?cipher=aes-256-cbc` |
| Busy Timeout | `PRAGMA busy_timeout = 5000;` (5 seconds; prevents immediate lock errors under concurrent load) |
| Foreign Keys | `PRAGMA foreign_keys = ON;` (must be set at every new connection — SQLite does not persist this) |

**WAL Mode rationale:** WAL allows multiple concurrent READs from the REST API handler (serving Node A, B and C clients) while a single WRITE (from the Orchestrator) is in progress. This critical for `wip_state` and `audit_log` which are read and written at high frequency.

---

## 3. Database Conventions

### 3.1 Naming

| Subject | Convention | Example |
| :--- | :--- | :--- |
| Table names | `snake_case`, plural nouns | `prescriptions_wip` |
| Column names | `snake_case` | `patient_last` |
| Primary keys | Always named `<singular_table_noun>_id` | `rx_id`, `log_id` |
| Foreign keys | Named after the column they reference | `rx_id`, `rule_id` |
| Boolean columns | `INTEGER` with prefix `is_` or `has_`; values 0 or 1 | `is_active` |
| Timestamp columns | `TEXT` in ISO 8601 UTC format: `YYYY-MM-DDTHH:MM:SSZ` | `created_at` |

### 3.2 Data Types

SQLite3 uses a flexible type affinity system. This document specifies the declared affinity for each column and the enforced range where a `CHECK` constraint is used.

| Declared Type | Affinity | Used For |
| :--- | :--- | :--- |
| `TEXT` | TEXT | Strings, UUIDs, ISO 8601 dates/timestamps, JSON blobs, enumerations |
| `INTEGER` | INTEGER | Whole numbers, booleans (0/1), Win32 HWNDs |
| `REAL` | REAL | Decimal quantities (e.g., drug quantity in mL or units) |

### 3.3 Primary Key Policy

All primary keys are **application-generated UUID4 strings** stored as `TEXT`. SQLite's `ROWID` is not used as a primary key in any PharmAlign table. This ensures that records can be safely migrated, replicated, or inspected without integer ID collisions.

**Exception:** `schema_migrations.version` uses an `INTEGER` primary key because it is a monotonically incrementing migration counter, not a data record.

### 3.4 NULL Policy

| Column Category | NULL Allowed? |
| :--- | :--- |
| Primary keys | Never NULL (`NOT NULL` always applied) |
| Foreign key references | NULL allowed when the relationship is optional |
| Required data fields | `NOT NULL` applied explicitly |
| Optional/contextual fields | NULL allowed; noted in the column description |
| Timestamp defaults | `NOT NULL` with `DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))` |

### 3.5 Immutability Rules

The `audit_log` table is **write-once, read-many**. No `UPDATE` or `DELETE` statement must ever target `audit_log`. Enforcement is via application logic in `PharmAlign_Orchestrator`; a SQLite trigger may be added in a future schema version to hard-enforce this at the database level.

---

## 4. Table Definitions

### 4.1 `prescriptions_wip`

**Purpose:** Tracks the complete lifecycle of each prescription from initial capture (fax scan or PMS scrape) through pharmacist review to final injection into the PMS. This is the primary working table consumed by the PPP Rule Engine.

```sql
CREATE TABLE prescriptions_wip (
    rx_id               TEXT    NOT NULL PRIMARY KEY,
    session_id          TEXT    NOT NULL,
    patient_id          TEXT    NOT NULL,
    patient_first       TEXT    NOT NULL,
    patient_last        TEXT    NOT NULL,
    patient_dob         TEXT,
    patient_hcn         TEXT,
    drug_name           TEXT    NOT NULL,
    din                 TEXT,
    quantity            REAL,
    days_supply         INTEGER,
    sig                 TEXT,
    daw_code            INTEGER CHECK (daw_code IS NULL OR daw_code BETWEEN 0 AND 9),
    payer_code          TEXT    NOT NULL,
    prescriber_name     TEXT,
    prescriber_id       TEXT,
    scan_image_path     TEXT,
    extraction_method   TEXT    NOT NULL DEFAULT 'uia'
                            CHECK (extraction_method IN ('uia', 'deepseek', 'manual')),
    extraction_status   TEXT    NOT NULL DEFAULT 'ok'
                            CHECK (extraction_status IN ('ok', 'manual_required', 'failed')),
    lifecycle_status    TEXT    NOT NULL DEFAULT 'scanned'
                            CHECK (lifecycle_status IN (
                                'scanned',
                                'needs_review',
                                'reviewed',
                                'injected',
                                'rejected'
                            )),
    ppp_evaluated_at    TEXT,
    ppp_result          TEXT    CHECK (ppp_result IN ('pass', 'warning', 'block', NULL)),
    created_at          TEXT    NOT NULL
                            DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at          TEXT    NOT NULL
                            DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
```

**Column Reference:**

| Column | Type | NULL | Description |
| :--- | :--- | :---: | :--- |
| `rx_id` | TEXT | ✗ | UUID4. Primary key. PharmAlign-generated — not the PMS Rx number. |
| `session_id` | TEXT | ✗ | FK → `wip_state.session_id`. Links this WIP record to the active client session. |
| `patient_id` | TEXT | ✗ | Internal PharmAlign patient reference. Derived from HCN or PMS patient key. |
| `patient_first` | TEXT | ✗ | Patient first name as extracted. PHI — scrubbed before any outbound payload. |
| `patient_last` | TEXT | ✗ | Patient last name as extracted. PHI. |
| `patient_dob` | TEXT | ✓ | ISO 8601 date (`YYYY-MM-DD`). PHI. |
| `patient_hcn` | TEXT | ✓ | Health Card Number. PHI. Stored in encrypted DB; never in any outbound payload. |
| `drug_name` | TEXT | ✗ | Drug name as extracted. |
| `din` | TEXT | ✓ | 8-digit Drug Identification Number. NULL if extraction failed. |
| `quantity` | REAL | ✓ | Dispensed quantity in the unit of measure on the Sig. |
| `days_supply` | INTEGER | ✓ | Days supply as written. Used in quantity-vs-duration PPP checks. |
| `sig` | TEXT | ✓ | Directions as extracted (free text). |
| `daw_code` | INTEGER | ✓ | 0–9. NULL if not yet validated. `0` = generic permitted; `1`–`9` = brand required. |
| `payer_code` | TEXT | ✗ | Payer identifier. Values include: `'ODB'`, `'BLUECROSS'`, `'SUNLIFE'`, `'PRIVATE'`. |
| `prescriber_name` | TEXT | ✓ | Prescriber name. PHI (Indirect Identifier). |
| `prescriber_id` | TEXT | ✓ | CPSO number (Ontario prescriber license). |
| `scan_image_path` | TEXT | ✓ | Path to the temporary prescription image. NULL for manual/scrape entry. |
| `extraction_method` | TEXT | ✗ | How the data was obtained: `uia` (PMS scrape), `deepseek` (fallback), `manual`. |
| `extraction_status` | TEXT | ✗ | `ok` / `manual_required` (field below confidence threshold) / `failed`. |
| `lifecycle_status` | TEXT | ✗ | Enum tracking the script's progress through the workflow. |
| `ppp_evaluated_at` | TEXT | ✓ | ISO 8601 timestamp of the last PPP Rule Engine evaluation. NULL if not yet evaluated. |
| `ppp_result` | TEXT | ✓ | Last PPP evaluation outcome: `pass`, `warning`, `block`. NULL if not evaluated. |
| `created_at` | TEXT | ✗ | Auto-set on INSERT. ISO 8601 UTC. |
| `updated_at` | TEXT | ✗ | Must be manually set to `NOW` on every UPDATE by the Orchestrator. |

**Lifecycle Status Flow:**

```
scanned → needs_review → reviewed → injected
              ↓
           rejected
```

---

### 4.2 `ppp_rules`

**Purpose:** Stores the active, versioned PPP Rule library. Each row is one enumerated compliance rule. Rows are loaded from signed rule packages distributed by the PharmAlign Cloud. Client nodes (B/C) read this table via the REST API `GET /ppp_rules` endpoint and may not modify it.

```sql
CREATE TABLE ppp_rules (
    rule_id             TEXT    NOT NULL PRIMARY KEY,
    rule_name           TEXT    NOT NULL,
    severity            TEXT    NOT NULL
                            CHECK (severity IN ('critical', 'warning')),
    payer_codes         TEXT    NOT NULL,
    logic_type          TEXT    NOT NULL
                            CHECK (logic_type IN ('python', 'json')),
    logic_body          TEXT    NOT NULL,
    alert_message       TEXT    NOT NULL,
    system_action       TEXT    NOT NULL
                            CHECK (system_action IN (
                                'block_submit',
                                'show_warning',
                                'prompt_user'
                            )),
    source_citation     TEXT,
    effective_date      TEXT    NOT NULL,
    expiry_date         TEXT,
    is_active           INTEGER NOT NULL DEFAULT 1
                            CHECK (is_active IN (0, 1)),
    rule_version        TEXT    NOT NULL DEFAULT '1.0',
    created_at          TEXT    NOT NULL
                            DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
```

**Column Reference:**

| Column | Type | NULL | Description |
| :--- | :--- | :---: | :--- |
| `rule_id` | TEXT | ✗ | Structured identifier: `PPP-{PAYER}-{CATEGORY}-{NNN}`. Example: `PPP-ODB-DAW-001`. |
| `rule_name` | TEXT | ✗ | Human-readable name. Example: `"ODB Brand DAW Code Missing"`. |
| `severity` | TEXT | ✗ | `critical` (triggers Block Result) or `warning` (triggers Warning Result). |
| `payer_codes` | TEXT | ✗ | JSON array of payer codes this rule applies to. Example: `["ODB", "BLUECROSS"]`. |
| `logic_type` | TEXT | ✗ | `python` (serialised callable) or `json` (declarative condition tree). |
| `logic_body` | TEXT | ✗ | The rule logic payload. See PPP Rule Engine V1.3 for the Teacher-generated format. |
| `alert_message` | TEXT | ✗ | User-facing message text displayed in the Action Card. |
| `system_action` | TEXT | ✗ | `block_submit` / `show_warning` / `prompt_user`. |
| `source_citation` | TEXT | ✓ | Regulatory source reference. Example: `"ODB Formulary §4.2.1 (2025 Edition)"`. |
| `effective_date` | TEXT | ✗ | ISO 8601 date from which this rule version is enforceable. |
| `expiry_date` | TEXT | ✓ | ISO 8601 date after which this rule is no longer active. NULL = no expiry. |
| `is_active` | INTEGER | ✗ | `1` = live and enforced. `0` = staged/retired but retained for audit history. |
| `rule_version` | TEXT | ✗ | Semantic version of this rule entry. Incremented when the rule logic is updated. |
| `created_at` | TEXT | ✗ | Auto-set on INSERT. |

**Rule ID Convention:**

`PPP-{PAYER}-{CATEGORY}-{NNN}` where:
- `{PAYER}`: `ODB`, `BC` (BlueCross), `SL` (Sun Life), `ALL` (universal)
- `{CATEGORY}`: `DAW`, `LU`, `QTY` (quantity), `DUP` (duplication), `LIC` (licensing), `OP` (operational)
- `{NNN}`: Zero-padded sequence within the category

Examples: `PPP-ODB-DAW-001`, `PPP-ODB-LU-001`, `PPP-ALL-DUP-001`

---

### 4.3 `audit_log`

**Purpose:** Immutable record of every significant system event. Write-once. Supports PIPEDA/PHIPA compliance auditing and post-incident forensics. All entries are PII-scrubbed by the PII Scrubber (TDD V1.9, Section 7.3) before the `event_data` JSON blob is written.

```sql
CREATE TABLE audit_log (
    log_id          TEXT    NOT NULL PRIMARY KEY,
    event_type      TEXT    NOT NULL,
    timestamp       TEXT    NOT NULL,
    session_user    TEXT    NOT NULL,
    session_id      TEXT,
    rx_id           TEXT,
    rule_id         TEXT,
    node_id         TEXT    NOT NULL
                        CHECK (node_id IN ('A', 'B', 'C')),
    event_data      TEXT,
    severity        TEXT    CHECK (severity IN ('info', 'warning', 'critical', NULL)),
    destination     TEXT
);
```

**Column Reference:**

| Column | Type | NULL | Description |
| :--- | :--- | :---: | :--- |
| `log_id` | TEXT | ✗ | UUID4. Primary key. |
| `event_type` | TEXT | ✗ | Enumerated event code. See Section 4.3.1. |
| `timestamp` | TEXT | ✗ | ISO 8601 UTC. Set by the application at write time — not a DB default. |
| `session_user` | TEXT | ✗ | Staff badge ID (not patient ID). Retrieved from `wip_state.user_id`. |
| `session_id` | TEXT | ✓ | FK → `wip_state.session_id`. NULL for system events (e.g., node startup). |
| `rx_id` | TEXT | ✓ | FK → `prescriptions_wip.rx_id`. NULL for non-Rx events. |
| `rule_id` | TEXT | ✓ | FK → `ppp_rules.rule_id`. NULL for non-rule events. |
| `node_id` | TEXT | ✗ | Which node generated this event: `'A'`, `'B'`, or `'C'`. |
| `event_data` | TEXT | ✓ | JSON blob with event-specific fields. PII-scrubbed before write. |
| `severity` | TEXT | ✓ | Event severity level. NULL for informational events with no severity. |
| `destination` | TEXT | ✓ | If the PII Scrubber ran, the target outbound channel. NULL for internal events. |

#### 4.3.1 Mandatory Event Types

The following `event_type` values must be logged by `PharmAlign_Orchestrator`:

| `event_type` | Trigger |
| :--- | :--- |
| `ppp_block` | PPP Rule Engine returns Block Result |
| `ppp_warning` | PPP Rule Engine returns Warning Result |
| `ppp_pass` | PPP Rule Engine returns Pass Result |
| `blocking_overlay_shown` | Blocking Overlay rendered over PMS |
| `blocking_overlay_dismissed` | Violation resolved; overlay dismissed |
| `emergency_bypass` | User activates Ctrl+Alt+F12 |
| `precision_anchor_shown` | Precision Anchor rendered on PMS field |
| `auto_fix_applied` | Ghost Auto-Fix Button dispatched Win32 macro |
| `auto_dismiss` | Action Card removed due to field correction detected |
| `deepseek_fallback` | UIA score below 0.72; DeepSeek Vision used |
| `extraction_manual_required` | DeepSeek fallback also failed; manual entry needed |
| `pii_scrub_pass` | PII Scrubber ran successfully |
| `pii_scrubber_failure` | PII Scrubber raised an exception |
| `emergency_bypass` | Ctrl+Alt+F12 activated |
| `node_startup` | PharmAlign_Orchestrator started on Node A |
| `node_shutdown` | PharmAlign_Orchestrator shut down cleanly |
| `rule_set_updated` | New signed rule package applied |
| `license_validated` | License key checked and accepted at startup |
| `license_violation` | Feature access denied due to license tier |
| `api_auth_failure` | Node B/C presented invalid or expired session token |

#### 4.3.2 Immutability Enforcement

The `PharmAlign_Orchestrator` service must:
1. Never issue `UPDATE audit_log` or `DELETE FROM audit_log` statements.
2. Log any attempt to do so as a `pii_scrubber_failure`-class event.

A SQLite trigger to enforce immutability will be added in schema migration V2 (Phase 4a — QA planning):

```sql
-- To be added in migration V2 (placeholder — not in V1 schema)
-- CREATE TRIGGER prevent_audit_modification
-- BEFORE UPDATE ON audit_log BEGIN
--     SELECT RAISE(ABORT, 'audit_log is immutable');
-- END;
```

---

### 4.4 `wip_state`

**Purpose:** Stores the live alert state for each active client session. One row per active client session (keyed by `session_id`). The System Tray Resident reads `alert_count` from this table via the REST API to determine the tray dot colour and tooltip text. When a Node B/C client disconnects cleanly, its row is removed.

```sql
CREATE TABLE wip_state (
    session_id      TEXT    NOT NULL PRIMARY KEY,
    hwnd            INTEGER,
    node_id         TEXT    NOT NULL
                        CHECK (node_id IN ('B', 'C')),
    user_id         TEXT    NOT NULL,
    active_rx_id    TEXT,
    pms_context     TEXT,
    alert_count     INTEGER NOT NULL DEFAULT 0
                        CHECK (alert_count >= 0),
    alerts_json     TEXT,
    degraded_mode   INTEGER NOT NULL DEFAULT 0
                        CHECK (degraded_mode IN (0, 1)),
    last_heartbeat  TEXT    NOT NULL
                        DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    created_at      TEXT    NOT NULL
                        DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at      TEXT    NOT NULL
                        DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
```

**Column Reference:**

| Column | Type | NULL | Description |
| :--- | :--- | :---: | :--- |
| `session_id` | TEXT | ✗ | UUID4 issued by Node A at client login. Matches the `Authorization` token scope. |
| `hwnd` | INTEGER | ✓ | Win32 HWND of the active PMS window on the client. NULL if PMS is not focused. |
| `node_id` | TEXT | ✗ | `'B'` or `'C'`. Node A does not have a wip_state row. |
| `user_id` | TEXT | ✗ | Staff badge ID of the logged-in user. |
| `active_rx_id` | TEXT | ✓ | FK → `prescriptions_wip.rx_id`. The prescription currently on-screen. NULL if idle. |
| `pms_context` | TEXT | ✓ | Current PMS window title / screen context as detected by `uiautomation`. |
| `alert_count` | INTEGER | ✗ | Number of unresolved Action Cards for this session. Drives tray dot state. |
| `alerts_json` | TEXT | ✓ | JSON array of active alert summaries: `[{rule_id, severity, field_name}, ...]`. |
| `degraded_mode` | INTEGER | ✗ | `1` if Node A is unreachable and client is operating in Degraded Mode. |
| `last_heartbeat` | TEXT | ✗ | Timestamp of last REST API health-check ping from this client. |
| `created_at` | TEXT | ✗ | Session creation time. |
| `updated_at` | TEXT | ✗ | Must be set to `NOW` on every UPDATE. |

**Alert Count Rules:** The `alert_count` must be updated atomically whenever `alerts_json` changes. A mismatch between `alert_count` and the length of the `alerts_json` array is a data integrity error.

---

### 4.5 `patient_history`

**Purpose:** A local medication history cache for each patient, populated from the PMS via the one-time and incremental sync process (TDD V1.9, Section 5.2). Used exclusively by the **File Hygiene (Clean-Up) Engine** (TDD V1.9, Module C) to detect duplicate therapy classes and flag potential drug replacements.

```sql
CREATE TABLE patient_history (
    history_id              TEXT    NOT NULL PRIMARY KEY,
    patient_id              TEXT    NOT NULL,
    drug_name               TEXT    NOT NULL,
    din                     TEXT,
    drug_class              TEXT,
    therapeutic_class       TEXT,
    fill_date               TEXT    NOT NULL,
    prescriber_id           TEXT,
    status                  TEXT    NOT NULL DEFAULT 'active'
                                CHECK (status IN ('active', 'inactive', 'discontinued')),
    discontinuation_reason  TEXT,
    pms_source_id           TEXT,
    imported_at             TEXT    NOT NULL
                                DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    last_synced_at          TEXT
);
```

**Column Reference:**

| Column | Type | NULL | Description |
| :--- | :--- | :---: | :--- |
| `history_id` | TEXT | ✗ | UUID4. Primary key. |
| `patient_id` | TEXT | ✗ | Internal PharmAlign patient reference. Matches `prescriptions_wip.patient_id`. |
| `drug_name` | TEXT | ✗ | Drug name as imported from PMS. |
| `din` | TEXT | ✓ | 8-digit DIN. NULL if PMS record predates DIN tracking. |
| `drug_class` | TEXT | ✓ | ATC Level 3 code (e.g., `C09A` = ACE Inhibitors). Used for therapeutic duplication checks. |
| `therapeutic_class` | TEXT | ✓ | Human-readable class name (e.g., `"ACE Inhibitor"`). |
| `fill_date` | TEXT | ✗ | ISO 8601 date of the last fill for this history record. |
| `prescriber_id` | TEXT | ✓ | CPSO number of the prescribing physician. |
| `status` | TEXT | ✗ | `active` / `inactive` / `discontinued`. Used by Clean-Up Engine to flag conflicts. |
| `discontinuation_reason` | TEXT | ✓ | Reason code if status is `discontinued`. Example: `"Allergy"`, `"Ineffective"`. |
| `pms_source_id` | TEXT | ✓ | The PMS's own internal Rx or record number. Used to de-duplicate during sync. |
| `imported_at` | TEXT | ✗ | When this row was first imported from the PMS. |
| `last_synced_at` | TEXT | ✓ | When this row was last updated during an incremental sync. NULL after initial import. |

---

### 4.6 `schema_migrations`

**Purpose:** Tracks which schema migrations have been applied to this database instance. Ensures that the `PharmAlign_Orchestrator` at startup can detect schema version and apply any pending migrations before opening connections.

```sql
CREATE TABLE schema_migrations (
    version         INTEGER NOT NULL PRIMARY KEY,
    description     TEXT    NOT NULL,
    applied_at      TEXT    NOT NULL
                        DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

-- Seed row for the initial schema:
INSERT INTO schema_migrations (version, description)
VALUES (1, 'Initial schema: prescriptions_wip, ppp_rules, audit_log, wip_state, patient_history');
```

---

## 5. Indexes

The following indexes must be created at database initialisation alongside the tables:

```sql
-- prescriptions_wip: filter by session and lifecycle status (primary query patterns)
CREATE INDEX idx_wip_session_id        ON prescriptions_wip (session_id);
CREATE INDEX idx_wip_lifecycle_status  ON prescriptions_wip (lifecycle_status);
CREATE INDEX idx_wip_patient_id        ON prescriptions_wip (patient_id);
CREATE INDEX idx_wip_payer_code        ON prescriptions_wip (payer_code);

-- ppp_rules: active rule lookup (called on every PPP evaluation)
CREATE INDEX idx_rules_is_active       ON ppp_rules (is_active);
CREATE INDEX idx_rules_severity        ON ppp_rules (severity);

-- audit_log: time-range queries for compliance export
CREATE INDEX idx_audit_timestamp       ON audit_log (timestamp);
CREATE INDEX idx_audit_event_type      ON audit_log (event_type);
CREATE INDEX idx_audit_session_user    ON audit_log (session_user);
CREATE INDEX idx_audit_rx_id           ON audit_log (rx_id);

-- wip_state: heartbeat expiry cleanup
CREATE INDEX idx_wip_state_heartbeat   ON wip_state (last_heartbeat);

-- patient_history: therapeutic duplication check (primary use case)
CREATE INDEX idx_history_patient_id    ON patient_history (patient_id);
CREATE INDEX idx_history_drug_class    ON patient_history (drug_class);
CREATE INDEX idx_history_status        ON patient_history (status);
```

---

## 6. Foreign Key Summary

SQLite3 enforces foreign keys only when `PRAGMA foreign_keys = ON;` is set. The `PharmAlign_Orchestrator` must apply this pragma at every new connection.

| Table | Column | References | On Behaviour |
| :--- | :--- | :--- | :--- |
| `prescriptions_wip` | `session_id` | `wip_state.session_id` | No cascade — wip rows persist after session ends for audit |
| `audit_log` | `session_id` | `wip_state.session_id` | No cascade — audit rows must never be deleted |
| `audit_log` | `rx_id` | `prescriptions_wip.rx_id` | No cascade — audit rows must never be deleted |
| `audit_log` | `rule_id` | `ppp_rules.rule_id` | No cascade — rules may be deactivated but not deleted |
| `wip_state` | `active_rx_id` | `prescriptions_wip.rx_id` | SET NULL — if WIP record deleted, session becomes rx-less |

**Note:** All referenced rows (`wip_state`, `prescriptions_wip`, `ppp_rules`) must be inserted **before** the rows that reference them.

---

## 7. Schema Versioning & Migration

The `schema_migrations` table (Section 4.6) tracks which versions have been applied. The `PharmAlign_Orchestrator` must execute the following startup check:

```python
# Pseudocode — startup schema check
current_version = db.query("SELECT MAX(version) FROM schema_migrations").scalar()
if current_version < EXPECTED_SCHEMA_VERSION:
    for migration in pending_migrations(from=current_version):
        migration.apply(db)
        db.execute("INSERT INTO schema_migrations (version, description) VALUES (?, ?)",
                   migration.version, migration.description)
```

**Upcoming migration slots** (for future document versions):

| Version | Description | Status |
| :---: | :--- | :--- |
| 1 | Initial schema (this document) | ✅ Current |
| 2 | Add `prevent_audit_modification` trigger to `audit_log` | Reserved — Phase 4a |
| 3 | Add `retry_queue` table for Degraded Mode audit event replay | Reserved — Phase 4a |

---

## 8. Entity-Relationship Diagram

The following Mermaid ERD diagram is the authoritative visual representation of the schema. VS Code and GitHub render Mermaid diagrams natively.

> **Note:** A formal SVG export of this diagram is planned for `images/diagrams/pharmalign-erd-v1.0.svg` in Phase 5b.

```mermaid
erDiagram
    PRESCRIPTIONS_WIP {
        TEXT rx_id PK
        TEXT session_id FK
        TEXT patient_id
        TEXT patient_first
        TEXT patient_last
        TEXT patient_dob
        TEXT patient_hcn
        TEXT drug_name
        TEXT din
        REAL quantity
        INTEGER days_supply
        TEXT sig
        INTEGER daw_code
        TEXT payer_code
        TEXT prescriber_name
        TEXT prescriber_id
        TEXT scan_image_path
        TEXT extraction_method
        TEXT extraction_status
        TEXT lifecycle_status
        TEXT ppp_evaluated_at
        TEXT ppp_result
        TEXT created_at
        TEXT updated_at
    }

    PPP_RULES {
        TEXT rule_id PK
        TEXT rule_name
        TEXT severity
        TEXT payer_codes
        TEXT logic_type
        TEXT logic_body
        TEXT alert_message
        TEXT system_action
        TEXT source_citation
        TEXT effective_date
        TEXT expiry_date
        INTEGER is_active
        TEXT rule_version
        TEXT created_at
    }

    AUDIT_LOG {
        TEXT log_id PK
        TEXT event_type
        TEXT timestamp
        TEXT session_user
        TEXT session_id FK
        TEXT rx_id FK
        TEXT rule_id FK
        TEXT node_id
        TEXT event_data
        TEXT severity
        TEXT destination
    }

    WIP_STATE {
        TEXT session_id PK
        INTEGER hwnd
        TEXT node_id
        TEXT user_id
        TEXT active_rx_id FK
        TEXT pms_context
        INTEGER alert_count
        TEXT alerts_json
        INTEGER degraded_mode
        TEXT last_heartbeat
        TEXT created_at
        TEXT updated_at
    }

    PATIENT_HISTORY {
        TEXT history_id PK
        TEXT patient_id
        TEXT drug_name
        TEXT din
        TEXT drug_class
        TEXT therapeutic_class
        TEXT fill_date
        TEXT prescriber_id
        TEXT status
        TEXT discontinuation_reason
        TEXT pms_source_id
        TEXT imported_at
        TEXT last_synced_at
    }

    SCHEMA_MIGRATIONS {
        INTEGER version PK
        TEXT description
        TEXT applied_at
    }

    WIP_STATE         ||--o{ PRESCRIPTIONS_WIP : "session_id"
    PRESCRIPTIONS_WIP ||--o{ AUDIT_LOG          : "rx_id"
    WIP_STATE         ||--o{ AUDIT_LOG          : "session_id"
    PPP_RULES         ||--o{ AUDIT_LOG          : "rule_id"
    WIP_STATE         }o--o| PRESCRIPTIONS_WIP  : "active_rx_id"
```

---

## 9. Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-04-08 | FC | Initial document. All 6 tables defined: `prescriptions_wip`, `ppp_rules`, `audit_log`, `wip_state`, `patient_history`, `schema_migrations`. Full column specs, constraints, CHECK constraints, index set, FK summary, migration framework, and Mermaid ERD. Phase 2b of the Roadmap. |
