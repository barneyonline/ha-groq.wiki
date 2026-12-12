<img src="images/banners/release-notes.png" alt="Release Notes banner" width="100%">

For full details, see the [changelog](https://github.com/barneyonline/ha-groq/blob/main/CHANGELOG.md) and [user guide](https://github.com/barneyonline/ha-groq/blob/v2.5.0/docs/user-guide.md).

## [v2.5.0](https://github.com/barneyonline/ha-groq/releases/tag/v2.5.0) — 12 December 2026

**Upgrade Home Assistant to 2026.12.0 or newer first.** Existing services keep their models. Check **Settings → System → Repairs** for retired models, permissions and terms.

- Replace Compound or Compound Mini with GPT-OSS 20B or 120B for [browser search](Text-Generation#browser-search-and-citations).
- Use Qwen 3.8 27B for images with Assist tools or [structured camera results](Image-Recognition#structured-camera-results). Image limits include retained history and the 20 MB encoded request.
- [Speech recognition](Speech-to-Text) now offers 44 languages and 66 locales. Direct uploads allow 25 MB. Long transcription supports up to 64 MiB and 30 minutes with local `ffmpeg`.
- Orpheus matches the selected language and voices. Vocal directions apply only to English. Playback conversion may require `ffmpeg`.
- Fixes cover tool validation, media picker inputs, service selection, saved options and speech playback.

## v2.4.0–v2.4.2

Assist and AI Tasks accept up to 64 tool calls per round and share eight concurrent calls per account. Repairs link to affected services. Matching requests can share work, and speech recognition adds Polish.

## v2.3.0–v2.3.1

The minimum rose to Home Assistant 2026.11.0. These releases added Marketplace installation guidance, conditional settings and Hungarian speech recognition. They also improved image history handling and tool cancellation.

## v2.2.0–v2.2.3

**Vocabulary and context** helps Whisper recognise names and specialist terms. Maintenance releases improved speech request accounting, temporary file cleanup, streaming and model refreshes.

## v2.1.0 — 24 October 2026

- **Breaking change:** Home Assistant `2026.10.0` or newer is required. Upgrade Home Assistant before installing this release. See [Installation](Installation#updating).
- **Structured Outputs:** on Home Assistant 2026.11 and newer, **Schema Name**, **Schema**, and **Strict** appear only while Structured Outputs is enabled for a compatible model. On 2026.10, these fields remain visible for compatible models. Disabling the toggle preserves saved values; changing to an incompatible model clears them. See [Text Generation](Text-Generation#structured-outputs).
- **Home Assistant APIs:** Assist, tool results, config forms, actions, and AI Task structures use current Home Assistant and Probatio APIs. Obsolete compatibility paths were removed.
- **Performance:** cache packaged action descriptions, reuse service choices across matching actions, and avoid buffering streamed Assist text twice.
- **Development:** both Docker environments now verify Home Assistant `2026.10.0` with pytest helper `0.13.371`. Conditional-field tests cover marker contracts and persistence; Home Assistant 2026.11 frontend rendering is outside the pinned harness. See [Development](Development#home-assistant-api-contracts).

Source PRs: [#64 — conditional Structured Outputs fields](https://github.com/barneyonline/ha-groq/pull/64), [#62 — Home Assistant 2026.10 and Probatio](https://github.com/barneyonline/ha-groq/pull/62), [#65 — release preparation](https://github.com/barneyonline/ha-groq/pull/65).

## v2.0.3 — 5 October 2026

Added **Romanian** (`ro-RO`) to Speech-to-Text service configuration and `groq.transcribe_audio`, allowing Groq STT in Romanian Assist pipelines. Romanian Home Assistant locales default to `ro-RO`, and requests send the base language hint `ro` to Groq. Both built-in Whisper models support this configuration. See [Speech-to-Text](Speech-to-Text#language-hints).

Source PRs: [#60 — Romanian STT support](https://github.com/barneyonline/ha-groq/pull/60), [#61 — release preparation](https://github.com/barneyonline/ha-groq/pull/61). See the [published release](https://github.com/barneyonline/ha-groq/releases/tag/v2.0.3) for its publication date; the changelog entry is dated 4 October.

## v2.0.2 — 1 October 2026

Updated the streaming test double to match Home Assistant's tool-result contract, restoring compatibility checks against Home Assistant 2026.10. Removed duplicate GitHub Actions push checks for release branches while retaining pull-request and main-branch checks. These changes affect testing and CI.

Source PRs: [#56 — release CI triggers](https://github.com/barneyonline/ha-groq/pull/56), [#57 — streaming test contract](https://github.com/barneyonline/ha-groq/pull/57), [#58 — release preparation](https://github.com/barneyonline/ha-groq/pull/58).

## v2.0.1 — 27 September 2026

- **Breaking change:** raised the minimum Home Assistant version to `2026.9.0`.
- **Assist and AI Tasks:** support Home Assistant 2026.10 tool results, preserving tool failure status without reading deprecated chat-log properties, while retaining 2026.9 support in this release.
- **Configuration versions:** added a translated defensive migration error for unsupported entry versions. Home Assistant normally rejects newer versions before calling the migration handler, so ordinary setup continues to show Home Assistant's own error. See [Troubleshooting](Troubleshooting#home-assistant-version-and-upgrade-failures).

Source PRs: [#53 — minimum version and migration message](https://github.com/barneyonline/ha-groq/pull/53), [#54 — Home Assistant tool results](https://github.com/barneyonline/ha-groq/pull/54), [#55 — release preparation](https://github.com/barneyonline/ha-groq/pull/55).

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
