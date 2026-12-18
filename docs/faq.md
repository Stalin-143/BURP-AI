---
description: Answers to common questions about BurpAI, including what it sends, why the key must be re-entered, and why Burp pauses during analysis.
---

# FAQ

## Does BurpAI send my traffic to someone else?

Yes. **Analyze with AI** sends up to 2000 characters of the request and 2000 of the response to `inference.do-ai.run`, and chat sends what you type. Nothing is sent by browsing, by the history table, or by **Send Request**. Details are in [Data Handling](privacy-security.md).

## Are my cookies and tokens included?

They are if they sit in the first 2000 characters of the request or response, because headers are part of the text. Replace them with placeholders in the Request editor before you analyze.

## Why do I have to paste the API key again after restarting Burp?

**Save** writes the key to Burp's extension settings, but the extension never reads it back at startup. Paste it and click **Save** after each load.

## Why does Burp stop responding when I click Analyze with AI?

That button makes the network call on Burp's interface thread, so the window waits for the answer. If several models fail, each can take up to 15 seconds. Chat and **Auto Analyze** run in the background.

## Why is the analysis cut off, or missing a parameter?

Two limits apply: only the first 2000 characters of each side are sent, and the answer is limited to 400 tokens. See [Analysis Flow and Limits](how-it-works.md#limits).

## Can I use a different AI provider or model?

Not without editing `burpaai.py`. The endpoint URL and the 11-model list are fixed in the file. The code is short and the model list is the `primary_models` list near the top of `registerExtenderCallbacks`.

## What does Auto Analyze do?

It runs **Analyze with AI** after every **Send Request** in the BurpAI Repeater panel. It does not look at proxy traffic.

## Is the severity label reliable?

No. It comes from keywords in the model's text, for example `ssrf` gives HIGH and `cors` gives LOW. Use it to sort your reading, not to rate a finding.

## Does it work in Burp Suite Community Edition?

The README lists Community Edition as supported. The extension uses the standard Burp extender interfaces and Burp's message editors, and needs a Jython 2.7 standalone JAR.

## Which Python does it use?

Jython 2.7, through Burp. The code is not Python 3.

## How do I report a security problem in BurpAI itself?

Email support@w4nn4d13.in with steps to reproduce. See [Data Handling](privacy-security.md#reporting-a-vulnerability-in-burpai).
