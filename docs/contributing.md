---
description: How to report bugs, propose features and send pull requests to BurpAI, including the Jython 2.7 code style.
---

# Contributing

Bug reports, fixes and documentation changes are welcome.

## Report a bug

Search the [open issues](https://github.com/0x5t4l1n/BURP-AI/issues) first, then include:

- Steps to reproduce, and what you expected compared with what happened.
- Your Burp Suite version, operating system and Java version.
- The text from the extension's **Output** and **Errors** tabs, with cookies, tokens and your API key removed.

Report security vulnerabilities privately instead. See [Data Handling](privacy-security.md#reporting-a-vulnerability-in-burpai).

## Suggest a feature

Describe the use case and what you would do today without it. Note any effect on speed or on what is sent to the AI service.

## Send a pull request

1. Fork the repository and create a branch, for example `feature/short-name`.
2. Make the change and test it in Burp Suite.
3. Update the documentation under `docs/` and the changelog if behavior changed.
4. Commit with a clear message, push, and open a pull request that explains what and why.

## Code style

`burpaai.py` runs on Jython 2.7, so write Python 2.7 compatible code.

- `snake_case` for functions and variables, `PascalCase` for classes.
- Docstrings on functions and classes.
- Imports grouped as Burp, Java and Swing, then the standard library.
- `try` and `except` with messages that say what failed.
- Comments explain why, not what.

## What to test

- Loading and unloading the extension in Burp Suite Professional and Community Edition.
- **Analyze with AI** with and without a response, and with an invalid key.
- Failover, by selecting a model that returns an error.
- That nothing new is sent to the AI service without being documented in [Analysis Flow and Limits](how-it-works.md).

## Build the documentation

The site is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

```bash
pip install mkdocs-material
mkdocs serve
```

Open `http://127.0.0.1:8000/`. Pages are Markdown files in `docs/`, and the sidebar is the `nav` list in `mkdocs.yml`. `mkdocs build --strict` must pass before you open a pull request.
