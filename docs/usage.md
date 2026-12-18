---
description: A tour of the BurpAI tab in Burp Suite: toolbar, chat, request history, the Repeater panel, and the Send to BurpAI context menu.
---

# Using BurpAI

The **BurpAI** tab has a toolbar on top and three working areas below it.

## Toolbar

| Control | What it does |
| --- | --- |
| **API Key** field and **Save** | Stores the key for this session and with Burp's extension settings. The status changes to `Connected`. |
| **Model** dropdown | Chooses the model that is tried first. Changing it takes effect on the next request. See [Models and Fallback](models.md). |
| **Status** | `Ready` until a key is saved, then `Connected`. It does not report the health of the AI service. |

## Chat panel

The chat panel is a running log with a timestamp on every line.

| Prefix | Meaning |
| --- | --- |
| `[YOU]` | Text you typed. |
| `[AI]` | The model's answer to a typed message. |
| `[ANALYSIS]` | The formatted result of **Analyze with AI**. |
| `[System]` | Extension messages, such as errors and `Analyzing for P1 vulnerabilities...`. |

Type in the input box and press **Enter** or click **Send**. The text goes to the selected model as written, with no request or response attached. Chat is for questions such as "what would a blind SSRF probe against this parameter look like".

## Request history

**Request History** is a table with the columns `#`, `Method`, `Host`, `Path` and `Status`.

- The extension adds a row for every response that passes through Burp from any tool, and keeps the newest 1000 entries.
- Host and path are shortened for display (25 and 35 characters). The stored request and response are complete.
- Click a row to load its request and response into the Repeater panel.
- The table lives in memory. It is empty after you reload the extension.

## Repeater panel

The Repeater panel has **Request** and **Response** tabs that use Burp's own message editors, so you can edit with the usual tools.

| Control | What it does |
| --- | --- |
| **Send Request** | Sends the request in the editor through Burp's HTTP stack and shows the response. |
| **Analyze with AI** | Sends the request, and the response if one is present, to the model with the analysis prompt. |
| **Auto Analyze** | When ticked, runs **Analyze with AI** after each **Send Request** in this panel. It does not analyze proxy traffic. |

## Send to BurpAI (context menu)

Right-click a message in Proxy, Repeater or Target and choose **Send to BurpAI**. The first selected message is loaded into the Repeater panel and added to the history. Nothing is sent to the AI until you click **Analyze with AI**.

## Reading an analysis

An `[ANALYSIS]` entry follows the sections the prompt asks for:

| Section | Content |
| --- | --- |
| `[VULNS]` | Vulnerability names, each with a severity label. |
| `[ATTACK POINTS]` | The parameter, header or endpoint the model points at. |
| `[PAYLOADS]` | Raw test strings to try. |
| `[EXPLOIT IDEA]` | Steps to trigger the issue and the expected result. |

!!! warning "Severity is a keyword match"
    BurpAI sets each label by looking for words in the model's text: `rce` or `code execution` gives CRITICAL, `idor`, `ssrf` or `sqli` give HIGH, `xss` or `csrf` give MEDIUM, `cors` or `missing headers` give LOW, and anything unmatched is MEDIUM. The model can be wrong, and the label can be wrong on top of that. Confirm every finding by hand before you report it.

If the answer does not parse into these sections, the raw text is shown instead.

## A typical session

1. Browse the target through Burp so the history fills.
2. Pick a request that handles an object ID, a URL, or a login, and **Send to BurpAI**.
3. Click **Analyze with AI** and read the `[ATTACK POINTS]`.
4. Edit the request using a suggested payload, click **Send Request**, and compare the response.
5. Ask a follow-up in chat if the answer is unclear.
