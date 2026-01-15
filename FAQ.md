# Frequently Asked Questions

---

## General

### What comment styles are supported?

Currently, only `#` comments are supported (Python, Ruby, Bash, etc.).

Support for `//`, `/* */`, `--`, and `<!-- -->` is on the [Roadmap](Roadmap).

### Does this work with private repositories?

Yes! The `GITHUB_TOKEN` provided by GitHub Actions has access to the repository it runs in, including private repos.

### Can I use this with GitHub Enterprise?

The tool uses the standard GitHub API. GitHub Enterprise should work if you configure the `GITHUB_TOKEN` appropriately.

---

## Issues

### Why wasn't my TODO picked up?

1. **Check the file extension**: Is it in `include_extensions`?
2. **Check the directory**: Is it excluded in `exclude_directories`?
3. **Check the format**: Is the syntax exactly correct?
4. **Check for typos**: `TITLE:` and `REF:` are case-insensitive, but the title must match exactly for references.

### Why did an issue get created as a duplicate?

The duplicate detection uses fuzzy matching with a default threshold of 85%. If two titles are similar but not identical, both may be created.

**Solution**: Increase `duplicate_threshold` in config or use identical titles.

### How do I prevent auto-close?

Set `auto_close: false` in `.github/todo-config.yml`.

### Can I manually close TODO issues?

Yes! Manually closing an issue does not affect the workflow. However, if the TODO still exists in code and auto-close is enabled, a new run won't re-open it (re-open is on the Roadmap).

---

## Configuration

### Where do I put the config file?

`.github/todo-config.yml` (note: NOT in `.github/workflows/`)

### What if I don't have a config file?

The tool uses sensible defaults. A config file is optional.

### Can I have different configs for different branches?

Currently, no. The config is read from the repository root. This could be added as a feature.

---

## Workflow

### When does the workflow run?

- On every push to `main`
- Manually via "Run workflow" in the Actions tab

### Can I run it on pull requests?

Currently, the workflow triggers on `push` to `main`. You can modify `.github/workflows/todo-to-issues.yml` to add `pull_request` triggers, but be aware that creating issues on PRs may cause noise.

### How do I test locally?

```bash
pip install -r .github/scripts/requirements.txt
python3 .github/scripts/todo_to_issues.py --dry-run
```

---

## Troubleshooting

### Error: "GITHUB_TOKEN and REPO_NAME are required"

This error occurs in non-dry-run mode when environment variables are missing. In GitHub Actions, these are set automatically. For local testing, use `--dry-run`.

### Error: "Could not assign to {user}"

The user may not have push access to the repository, or the username is incorrect.

### The workflow passed but no issues were created

1. Check if the TODO format is correct
2. The TODO may already exist as an issue
3. The file extension may not be in `include_extensions`
4. Check the "Process TODOs" step output in the workflow logs

---

## Feature Requests

### Can you add support for {feature}?

Check the [Roadmap](Roadmap) first. If it's not there, open an issue with the `enhancement` label!

### Can I contribute?

Absolutely! See [CONTRIBUTING.md](https://github.com/Kudakwashemaro/TODO-TO-ISSUES-DOCUMENTATION-TOOL/blob/main/CONTRIBUTING.md).
