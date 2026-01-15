<img width="1020" height="556" alt="Gemini_Generated_Image_d5zii4d5zii4d5zi (1)" src="https://github.com/user-attachments/assets/980f6ea8-5966-4f63-8b26-fffdb0c64dd1" />
 
# [TODO-TO-ISSUES-DOCUMENTATION-TOOL](https://github.com/Kudakwashemaro/TODO-TO-ISSUES-DOCUMENTATION-TOOL) Wiki
Welcome to the official wiki for the **TODO-To-Issues-Documentation-Tool**.

This wiki provides in-depth documentation, tutorials, and reference materials for using and extending the tool.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started.md) | How to use this template in your repository |
| [TODO Syntax Guide](TODO-Syntax-Guide.md) | Complete reference for TODO formats and metadata |
| [Configuration](Configuration.md) | All configuration options explained |
| [Roadmap](Roadmap.md) | Planned features and improvements |
| [Architecture](Architecture.md) | Technical design and code structure |
| [FAQ](FAQ.md) | Frequently asked questions |

---

## What is TODO-to-Issues?

A GitHub Template Repository that automatically converts structured TODO comments in your code into **fully managed GitHub Issues**.

### Key Features

- **Title-Based Anchoring**: Group multiple TODOs across files under a single Issue
- **Rich Metadata**: Priority, Type, Effort, Epic, Assignee
- **Automatic Labels**: Issues are labeled based on metadata
- **Cross-File References**: Track the same concern in multiple locations
- **Auto-Close**: Issues are closed when TODOs are removed
- **Duplicate Detection**: Fuzzy matching prevents duplicate issues

---

## How It Works

```
Code Comment → Workflow Trigger → Issue Creation/Update
```

1. You write a `TODO(TITLE: ...)` comment in your code
2. On push to `main`, the GitHub Action scans your codebase
3. New issues are created for new TODOs
4. Existing issues are updated with new references
5. Issues are closed when TODOs are removed

---

## Example

```python
# TODO(TITLE: Add user authentication, PRIORITY: critical, TYPE: feature)
```

**Creates:**
- Issue titled: `TODO: Add user authentication`
- Labels: `todo`, `tech-debt`, `priority:critical`, `type:feature`
- Body with file location, commit link, and code context

---

## Getting Help

- **Issues**: Report bugs or request features via [GitHub Issues](https://github.com/Kudakwashemaro/T[TODO-TO-ISSUES-DOCUMENTATION-TOOL](https://github.com/Kudakwashemaro/TODO-TO-ISSUES-DOCUMENTATION-TOOL)/issues)
- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/Kudakwashemaro/[TODO-TO-ISSUES-DOCUMENTATION-TOOL](https://github.com/Kudakwashemaro/TODO-TO-ISSUES-DOCUMENTATION-TOOL)/discussions)
- **Contributing**: See [CONTRIBUTING.md](../CONTRIBUTING.md)
