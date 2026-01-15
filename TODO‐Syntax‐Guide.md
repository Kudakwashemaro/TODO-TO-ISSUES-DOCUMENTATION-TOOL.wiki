# TODO Syntax Guide

This guide covers all supported TODO formats and metadata options.

---

## Basic Formats

### Canonical TODO (Creates an Issue)

Use **once per concern**, typically where the primary work will occur.

```python
# TODO(TITLE: Your descriptive title here)
```

With a description:

```python
# TODO(TITLE: Fix login timeout): Session expires too quickly on mobile
```

### Reference TODO (Links to an Issue)

Use in other locations where the same concern applies:

```python
# TODO(REF: Fix login timeout): Also affects the admin panel
```

> ⚠️ The `REF` title **must exactly match** the canonical `TITLE`.

---

## Metadata Fields

All metadata is optional and only read from the Canonical TODO.

| Field | Values | Example |
|-------|--------|---------|
| `PRIORITY` | `critical`, `high`, `medium`, `low` | `PRIORITY: high` |
| `TYPE` | `bug`, `feature`, `refactor`, `documentation`, `test`, `performance`, `security`, `accessibility` | `TYPE: bug` |
| `EFFORT` | `small`, `medium`, `large`, `xlarge` | `EFFORT: medium` |
| `EPIC` | Any string (becomes a label) | `EPIC: auth-rewrite` |
| `ASSIGNEE` | GitHub username | `ASSIGNEE: octocat` |

### Full Example

```python
# TODO(TITLE: Implement two-factor authentication, PRIORITY: critical, TYPE: security, EFFORT: large, EPIC: auth-rewrite, ASSIGNEE: octocat): Add TOTP support
```

**Creates an Issue with:**
- **Title**: `TODO: Implement two-factor authentication`
- **Labels**: `todo`, `tech-debt`, `priority:critical`, `type:security`, `effort:large`, `epic:auth-rewrite`
- **Assignee**: `@octocat`
- **Body**: Contains location, commit, and description

---

## Label Mappings

### Priority Labels
| Metadata | Label |
|----------|-------|
| `PRIORITY: critical` | `priority:critical` |
| `PRIORITY: high` | `priority:high` |
| `PRIORITY: medium` | `priority:medium` |
| `PRIORITY: low` | `priority:low` |

### Type Labels
| Metadata | Label |
|----------|-------|
| `TYPE: bug` | `type:bug` |
| `TYPE: feature` | `type:feature` |
| `TYPE: refactor` | `type:refactor` |
| `TYPE: documentation` | `type:documentation` |
| `TYPE: test` | `type:test` |
| `TYPE: performance` | `type:performance` |
| `TYPE: security` | `type:security` |
| `TYPE: accessibility` | `type:accessibility` |

### Effort Labels
| Metadata | Label | Meaning |
|----------|-------|---------|
| `EFFORT: small` | `effort:small` | < 2 hours |
| `EFFORT: medium` | `effort:medium` | 2-8 hours |
| `EFFORT: large` | `effort:large` | 1-3 days |
| `EFFORT: xlarge` | `effort:xlarge` | > 3 days |

### Default Labels

All issues automatically receive:
- `todo`
- `tech-debt`

These can be customized in `todo-config.yml`.

---

## Best Practices

### ✅ Do

- Keep titles **stable and exact** (don't change after issue is created)
- Use **one canonical TODO** per concern
- Add **meaningful context** to reference TODOs
- Use metadata for **planning and prioritization**
- **Remove TODOs** when work is complete

### ❌ Don't

- Duplicate canonical TODOs with the same title
- Change titles after issue creation
- Use `REF` without a matching `TITLE`
- Use special characters in titles (stick to alphanumeric and hyphens)
- Omit the colon before descriptions

---

## Cross-File Example

**File 1: services/user_service.py**
```python
# TODO(TITLE: Add Redis caching, PRIORITY: high, TYPE: performance)
def get_user(user_id):
    return db.query(User, user_id)
```

**File 2: services/product_service.py**
```python
# TODO(REF: Add Redis caching): Product queries also need caching
def get_product(product_id):
    return db.query(Product, product_id)
```

**File 3: config/cache.py**
```python
# TODO(REF: Add Redis caching): Configure Redis connection here
CACHE_BACKEND = "dummy"
```

**Result:**
- **One Issue**: `TODO: Add Redis caching`
- **Three Locations**: All tracked in the issue body as a checklist
