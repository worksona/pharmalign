# PharmAlign UI Design Master

**Version:** 2.1 (Unified: System Tray, Command Center, Precision Anchors & Blocking Overlay)
**Status:** Draft
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)
**Supersedes:** `PharmAlign UI Design_ Anchors & Alerts.md` (V1.0, Deprecated), `PharmAlign UI Design_ System Tray & Command Center.md` (V1.0, Deprecated)

---

## 1. Design Philosophy

PharmAlign operates as a **silent partner** to the legacy Pharmacy Management System (PMS). In a busy pharmacy environment, persistent UI chrome creates cognitive overload. PharmAlign's interface is therefore governed by two principles:

1. **Silence by Default:** The system monitors in the background and does not present any visual interface unless triggered by a pending alert or user invocation.
2. **Precision on Demand:** When the system does present itself — whether via a queued alert notification, an on-demand panel, or a blocking overlay — the information displayed is specific, actionable, and requires minimum reading time.

The interface has four layered components, each activated at the appropriate severity level:

| Component | Activation | Severity Handled |
| :--- | :--- | :--- |
| **A. System Tray Resident** | Always present | Status indicator for all states |
| **B. Command Center** | On-demand or auto (medium) | Low and medium severity alerts |
| **C. Precision Anchors** | On-demand hover or auto (blocking) | All severity levels (laser pointer + blocker) |
| **D. Blocking Overlay** | Automatic only | Critical (high severity) violations only |

---

## 2. Component A: System Tray Resident (The "Heartbeat")

The System Tray icon is the permanent lifecycle anchor for the PharmAlign application. It is managed by `watchdog.exe` as defined in SAD V1.3, Section 8.1.

### 2.1 Visual States

The tray icon uses a minimalist, monochrome PharmAlign logo with a dynamic coloured status dot. The dot colour and tooltip text update in real time based on system condition.

| State | Dot Colour | Tooltip Text | System Condition |
| :--- | :---: | :--- | :--- |
| **Active — Clear** | 🟢 Green | `PharmAlign: Ready — No Alerts` | Normal operation; PMS detected; zero pending alerts |
| **Active — Alerts Pending** | 🟠 Orange | `PharmAlign: {n} Pending Alerts — Click to Review` | PMS detected; 1 or more low/medium severity alerts queued in `wip_state` |
| **Standby** | 🟡 Yellow | `PharmAlign: Ready — Searching for PMS...` | Running, but no PMS window detected yet |
| **Error** | 🔴 Red | `PharmAlign: Critical Error` | Database lock, local AI server timeout, or Watchdog failure |

> 📐 **Diagram:** [`images/ui/ui-system-tray-states.svg`](images/ui/ui-system-tray-states.svg) — All four tray icon states with dot colours, tooltip text, and badge behaviour shown side-by-side.

**Alert Count (Orange State):**
- The `{n}` value in the orange tooltip is read live from the `wip_state` table.
- It reflects the count of unresolved low/medium severity alerts for the currently active session.
- The count updates automatically each time the **PMS Observer Engine** detects a state change — no manual refresh required.
- A high-severity (blocking) alert bypasses the orange state entirely. It triggers the **Blocking Overlay** (Component D) and the **Command Center** auto-opens. The tray dot transitions to Red for the duration of the block.

### 2.2 Interaction Model

* **Single left-click:** Triggers the slide-in animation of the **Command Center** (Component B).
* **Hover:** Displays the current telemetry tooltip with live alert count (orange state) or status message.
* **Right-click:** Opens a standard Windows context menu for quick actions without launching the full Command Center:
  * 💬 *PharmAlign Chatbot* (RAG-based policy lookup)
  * 📊 *Generate Reports* (Audit logs, labour savings)
  * ⚙️ *Settings*
  * 🔄 *Refresh PMS Observer* (Manual UIA re-hook)
  * ❌ *Exit / Release Hooks*

---

## 3. Component B: Command Center (On-Demand Dashboard)

The Command Center is the primary interactive interface of PharmAlign. It replaces the persistent sidebar model. Rather than occupying screen real estate at all times, it slides into view on the right-hand side of the screen only when invoked.

### 3.1 Opening Triggers

The Command Center opens via two paths:

1. **User Invocation:** Single left-click on the System Tray icon.
2. **Automatic Trigger:** A medium or high-severity rule violation causes the Command Center to slide open automatically, bringing the Alert Hub into focus.

### 3.2 Aesthetic Specifications

* **Material:** Frosted glass effect (Acrylic/Mica simulation via PySide6 `Qt.WA_TranslucentBackground` with blur effects).
* **Geometry:** Rounded corners (12px radius), soft drop shadow (`QGraphicsDropShadowEffect`) to create visual separation from the dense PMS interface beneath it.
* **Typography:** Modern sans-serif (Inter or Segoe UI). Heavy weights for headers; muted, high-contrast grays for body text.
* **Animation:** Slides in from the right (300ms ease-out). Dismissed by clicking anywhere outside the panel or pressing Escape.

### 3.3 Structural Layout

The Command Center is divided into three zones:

#### Zone 1: Vertical Navigation Rail (Left Rail)

A thin, icon-only rail for switching the main content view:

* 🔔 **Alert Hub** (Default view when opened)
* 💬 **Clinical Chatbot**
* 📈 **Productivity and Reporting**

#### Zone 2: Alert Hub (Main Canvas)

This is the "inbox" of all pending Pharmacy Process Policy (PPP) violations. It is the direct functional successor to the Action Panel described in the deprecated `Anchors & Alerts` document.

* **Header:** "Active Alerts (n)" — count drawn live from `wip_state`.
* **SLA Countdown Timer:** If a prescription has an SLA attached, a countdown timer is displayed in the header.
* **Alert Card List:** A vertically scrollable list of Action Cards, sorted by severity (Critical → Warning → Informational).
* **Auto-Dismiss:** When the PMS Observer Engine detects that the user has manually corrected a field, the corresponding Alert Card animates out of the list and the counter decrements. No click required.

#### Zone 3: Action Card Detail (Card UI)

Each Alert Card in the Alert Hub is designed for minimum reading time and maximum actionability:

* **Severity Indicator:** Coloured left border — Red (Critical), Orange (Warning).
* **Icon:** High-quality icon indicating the violation type (e.g., clock for duration mismatch, document for missing SIG, shield for DAW code issue).
* **Short Title:** e.g., "QUANTITY MISMATCH" or "MISSING DAW CODE."
* **Data Pairing:** Displays the conflict explicitly (e.g., "Calculated: 45 days | Entered: 100").
* **Instructional Text:** Clear, non-technical explanation of the issue.
* **Ghost Auto-Fix Button:** Transparent button with a coloured border. Turns solid on hover. Clicking it dispatches a Win32 macro to correct the PMS field automatically.
* **Index Number:** Matches the Precision Anchor ID displayed on the corresponding PMS field.

> 📐 **Diagram:** [`images/ui/ui-command-center-layout.svg`](images/ui/ui-command-center-layout.svg) — Full 3-zone Command Center wireframe: Nav Rail (Zone 1), Alert Hub header with SLA timer (Zone 2), and two live Action Cards — Critical and Warning (Zone 3).

### 3.4 Alert Card States

| Element | Active (In-Focus PMS Window) | Inactive (Background PMS Window) |
| :--- | :--- | :--- |
| **Background** | Pure White (`#FFFFFF`) | Soft Gray (`#F1F5F9`) |
| **Border** | 2px Solid (Red or Orange) | 1px Dotted (`#CBD5E1`) |
| **Opacity** | 100% | 60% (Ghosted) |
| **Auto-Fix Button** | Blue (`#2563EB`) — Enabled | Gray (`#94A3B8`) — Disabled |

---

> 📐 **Diagram:** [`images/ui/ui-action-card-anatomy.svg`](images/ui/ui-action-card-anatomy.svg) — Annotated side-by-side of an Action Card in Active and Inactive (60% ghosted) states with a full state comparison table.

---

## 4. Component C: Precision Anchors (The Visual Link)

Precision Anchors are the spatial bridge between an Action Card in the Command Center and the specific field in the PMS that requires attention. They appear directly on the PMS interface, overlaid using PySide6 with the `Qt.WindowTransparentForInput` flag so they do not intercept user clicks.

### 4.1 Visual Specification

* **Shape:** 24px diameter circle.
* **Positioning:** Attached to the **Top-Right (TR)** exterior corner of the target input field or button in the PMS window.
* **Colour Palette:**
  * 🔴 **Critical (Blocker):** `#FF0000` — Audit risk, clinical danger. Triggers blocking behaviour (see Component D).
  * 🟠 **Warning (Non-Blocker):** `#FF8C00` — Billing optimisation, clinical note suggested.
* **Typography:** White, 12pt Bold Sans-Serif, centred. Displays the Alert Card index number.
* **Transparency:** Rendered using `Qt.WindowTransparentForInput` so the pharmacist can click through the anchor to interact with the PMS field beneath.

### 4.2 Anchor Display Modes

Precision Anchors operate in two distinct modes depending on context:

**Mode 1: Hover (Laser Pointer)**
- Triggered when the user hovers over an Action Card in the Command Center.
- A pulsing, glowing ring briefly appears on the corresponding PMS field for 1.5 seconds.
- Purpose: to immediately direct the pharmacist's eye to the exact problem location without permanent visual clutter.
- The anchor fades out automatically when the hover interaction ends.

**Mode 2: Persistent (Focus-Aware)**
- Active when the Command Center detects that the PMS window associated with the alert is in the foreground.
- The anchor remains visible (solid, no pulse) as long as the violation is unresolved and the PMS window is focused.
- When the PMS window loses focus, the anchor is hidden (opacity 0%).
- When the violation is resolved, the anchor fades out (0.3s ease-out).

> 📐 **Diagram:** [`images/ui/ui-precision-anchor-modes.svg`](images/ui/ui-precision-anchor-modes.svg) — Mode 1 (Hover: 1.5s pulsing glow ring) vs Mode 2 (Persistent: solid 24px circles on live Propel Rx fields), with anchor colour and behaviour specs.

### 4.3 Focus-Aware Logic

When the **PMS Observer Engine** detects a change in the foreground window via `uiautomation`:

1. **Identify:** Determine which window handle (`HWND`) is currently in the foreground.
2. **Query:** Check `wip_state` for alerts associated with the current `HWND`.
3. **Render:**
   * Anchors for the current `HWND` are set to visible (Persistent Mode).
   * Action Cards in the Command Center associated with the current `HWND` are set to State: Active.
   * All other anchors and cards are set to State: Inactive (ghosted or hidden).

---

## 5. Component D: Blocking Overlay (The "Hard Stop")

The Blocking Overlay is a separate, higher-urgency intervention reserved exclusively for **Critical (Red) severity rule violations**. It activates automatically — it cannot be user-invoked.

### 5.1 Activation

A Critical violation is detected by the **PPP Rule Engine** (Layer 2, per SAD V1.3 Section 3.2). The Rule Engine signals the **Input Listener**, which:

1. **Intercepts the Submit keystroke** (e.g., Enter, F-key) at the OS level via `pynput`. The keystroke is consumed — the user cannot proceed.
2. **Triggers the Blocking Overlay** via the Overlay Manager.
3. **Auto-opens the Command Center** if it is not already open, with the violating Alert Card scrolled into view.

### 5.2 Visual Specification

* **Appearance:** A semi-transparent red overlay (`rgba(255, 0, 0, 0.15)`) rendered TopMost over the entire PMS input area — not just the field.
* **Modal Error Banner:** A solid Red banner at the top of the PMS window displaying the specific PPP violation message (e.g., "Missing Documentation for Limited Use Code. Transaction blocked.").
* **Critical Anchor:** The Precision Anchor on the offending field pulses continuously at full opacity until the violation is cleared.

> 📐 **Diagram:** [`images/ui/ui-blocking-overlay.svg`](images/ui/ui-blocking-overlay.svg) — Full blocking state scene: red wash over McKesson Propel Rx entry screen, solid red modal banner, pulsing critical anchor on the DAW field, Command Center auto-open with bypass option.

### 5.3 Resolution

The Blocking Overlay remains active until:

1. The user corrects the PMS data to satisfy the Rule Engine condition.
2. The PMS Observer Engine detects the correction (within `<200ms`).
3. The Rule Engine re-validates and issues a Pass result.
4. The overlay fades out, the anchor fades out, and the Input Listener re-enables the Submit keystroke.

### 5.4 Emergency Bypass

If the overlay must be dismissed immediately (e.g., system malfunction or urgent dispensing need):

* **Global Hotkey:** `Ctrl + Alt + F12` — registered at OS level.
* **Effect:** Instantly terminates the PySide6 overlay process, releases all input hooks, and returns full control to the PMS.
* **Audit Log:** Every bypass event is written to the `audit_log` table with a timestamp, session user, and the rule that was bypassed. A bypass does not clear the alert — the Action Card remains in the Command Center.

---

## 6. Interaction Workflows

### 6.1 Passive Monitoring (No Violations)

1. PharmAlign runs silently. System Tray icon shows 🟢 Green.
2. PMS Observer Engine polls the active window continuously.
3. No anchors, no Command Center, no overlays visible.

### 6.2 Low or Medium Severity Alert

1. PMS Observer Engine detects a non-critical rule violation.
2. PPP Rule Engine issues a Warning result.
3. Alert Card is added to the Command Center Alert Hub.
4. System Tray dot transitions to 🟠 Orange. Tooltip updates: `"PharmAlign: 1 Pending Alert — Click to Review"`.
5. User clicks tray icon → Command Center slides in.
6. User hovers over the Alert Card → Precision Anchor (Laser Pointer Mode) briefly highlights the PMS field.
7. User clicks **[Auto-Fix]** → Win32 macro corrects the field → Observer detects the fix → Alert Card animates out → dot returns to 🟢 Green if no remaining alerts.

### 6.3 Critical (Blocking) Violation

1. PMS Observer Engine detects a critical rule violation.
2. PPP Rule Engine issues a Block result.
3. Input Listener consumes the Submit keystroke.
4. Blocking Overlay activates over the PMS window.
5. Command Center auto-opens with the violating Alert Card at the top.
6. Critical Precision Anchor pulses on the offending field.
7. System Tray dot transitions to 🔴 Red.
8. User corrects the issue → Observer detects fix → Rule Engine re-validates → Pass issued → Overlay fades, Anchor fades, Submit keystrokes re-enabled.

### 6.4 Auto-Dismiss (User Corrects Manually)

If the pharmacist manually types the correction directly into the PMS without clicking Auto-Fix:

1. PMS Observer Engine detects the field change within `<200ms`.
2. The Rule Engine re-evaluates the rule.
3. On Pass: the Action Card smoothly animates out (0.3s fade). The Alert Hub counter decrements.
4. If no remaining alerts: Command Center collapses (if auto-opened). Tray dot returns to 🟢 Green.

> 📐 **Diagram:** [`images/diagrams/diagrams-ui-interaction-workflow.svg`](images/diagrams/diagrams-ui-interaction-workflow.svg) — All four interaction paths (Passive, Low/Medium Alert, Critical Block, Auto-Dismiss) as a side-by-side flowchart from system event to resolution.

---

## 7. Diagram Index

All diagrams supporting this document are stored in the `images/` directory and follow the naming convention defined in `rules/IMAGE_RULES.md`. All files are SVG format unless otherwise noted.

| Diagram | File | Section | Format |
| :--- | :--- | :---: | :---: |
| System Tray — All Four Visual States | [`images/ui/ui-system-tray-states.svg`](images/ui/ui-system-tray-states.svg) | 2.1 | SVG |
| Command Center — 3-Zone Layout Wireframe | [`images/ui/ui-command-center-layout.svg`](images/ui/ui-command-center-layout.svg) | 3.3 | SVG |
| Action Card Anatomy — Active vs Inactive | [`images/ui/ui-action-card-anatomy.svg`](images/ui/ui-action-card-anatomy.svg) | 3.4 | SVG |
| Precision Anchors — Hover vs Persistent Modes | [`images/ui/ui-precision-anchor-modes.svg`](images/ui/ui-precision-anchor-modes.svg) | 4.2 | SVG |
| Blocking Overlay — Critical Violation Scene | [`images/ui/ui-blocking-overlay.svg`](images/ui/ui-blocking-overlay.svg) | 5.2 | SVG |
| Interaction Workflow — All Four Paths | [`images/diagrams/diagrams-ui-interaction-workflow.svg`](images/diagrams/diagrams-ui-interaction-workflow.svg) | 6 | SVG |
| Old UI Design Reference (Anchors & Alerts) | [`images/ui/ui-anchor-alert-sample-reference.png`](images/ui/ui-anchor-alert-sample-reference.png) | — | PNG (ref only) |
| Old UI Design Reference (Command Center) | [`images/ui/ui-command-center-reference.png`](images/ui/ui-command-center-reference.png) | — | PNG (ref only) |

---

## 8. Technical Alignment

| Requirement | Implementation |
| :--- | :--- |
| GUI Framework | PySide6 (Qt for Python) — LGPL compliant |
| Overlay rendering | `Qt.WindowStaysOnTopHint`, `Qt.WindowTransparentForInput`, `Qt.WA_TranslucentBackground` |
| Frosted glass effect | `QGraphicsBlurEffect` with `Qt.WA_TranslucentBackground` |
| Drop shadow | `QGraphicsDropShadowEffect` |
| Input interception | `pynput` (keyboard hooks) |
| PMS field detection | `pywin32`, `uiautomation` |
| Alert data source | `wip_state` table in local SQLite3 database (Node A) |
| Audit trail | All overlay activations, anchor events, and bypass actions logged to `audit_log` |
| Kill switch | `Ctrl + Alt + F12` — OS-level registration, terminates PySide6 process (SAD V1.3, Section 8.1) |
| Data sovereignty | All rendering data sourced from local Nuitka binary and encrypted SQLite DB — no cloud calls |

---

## 9. Document Change Log

| Version | Date | Author | Change Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-04-08 | FC | Initial unified master document. Consolidates `Anchors & Alerts` V1.0 and `System Tray & Command Center` V1.0. Persistent sidebar replaced by Command Center Alert Hub. Tray icon orange state updated to display dynamic alert count on hover. Four-component architecture formalised. Both source documents deprecated. |
| 2.1 | 2026-04-08 | FC | Six SVG diagrams added to `images/ui/` and `images/diagrams/`. Inline diagram callouts added to Sections 2.1, 3.3, 3.4, 4.2, 5.2, and 6.4. New Section 7 (Diagram Index) added. Old design reference PNGs moved to `images/ui/` with reference-only labels. Section 8 (Technical Alignment) and Section 9 (Change Log) renumbered accordingly. |
