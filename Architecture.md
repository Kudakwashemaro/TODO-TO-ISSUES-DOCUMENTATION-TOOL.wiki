# Architecture

This document describes the technical design and code structure of the TODO-to-Issues tool.

---

## Repository Structure

```
.github/
├── scripts/
│   ├── todo_to_issues.py    # Main script (Python)
│   └── requirements.txt     # Dependencies
├── tests/
│   └── test_todo_parser.py  # Unit tests
├── workflows/
│   ├── todo-to-issues.yml   # Main workflow
│   └── test.yml             # CI workflow for tests
└── todo-config.yml          # User configuration
```

---

## Data Flow

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Code Files    │────▶│  Python Script   │────▶│  GitHub API     │
│   (.py, .js)    │     │  todo_to_issues  │     │  (Issues)       │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                       │                        │
        │                       │                        │
        ▼                       ▼                        ▼
   TODO Comments          Parse & Group            Create/Update
   are scanned            by Title                 Issues
```

---

## Core Modules

### `todo_to_issues.py`

The main script, structured as follows:

| Function | Purpose |
|----------|---------|
| `load_config()` | Loads `.github/todo-config.yml` or returns defaults |
| `parse_metadata(str)` | Parses `KEY: value` pairs from TODO metadata |
| `extract_labels_from_metadata(dict)` | Converts metadata to GitHub labels |
| `similarity_ratio(s1, s2)` | Calculates string similarity (0-1) |
| `find_duplicate(title, existing)` | Finds potential duplicate by fuzzy match |
| `main()` | Entry point: scan, match, create, update, close |

### Regex Patterns

**Canonical TODO:**
```regex
#\s*TODO\(TITLE:\s*([^,)]+)(?:,\s*([^)]*))?\)(?::\s*(.*))?
```
- Group 1: Title
- Group 2: Metadata string
- Group 3: Description

**Reference TODO:**
```regex
#\s*TODO\(REF:\s*([^,)]+)(?:,\s*([^)]*))?\)(?::\s*(.*))?
```

---

## Workflow Execution

### `todo-to-issues.yml`

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:

steps:
  1. Checkout repository
  2. Set up Python 3.11
  3. Install dependencies from requirements.txt
  4. Run todo_to_issues.py with env vars:
     - GITHUB_TOKEN
     - REPO_NAME
     - COMMIT_SHA
```

---

## Issue Body Template

Each created issue has this structure:

```markdown
**TODO:** {description}

**Location:** `{file}:{line}`
**Permalink:** {github_link}
**Commit:** {sha[:7]}

### Metadata
- **PRIORITY**: high
- **TYPE**: feature

---

### Code Context
```
# TODO(TITLE: Example, PRIORITY: high)
```

---

### Related TODO References
- [ ] [`other_file.py:42`](link) – Description
```

---

## Testing

Tests are located in `.github/tests/` and use Python's `unittest`.

**Run locally:**
```bash
python3 -m unittest discover .github/tests
```

**Test coverage:**
- `parse_metadata()` - Key-value parsing
- `extract_labels_from_metadata()` - Label generation
- `similarity_ratio()` - String comparison
- `find_duplicate()` - Duplicate detection

---

## Dependencies

| Package | Purpose |
|---------|---------|
| `PyGithub` | GitHub API client |
| `PyYAML` | Configuration file parsing |

---

## Extension Points

To extend the tool:

1. **Add new metadata fields**: Update `extract_labels_from_metadata()` and label mappings
2. **Support new comment styles**: Add regex patterns for `//`, `/* */`, etc.
3. **Add notifications**: Hook into `main()` after issue operations
4. **Custom issue templates**: Modify `body_content` in `main()`
