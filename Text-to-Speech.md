# Text-to-Speech

Text-to-Speech services create Home Assistant TTS entities backed by Groq Orpheus models.

## Setup

1. Open the Groq integration page.
2. Choose Add Text-to-Speech.
3. Enter a friendly service name.
4. Select a Groq speech model.
5. Select a voice for that model.
6. Optionally choose a default vocal direction.
7. Optionally enable audio normalization.

## Service Call

Replace the entity ID with the Groq TTS entity created by your service.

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

## Built-In Fallback Models

The setup flow prefers live Groq model discovery. If discovery is unavailable, the integration has built-in fallback model IDs:

- `canopylabs/orpheus-v1-english`
- `canopylabs/orpheus-arabic-saudi`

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

## Vocal Directions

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

## Audio Normalization

Audio normalization converts generated output to normalized MP3 using `ffmpeg`. Enable it when you want more consistent loudness on small speakers.

The Home Assistant host must have `ffmpeg` available for normalization.

## Free-Tier Protection

The integration includes a local free-tier protection option for built-in Orpheus limits. This is a conservative local guard and does not replace Groq account-side rate limits.
