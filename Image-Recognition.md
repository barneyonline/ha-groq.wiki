<img src="images/banners/image-recognition.png" alt="Image Recognition banner" width="100%">

Use this page to configure Groq Image Recognition services for camera snapshots, Home Assistant media images, allowlisted local files, image URLs, and OCR-style prompts.

## Contents

- [Setup](#setup)
- [Analyze image action](#analyze-image-action)
- [Extract text action](#extract-text-action)
- [Image inputs](#image-inputs)
- [Built-in fallback models](#built-in-fallback-models)
- [Related pages](#related-pages)

## Setup

1. Open the Groq integration page.
2. Choose **Add Image Recognition**.
3. Enter a friendly service name.
4. Choose Qwen 3.8 27B when available. Optionally enable **Local response cache** for this service.
5. Optionally set a system prompt to guide answers.
6. Enable free-tier protection if you want this service paused locally after Groq reports a limit reset time.

| View | Screenshot |
| --- | --- |
| Image Recognition setup | <a href="images/image-recognition-setup.png" target="_blank" rel="noopener"><img src="images/image-recognition-setup.png" alt="Image Recognition setup form" width="420"></a> |
| Analyze Image action | <a href="images/analyze-image-action.png" target="_blank" rel="noopener"><img src="images/analyze-image-action.png" alt="Analyze Image action" width="420"></a> |

## Analyze image action

Use `groq.analyze_image` when you want the model to answer a question about an image. The action requires the Image Recognition `service_id`.

```yaml
action: groq.analyze_image
data:
  service_id: Front Camera Vision
  prompt: Describe anything unusual in this camera image.
  camera_entity_id: camera.front_yard
  model: qwen/qwen3.8-27b
response_variable: groq_image
```

You can also pass an image URL:

```yaml
action: groq.analyze_image
data:
  service_id: Front Camera Vision
  prompt: Describe anything unusual in this camera image.
  image_url: https://example.com/snapshot.jpg
response_variable: groq_image
```

### Structured camera results

For an automation that needs a number, configure the service with Qwen 3.8 and supply a schema. Replace the service and camera with your own. Read the validated count from `{{ delivery.data.parcel_count }}`. Omit the schema for a text response.

```yaml
action: groq.analyze_image
data:
  service_id: Front Camera Vision
  camera_entity_id: camera.front_yard
  prompt: Count visible delivery parcels.
  schema_name: delivery
  strict: true
  schema:
    type: object
    properties:
      parcel_count:
        type: integer
    required: [parcel_count]
    additionalProperties: false
response_variable: delivery
```

## Extract text action

Use `groq.extract_text_from_image` when you want OCR-style output from the configured Image Recognition service. The action requires the Image Recognition `service_id`.

```yaml
action: groq.extract_text_from_image
data:
  service_id: Entry OCR
  camera_entity_id: camera.entry_table
  prompt: Extract all visible text. Return only the text.
response_variable: groq_ocr
```

<a href="images/extract-text-from-image-action.png" target="_blank" rel="noopener"><img src="images/extract-text-from-image-action.png" alt="Extract Text From Image action" width="640"></a>

## Image inputs

The image actions support these input sources:

| Input | Use it for | Notes |
| --- | --- | --- |
| `camera_entity_id` | Current Home Assistant camera snapshot | Honors the invoking user's entity read permissions. |
| `image_file` | Home Assistant media image | Requires administrator access. Use the media selector from Developer Tools -> Actions. |
| `image_path` | Optional local file path | Requires administrator access and a path allowed in Home Assistant `allowlist_external_dirs`. |
| `image_url` | Public or data URL | Useful for webhook or externally hosted snapshots. |

Provide one image source per call.

The encoded request must fit within 20 MB, including text and history. Base64 encoding leaves less than 15 MB for source images.

Assist and AI Tasks allow 10 MiB per attachment. Current images take priority over retained history. Together they count toward the model limit of three images for Qwen 3.8, five for Muse Spark Open or four by default.

Image Recognition devices also offer optional [usage sensors](Usage-and-Diagnostics) for completed image analysis and OCR requests, token usage, and response time.

## Built-in fallback models

Setup uses `qwen/qwen3.8-27b` when discovery is unavailable. Muse Spark Open is an option when Groq returns it for your account.

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Text Generation](Text-Generation)
- [Troubleshooting](Troubleshooting)
