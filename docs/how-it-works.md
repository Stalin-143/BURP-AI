---
description: What BurpAI sends to the AI service, how much of it, and the limits on history, answer length and timeouts.
---

# Analysis Flow and Limits

This page describes what happens when you click **Analyze with AI**, using the behavior in `burpaai.py`.

## The flow

1. **Collect.** The extension reads the request from the Repeater panel's Request editor, and the response from the Response editor if it has content. An empty Request editor stops the analysis with `Error: Request editor is empty`.
2. **Check the key.** With no saved key it stops with `Error: API key not configured - cannot analyze`.
3. **Build the prompt.** It uses one of two prompts, a request and response version or a request-only version. Both ask the model to act as a bug bounty hunter focused on P1 and P2 issues and to answer in four sections: `[VULNS]`, `[ATTACK POINTS]`, `[PAYLOADS]` and `[EXPLOIT IDEA]`.
4. **Call the model** at `https://inference.do-ai.run/v1/chat/completions`, with the [fallback](models.md#fallback-order) if the first model fails.
5. **Parse and show.** The answer is split into sections, each vulnerability gets a severity label by keyword, and the result appears in the chat panel as `[ANALYSIS]`. If parsing fails, the raw answer is shown.

!!! warning "The Analyze button can freeze Burp's window"
    Clicking **Analyze with AI** makes the network call on Burp's user interface thread. While it waits for the model, which can be 15 seconds per model that fails, the Burp window does not respond. Chat messages and **Auto Analyze** run on a background thread and do not block the interface.

## What is sent

| Item | Detail |
| --- | --- |
| Destination | `https://inference.do-ai.run/v1/chat/completions` over HTTPS |
| Authentication | `Authorization: Bearer <your API key>` |
| Request text | The first **2000 characters** of the request, headers included |
| Response text | The first **2000 characters** of the response, if there is one |
| Instructions | The analysis prompt, followed by the request and response text |
| Chat messages | Only the text you typed, with no request or response |

The headers are part of the request text. If a request carries `Cookie:` or `Authorization:` lines within its first 2000 characters, those values are sent to the AI service.

## Limits

| Limit | Value | Effect |
| --- | --- | --- |
| Request and response text | 2000 characters each | Anything after that is not analyzed. A long body can hide the vulnerable parameter. |
| Answer length | `max_tokens` of 400 | Long answers are cut off. |
| Timeout per model | 15 seconds | A slow model counts as a failure and the next one is tried. |
| History | 1000 entries | The oldest entry is dropped when the 1001st arrives. |
| History table columns | Host 25, path 35 characters | Display only. |
| Chat history | In memory | Cleared when the extension reloads. |

## What the extension does on the network

BurpAI makes one kind of outbound call: the chat completion request above. There is no other URL in the code, no analytics, and no update check. The proxy history and the Repeater use Burp's own HTTP stack, as they do without the extension.

## What is stored

| Data | Where |
| --- | --- |
| API key | In memory, and saved with Burp's extension settings under `burpaai_api_key` when you click **Save** |
| Traffic history | In memory only, up to 1000 entries |
| Chat log | In memory only |

The extension does not write a configuration or history file of its own.
