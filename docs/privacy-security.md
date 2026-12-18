---
description: What BurpAI sends to a third-party AI service, what stays local, and how to use it on real engagements without leaking client data.
---

# Data Handling

BurpAI is a bridge between Burp Suite and an AI service you do not control. This page says what crosses that bridge and how to keep client data off it.

## Where your data goes

Every analysis and every chat message is an HTTPS request to `inference.do-ai.run`, using your own API key. What DigitalOcean and the model provider do with the content is set by their terms, not by this project. Read them before you send client data.

| Action | Leaves your machine |
| --- | --- |
| **Analyze with AI** | Up to 2000 characters of the request, up to 2000 of the response, and the analysis prompt |
| Chat message | The text you typed |
| **Send Request**, history, **Send to BurpAI** | Nothing to the AI service. Requests go to the target only, as in Burp. |
| Failover to another model | The same prompt again, to the next model |

## What a request contains

A raw HTTP request is more than a URL and a body. In the first 2000 characters you will usually find:

- `Cookie` and `Authorization` headers, which can be live session tokens
- API keys and CSRF tokens in headers or query strings
- Personal data in form fields and JSON bodies
- Internal hostnames and paths

All of it is sent as plain prompt text.

## Using BurpAI on engagements

1. **Get permission first.** Check that your contract or rules of engagement allow client data to go to a third-party AI service. Many do not.
2. **Redact before you analyze.** Replace tokens and cookies in the Request editor with placeholders such as `REDACTED`, then click **Analyze with AI**. Analysis works on the structure of the request, not on the secret values.
3. **Prefer test accounts and test data.** A request from a throwaway account costs nothing if it leaks.
4. **Keep Auto Analyze off** unless every request you send from the panel is safe to share.
5. **Rotate the key** if you think it was exposed. The key is a bearer credential for your DigitalOcean account's inference usage.

## What stays on your machine

| Data | Stored | Notes |
| --- | --- | --- |
| API key | In memory, and in Burp's extension settings after **Save** | Burp stores extension settings in its own configuration, not encrypted by BurpAI. Treat the machine and Burp project files accordingly. |
| Traffic history | In memory, up to 1000 entries | Gone when the extension reloads. |
| Chat log | In memory | Gone when the extension reloads. |

BurpAI writes no files of its own and contains no analytics or update check. The one outbound call is the chat completion request.

## Limits of the analysis

- **Answers are not verified.** Models invent vulnerabilities and miss real ones. The severity label is a keyword match on the model's text.
- **Only part of the message is read.** The first 2000 characters of each side are analyzed, so a long header block can push the body out of view.
- **Payloads are suggestions.** Review each one before you send it, and send it only to a system you are authorized to test.

## Reporting a vulnerability in BurpAI

Send details to **support@w4nn4d13.in**. Include a description, steps to reproduce, a proof of concept if you have one, the impact, and the affected version. Please do not open a public issue for a vulnerability.

The project's [SECURITY.md](https://github.com/0x5t4l1n/BURP-AI/blob/master/SECURITY.md) holds the same policy.
