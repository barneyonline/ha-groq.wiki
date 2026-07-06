<img src="images/banners/troubleshooting.png" alt="Troubleshooting banner" width="100%">

Use this page to diagnose authentication failures, missing services or models, cloud connectivity, rate limits, TTS audio issues, and safe issue reporting.

## Contents

- [Authentication issues](#authentication-issues)
- [Cannot connect](#cannot-connect)
- [Model is missing](#model-is-missing)
- [Service or entity is missing](#service-or-entity-is-missing)
- [Action target is missing](#action-target-is-missing)
- [Unsupported option](#unsupported-option)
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

<a href="images/groq-reauth-flow.png" target="_blank" rel="noopener"><img src="images/groq-reauth-flow.png" alt="Groq reauthentication flow" width="420"></a>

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

<a href="images/list-models-action.png" target="_blank" rel="noopener"><img src="images/list-models-action.png" alt="List Models action" width="640"></a>

## Service or entity is missing

The initial Groq setup flow creates only an account entry. Service-specific behavior appears after you add service entries from the integration page.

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

## Action target is missing

Groq response actions require explicit targets. If an automation that used to work starts failing after updating:

- add `service_id` to service-level actions: `groq.generate_text`, `groq.generate_structured`, `groq.analyze_image`, `groq.extract_text_from_image`, and `groq.transcribe_audio`
- add `config_entry_id` to account-level actions: `groq.clear_cache` and `groq.list_models`
- use Developer Tools -> Actions to pick the configured Groq service or account when you are unsure of the exact target value

## Unsupported option

Reasoning, prompt caching, and structured-output controls are gated by model capability. If an option is unavailable or rejected, choose a model that supports that capability.

For image, speech, and TTS services, the setup flow filters model choices by service type. If a manually entered model fails, verify it supports the selected Groq endpoint.

## Text-to-Speech audio processing fails

Direct single-part TTS output can use Groq-generated WAV, MP3, FLAC, OGG, or MULAW audio without `ffmpeg`. Audio normalization, Long TTS stitching, and processed playback conversion require `ffmpeg` on the Home Assistant host.

If processed TTS fails:

1. Disable audio normalization and Long TTS.
2. Try a short `tts.speak` message with a direct Groq output format.
3. Confirm `ffmpeg` is installed and available to Home Assistant.
4. Check Home Assistant logs for process errors.

## Rate limits

Groq account limits and model limits are enforced by Groq. The integration also includes local per-service free-tier protection, but that protection is not a complete account quota system.

If requests fail with rate-limit errors:

- reduce automation frequency
- use prompt caching where appropriate
- split heavy automations across separate named services only when that matches your account/project design
- check Groq account limits and the Groq status page

## Diagnostics

Download diagnostics from the Groq integration page when reporting issues.

Diagnostics include setup options, enabled service types, selected models, and runtime configuration. API keys are redacted.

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
