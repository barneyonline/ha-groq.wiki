<img src="images/banners/installation.png" alt="Installation banner" width="100%">

Use this page for first install, updates, initial account setup, and the screenshots needed to document the setup flow.

## Contents

- [Quick start](#quick-start)
- [Requirements and compatibility](#requirements-and-compatibility)
- [Installation](#installation)
- [Initial setup](#initial-setup)
- [Updating](#updating)
- [Removing the integration](#removing-the-integration)
- [Related pages](#related-pages)

## Quick start

1. Install Groq through HACS as a custom repository, or copy `custom_components/groq` manually.
2. Restart Home Assistant.
3. Add the **Groq** integration from Settings -> Devices and services -> Add integration.
4. Enter a friendly account name and a Groq API key from the [Groq Console](https://console.groq.com/).
5. Open the Groq integration page and add at least one named service entry.

## Requirements and compatibility

- A recent Home Assistant version with config subentry support.
- A Groq API key from the [Groq Console](https://console.groq.com/).
- Network access from Home Assistant to `https://api.groq.com`.
- `ffmpeg` on the Home Assistant host only if you enable Text-to-Speech audio normalization.

## Installation

### Recommended: HACS

| Step | Screenshot |
| --- | --- |
| 1. In Home Assistant, open HACS -> Integrations -> Custom repositories. Add `https://github.com/barneyonline/ha-groq` as an **Integration** repository. | <a href="images/hacs-custom-repository.png" target="_blank" rel="noopener"><img src="images/hacs-custom-repository.png" alt="HACS custom repository dialog for Groq" width="420"></a> |
| 2. Open the Groq repository entry in HACS and download it. | <a href="images/hacs-download-groq.png" target="_blank" rel="noopener"><img src="images/hacs-download-groq.png" alt="HACS Groq download dialog" width="420"></a> |
| 3. Restart Home Assistant when HACS prompts you. | <a href="images/hacs-restart-required.png" target="_blank" rel="noopener"><img src="images/hacs-restart-required.png" alt="HACS restart required prompt" width="420"></a> |
| 4. Go to Settings -> Devices and services -> Add integration and select **Groq**. | <a href="images/add-integration-select-groq.png" target="_blank" rel="noopener"><img src="images/add-integration-select-groq.png" alt="Add integration dialog showing Groq" width="420"></a> |

### Alternative: Manual copy

1. Download or clone the repository.
2. Copy `custom_components/groq` into your Home Assistant `custom_components` directory.

```text
<homeassistant_config_dir>/
  custom_components/
    groq/
      __init__.py
      manifest.json
      ...
```

3. Restart Home Assistant.
4. Go to Settings -> Devices and services -> Add integration -> **Groq**.
5. Enter a friendly account name and your Groq API key.

## Initial setup

The first setup flow creates a Groq account entry. Service-specific behavior is added afterwards from the integration page.

| Step | Screenshot |
| --- | --- |
| 1. Enter a friendly Groq account name and API key. | <a href="images/add-integration-account.png" target="_blank" rel="noopener"><img src="images/add-integration-account.png" alt="Groq account setup form" width="420"></a> |
| 2. Open the created Groq integration entry and use the service buttons at the top of the page. | <a href="images/add-service-buttons.png" target="_blank" rel="noopener"><img src="images/add-service-buttons.png" alt="Groq integration service buttons" width="420"></a> |
| 3. Choose the service button you want to add: Text Generation, Speech-to-Text, Text-to-Speech, or Image Recognition. | <a href="images/add-text-generation-service.png" target="_blank" rel="noopener"><img src="images/add-text-generation-service.png" alt="Text Generation service setup form" width="420"></a> |

Use [Account and Service Setup](Account-and-Service-Setup) for service names, multiple accounts, model discovery, and reauthentication.

## Updating

When installed through HACS, update the integration from HACS and restart Home Assistant.

For manual installs, replace the `custom_components/groq` directory with the updated version and restart Home Assistant.

After updating, review your service entries if release notes mention model, capability, or option changes.

## Removing the integration

- Go to Settings -> Devices and services -> Integrations.
- Locate **Groq** and delete the integration entry to remove the account and service entries.
- If installed through HACS, remove the HACS repository entry after deleting the integration from Home Assistant.

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Text Generation](Text-Generation)
- [Troubleshooting](Troubleshooting)
