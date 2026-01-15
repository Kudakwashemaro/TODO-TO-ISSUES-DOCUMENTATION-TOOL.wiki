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

## Roadmap Timeline

> **Note**: This timeline assumes ~1 hour of development per week.

```mermaid
gantt
    title TODO-to-Issues Roadmap 2026
    dateFormat YYYY-MM-DD
    
    section Phase 1 - Enhanced Parsing
    Multi-line TODO support           :p1a, 2026-01-20, 4w
    Language-agnostic comments        :p1b, after p1a, 6w
    Inline code block detection       :p1c, after p1b, 3w
    
    section Phase 2 - Issue Management  
    Due Date support                  :p2a, after p1c, 4w
    GitHub Projects integration       :p2b, after p2a, 6w
    Parent/Child issue linking        :p2c, after p2b, 4w
    Re-open closed issues             :p2d, after p2c, 2w
    
    section Phase 3 - Notifications
    Slack/Discord notifications       :p3a, after p2d, 4w
    Weekly TODO digest                :p3b, after p3a, 3w
    PR comment summary                :p3c, after p3b, 3w
    
    section Phase 4 - Developer Experience
    Pre-commit hook                   :p4a, after p3c, 3w
    CLI tool                          :p4b, after p4a, 6w
    GitHub Action Marketplace         :p4c, after p4b, 3w
```

### Estimated Timeline Summary

| Phase | Features | Start | End | Hours |
|-------|----------|-------|-----|-------|
| **Phase 1** | Enhanced Parsing | Jan 2026 | Apr 2026 | ~13 hrs |
| **Phase 2** | Issue Management | Apr 2026 | Jul 2026 | ~16 hrs |
| **Phase 3** | Notifications | Aug 2026 | Oct 2026 | ~10 hrs |
| **Phase 4** | Developer Experience | Oct 2026 | Dec 2026 | ~12 hrs |

> **Total**: ~51 hours (1 hr/week × 51 weeks)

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
