# PharmAlign Documentation: Image Referencing Rules & Conventions

**Version:** 1.0
**Status:** Active
**Confidentiality:** Internal Use Only
**Applies To:** All `.md` files in the `/pharmalign` documentation folder
**Maintained By:** Fulvio Ciano (FC)

---

## 1. Core Principle

Images **must never be embedded** directly inside a Markdown document. All images are stored in the designated `/images` directory and **referenced by path** from within the `.md` file. This keeps documents clean, portable, and version-control friendly.

---

## 2. Directory Structure

All images used across any PharmAlign `.md` document must be stored in the following directory:

```text
/pharmalign
│
├── images/
│   ├── architecture/
│   ├── ui/
│   └── diagrams/
│
├── PharmAlign Software Architecture Document (SAD) V1.3.md
├── PharmAlign Technical Design Document (TDD) V1.5.md
└── ... (other .md files)
```

### Subdirectory Conventions

| Subdirectory | Contents |
| :--- | :--- |
| `images/architecture/` | System architecture diagrams, infrastructure maps, node diagrams |
| `images/ui/` | UI mockups, wireframes, screen captures, component layouts |
| `images/diagrams/` | Flowcharts, sequence diagrams, ERDs, decision trees, rule engine maps |

> If no subdirectory clearly fits, place the image directly under `images/` with a descriptive filename.

---

## 3. File Naming Convention

Image filenames must be:

- **Lowercase** — no uppercase letters
- **Hyphen-separated** — no spaces, underscores, or camelCase
- **Descriptive** — the name should convey the image's content without needing to open it
- **Versioned if needed** — append `-v{n}` when an image is updated (e.g., `-v2`)

### File Naming Format

```text
{topic}-{description}[-v{n}].{ext}
```

### Naming Examples

| ✅ Correct | ❌ Incorrect |
| :--- | :--- |
| `architecture-node-overview.png` | `ArchDiagram.png` |
| `ui-command-center-layout.png` | `command center layout FINAL.png` |
| `diagrams-odb-billing-flow-v2.png` | `ODB Flow NEW2.PNG` |
| `ui-pharmacy-tech-entry-view.png` | `screen_shot_1.png` |

---

## 4. Referencing Images in Markdown

### Standard Syntax

Use standard Markdown image syntax with a **relative path** from the document's location to the image file:

```markdown
![Alt text](../images/subdirectory/filename.ext)
```

### Image Reference Rules

1. **Alt text is mandatory.** It must briefly describe the image for accessibility and fallback rendering. Do not leave it blank (`![](...)` is not permitted).
2. **Use relative paths only.** Do not use absolute paths (e.g., `C:\pharmalign\images\...`) or external URLs for internally produced images.
3. **Path must be lowercase** and match the actual filename exactly — paths are case-sensitive in many environments.
4. **Do not embed images as Base64** or any other inline data format.

### Image Reference Examples

```markdown
![System architecture overview showing all five processing nodes](../images/architecture/architecture-node-overview.png)

![Command Center UI layout with annotated action zones](../images/ui/ui-command-center-layout.png)

![ODB billing flow decision tree](../images/diagrams/diagrams-odb-billing-flow-v2.png)
```

---

## 5. Adding a Caption

Markdown does not natively support image captions. Use an italicised line directly beneath the image reference to serve as a caption:

```markdown
![ODB billing flow decision tree](../images/diagrams/diagrams-odb-billing-flow-v2.png)
*Figure 1: ODB Billing Flow — decision tree for adjudication routing (v2, updated 2026-03-15)*
```

### Caption Formatting

```text
*Figure {n}: {Brief description} — {optional detail or version note}*
```

> Figure numbers should be sequential per document section (e.g., Figure 1, Figure 2 within Section 3, then reset or continue — be consistent within the same document).

---

## 6. Supported File Formats

| Format | Extension | Use Case |
| :--- | :---: | :--- |
| PNG | `.png` | Screenshots, UI mockups, diagrams with transparency |
| JPEG | `.jpg` | Photographs, high-resolution renders without transparency |
| SVG | `.svg` | Vector diagrams, scalable architecture maps (preferred for diagrams) |
| GIF | `.gif` | Animated UI walkthroughs only — use sparingly |

> **Preferred format for diagrams:** `.svg` — it scales without quality loss and has a smaller file size than rasterised equivalents.

---

## 7. What Is Not Permitted

The following practices are **prohibited** in all PharmAlign `.md` documents:

| ❌ Prohibited Practice | Reason |
| :--- | :--- |
| Inline Base64 image data (`data:image/png;base64,...`) | Bloats file size, unreadable in source, not version-control friendly |
| Absolute file paths (`C:\users\...`) | Breaks portability across machines and environments |
| External image URLs from third-party hosts | Creates external dependency; images may disappear or change |
| Embedding screenshots directly from clipboard | These appear as Base64 blobs in some editors — save to file first |
| Images stored anywhere outside `/images/` | Breaks the naming and discovery convention |

---

## 8. Real-World Example

The following shows a correctly formatted image reference inside a PharmAlign `.md` document:

```markdown
### 5.1 System Architecture Overview

The PharmAlign backend is composed of five processing nodes arranged in a hub-and-spoke topology. Node A serves as the central orchestration point, communicating with Nodes B through E via a message queue.

![System architecture overview showing all five processing nodes and their communication paths](../images/architecture/architecture-node-overview.png)
*Figure 1: PharmAlign system architecture — five-node hub-and-spoke topology (SAD V1.3)*

> **[FC | 2026-04-01]** [NOTE] This diagram reflects the V1.3 architecture. Update required if Node F is approved in the next phase.
```

---

## 9. Checklist Before Committing an Image Reference

Before adding or updating an image reference in any `.md` document, confirm the following:

- [ ] Image file is saved under `/images/` in the correct subdirectory
- [ ] Filename is lowercase, hyphen-separated, and descriptive
- [ ] Alt text is present and meaningful
- [ ] Path in the Markdown reference is relative (not absolute)
- [ ] A caption (`*Figure n: ...*`) is included below the reference
- [ ] File format is appropriate for the content type (`.svg` preferred for diagrams)
- [ ] No Base64 data or external URLs are used

---

-End of PharmAlign Image Referencing Rules v1.0-
