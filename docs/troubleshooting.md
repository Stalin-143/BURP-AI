---
description: Fixes for BurpAI error messages, from a missing Jython JAR to API authentication failures and empty analyses.
---

# Troubleshooting

Messages that start with `[System]` in the chat panel come from the extension. Fuller detail, including Python tracebacks, is in Burp's extension **Output** and **Errors** tabs.

## Messages in the chat panel

| Message | Cause | Fix |
| --- | --- | --- |
| `Error: API key not configured` or `... - cannot analyze` | No key has been saved in this session. The key is not reloaded from Burp's settings at startup. | Paste the key into **API Key** and click **Save**. |
| `API authentication failed - check API key` | The service answered HTTP 401. BurpAI stops at once and does not try other models. | Check the key for typos and whitespace, and that it is active in your DigitalOcean account. |
| `AI service temporarily unavailable - tried all models` | Every model returned an error, an empty answer or timed out. | Check outbound HTTPS to `inference.do-ai.run` (proxy, VPN, firewall). Try again later. |
| `AI service error` | An unexpected exception inside the call. | Read the **Errors** tab for the traceback and [open an issue](https://github.com/0x5t4l1n/BURP-AI/issues). |
| `Error: Request editor is empty` | **Analyze with AI** or **Send Request** was used with nothing in the Request editor. | Load a request first: click a history row, or right-click a message and choose **Send to BurpAI**. |
| `Error: Could not parse host from request` | The request text has no usable host or URL. | Check the request line and the `Host` header. |
| `Error: No response from server` | **Send Request** got no response from the target. | Check the target and your Burp upstream proxy settings. |

## The extension does not load

| Symptom | Fix |
| --- | --- |
| Burp reports that it cannot load a Python extension | Set the **Python environment** in Burp's Extensions settings to a Jython 2.7 standalone JAR. See [Installation](installation.md). |
| The extension loads but no **BurpAI** tab appears | Open the extension's **Errors** tab. A traceback from `registerExtenderCallbacks` names the failing step. |
| Syntax errors on load | Use Jython 2.7. Burp's Python support does not run Python 3. |

## The analysis looks wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The answer ignores a parameter near the end of the request | Only the first 2000 characters of the request and of the response are sent. | Trim the request to the part you care about, or remove large headers. |
| The answer ends mid-sentence | The service is asked for at most 400 tokens. | Ask a narrower follow-up in chat. |
| The answer is plain text instead of sections | The model did not follow the `[VULNS]` format, so the raw text is shown. | Run it again, or pick another model. |
| Severity labels look off | Labels come from keyword matching on the answer. | Judge the finding yourself. |

## The Burp window freezes

**Analyze with AI** makes its call on the interface thread, so Burp waits for the answer. With several failing models this can last a minute or more. Chat messages and **Auto Analyze** run in the background, so use one of those for slow models. See [Analysis Flow and Limits](how-it-works.md).

## Still stuck

Open an issue at [github.com/0x5t4l1n/BURP-AI/issues](https://github.com/0x5t4l1n/BURP-AI/issues) with your Burp Suite version, operating system, Java version, the steps you took, and the text from the **Errors** tab. Remove cookies, tokens and your API key from anything you paste. For a security problem, use the contact in [Data Handling](privacy-security.md#reporting-a-vulnerability-in-burpai) instead of a public issue.
