<img src="images/banners/release-notes.png" alt="Release Notes banner" width="100%">

This page summarizes the 18 merged PRs after [#33](https://github.com/barneyonline/ha-groq/pull/33), through [#52](https://github.com/barneyonline/ha-groq/pull/52). It reflects the published v2.0.0 release on 5 September 2026.

For the complete project history, see the [changelog](https://github.com/barneyonline/ha-groq/blob/main/CHANGELOG.md) and [releases](https://github.com/barneyonline/ha-groq/releases).

## v2.0.0 — 5 September 2026

- **Speech:** optional transcription timestamps and metadata, plus `groq.translate_audio` for English translation using Whisper Large V3. Existing transcription calls retain their text response. See [Speech-to-Text](Speech-to-Text).
- **Usage:** seven disabled-by-default diagnostic sensors on Text Generation and Image Recognition devices. See [Usage and Diagnostics](Usage-and-Diagnostics).
- **Assist and search:** streaming with Home Assistant tools, opt-in GPT-OSS browser search, and source citations in text responses and Assist trace metadata. See [Text Generation](Text-Generation).
- **Configuration and requests:** preserve credentials and unrelated options, honor cleared Assist control, validate structured results and tool arguments, respect active/discovered models and per-service cache settings, and improve model-permission and rate-limit repairs.
- **Audio and resource handling:** bounded caches, media reads and ffmpeg output; shared identical speech requests; cancellation and unload cleanup. See [Text-to-Speech](Text-to-Speech) and [Troubleshooting](Troubleshooting).
- **Development:** matched Home Assistant 2026.6.0 and 2026.9.0 test environments, strict typing against installed Home Assistant source, stronger behavioral regressions, Black 26.3.1, and OIDC for CI uploads. See [Development](Development).

Source PRs: [#48 — configuration and reliability](https://github.com/barneyonline/ha-groq/pull/48), [#49 — formatting and CI uploads](https://github.com/barneyonline/ha-groq/pull/49), [#50 — behavioral and lifecycle tests](https://github.com/barneyonline/ha-groq/pull/50), [#51 — speech, usage, streaming, and search](https://github.com/barneyonline/ha-groq/pull/51), [#52 — release preparation](https://github.com/barneyonline/ha-groq/pull/52).

## v1.4.4 — 3 September 2026

Restored setup on Home Assistant 2026.9 by choosing the OpenAPI serializer that matches Home Assistant's schema type, while preserving support for older releases. Upgrade if logs report a missing `voluptuous_openapi` module. Local and CI tests also gained reusable prepared environments and coverage data.

Source PRs: [#46 — faster local and CI tests](https://github.com/barneyonline/ha-groq/pull/46), [#47 — Home Assistant 2026.9 compatibility and release](https://github.com/barneyonline/ha-groq/pull/47).

## v1.4.3 — 15 August 2026

Adding or editing service entries now automatically reloads the Groq account so Conversation, STT, and TTS entities appear in voice assistant pipelines.

Source PR: [#45 — Assist service discovery and release](https://github.com/barneyonline/ha-groq/pull/45).

## v1.4.2 — 15 August 2026

Camera access now honors caller permissions. Media-source and local-path inputs require administrator access, and attachment and provider-response sizes are bounded. Endpoint URLs are redacted from diagnostics. Performance tooling separates TTS synthesis, network latency, cache hits, and post-processing, and improves import and rate-limit measurements.

Source PRs: [#42 — security boundaries](https://github.com/barneyonline/ha-groq/pull/42), [#43 — performance measurements](https://github.com/barneyonline/ha-groq/pull/43), [#44 — release preparation](https://github.com/barneyonline/ha-groq/pull/44).

## v1.4.1 — 6 August 2026

Groq Assist agents advertise home-control support when a Home Assistant LLM API is selected, fixing the incorrect warning that the assistant cannot control the home. Configuration and documentation use clearer "additional" and "optional" terminology.

Source PRs: [#38 — Assist control capability](https://github.com/barneyonline/ha-groq/pull/38), [#39 — terminology](https://github.com/barneyonline/ha-groq/pull/39), [#40 — release preparation](https://github.com/barneyonline/ha-groq/pull/40).

## v1.4.0 — 17 July 2026

Runtime credential failures trigger reauthentication. Configured Groq services appear as Home Assistant service devices, errors use translated messages, and TTS cancellation and ffmpeg timeout cleanup are improved. Dark-mode brand icons were added. The quality-scale claim is explicitly self-assessed.

Source PRs: [#35 — dark-mode icons](https://github.com/barneyonline/ha-groq/pull/35), [#36 — Home Assistant lifecycle and conventions](https://github.com/barneyonline/ha-groq/pull/36), [#37 — release preparation](https://github.com/barneyonline/ha-groq/pull/37).

## v1.3.2 — 6 July 2026

Released the expanded TTS playback format, sample-rate, and speed controls and the Indonesian `id-ID` transcription hint from PR #33. These features were already covered by the earlier wiki update.

Source PR: [#34 — release preparation](https://github.com/barneyonline/ha-groq/pull/34).

## Related pages

- [Installation](Installation#updating)
- [Home](Home)
- [Troubleshooting](Troubleshooting)
