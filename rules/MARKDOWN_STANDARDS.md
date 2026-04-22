# PharmAlign Documentation: Markdown Standards & Formatting Rules

**Version:** 1.0
**Status:** Active
**Confidentiality:** Internal Use Only
**Applies To:** All `.md` files in the `/pharmalign` documentation folder
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Core Principle

All PharmAlign `.md` documents must be written in **clean, standard Markdown** that renders correctly in VS Code, GitHub, and Obsidian without relying on workarounds, escape artefacts, or non-standard constructs. Documents should be authored directly in Markdown — not exported from Word or Google Docs without a cleanup pass.

---

## 2. Document Metadata Block

Every `.md` document **must** open with a standard metadata block before any other content. The format is fixed and must appear at the top of the file:

```markdown
# Document Title

**Version:** X.Y (optional subtitle)
**Status:** Draft | In Review | Approved for Development
**Confidentiality:** Internal Use Only | Restricted | Public
**Maintained By:** Full Name (INITIALS)

---
```

### Metadata Block Rules

- The `# Document Title` must be plain text — no bold, no escaped characters.
- Each metadata field uses `**Label:** Value` format on its own line.
- A bare `---` horizontal rule must immediately follow the metadata block to separate it from the body.
- **Do not** add extra blank lines between metadata fields.

### Correct Metadata Block

```markdown
# PharmAlign: Software Architecture Document (SAD)

**Version:** 1.3 (Local Edge Ingestion Update)
**Status:** Approved for Development
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---
```

### Incorrect Metadata Block

```markdown
# **PharmAlign: Software Architecture Document (SAD)**

**Version:** 1.3 (Local Edge Ingestion Update)

**Status:** Approved for Development

## ---
```

---

## 3. Heading Hierarchy

### 3.1 Rules

- Use **standard Markdown heading markers** (`#`, `##`, `###`, `####`) only.
- **Never wrap headings in bold** (`**`) or italic (`*`). The heading marker itself provides emphasis.
- **Never place a horizontal rule inside a heading** (e.g., `## ---` is strictly prohibited).
- Section numbers in headings must be **plain text** — no escaped periods (`1\.` is wrong; `1.` is correct).
- Maintain a strict nesting hierarchy — do not skip levels (e.g., do not jump from `##` directly to `####`).
- **Do not end a heading with trailing punctuation** — colons, periods, exclamation marks, and question marks are not permitted at the end of a heading (see Section 3.3 and MD026).
- **Do not reuse heading text** within the same document — every heading must be uniquely named (see MD024).

### 3.2 Correct Heading Format

```markdown
# 1. Introduction

## 1.1 Purpose

### 1.1.1 Background
```

### 3.3 Prohibited Heading Patterns

| ❌ Prohibited | Reason | ✅ Correct |
| :--- | :--- | :--- |
| `## **2. Architecture**` | Bold inside heading | `## 2. Architecture` |
| `### **3.1 Purpose**` | Bold inside heading | `### 3.1 Purpose` |
| `## ---` | HR marker inside heading tag | `---` (on its own line) |
| `**1\. Introduction**` | Escaped period + bold | `# 1. Introduction` |
| `### Rules:` | Trailing colon (MD026) | `### Formatting Rules` |
| `### Example:` | Trailing colon (MD026) | `### Format Example` |
| Two headings named `### Rules` | Duplicate heading (MD024) | Use unique names per section |

---

## 4. Section Separators (Horizontal Rules)

Use a **bare `---`** on its own line to create a horizontal rule between major sections. This is the only permitted separator format.

### Separator Rules

- `---` must be on its own line with a blank line **above and below** it.
- Never use `## ---`, `### ---`, or any variant that combines a heading marker with `---`.
- Never use `***`, `___`, or `===` as separators — `---` is the project standard.

### Correct Separator Usage

```markdown
## 3. Data View

Content here.

---

## 4. Security

Content here.
```

### Incorrect Separator Usage

```text
## ---

**4\. Security**
```

---

## 5. Escape Character Artefacts

Escape artefacts (`\`, `\+`, `\-\>`, `\+1`) are a common symptom of documents copy-pasted from **Google Docs** or **Microsoft Word** into Markdown. They must be removed before a document is committed.

### 5.1 Common Artefacts to Remove

| Artefact | Replace With |
| :---: | :--- |
| `\+1` | *(delete entirely — these are Google Docs comment indicators)* |
| `1\.` | `1.` (plain numbered list or heading) |
| `\-\>` | `→` or `->` depending on context |
| `\-\-\-` | `---` (standard horizontal rule) |
| `\*` | `*` (if inside a list or text where escaping is not needed) |
| `\\` | *(review individually — remove if not serving a deliberate purpose)* |

### 5.2 Pre-Commit Checklist for Imported Documents

Before committing any document that originated from Word or Google Docs, search for and remove the following:

- [ ] `\+1` — Google Docs comment artefact; delete all instances
- [ ] `\.` after digits in headings — replace `1\.` with `1.`
- [ ] `\-\>` — replace with `→` or plain `->`
- [ ] `\-\-\-` — replace with `---`
- [ ] `## ---` — replace with `---` on its own line and convert the bold text below it to a proper `##` heading
- [ ] Bold text acting as headings (`**Section Title**` on its own line) — replace with the appropriate `##` or `###` heading marker

---

## 6. Bold and Italic Usage

### Bold and Italic Rules

- Use `**bold**` to emphasise **key terms, labels, and proper names** when first introduced within running text.
- Use `*italic*` for titles of external documents, publications, or for light de-emphasis.
- Do **not** use bold as a substitute for a heading.
- Do **not** apply bold to an entire sentence or paragraph.
- Do **not** use bold inside heading markers (see Section 3).
- Do **not** use bold or italic as the sole content of a standalone paragraph line — this triggers MD036 and will be flagged as emphasis used instead of a heading. Use a plain text label or a proper heading instead.

### Bold and Italic Examples

```markdown
The system uses **SQLite3** in WAL mode for concurrent access.  ✅

**The system uses SQLite3 in WAL mode for concurrent access.**  ❌ (entire sentence bolded)

### **3.1 Data Layer**  ❌ (bold inside heading)

### 3.1 Data Layer  ✅

**Before (incorrect):**  ❌ (bold-only paragraph — MD036)

Before (incorrect):      ✅ (plain text label — no violation)
```

---

## 7. Inline Code Formatting

Use backtick `` ` `` inline code formatting for all of the following:

| Category | Example |
| :--- | :--- |
| File and folder names | `` `prescriptions_wip` ``, `` `PharmAlign.exe` `` |
| Table and column names | `` `wip_state` ``, `` `audit_log` `` |
| Code values and constants | `` `needs_review` ``, `` `ODB` `` |
| CLI commands and flags | `` `POST /api/generate` `` |
| Configuration keys | `` `Qt.WindowStaysOnTopHint` `` |
| Version strings in text | `` `TLS 1.3` ``, `` `Python 3.10+` `` |
| Technology names used as code | `` `pywin32` ``, `` `uiautomation` ``, `` `pynput` `` |

**Do not** use backticks for general technology brand names used in a non-code context (e.g., *SQLite*, *Ollama*, *DeepSeek* when mentioned as product names in prose).

### 7.1 Bare Angle Brackets

Bare `<` and `>` characters in prose are interpreted as HTML tags by most Markdown renderers. If not closed correctly, they will corrupt the rendering of everything that follows on the line.

- Wrap any measurement, comparison, or technical value containing `<` or `>` in a backtick code span.
- Do **not** write bare `<` or `>` in running prose.

| ❌ Prohibited | ✅ Correct |
| :--- | :--- |
| `within <200ms` | `` within `<200ms` `` |
| `response time >500ms` | `` response time `>500ms` `` |
| `version <3.10` | `` version `<3.10` `` |

### 7.2 Fenced Code Blocks

Every fenced code block **must** include a language specifier immediately after the opening triple backtick (MD040). This enables syntax highlighting and avoids linting violations.

Common language tags:

| Content | Language Tag |
| :--- | :--- |
| Markdown examples | ` ```markdown ` |
| Python code | ` ```python ` |
| Plain text, file paths, pseudocode | ` ```text ` |
| JSON | ` ```json ` |
| Bash / shell commands | ` ```bash ` |

| ❌ Prohibited | ✅ Correct |
| :--- | :--- |
| Opening ` ``` ` with no language | ` ```text ` or ` ```markdown ` etc. |

---

## 8. Lists

### 8.1 Unordered Lists

- Use `*` or `-` as the list marker — be consistent within a single document (pick one and do not mix).
- Indent nested list items by **2 spaces** (not 4, not a tab).
- Do not leave blank lines between items in a simple list; only use blank lines between items that contain multiple paragraphs.

### 8.2 Ordered Lists

- Use `1.`, `2.`, `3.` format — do not escape the period (`1\.` is wrong).
- For steps in a workflow, always use ordered lists so sequence is explicit.

### 8.3 Prohibited List Patterns

```markdown
* **Step 1:** Do this.  ✅ (bold label for a step item is acceptable)

* \+1               ❌ (artefact — delete)

1\. First item       ❌ (escaped period — use 1. instead)
```

---

## 9. Tables

### 9.1 Alignment Convention

| Column Type | Alignment |
| :--- | :--- |
| Labels, descriptions, prose | `:---` (left-align) |
| Short codes, tags, booleans | `:---:` (centre-align) |
| Numbers, versions, sizes | `---:` (right-align) |

### 9.2 Table Rules

- Every table must have a **header row** and a **separator row** (`| :--- | :--- |`).
- Column widths in the raw Markdown do not need to be padded to align — the renderer handles this.
- Do not use tables for content that would read more naturally as a bulleted list.
- **Never use a pipe character `|` inside a table cell** — even inside a backtick code span. The `|` is the table column delimiter and will break the table structure in most renderers. Use an em dash `—` as the separator instead.

### 9.3 Pipe Character in Table Cells

| ❌ Prohibited | ✅ Correct |
| :--- | :--- |
| `` `PharmAlign: Ready \| PMS Detected` `` | `` `PharmAlign: Ready — PMS Detected` `` |
| `Active \| Verified` in prose inside a cell | `Active — Verified` in prose inside a cell |

---

## 10. Real-World Correction Examples

The following before/after pairs illustrate how to fix the most common problems found in PharmAlign documents.

### Example A — Section heading with bold, escaped number, and `## ---` separator

Before (incorrect):

```text
## ---

**1\. Introduction**

### **1.1 Purpose**
```

After (correct):

```markdown
---

# 1. Introduction

## 1.1 Purpose
```

---

### Example B — Google Docs artefacts in list items

Before (incorrect):

```markdown
* **Automated Ingestion:** Digitizing paper/fax workflows using local AI models (Ollama/DeepSeek).
  \+1

* **Real-Time Compliance:** Enforcing deterministic PPP.
  \+1
```

After (correct):

```markdown
* **Automated Ingestion:** Digitizing paper/fax workflows using local AI models (Ollama/DeepSeek).
* **Real-Time Compliance:** Enforcing deterministic PPP.
```

---

### Example C — Arrow escape artefact in rule logic

Before (incorrect):

```markdown
IF Payer \== 'ODB' AND DAW\_Code \== 'None' \-\> ALERT.
```

After (correct):

```markdown
`IF Payer == 'ODB' AND DAW_Code == 'None' -> ALERT`
```

(Rule logic should always be in an inline code span or fenced code block.)

---

## 11. Summary Checklist

Use this before finalising or committing any `.md` document:

- [ ] Document opens with the standard metadata block (Section 2)
- [ ] All headings use plain `#` markers — no bold, no escaped numbers
- [ ] No heading ends with trailing punctuation such as `:`, `.`, `?`, `!` (Section 3.1 / MD026)
- [ ] All heading names are unique within the document (Section 3.1 / MD024)
- [ ] No `## ---` constructs anywhere in the document
- [ ] Section separators use bare `---` with blank lines above and below
- [ ] No `\+1`, `\.`, `\-\>`, or other escape artefacts in the text
- [ ] Inline code backticks used for all file names, table names, code values, and CLI commands
- [ ] All fenced code blocks specify a language (` ```markdown `, ` ```text `, etc.) (Section 7.2 / MD040)
- [ ] No bold-only or italic-only paragraph lines used as pseudo-labels (Section 6 / MD036)
- [ ] Bold used only for key terms and labels in running text, not as headings
- [ ] List markers are consistent within the document (`*` or `-`, not mixed)
- [ ] Ordered list items use `1.` not `1\.`
- [ ] Tables follow the alignment convention in Section 9
- [ ] No pipe `|` characters inside table cells — use `—` em dash instead (Section 9.2)
- [ ] No bare `<` or `>` characters in prose — wrap in backticks (Section 7.1)

---

-End of PharmAlign Markdown Standards v1.0-
