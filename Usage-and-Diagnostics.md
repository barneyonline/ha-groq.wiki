<img src="images/banners/usage-and-diagnostics.png" alt="Usage and Diagnostics banner" width="100%">

Use this page to enable and interpret the optional usage sensors added in v2.0.0.

## Enable sensors

1. Open Settings -> Devices and services -> **Groq**.
2. Open a Text Generation or Image Recognition service device.
3. Open its entity list, including disabled entities.
4. Enable the diagnostic sensors you want to use.

All seven sensors are disabled by default. They update when the integration completes a generation request; enabling them does not poll Groq or make extra API calls.

<a href="images/usage-sensors-disabled.png" target="_blank" rel="noopener"><img src="images/usage-sensors-disabled.png" alt="Groq device Diagnostic section listing the seven usage sensors" width="420"></a>

## Measurements

| Sensor | Meaning |
| --- | --- |
| Successful generation requests | Completed Groq generation requests for this service since the account runtime started. |
| Last input tokens | Provider-reported prompt tokens for the latest completed request. |
| Last output tokens | Provider-reported completion tokens for the latest completed request. |
| Last total tokens | Provider-reported total tokens for the latest completed request. |
| Last cached input tokens | Prompt tokens served from Groq's provider cache on the latest request. |
| Last response time | Provider-reported total request time in seconds. |
| Last provider cache hit rate | Cached input tokens divided by input tokens, expressed as a percentage for the latest request. |

These measurements cover Text Generation actions, Assist, AI Tasks, and Image Recognition actions. Each completed Assist tool round can count as a separate request. STT and TTS usage is not included.

The request counter resets on integration reload or Home Assistant restart. Measurements start as unknown, and missing provider values remain unknown rather than carrying over from a previous request. Token and time sensors describe the latest request, not accumulated totals. Response time is Groq's measurement, not end-to-end Home Assistant or speaker latency.

A local response-cache hit makes no provider request and does not increment the counter. Groq provider-cache hits still count as requests. These sensors do not measure organization-wide usage, billing, or remaining quota; use Groq Console for account-level information.

Sensors retain no prompts, generated responses, or source URLs. For downloadable integration diagnostics and issue reporting, see [Troubleshooting](Troubleshooting#diagnostics).

Matching text or image requests can share one in-flight request when local caching is enabled. If Groq reports which token limit was reached, integration diagnostics distinguish input from output throttling.

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Text Generation](Text-Generation)
- [Image Recognition](Image-Recognition)
- [Troubleshooting](Troubleshooting)
