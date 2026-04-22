# PharmAlign Documentation: Commenting Rules & Conventions

**Version:** 1.0
**Status:** Active
**Confidentiality:** Internal Use Only
**Applies To:** All `.md` files in the `/pharmalign` documentation folder
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Approved Commentator Roster

Only the following individuals are authorized to leave tagged comments in PharmAlign documentation files.

| Full Name | Role | Comment Tag |
| :--- | :--- | :---: |
| Fulvio Ciano | Project Manager & Architect | `FC` |
| Jason Buerfeind | Subject Matter Expert & Product Owner | `JBu` |
| David Olsson | Senior Developer & AI Specialist | `DO` |
| Jen Boger | Product Specialist | `JBo` |

> **Note:** No other initials or tag formats should be used. If a new team member joins, this roster must be updated before they begin commenting.

---

## 2. Comment Tag Format

All comments must follow this exact format:

```text
> **[INITIALS | YYYY-MM-DD]** Your comment text here.
```

### Formatting Rules

- The `>` blockquote character makes the comment visually distinct from document content in all Markdown renderers (VS Code, GitHub, Obsidian, etc.).
- **Initials** must match the approved roster exactly (case-sensitive: `FC`, `JBu`, `DO`, `JBo`).
- **Date** must use ISO 8601 format: `YYYY-MM-DD` (e.g., `2026-04-01`).
- Comment text follows on the same line after the closing `**`.

### Format Example

```markdown
> **[FC | 2026-04-01]** This section needs to be reconciled with the TDD v1.5 before the next review cycle.
```

---

## 3. Comment Placement

Comments must be placed on the line(s) **immediately below** the content they reference — whether that is a heading, paragraph, list item, or table row. Leave a blank line after the comment block before the next document content begins.

### Placement Example

```markdown
### 3.2 Role-Based Access Control (RBAC)

The Python application renders distinct "Views" based on the logged-in user persona.

> **[JBo | 2026-04-01]** [QUESTION] Should we also define a "Read-Only" view for external auditors?

* **Pharmacy Technician View (The "Entry Engine"):**
```

---

## 4. Threaded Replies

When responding to an existing comment, use an additional level of blockquote `>>` to create a reply thread. Each reply must still include its own tag and date.

```markdown
> **[FC | 2026-04-01]** The GPU requirement for Node A should be explicitly stated here.

>> **[DO | 2026-04-02]** Agreed. I've updated SAD Section 5.1 to include NVIDIA GTX 1660+. Consider this resolved.

>>> **[FC | 2026-04-03]** Confirmed. Marking resolved. ✅
```

---

## 5. Optional Scope Tags

To help categorize comments at a glance, you may prefix your comment text with one of the following optional scope keywords in brackets:

| Tag | Meaning |
| :---: | :--- |
| `[QUESTION]` | A question requiring a response or decision |
| `[ACTION]` | A task that needs to be completed by someone |
| `[CONCERN]` | A risk, inconsistency, or issue flagged for discussion |
| `[RESOLVED]` | The comment thread has been closed (see Section 6) |
| `[NOTE]` | A general informational observation |

### Scope Tag Example

```markdown
> **[JBu | 2026-04-01]** [CONCERN] The ODB billing codes referenced in Section 4.1 may be outdated — the 2026 manual was released last month.

> **[JBo | 2026-04-01]** [ACTION] FC — can you verify the current ODB manual version before the next draft?
```

---

## 6. Marking a Comment as Resolved

When a comment or thread has been fully addressed, the **original commenter** (or the project manager) should mark it resolved by:

1. Adding `✅` at the end of the final reply.
2. Optionally, wrapping the entire original comment in `~~strikethrough~~` to visually suppress it in rendered Markdown.

### Resolved Example with Strikethrough

```markdown
> ~~**[FC | 2026-04-01]** [CONCERN] SAD version number in filename does not match the header version.~~
>> ~~**[DO | 2026-04-02]** Fixed. Header updated to V1.2 to match filename.~~ ✅
```

### Resolved Example Simple

```markdown
> **[FC | 2026-04-01]** SAD version number does not match header.
>> **[DO | 2026-04-02]** Fixed. ✅
```

---

## 7. General Rules & Etiquette

1. **Do not edit another person's comment.** If you disagree or have a follow-up, add a reply below using `>>`.
2. **Do not delete comments.** Archive them using strikethrough when resolved (see Section 6) so there is a traceable history of decisions.
3. **One topic per comment block.** If you have two separate observations about the same section, post two separate blockquote comments.
4. **Be concise.** Comments should be action-oriented or specific. Avoid vague comments like `> **[FC | 2026-04-01]** This needs work.`
5. **Use today's date.** Always use the actual current date in `YYYY-MM-DD` format — do not back-date or forward-date comments.

---

## 8. Real-World Example

The following shows how a commented section of `findings.md` might look in practice:

```markdown
### 1.3 UI Design Strategy: Sidebar vs. Command Center

* **Status:** Pending clarification.
* **Recommendation:** Clarify if the Command Center has superseded the Sidebar. The documentation should be merged or the older design (Sidebar) should be deprecated.

> **[JBo | 2026-04-01]** [QUESTION] Is the Sidebar document still being actively referenced by any team members, or can we formally deprecate it?

>> **[JBu | 2026-04-02]** [ACTION] The Command Center design supersedes the Sidebar. I'll update the UI Design doc to mark the Sidebar as deprecated. Assigning to DO for the SAD reference update.

>>> **[DO | 2026-04-03]** SAD Section 3.4 updated. Sidebar reference removed. ✅
```

---

-End of PharmAlign Commenting Rules v1.0-
