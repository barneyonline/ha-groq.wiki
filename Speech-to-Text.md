<img src="images/banners/speech-to-text.png" alt="Speech-to-Text banner" width="100%">

Use this page to configure Groq Speech-to-Text services for Home Assistant voice pipelines, audio transcription with timestamps, and translation into English.

## Contents

- [Setup](#setup)
- [Voice pipelines](#voice-pipelines)
- [Transcribe audio action](#transcribe-audio-action)
- [Timestamps and speech metadata](#timestamps-and-speech-metadata)
- [Translate audio into English](#translate-audio-into-english)
- [Audio inputs and permissions](#audio-inputs-and-permissions)
- [Language hints](#language-hints)
- [Built-in fallback models](#built-in-fallback-models)
- [Related pages](#related-pages)

## Setup

Speech-to-Text services create Home Assistant STT entities for voice pipelines.

1. Open the Groq integration page.
2. Choose **Add Speech-to-Text**.
3. Enter a friendly service name.
4. Select a Groq Whisper model.
5. Select a language hint.
6. Optionally enter names and specialist terms under **Vocabulary and context**. Avoid commands because Whisper may repeat them during silence and Assist could act on them.
7. Enable free-tier protection if you want this service paused locally after Groq reports a limit reset time.

| View | Screenshot |
| --- | --- |
| Speech-to-Text setup | <a href="images/speech-to-text-setup.png" target="_blank" rel="noopener"><img src="images/speech-to-text-setup.png" alt="Speech-to-Text setup form" width="420"></a> |
| Generated STT entity | <a href="images/speech-to-text-entity.png" target="_blank" rel="noopener"><img src="images/speech-to-text-entity.png" alt="Groq Speech-to-Text entity" width="420"></a> |

## Voice pipelines

After creating a Speech-to-Text service, select the generated Groq STT entity in a Home Assistant voice pipeline.

Adding or changing a service automatically reloads the Groq account so the entity becomes available to Assist. The voice pipeline continues to receive plain text; timestamp options apply to the direct transcription action.

<a href="images/speech-to-text-voice-pipeline.png" target="_blank" rel="noopener"><img src="images/speech-to-text-voice-pipeline.png" alt="Voice pipeline using Groq Speech-to-Text and Text-to-Speech" width="420"></a>

## Transcribe audio action

Use `groq.transcribe_audio` from Developer Tools -> Actions, scripts, or automations when you want to transcribe an audio file outside the normal voice pipeline. The action requires the Speech-to-Text `service_id`.

```yaml
action: groq.transcribe_audio
data:
  service_id: Voice Pipeline STT
  audio_file: media-source://media_source/local/recording.wav
  language: en-US
  prompt: Home Assistant, Zigbee and Philips Hue.
response_variable: groq_transcript
```

Assist and transcription use the saved vocabulary hint. Set `prompt` to override it for one call or `prompt: ""` to clear it for that call. Translation ignores the saved hint and accepts a separate English prompt.

<a href="images/transcribe-audio-action.png" target="_blank" rel="noopener"><img src="images/transcribe-audio-action.png" alt="Transcribe Audio action" width="640"></a>

## Timestamps and speech metadata

From v2.0.0, set `response_format: verbose_json` to request additional metadata. Existing calls can leave this field empty or use `json` to keep the normal text response.

```yaml
action: groq.transcribe_audio
data:
  service_id: Voice Pipeline STT
  audio_file: media-source://media_source/local/recording.wav
  response_format: verbose_json
  timestamp_granularities:
    - word
    - segment
response_variable: groq_transcript
```

`timestamp_granularities` accepts `word`, `segment`, or both, and requires `verbose_json`. Leave it empty if you do not need explicit timestamp granularity.

The response contains `text`, `model`, `language`, and `filename`. Verbose responses also retain `duration`, `segments`, and `words` when Groq supplies them; the detected language replaces the configured hint when present. Read the transcript with `{{ groq_transcript.text }}`.

Segment metadata can include `avg_logprob`, `compression_ratio`, and `no_speech_prob`. These help diagnose recognition problems but do not guarantee transcript accuracy. Missing provider fields are not synthesized.

## Translate audio into English

Use `groq.translate_audio` with an existing Speech-to-Text `service_id`:

```yaml
action: groq.translate_audio
data:
  service_id: Voice Pipeline STT
  audio_file: media-source://media_source/local/recording.wav
response_variable: groq_translation
```

The action uses that service's account and free-tier protection, but defaults to `whisper-large-v3` even if the service normally uses `whisper-large-v3-turbo`. Leave **Model** empty or select `whisper-large-v3`; Turbo is not supported for translation.

The translated English text is in `{{ groq_translation.text }}`. Translation does not accept a language selector, response-format option, or timestamps. Transcription language hints do not change the translation target language.

<a href="images/translate-audio-action.png" target="_blank" rel="noopener"><img src="images/translate-audio-action.png" alt="Translate Audio action using the selected Speech-to-Text service" width="640"></a>

## Audio inputs and permissions

Provide one audio source: `audio_file` for a media-source selection, or `audio_path` for a local file on the Home Assistant host. Both transcription and translation require administrator access for these inputs. Local paths must also be allowed by Home Assistant's `allowlist_external_dirs`.

Direct transcription and translation uploads are limited to 25 MB including any WAV header.

### Long recordings

For transcription only, use local `ffmpeg` and `long_recording: true` for files up to **64 MiB and 30 minutes**. Use the default JSON format without timestamps. Overlapping chunks can increase usage and repeat or omit words at the joins.

```yaml
action: groq.transcribe_audio
data:
  service_id: Voice Pipeline STT
  audio_path: /media/recording.m4a
  long_recording: true
response_variable: groq_transcript
```

## Language hints

Assist, service setup and `groq.transcribe_audio` offer 44 languages and 66 locale choices, including Hungarian, Polish and Catalan. New services match regional settings where possible. Existing services keep their language.

Choose the locale used by your Assist pipeline. Groq receives a language hint such as `en` for Australian English (`en-AU`) or `pt` for Brazilian Portuguese (`pt-BR`).

## Built-in fallback models

The setup flow prefers live Groq model discovery. If discovery is unavailable, the integration has built-in fallback model IDs:

- `whisper-large-v3-turbo`
- `whisper-large-v3`

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Text Generation](Text-Generation)
- [Text-to-Speech](Text-to-Speech)
- [Troubleshooting](Troubleshooting)
