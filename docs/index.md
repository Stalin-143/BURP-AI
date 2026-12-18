---
description: BurpAI adds a tab to Burp Suite that sends a request and response to an AI model and lists likely vulnerabilities, attack points and test payloads.
---

# BurpAI

**AI-assisted request analysis inside Burp Suite.**

BurpAI is a single-file Jython extension (`burpaai.py`). It adds a **BurpAI** tab to Burp Suite with a chat panel, a request history, and a Repeater-style editor. Pick a request, press **Analyze with AI**, and the extension asks an AI model for a short list of likely vulnerabilities, the parameters involved, test payloads, and an exploit idea.

!!! warning "Your traffic leaves your machine"
    Each analysis sends the selected request, and the response if there is one, to the AI service at `inference.do-ai.run`. Requests contain cookies and tokens. Read [Data Handling](privacy-security.md) before you analyze anything from a real engagement.

## Where to start

| If you want to... | Read |
| --- | --- |
| Load the extension into Burp Suite | [Installation](installation.md) |
| Learn the toolbar, panels and buttons | [Using BurpAI](usage.md) |
| See which models are available and how failover works | [Models and Fallback](models.md) |
| Know exactly what is sent, truncated and stored | [Analysis Flow and Limits](how-it-works.md) and [Data Handling](privacy-security.md) |
| Fix an error message | [Troubleshooting](troubleshooting.md) |

## What the extension does

- **Analyzes a request or a request/response pair** with a bug bounty style prompt that asks for P1 and P2 issues first: RCE, IDOR, SSRF, SQL injection, authentication bypass and critical misconfiguration.
- **Fails over between 11 models.** If the selected model returns an error or an empty answer, the next model in the list is tried.
- **Takes free-form questions** in the chat panel, sent to the selected model as typed.
- **Records proxy traffic** into a history table of up to 1000 entries, and loads any entry back into the editors.
- **Adds a context menu item**, **Send to BurpAI**, on messages in Proxy, Repeater and Target.
- **Optionally analyzes after each send** from the extension's own Repeater panel (the **Auto Analyze** checkbox).

## What it does not do

- It does not run the payloads it suggests. Sending a request is a separate action you take.
- It does not verify findings. The severity label (CRITICAL, HIGH, MEDIUM, LOW) is chosen by matching keywords in the model's answer, so treat it as a hint.
- It does not analyze more than the first 2000 characters of a request and 2000 of a response. See [Analysis Flow and Limits](how-it-works.md).

## Requirements

| Item | Detail |
| --- | --- |
| Burp Suite | Professional or Community Edition |
| Python runtime for Burp | Jython 2.7 standalone JAR, configured in Burp |
| API key | A key for the DigitalOcean AI inference endpoint |
| Network | Outbound HTTPS from the machine running Burp to `inference.do-ai.run` |

!!! note "For authorized testing only"
    Use BurpAI only against systems you have written permission to test. See the [Disclaimer](disclaimer.md).
