<img src="images/banners/text-to-speech.png" alt="Text-to-Speech banner" width="100%">

Use this page to configure Groq Text-to-Speech entities backed by Orpheus models and call them through Home Assistant `tts.speak`.

## Contents

- [Setup](#setup)
- [Speak action](#speak-action)
- [Voices](#voices)
- [Vocal directions](#vocal-directions)
- [Audio normalization](#audio-normalization)
- [Free-tier protection](#free-tier-protection)
- [Built-in fallback models](#built-in-fallback-models)
- [Related pages](#related-pages)

## Setup

Text-to-Speech services create Home Assistant TTS entities.

1. Open the Groq integration page.
2. Choose **Add Text-to-Speech**.
3. Enter a friendly service name.
4. Select a Groq speech model.
5. Select a voice for that model.
6. Optionally choose a default vocal direction.
7. Optionally enable audio normalization.

| View | Screenshot |
| --- | --- |
| Text-to-Speech setup | <a href="images/text-to-speech-setup.png" target="_blank" rel="noopener"><img src="images/text-to-speech-setup.png" alt="Text-to-Speech setup form" width="420"></a> |
| Generated TTS entity | <a href="images/text-to-speech-entity.png" target="_blank" rel="noopener"><img src="images/text-to-speech-entity.png" alt="Groq Text-to-Speech entity" width="420"></a> |

## Speak action

Replace the entity ID with the Groq TTS entity created by your named Text-to-Speech service.

```yaml
action: tts.speak
target:
  entity_id: tts.groq_text_to_speech
data:
  cache: true
  media_player_entity_id: media_player.living_room_speaker
  message: The front door has been open for five minutes.
  options:
    voice: hannah
    vocal_directions: calm
```

<a href="images/tts-speak-action.png" target="_blank" rel="noopener"><img src="images/tts-speak-action.png" alt="Speak action using text-to-speech" width="640"></a>

## Voices

English Orpheus voices:

- `autumn`
- `diana`
- `hannah`
- `austin`
- `daniel`
- `troy`

Arabic Saudi Orpheus voices:

- `abdullah`
- `fahad`
- `sultan`
- `lulwa`
- `noura`
- `aisha`

Changing the model clears voices that are not available for the new model.

## Vocal directions

Vocal directions control delivery style. Built-in presets include:

- `cheerful`
- `friendly`
- `warm`
- `professional`
- `calm`
- `excited`
- `whisper`
- `dramatic`

You can also type a custom vocal direction in supported flows.

## Audio normalization

Audio normalization converts generated output to normalized MP3 using `ffmpeg`. Enable it when you want more consistent loudness on small speakers.

The Home Assistant host must have `ffmpeg` available for normalization. If normalized TTS fails, disable audio normalization and test basic TTS before checking the host `ffmpeg` installation.

## Free-tier protection

The integration includes a local free-tier protection option for built-in Orpheus limits. This is a conservative local guard and does not replace Groq account-side rate limits.

## Built-in fallback models

The setup flow prefers live Groq model discovery. If discovery is unavailable, the integration has built-in fallback model IDs:

- `canopylabs/orpheus-v1-english`
- `canopylabs/orpheus-arabic-saudi`

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Speech-to-Text](Speech-to-Text)
- [Troubleshooting](Troubleshooting)
