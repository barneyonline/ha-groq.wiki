# Troubleshooting

## Invalid API Key

If setup fails with an authentication error:

1. Confirm the API key in the Groq Console.
2. Create a fresh key if needed.
3. Run the Groq reauthentication flow in Home Assistant.

API keys are redacted from diagnostics, but they should still never be posted in public issues.

## Cannot Connect

Check:

- Home Assistant can reach `https://api.groq.com`
- DNS works from the Home Assistant host
- no firewall or proxy is blocking outbound HTTPS
- Groq is not reporting an outage on the [Groq status page](https://groqstatus.com/)

## Model Is Missing

The setup flow discovers active models for the selected API key and filters them by service type.

If a model is missing:

- confirm the model is available to your Groq account
- confirm the model supports the service type you are adding
- retry setup later if Groq model discovery is temporarily unavailable

## Unsupported Option

Reasoning, prompt caching, and structured output controls are gated by model capability. If an option is unavailable or rejected, choose a model that supports that capability.

## Text-to-Speech Audio Normalization Fails

Audio normalization requires `ffmpeg` on the Home Assistant host.

If normalized TTS fails:

1. Disable audio normalization and test basic TTS.
2. Confirm `ffmpeg` is installed and available to Home Assistant.
3. Check Home Assistant logs for process errors.

## Rate Limits

Groq account limits and model limits are enforced by Groq. The integration also includes local free-tier protection for built-in Orpheus TTS limits, but that protection is not a complete account quota system.

If requests fail with rate-limit errors, reduce automation frequency, use caching where appropriate, or check Groq account limits.

## Diagnostics

Download diagnostics from the Groq integration page when reporting issues.

Diagnostics include setup options, enabled service types, selected models, and runtime configuration. API keys are redacted.

Do not include private prompts, camera images, generated audio, household data, or API keys in public issues.
