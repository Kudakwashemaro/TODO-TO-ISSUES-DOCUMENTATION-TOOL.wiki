# Getting Started

This guide will help you set up the TODO-to-Issues workflow in your repository.

---

## Option 1: Use This Template (Recommended)

1. Go to [TODO-TO-ISSUES-DOCUMENTATION-TOOL](https://github.com/Kudakwashemaro/TODO-TO-ISSUES-DOCUMENTATION-TOOL)
2. Click **"Use this template"** → **"Create a new repository"**
3. Name your new repository and create it
4. **Done!** The workflow is pre-configured

---

## Option 2: Manual Setup

If you want to add this to an existing repository:

### Step 1: Copy the Workflow Files

Copy the following files to your repository:

```
.github/
├── scripts/
│   ├── todo_to_issues.py
│   └── requirements.txt
├── workflows/
│   └── todo-to-issues.yml
└── todo-config.yml
```

### Step 2: Configure (Optional)

Edit `.github/todo-config.yml` to customize behavior:

```yaml
default_labels: ['todo', 'tech-debt']
include_extensions: ['.py', '.js', '.ts']
exclude_directories: ['node_modules', 'dist']
auto_close: true
duplicate_threshold: 0.85
```

### Step 3: Add TODOs to Your Code

```python
# TODO(TITLE: Implement user login, PRIORITY: high, TYPE: feature)
```

### Step 4: Push to Main

The workflow runs automatically on push to `main`.

---

## Testing Locally (Dry Run)

Before pushing, you can test the scanner locally:

```bash
# Install dependencies
pip install -r .github/scripts/requirements.txt

# Run in dry-run mode (no API calls)
python3 .github/scripts/todo_to_issues.py --dry-run
```

**Output:**
```
================================================================================
SCANNING REPOSITORY FOR TODOs
================================================================================

Found 3 canonical TODO titles
Found 2 referenced TODOs

[DRY RUN] Skipping Issue Check and Creation

WOULD CREATE ISSUES FOR:
 - Implement user login
 - Add caching layer
 - Fix security vulnerability
```

---

## What Happens After Setup?

When you push code with TODOs:

1. **Workflow Triggers**: GitHub Actions runs the scanner
2. **Issues Created**: New TODOs become new Issues
3. **Issues Updated**: References are added to existing Issues
4. **Issues Closed**: Removed TODOs close their Issues (if `auto_close: true`)

---

## Next Steps

- Read the [TODO Syntax Guide](TODO-Syntax-Guide) for all supported formats
- Review [Configuration](Configuration) options
- Check out the [Roadmap](Roadmap) for upcoming features
