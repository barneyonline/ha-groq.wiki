<img src="images/banners/home.png" alt="Groq Home Assistant banner" width="100%">

Use this wiki to install the Groq integration, add named AI services, choose the right Home Assistant surface, and troubleshoot Groq API or model issues.

This wiki covers [v2.1.0](https://github.com/barneyonline/ha-groq/releases/tag/v2.1.0), released on 24 October 2026, and repository development changes through [PR #66](https://github.com/barneyonline/ha-groq/pull/66). See [Release Notes](Release-Notes) for release history and upgrade guidance.

> [!IMPORTANT]
> This is an unofficial community project. It is not affiliated with, endorsed by, or supported by Groq.
>
> Groq model availability, account limits, rate limits, and feature support can vary by Groq account, project, and model.

## Common tasks

| Task | Start here |
| --- | --- |
| Install through HACS or manually | [Installation](Installation) |
| Add an API key and named service entries | [Account and Service Setup](Account-and-Service-Setup) |
| Use Assist, AI Tasks, streaming tools, browser search, citations, structured outputs, or local response caching | [Text Generation](Text-Generation) |
| Use voice pipelines, transcribe with timestamps, or translate recorded speech into English | [Speech-to-Text](Speech-to-Text) |
| Generate speech through `tts.speak`, including Groq output formats, sample rate, speed, and Long TTS | [Text-to-Speech](Text-to-Speech) |
| Analyze camera snapshots, media images, local images, image URLs, OCR prompts, or Qwen vision models | [Image Recognition](Image-Recognition) |
| Fix auth, model, rate-limit, TTS, or diagnostics issues | [Troubleshooting](Troubleshooting) |
| Enable request, token, response-time, and provider-cache sensors | [Usage and Diagnostics](Usage-and-Diagnostics) |
| Run tests or contribute changes | [Development](Development) |

## Release links

- [Latest release](https://github.com/barneyonline/ha-groq/releases)
- [Repository](https://github.com/barneyonline/ha-groq)
- [Issues](https://github.com/barneyonline/ha-groq/issues)
- [Groq Console](https://console.groq.com/)
- [Groq status](https://groqstatus.com/)

## Requirements

- Home Assistant `2026.10.0` or newer. Upgrade Home Assistant before installing Groq v2.1.0.
- A Groq API key from the [Groq Console](https://console.groq.com/).
- Network access from Home Assistant to `https://api.groq.com`.
- Optional: `ffmpeg` on the Home Assistant host if you enable TTS audio normalization, Long TTS, or processed playback conversion.

## Action targets

Groq response actions require explicit targets. Use `service_id` for service-level actions such as `groq.generate_text`, `groq.analyze_image`, and `groq.transcribe_audio`. Use `config_entry_id` for account-level actions such as `groq.clear_cache` and `groq.list_models`.

## Install

- [Installation](Installation)
- [Account and Service Setup](Account-and-Service-Setup)

## Operate

- [Text Generation](Text-Generation)
- [Speech-to-Text](Speech-to-Text)
- [Text-to-Speech](Text-to-Speech)
- [Image Recognition](Image-Recognition)
- [Usage and Diagnostics](Usage-and-Diagnostics)

## Troubleshoot

- [Troubleshooting](Troubleshooting)

## Technical and development

- [Development](Development)
- [Release Notes](Release-Notes)
