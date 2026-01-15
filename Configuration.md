# Configuration

The tool is configured via `.github/todo-config.yml`.

---

## Full Configuration Reference

```yaml
# Default labels applied to all TODO issues
default_labels:
  - todo
  - tech-debt

# File extensions to scan for TODOs
include_extensions:
  - .py
  - .js
  - .ts
  - .jsx
  - .tsx
  - .java
  - .c
  - .cpp
  - .h
  - .hpp
  - .cs
  - .go
  - .rs
  - .rb
  - .php
  - .sh
  - .bash

# File extensions to exclude from scanning
exclude_extensions:
  - .md
  - .txt
  - .rst
  - .html
  - .xml
  - .json
  - .yaml
  - .yml
  - .toml
  - .ini
  - .cfg

# Directories to exclude from scanning
exclude_directories:
  - .git
  - .github
  - .venv
  - venv
  - node_modules
  - __pycache__
  - .pytest_cache
  - dist
  - build

# Automatically close issues when TODOs are removed from code
auto_close: true

# Similarity threshold for duplicate detection (0.0 to 1.0)
# Higher = stricter, Lower = more aggressive duplicate detection
duplicate_threshold: 0.85
```

---

## Configuration Options Explained

### `default_labels`

Labels automatically applied to every TODO issue.

```yaml
default_labels:
  - todo
  - tech-debt
  - needs-review  # Add custom labels
```

### `include_extensions`

Only files with these extensions will be scanned.

```yaml
include_extensions:
  - .py
  - .js
  - .ts
```

> **Tip**: If your project uses an uncommon language, add its extension here.

### `exclude_extensions`

Files with these extensions are never scanned (takes precedence over include).

```yaml
exclude_extensions:
  - .md
  - .json
```

### `exclude_directories`

Directories to skip entirely. Useful for dependencies, build artifacts, etc.

```yaml
exclude_directories:
  - node_modules
  - vendor
  - .venv
```

### `auto_close`

When `true`, issues are automatically closed if their corresponding TODO is removed from the codebase.

```yaml
auto_close: true  # Default
auto_close: false # Disable auto-close
```

### `duplicate_threshold`

Controls how similar two TODO titles must be to be considered duplicates.

```yaml
duplicate_threshold: 0.85  # 85% similarity required
```

| Value | Behavior |
|-------|----------|
| `1.0` | Exact match only |
| `0.85` | Similar titles caught (default) |
| `0.7` | More aggressive duplicate detection |
| `0.5` | Very aggressive (may have false positives) |

---

## No Configuration File?

If `.github/todo-config.yml` doesn't exist, the tool uses sensible defaults.

You can create it later to customize behavior.
