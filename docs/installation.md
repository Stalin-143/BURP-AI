---
description: Load burpaai.py into Burp Suite with Jython, save an API key, and confirm the BurpAI tab works.
---

# Installation

BurpAI is one Python file. There is no installer and no build step.

## Prerequisites

1. **Burp Suite**, Professional or Community Edition.
2. **Jython 2.7 standalone JAR.** Burp does not bundle it. Download it from the Jython project, then in Burp open the Extensions settings and set the **Python environment** to that JAR. Without it, Burp cannot load any `.py` extension.
3. **An API key** for the DigitalOcean AI inference endpoint that BurpAI calls (`https://inference.do-ai.run/v1/chat/completions`).
4. **Outbound HTTPS** from your machine to that endpoint.

## Load the extension

1. Get the file:

    ```bash
    git clone https://github.com/0x5t4l1n/BURP-AI.git
    cd BURP-AI
    ```

2. In Burp Suite, open **Extensions**, then **Installed**, then **Add**.
3. Set **Extension type** to **Python** and select `burpaai.py`.
4. Confirm. The extension output should print `BurpAI loaded successfully - ready to capture requests`, and a **BurpAI** tab appears in the main window.

## Save your API key

1. Open the **BurpAI** tab.
2. Paste the key into the **API Key** field in the toolbar.
3. Click **Save**. The **Status** label changes from `Ready` to `Connected`.

!!! warning "The key is not reloaded"
    **Save** stores the key with Burp's extension settings, but the extension does not read it back when it starts. After you reload the extension or restart Burp, paste the key and click **Save** again.

!!! note "`Connected` is not a connection test"
    The label changes as soon as the key is saved. No request is made until your first analysis or chat message, so a wrong key shows up then, as `API authentication failed - check API key`.

## Verify the installation

1. Select any request in Proxy, Repeater or Target.
2. Right-click and choose **Send to BurpAI**. The request and response load into the BurpAI Repeater panel, and the chat panel shows `[FORWARDED] Request from Proxy/Repeater/Target`.
3. Click **Analyze with AI**. The chat panel shows `Analyzing for P1 vulnerabilities...`, then an `[ANALYSIS]` entry with the model's findings.

If any step fails, see [Troubleshooting](troubleshooting.md).

## Update

Pull the repository and reload the extension in Burp (clear the **Loaded** checkbox, then set it again, or remove and re-add the file). Your API key must be saved again.
