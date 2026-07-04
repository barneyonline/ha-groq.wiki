<img src="images/banners/text-to-speech.png" alt="Text-to-Speech banner" width="100%">

Use this page to configure Groq Text-to-Speech entities backed by Orpheus models and call them through Home Assistant `tts.speak`.

## Contents

- [Setup](#setup)
- [Speak action](#speak-action)
- [Voices](#voices)
- [Vocal directions](#vocal-directions)
- [Playback format and audio processing](#playback-format-and-audio-processing)
- [Long TTS](#long-tts)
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
7. Choose a playback format.
8. Optionally enable audio normalization or Long TTS if `ffmpeg` is available.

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
    response_format: mp3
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

You can also type a custom vocal direction in supported flows. Vocal directions must be a single word. Choose `None` or clear the field to remove a default direction.

## Playback format and audio processing

Groq Orpheus requests are made as WAV. Home Assistant can serve the result as:

- `wav`: default, no conversion unless other audio processing is enabled.
- `mp3`: safest choice for most speakers, including HomePod and Apple TV targets.
- `flac`: lossless playback for supported speakers.

MP3 and FLAC playback use `ffmpeg`. Audio normalization also uses `ffmpeg` and can make generated audio more consistent on small speakers. If processed TTS fails, switch playback format to WAV, disable audio normalization and Long TTS, then check the host `ffmpeg` installation.

## Long TTS

Long TTS splits announcements that exceed the Groq Orpheus single-request limit into multiple chunks, sends them sequentially, and stitches the audio with `ffmpeg`.

Enable Long TTS only when you need longer announcements. It uses more CPU and more Groq request quota than a normal `tts.speak` call.

## Free-tier protection

The integration includes a local free-tier protection option for built-in Orpheus request, token, and character limits. This is a conservative local guard and does not replace Groq account-side rate limits.

## Built-in fallback models

The setup flow prefers live Groq model discovery. If discovery is unavailable, the integration has built-in fallback model IDs:

- `canopylabs/orpheus-v1-english`
- `canopylabs/orpheus-arabic-saudi`

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Speech-to-Text](Speech-to-Text)
- [Troubleshooting](Troubleshooting)
