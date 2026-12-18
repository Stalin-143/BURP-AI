---
description: The 11 AI models BurpAI can call and how it falls back to the next model when one fails.
---

# Models and Fallback

BurpAI calls one endpoint, `https://inference.do-ai.run/v1/chat/completions`, and chooses the model by name in each request.

## Available models

The **Model** dropdown lists these 11 models, in this order:

| # | Model name |
| --- | --- |
| 1 | `alibaba-qwen3-32b` |
| 2 | `deepseek-r1-distill-llama-70b` |
| 3 | `glm-5` |
| 4 | `kimi-k2.5` (default) |
| 5 | `llama3-8b-instruct` |
| 6 | `llama3.3-70b-instruct` |
| 7 | `minimax-m2.5` |
| 8 | `mistral-nemo-instruct-2407` |
| 9 | `nvidia-nemotron-3-super-120b` |
| 10 | `openai-gpt-oss-120b` |
| 11 | `openai-gpt-oss-20b` |

The list is fixed in `burpaai.py`. Whether the service accepts a given name for your key is decided by DigitalOcean, and a model that returns an error is skipped by the fallback below.

## Fallback order

Starting at the selected model, BurpAI tries each model in list order and wraps around from the end of the list to the start, until one returns a usable answer. Each model is tried once per request. For example, with `glm-5` selected the order is `glm-5`, `kimi-k2.5`, `llama3-8b-instruct`, and so on to `openai-gpt-oss-20b`, then `alibaba-qwen3-32b` and `deepseek-r1-distill-llama-70b`.

The rules, taken from the code:

| Situation | Result |
| --- | --- |
| The model returns text | Used. No further models are tried. |
| The text is empty but `reasoning_content` is present | The reasoning text is stripped of "thinking" lines and used if anything is left. |
| Any HTTP error except 401, a timeout, or an empty answer | The next model is tried. |
| HTTP 401 | Stops at once with `API authentication failed - check API key`. |
| Every model failed | `AI service temporarily unavailable - tried all models`. |

!!! note "Each attempt can take 15 seconds"
    Every model attempt has a 15 second timeout. If the first several models are down, one analysis can take a minute or more before the next model answers.

!!! warning "A fallback model sees your data too"
    When failover happens, the same prompt, with the same request and response text, is sent to the next model. The endpoint is the same, but the model changes.

## Choosing a model

BurpAI does not rate or rank the models. When a model returns its answer in `reasoning_content` instead of `content`, BurpAI strips lines that read like thinking ("let me think", "the user is asking", and similar) and keeps the section headers and payloads. To pick a model, run two of them on a request whose weak point you already know and compare the answers.
