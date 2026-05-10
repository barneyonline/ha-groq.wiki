<img src="images/banners/account-and-service-setup.png" alt="Account and Service Setup banner" width="100%">

Use this page to understand Groq account entries, service subentries, model discovery, and reauthentication.

## Contents

- [Account entry](#account-entry)
- [Multiple accounts](#multiple-accounts)
- [Service entries](#service-entries)
- [Model discovery](#model-discovery)
- [Reauthentication](#reauthentication)
- [Related pages](#related-pages)

## Account entry

Add a Groq account from Settings -> Devices and services -> Add integration -> **Groq**.

The setup flow asks for:

- **Name**: a friendly label for the Groq account, API key, or billing project.
- **Groq API key**: the key used by services created under this account.

The API key is stored by Home Assistant and redacted from diagnostics.

| Step | Screenshot |
| --- | --- |
| Add the Groq integration. | <a href="images/add-integration-select-groq.png" target="_blank" rel="noopener"><img src="images/add-integration-select-groq.png" alt="Add integration dialog showing Groq" width="420"></a> |
| Enter the account name and Groq API key. | <a href="images/add-integration-account.png" target="_blank" rel="noopener"><img src="images/add-integration-account.png" alt="Groq account setup form" width="420"></a> |

## Multiple accounts

Add another Groq account when you want to separate:

- API keys
- Groq projects
- billing or rate-limit pools
- production and testing services

Services use the API key from their parent Groq account.

## Service entries

After adding an account, open the Groq integration page and choose one of the service-specific buttons:

- **Add Text Generation**
- **Add Speech-to-Text**
- **Add Text-to-Speech**
- **Add Image Recognition**

Each service has a friendly name. Home Assistant uses that name for generated entities and for selecting defaults when service calls do not explicitly name a Groq account or service.

| Service type | Home Assistant surface | Main guide |
| --- | --- | --- |
| Text Generation | Conversation entity, AI Task entity, `groq.generate_text`, `groq.generate_structured` | [Text Generation](Text-Generation) |
| Speech-to-Text | STT entity for voice pipelines, `groq.transcribe_audio` | [Speech-to-Text](Speech-to-Text) |
| Text-to-Speech | TTS entity for `tts.speak` | [Text-to-Speech](Text-to-Speech) |
| Image Recognition | `groq.analyze_image`, `groq.extract_text_from_image` | [Image Recognition](Image-Recognition) |

| Step | Screenshot |
| --- | --- |
| Open the Groq integration page and use the service buttons at the top of the page. | <a href="images/add-service-buttons.png" target="_blank" rel="noopener"><img src="images/add-service-buttons.png" alt="Groq integration service buttons" width="420"></a> |
| Complete the service setup form. | <a href="images/add-text-generation-service.png" target="_blank" rel="noopener"><img src="images/add-text-generation-service.png" alt="Text Generation service setup form" width="420"></a> |

## Model discovery

During service setup, the integration asks Groq for active models available to the selected API key and filters them by service type.

Built-in model lists are used as a fallback when discovery is unavailable. Because Groq model availability can change, the list shown in your setup flow may differ from the built-in fallback list.

Use `groq.list_models` from Developer Tools -> Actions when you need to inspect model data for a configured account.

<a href="images/list-models-action.png" target="_blank" rel="noopener"><img src="images/list-models-action.png" alt="List Models action" width="640"></a>

## Reauthentication

If Groq reports that credentials are invalid, Home Assistant starts a reauthentication flow. Enter a new API key to keep existing services attached to the same account entry.

<a href="images/groq-reauth-flow.png" target="_blank" rel="noopener"><img src="images/groq-reauth-flow.png" alt="Groq reauthentication flow" width="420"></a>

## Related pages

- [Installation](Installation)
- [Text Generation](Text-Generation)
- [Speech-to-Text](Speech-to-Text)
- [Text-to-Speech](Text-to-Speech)
- [Image Recognition](Image-Recognition)
- [Troubleshooting](Troubleshooting)
