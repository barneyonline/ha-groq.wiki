<img src="images/banners/troubleshooting.png" alt="Troubleshooting banner" width="100%">

Use this page to diagnose authentication failures, missing services or models, cloud connectivity, rate limits, TTS audio issues, and safe issue reporting.

## Contents

- [Authentication issues](#authentication-issues)
- [Home Assistant version and upgrade failures](#home-assistant-version-and-upgrade-failures)
- [Home Assistant 2026.9 setup failure](#home-assistant-20269-setup-failure)
- [Cannot connect](#cannot-connect)
- [Model is missing](#model-is-missing)
- [Service or entity is missing](#service-or-entity-is-missing)
- [Assist cannot control the home](#assist-cannot-control-the-home)
- [Action target is missing](#action-target-is-missing)
- [Unsupported option](#unsupported-option)
- [Image or audio access fails](#image-or-audio-access-fails)
- [Text-to-Speech audio processing fails](#text-to-speech-audio-processing-fails)
- [Rate limits](#rate-limits)
- [Diagnostics](#diagnostics)
- [Support and issue reporting](#support-and-issue-reporting)
- [Privacy](#privacy)
- [Related pages](#related-pages)

## Authentication issues

If setup fails with an authentication error:

1. Confirm the API key in the [Groq Console](https://console.groq.com/).
2. Create a fresh key if needed.
3. Run the Groq reauthentication flow in Home Assistant.

API keys are redacted from diagnostics, but they should still never be posted in public issues.

Runtime credential failures also start reauthentication. Known organization or project model-permission errors instead create a model-specific repair: check that model's permissions in Groq Console before replacing a working key. Matching successful requests or removal of obsolete configuration clears the relevant recoverable repair without clearing other services' issues.

<a href="images/groq-reauth-flow.png" target="_blank" rel="noopener"><img src="images/groq-reauth-flow.png" alt="Groq reauthentication flow" width="420"></a>

## Home Assistant version and upgrade failures

Groq v2.1.0 requires Home Assistant `2026.10.0` or newer. If an update cannot load on an older Home Assistant installation, upgrade Home Assistant before installing this Groq release. Groq v2.0.1–v2.0.3 required `2026.9.0`; v2.0.0 required `2026.6.0`. See [Installation](Installation#updating).

If Home Assistant reports that an entry was created by a newer integration version, install a Groq version that supports that configuration. Groq also has a translated defensive migration error for unsupported configuration versions, but Home Assistant normally rejects a newer entry version before calling the integration's migration handler. The normal setup error may therefore come from Home Assistant itself.

## Home Assistant 2026.9 setup failure

For older installations, `ModuleNotFoundError: No module named 'voluptuous_openapi'` was fixed in Groq v1.4.4. If you remain on Home Assistant 2026.9, use a compatible Groq release through v2.0.3. To install v2.1.0, first upgrade Home Assistant to 2026.10 or newer. The current integration uses Probatio directly for schemas and tool descriptions; manually installing the legacy package is unnecessary.

## Cannot connect

Check:

- Home Assistant can reach `https://api.groq.com`
- DNS works from the Home Assistant host
- no firewall or proxy is blocking outbound HTTPS
- Groq is not reporting an outage on the [Groq status page](https://groqstatus.com/)

## Model is missing

The setup flow discovers active models for the selected API key and filters them by service type.

If a model is missing:

- confirm the model is available to your Groq account
- confirm the model supports the service type you are adding
- use `groq.list_models` with `config_entry_id` selected and `refresh` enabled to inspect the account model list
- retry setup later if Groq model discovery is temporarily unavailable

A successful empty or restricted discovery response is authoritative and can produce a "no compatible models" setup error. Built-in fallbacks are used when discovery fails, not to bypass an account's model list. Inactive models are rejected.

<a href="images/list-models-action.png" target="_blank" rel="noopener"><img src="images/list-models-action.png" alt="List Models action" width="640"></a>

## Service or entity is missing

The initial Groq setup flow creates only an account entry. Service-specific behavior appears after you add service entries from the integration page.

Since v1.4.3, adding or editing services automatically reloads the parent account so entities appear in Assist. Update older installations before relying on a manual reload workaround.

If the expected entity or service target is missing:

- open the Groq integration entry and confirm the service subentry exists
- reload the Groq integration entry
- confirm the service type matches the surface you expect
- check Home Assistant logs for setup errors

| Expected surface | Required service entry |
| --- | --- |
| Conversation entity or AI Task entity | Text Generation |
| STT entity for voice pipelines | Speech-to-Text |
| TTS entity for `tts.speak` | Text-to-Speech |
| `groq.analyze_image` or `groq.extract_text_from_image` defaults | Image Recognition |
| Usage diagnostic sensors | Text Generation or Image Recognition; sensors must be enabled manually |

Usage sensors are disabled by default and remain unknown until a completed generation request supplies measurements. See [Usage and Diagnostics](Usage-and-Diagnostics) for their scope and reset behavior.

## Assist cannot control the home

Select a Home Assistant LLM API in the Text Generation service's Assist control setting and use a tool-capable model. The integration advertises control support when an API is selected. Update to v1.4.1 or newer if Assist incorrectly says that a configured agent cannot control the home.

Clearing the selection disables those tools. Streaming with Home Assistant tools requires v2.0.0 or newer; incomplete or invalid streamed tool calls are rejected before execution.

## Action target is missing

Groq response actions require explicit targets. If an automation that used to work starts failing after updating:

- add `service_id` to service-level actions: `groq.generate_text`, `groq.generate_structured`, `groq.analyze_image`, `groq.extract_text_from_image`, `groq.transcribe_audio`, and `groq.translate_audio`
- add `config_entry_id` to account-level actions: `groq.clear_cache` and `groq.list_models`
- use Developer Tools -> Actions to pick the configured Groq service or account when you are unsure of the exact target value

## Unsupported option

Reasoning, local response caching, and structured-output controls are gated by model capability. If an option is unavailable or rejected, choose a model that supports that capability.

In Groq v2.1.0 on Home Assistant 2026.11 and newer, enable **Structured Outputs** to show **Schema Name**, **Schema**, and **Strict**. On 2026.10 those fields remain visible for compatible models. Turning the toggle off preserves saved schema settings; changing to an incompatible model clears them. See [Text Generation](Text-Generation#structured-outputs).

For image, speech, and TTS services, the setup flow filters model choices by service type. If a manually entered model fails, verify it supports the selected Groq endpoint.

Browser search requires a supported GPT-OSS model and cannot be combined with structured output. Transcription timestamps require `response_format: verbose_json`. Audio translation requires `whisper-large-v3` and supports English output only, without language or timestamp options. See [Text Generation](Text-Generation#browser-search-and-citations) and [Speech-to-Text](Speech-to-Text).

## Image or audio access fails

Camera inputs honor the invoking Home Assistant user's entity read permissions. Direct local paths and media-source image/audio inputs require administrator access; local paths must also be allowed in `allowlist_external_dirs`.

Reduce input size when a size-limit error appears: local audio uploads are limited to 25 MiB; camera, local, and inline image action inputs to 20 MiB. Assist and AI Task image attachments allow four attachments, up to 10 MiB each and 20 MiB combined.

## Text-to-Speech audio processing fails

Direct single-part TTS output can use Groq-generated WAV, MP3, FLAC, OGG, or MULAW audio without `ffmpeg`. Audio normalization, Long TTS stitching, and processed playback conversion require `ffmpeg` on the Home Assistant host.

If processed TTS fails:

1. Disable audio normalization and Long TTS.
2. Try a short `tts.speak` message with a direct Groq output format.
3. Confirm `ffmpeg` is installed and available to Home Assistant.
4. Check Home Assistant logs for process errors.

Processed audio output is limited to 64 MiB. Very long announcements can exceed that limit even when Long TTS is enabled; shorten or split the announcement. Hung or cancelled processing is cleaned up automatically.

## Rate limits

Groq account limits and model limits are enforced by Groq. The integration also includes local per-service free-tier protection, but that protection is not a complete account quota system.

If requests fail with rate-limit errors:

- reduce automation frequency
- use the local response cache where appropriate
- split heavy automations across separate named services only when that matches your account/project design
- check Groq account limits and the Groq status page

Wait for the reported reset window before retrying. Recovery is checked on a subsequent request; an error does not schedule an automatic replay of the failed action. Named services using the same account do not create extra account quota.

## Diagnostics

Download diagnostics from the Groq integration page when reporting issues.

Diagnostics include setup options, enabled service types, selected models, and runtime configuration. API keys, endpoint URLs, and prompt fields are redacted. Review the downloaded file before sharing it.

<a href="images/download-diagnostics.png" target="_blank" rel="noopener"><img src="images/download-diagnostics.png" alt="Groq integration menu showing Download diagnostics" width="280"></a>

## Support and issue reporting

Report issues at <https://github.com/barneyonline/ha-groq/issues>.

Before opening an issue:

- confirm Home Assistant version and integration version
- include which service type is affected
- include the selected model ID
- attach downloaded diagnostics if relevant
- include Home Assistant log excerpts around the failure

## Privacy

Do not include private prompts, camera images, generated audio, household data, local file paths containing sensitive names, or API keys in public issues.

## Related pages

- [Installation](Installation)
- [Account and Service Setup](Account-and-Service-Setup)
- [Text Generation](Text-Generation)
- [Speech-to-Text](Speech-to-Text)
- [Text-to-Speech](Text-to-Speech)
- [Image Recognition](Image-Recognition)
