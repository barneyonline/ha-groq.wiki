<img src="images/banners/text-generation.png" alt="Text Generation banner" width="100%">

Use this page for Assist, AI Tasks, Home Assistant LLM tools, direct response actions, structured outputs, reasoning, local response caching, and browser search.

## Contents

- [Common tasks](#common-tasks)
- [Setup](#setup)
- [Entities and actions](#entities-and-actions)
- [Assist control and streaming](#assist-control-and-streaming)
- [Service calls](#service-calls)
- [Additional request options](#additional-request-options)
- [Local response caching](#local-response-caching)
- [Browser search and citations](#browser-search-and-citations)
- [Built-in fallback models](#built-in-fallback-models)
- [Related pages](#related-pages)

## Common tasks

- Use the generated Conversation entity with Assist.
- Use the generated AI Task entity for data generation.
- Call `groq.generate_text` from scripts and automations with an explicit Text Generation `service_id`.
- Call `groq.generate_structured` when an automation needs JSON that follows a schema.
- Use `groq.clear_cache` with an explicit Groq account `config_entry_id` when cached text-generation responses need to be cleared.

## Setup

1. Open the Groq integration page.
2. Choose **Add Text Generation**.
3. Enter a friendly service name.
4. Select a compatible Groq chat model.
5. Configure defaults such as system prompt, Home Assistant LLM API access, temperature, token limits, streaming, reasoning, structured output, local response caching, browser search, Compound built-in tools, and free-tier protection.

| View | Screenshot |
| --- | --- |
| Basic Text Generation setup | <a href="images/add-text-generation-service.png" target="_blank" rel="noopener"><img src="images/add-text-generation-service.png" alt="Text Generation setup basic options" width="420"></a> |
| Additional Text Generation options | <a href="images/text-generation-setup-advanced.png" target="_blank" rel="noopener"><img src="images/text-generation-setup-advanced.png" alt="Text Generation setup additional options" width="420"></a> |
| Generated Conversation and AI Task entities | <a href="images/text-generation-entities.png" target="_blank" rel="noopener"><img src="images/text-generation-entities.png" alt="Text Generation entities" width="420"></a> |

## Entities and actions

| Surface | Use it for |
| --- | --- |
| Conversation entity | Home Assistant Assist conversations backed by the configured Groq service. Can use selected Home Assistant LLM APIs on models that support tool calls. |
| AI Task entity | Home Assistant data-generation tasks that can use structured schemas, image attachments, and Home Assistant tools when available. |
| `groq.generate_text` | Direct text generation from scripts, automations, dashboards, or Developer Tools -> Actions. Requires `service_id`. |
| `groq.generate_structured` | Text generation with an optional JSON Schema and strict structured-output mode. Requires `service_id`. |
| `groq.clear_cache` | Clear cached text-generation responses for a Groq account. Requires `config_entry_id`. |

Text Generation devices also offer seven disabled-by-default [usage sensors](Usage-and-Diagnostics). They cover requests from these generation surfaces, including individual Assist tool rounds.

## Assist control and streaming

Select a Home Assistant LLM API in the service's Assist control setting and choose a model that supports tool calls. Groq then advertises home-control support to Assist and can use the tools exposed by that API. Clear the selection to disable Home Assistant tool access. New or changed service entries automatically reload the Groq account so their entities become available to voice pipelines.

From v2.0.0, streaming works with Home Assistant tools enabled. Text arrives as Groq generates it; local tool calls wait until the full response has arrived and the complete arguments and exposed tool names have been validated. Cancelled, malformed, or incomplete streams do not execute pending calls. Tool loops remain limited to ten rounds.

Assist and AI Tasks preserve Home Assistant tool-result data and error flags, so the model can distinguish a failed tool call from a successful result. Groq v2.1.0 uses Home Assistant's current chat and tool APIs and requires Home Assistant 2026.10 or newer.

Assist and AI Tasks accept images only on compatible models. Image attachments are limited to four per request, 10 MiB each, and 20 MiB combined, and local/media-source inputs require administrator access.

## Service calls

### Basic text generation

```yaml
action: groq.generate_text
data:
  service_id: Home Summary
  prompt: Summarize the current home status for a dashboard notification.
  model: llama-3.1-8b-instant
  temperature: 0.2
response_variable: groq_text
```

### Select a named service

The `service_id` field is required for Text Generation response actions.

```yaml
action: groq.generate_text
data:
  service_id: Home Summary
  prompt: Write a short status update for the hallway dashboard.
response_variable: groq_text
```

### Structured outputs

Use `groq.generate_structured` when you want the response to follow a JSON Schema.

To configure service defaults, choose a compatible model, open the additional Text Generation options, and enable **Structured Outputs**. In v2.1.0, **Schema Name**, **Schema**, and **Strict** are shown as follows:

| Home Assistant version | Schema fields for compatible models |
| --- | --- |
| 2026.10 | Always visible, including while Structured Outputs is disabled. |
| 2026.11 and newer | Visible only while Structured Outputs is enabled. |

Disabling Structured Outputs preserves the saved schema, name, and strictness for later reuse. Switching to a model without Structured Outputs support clears those settings. These display rules apply to service configuration; direct actions still accept explicit schema arguments as shown below.

```yaml
action: groq.generate_structured
data:
  service_id: Home Summary
  prompt: Extract the room, device, and requested action from "turn off the kitchen lights".
  model: openai/gpt-oss-20b
  strict: true
  schema_name: home_intent
  schema:
    type: object
    properties:
      room:
        type: string
      device:
        type: string
      action:
        type: string
    required:
      - room
      - device
      - action
    additionalProperties: false
response_variable: groq_structured
```

<a href="images/generate-text-action.png" target="_blank" rel="noopener"><img src="images/generate-text-action.png" alt="Generate Text action" width="640"></a>

Explicit action arguments override service defaults. Omitted structured-output options inherit the service's configured schema name and strictness. Structured results are validated locally before they are returned or cached, including AI Task JSON fallback results. Schemas can use local references; remote schema fetching is disabled.

<a id="advanced-request-options"></a>

## Additional request options

The Text Generation setup flow and services support:

- model
- system prompt
- temperature
- maximum completion tokens
- top-p
- stop sequences
- seed
- service tier
- streaming Assist responses
- reasoning effort, reasoning format, and include-reasoning for supported models
- local response caching for supported models
- browser search for supported GPT-OSS models
- Compound built-in tools for `groq/compound` and `groq/compound-mini`
- structured outputs for supported models
- additional request body options

Use `request_body_options` for Groq chat completion fields that are not exposed as dedicated Home Assistant controls.

```yaml
action: groq.generate_text
data:
  service_id: Bedtime Writer
  prompt: Create a short goodnight message.
  model: openai/gpt-oss-20b
  request_body_options:
    user: home-assistant
    metadata:
      workflow: bedtime
response_variable: groq_text
```

Reasoning, local response caching, structured-output controls, and Home Assistant tool calls are gated by model capability. If an option is unavailable or rejected, choose a model that supports that capability. Invalid request-body values are reported in the configuration form.

### Compound built-in tools

Compound built-in tools are opt-in for `groq/compound` and `groq/compound-mini`. Leave the option empty to send an explicit empty allow-list and block Groq server-side web search, website visits, browser automation, code execution, and Wolfram Alpha.

Supported built-in tool IDs are:

- `web_search`
- `visit_website`
- `browser_automation`
- `code_interpreter`
- `wolfram_alpha`

`browser_automation` requires `web_search`. Enabling `visit_website`, `browser_automation`, or `wolfram_alpha` requests Groq's latest Compound system version.

Compound search domain filters can be supplied through `search_settings` in `request_body_options`.

## Local response caching

The **Local response cache** option stores matching service responses in Home Assistant and is opt-in per service. Disabling it remains effective even if another service on the same account enables it. Cached responses expire and share a 16 MiB serialized-content budget per account.

<a href="images/text-generation-cache-options.png" target="_blank" rel="noopener"><img src="images/text-generation-cache-options.png" alt="Local response cache option and description" width="560"></a>

This setting is separate from Groq's provider-side prompt caching. A local cache hit avoids a Groq request; provider prompt-cache reuse still involves a request and is reflected in the [provider cache sensors](Usage-and-Diagnostics). Browser search bypasses the local response cache.

Clear the account's local response cache when needed:

```yaml
action: groq.clear_cache
data:
  config_entry_id: YOUR_GROQ_ACCOUNT_ENTRY_ID
```

Select the account in Developer Tools -> Actions to obtain its stable `config_entry_id`.

## Browser search and citations

From v2.0.0, **Browser search** is available in the additional options for `openai/gpt-oss-20b`, `openai/gpt-oss-120b`, and `openai/gpt-oss-safeguard-20b`. It is off by default and allows Groq to search and browse public websites. Server-side tools may incur Groq charges and increase response time.

`groq.generate_text` accepts `browser_search: true` or `false` to override the service default for one call:

```yaml
action: groq.generate_text
data:
  service_id: Home Summary
  model: openai/gpt-oss-20b
  browser_search: true
  prompt: Find the latest Home Assistant release announcement and summarize its highlights.
response_variable: groq_search
```

Use a service with structured output disabled for this example. Browser search can coexist with exposed Home Assistant tools, but cannot be combined with structured output or a structured AI Task. Searches always bypass the local response cache.

Text action responses include a `citations` list of `{url, title}` objects when Groq supplies source annotations or search results. Access it as `{{ groq_search.citations }}`. Sources are also retained in Assist conversation trace metadata, including streamed responses; the integration does not append source URLs to spoken replies. Citations can be empty when the provider supplies no sources.

## Built-in fallback models

The setup flow prefers live Groq model discovery. If discovery is unavailable, the integration has built-in fallback model IDs including:

- `llama-3.1-8b-instant`
- `llama-3.3-70b-versatile`
- `meta-llama/llama-4-scout-17b-16e-instruct`
- `openai/gpt-oss-20b`
- `openai/gpt-oss-120b`
- `openai/gpt-oss-safeguard-20b`
- `qwen/qwen3-32b`
- `groq/compound`
- `groq/compound-mini`

Structured output is available only for compatible models. Reasoning and local response caching options are also only offered for models known to support them.

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Speech-to-Text](Speech-to-Text)
- [Text-to-Speech](Text-to-Speech)
- [Image Recognition](Image-Recognition)
- [Troubleshooting](Troubleshooting)
