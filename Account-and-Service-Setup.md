# Account and Service Setup

## Groq Account Entry

Add a Groq account from Settings -> Devices & services -> Add integration -> Groq.

The setup flow asks for:

- Name: a friendly label for the Groq account, API key, or billing project
- Groq API key: the key used by services created under this account

The API key is stored by Home Assistant and is redacted from diagnostics.

## Multiple Accounts

Add another Groq account when you want to separate:

- API keys
- Groq projects
- billing or rate-limit pools
- production and testing services

Services use the API key from their parent Groq account.

## Service Entries

After adding an account, open the Groq integration page and choose one of the service-specific buttons:

- Add Text Generation
- Add Speech-to-Text
- Add Text-to-Speech
- Add Image Recognition

Each service has a friendly name. Home Assistant uses the name for generated entities and for selecting defaults when service calls do not explicitly name a config entry or service ID.

## Model Discovery

During service setup, the integration asks Groq for active models available to the selected API key and filters them by service type.

Built-in model lists are used as a fallback when model discovery is unavailable. Because Groq model availability can change, the list shown in your setup flow may differ from the built-in fallback list.

## Reauthentication

If Groq reports that credentials are invalid, Home Assistant starts a reauthentication flow. Enter a new API key to keep existing services attached to the same account entry.
