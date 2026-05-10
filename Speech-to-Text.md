# Speech-to-Text

Speech-to-Text services create Home Assistant STT entities for voice pipelines.

## Setup

1. Open the Groq integration page.
2. Choose Add Speech-to-Text.
3. Enter a friendly service name.
4. Select a Groq Whisper model.
5. Select a language hint.

## Built-In Fallback Models

The setup flow prefers live Groq model discovery. If discovery is unavailable, the integration has built-in fallback model IDs:

- `whisper-large-v3-turbo`
- `whisper-large-v3`

## Language Hints

The service can send a language hint to Groq for transcription. The default follows the Home Assistant language when available.

Built-in language options include:

- English: `en-US`, `en-GB`, `en`
- German: `de-DE`
- Spanish: `es-ES`
- French: `fr-FR`
- Italian: `it-IT`
- Portuguese: `pt-PT`
- Dutch: `nl-NL`
- Japanese: `ja-JP`
- Korean: `ko-KR`
- Chinese: `zh-CN`

## Home Assistant Voice Pipelines

After creating a Speech-to-Text service, select the generated Groq STT entity in a Home Assistant voice pipeline.
