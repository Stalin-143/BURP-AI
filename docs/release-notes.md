---
description: BurpAI release notes. Version 1.0, released March 23, 2026.
---

# Release Notes

## 1.0 (March 23, 2026)

First public release.

### Features

- **AI analysis** of a request or a request and response pair, with a bug bounty style prompt and a four-section answer.
- **11 models** with automatic failover. See [Models and Fallback](models.md).
- **Chat panel** for free-form questions, with timestamps.
- **HTTP capture** through Burp's HTTP listener, with a history table of up to 1000 entries.
- **Send to BurpAI** context menu item for Proxy, Repeater and Target messages.
- **Repeater panel** built on Burp's native request and response editors.
- **Auto Analyze** option for requests sent from the BurpAI Repeater panel.

### Compatibility

- Jython 2.7 inside Burp Suite Professional or Community Edition.

### Known limitations

- Requests and responses are cut to 2000 characters each before analysis.
- Answers are limited to 400 tokens.
- **Analyze with AI** runs on Burp's interface thread, so the window can pause during the call.
- The saved API key is not loaded again at startup.
- Chat and history are kept in memory only.
- One API key and one endpoint, fixed in `burpaai.py`.

### Planned (from the project changelog)

Multiple API providers, encrypted local storage for chat history, exported reports, custom prompt templates, and a web interface. None of these exist in 1.0.

The complete original changelog is [`CHANGELOG.md`](https://github.com/0x5t4l1n/BURP-AI/blob/master/CHANGELOG.md) in the repository.
