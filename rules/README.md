# PharmAlign Documentation Rules

**Version:** 1.0
**Status:** Active
**Confidentiality:** Internal Use Only
**Maintained By:** Fulvio Ciano (FC)

---

This folder contains the authoring and contribution standards for all `.md` files in the `/pharmalign` documentation suite. All team members must read and follow these rules before creating or editing any document.

---

## Rules Index

| File | Purpose |
| :--- | :--- |
| [`COMMENTING_RULES.md`](COMMENTING_RULES.md) | How to leave tagged comments, reply threads, scope labels, and mark items resolved within any `.md` document |
| [`IMAGE_RULES.md`](IMAGE_RULES.md) | How to store, name, and reference images so they are never embedded in documents but stored in `/images` and linked by relative path |
| [`MARKDOWN_STANDARDS.md`](MARKDOWN_STANDARDS.md) | Markdown formatting rules covering heading hierarchy, metadata blocks, section separators, escape artefact removal, bold/italic usage, inline code, lists, and tables |

---

## Quick Reference

### Adding a Comment

```markdown
> **[FC | 2026-04-01]** [ACTION] Your comment text here.
```

See [`COMMENTING_RULES.md`](COMMENTING_RULES.md) for the full roster, reply thread format, and resolution conventions.

### Adding an Image

```markdown
![Descriptive alt text](../images/subdirectory/filename.png)
*Figure 1: Caption text — optional detail*
```

See [`IMAGE_RULES.md`](IMAGE_RULES.md) for naming conventions, subdirectory structure, supported formats, and the pre-commit checklist.

### Markdown Formatting Quick Rules

```markdown
# Document Title              ← plain text, no bold
## 2. Section Name            ← no bold, no escaped numbers
---                           ← bare separator, alone on its own line
`table_name`, `file.exe`      ← inline code for all code values
```

See [`MARKDOWN_STANDARDS.md`](MARKDOWN_STANDARDS.md) for all rules, prohibited patterns, and correction examples.

---

-Maintained by Fulvio Ciano (FC) — update this index if new rules files are added.-
