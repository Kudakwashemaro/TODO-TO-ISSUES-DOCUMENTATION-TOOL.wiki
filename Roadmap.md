# Roadmap & Future Improvements

This document outlines the planned improvements and feature roadmap for the TODO-to-Issues Document Tool.

---

## Current State (v1.0)

The template currently supports:
- ✅ Title-based anchoring with `TODO(TITLE: ...)` and `TODO(REF: ...)`
- ✅ Rich metadata: `PRIORITY`, `TYPE`, `EFFORT`, `EPIC`, `ASSIGNEE`
- ✅ Automatic label creation
- ✅ Cross-file reference tracking
- ✅ Auto-close issues when TODOs are removed
- ✅ Duplicate detection with fuzzy matching
- ✅ Configurable via `.github/todo-config.yml`
- ✅ Dry-run mode for local testing

---

## Proposed Improvements

### Phase 1: Enhanced Parsing (v1.1)

| Feature | Description | Priority |
|---------|-------------|----------|
| **Multi-line TODO support** | Parse TODOs that span multiple lines for longer descriptions | High |
| **Language-agnostic comment styles** | Support `//`, `/* */`, `--`, `<!-- -->` in addition to `#` | High |
| **Inline code block detection** | Extract surrounding code context (±3 lines) for better issue details | Medium |
| **Custom regex patterns** | Allow users to define their own TODO patterns in config | Low |

---

### Phase 2: Advanced Issue Management (v1.2)

| Feature | Description | Priority |
|---------|-------------|----------|
| **Due Date support** | `DUE: YYYY-MM-DD` metadata field → Issue milestones | High |
| **GitHub Projects integration** | Automatically add issues to a specified GitHub Project board | High |
| **Parent/Child issue linking** | Create hierarchical issue structures with `PARENT:` metadata | Medium |
| **Re-open closed issues** | If a TODO reappears after being removed, re-open the closed issue | Medium |
| **Stale TODO detection** | Flag TODOs that have existed for > N days without progress | Low |

---

### Phase 3: Notifications & Reporting (v1.3)

| Feature | Description | Priority |
|---------|-------------|----------|
| **Slack/Discord notifications** | Post summary to a webhook after each workflow run | High |
| **Weekly TODO digest** | Scheduled workflow that sends a report of open TODOs | Medium |
| **Metrics dashboard** | Track TODO age, density (per file/module), and resolution time | Medium |
| **PR comment summary** | Add a comment to PRs summarizing new/resolved TODOs | Low |

---

### Phase 4: Developer Experience (v1.4)

| Feature | Description | Priority |
|---------|-------------|----------|
| **VSCode extension** | Highlight recognized TODOs, show linked issue, quick-add metadata | High |
| **CLI tool** | Standalone `todo-issues` CLI for local scanning and reporting | Medium |
| **Pre-commit hook** | Validate TODO format before committing | Medium |
| **GitHub Action Marketplace** | Publish as a reusable action (in addition to template) | Low |

---

## Roadmap Timeline (Suggested)

```mermaid
gantt
    title TODO-to-Issues Roadmap
    dateFormat  YYYY-MM
    section Phase 1
    Multi-line TODOs           :2024-02, 1M
    Language-agnostic comments :2024-02, 1M
    section Phase 2
    Due Date support           :2024-03, 1M
    GitHub Projects integration:2024-04, 1M
    section Phase 3
    Slack notifications        :2024-05, 1M
    Weekly digest              :2024-05, 1M
    section Phase 4
    VSCode extension           :2024-07, 2M
```

---

## Contributing to the Roadmap

We welcome community input! If you have ideas for improvements:

1. **Open an Issue** with the `enhancement` label
2. **Start a Discussion** in the repository
3. **Submit a PR** implementing a roadmap item

Use the label `roadmap` to tag issues related to this document.

---

## Changelog

### v1.0.0 (Initial Release)
- Core functionality: Title-based anchoring, metadata, auto-close, duplicate detection
- Unit tests and CI workflow
- Example files and documentation
