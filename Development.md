<img src="images/banners/development.png" alt="Development banner" width="100%">

Use this page as a contributor map for the Groq integration source layout, runtime shape, test harness, and safety rules.

## Contents

- [Runtime shape](#runtime-shape)
- [Repository layout](#repository-layout)
- [Test harness](#test-harness)
- [CI parity checks](#ci-parity-checks)
- [Home Assistant API contracts](#home-assistant-api-contracts)
- [Performance measurements](#performance-measurements)
- [Development notes](#development-notes)
- [Related pages](#related-pages)

## Runtime shape

The integration creates one Groq account config entry and one or more service subentries. Service subentries determine which Home Assistant platforms are set up and which Groq response services have usable defaults.

```mermaid
flowchart TD
    A["Config flow"] --> B["Groq account entry"]
    B --> C["Service subentries"]
    C --> D["Runtime data"]
    D --> E["Groq API client"]
    D --> F["Conversation entity"]
    D --> G["AI Task entity"]
    D --> H["STT entity"]
    D --> I["TTS entity"]
    D --> J["Response services"]
    D --> L["Usage diagnostic sensors"]
    E --> K["Groq cloud APIs"]
```

## Repository layout

Integration source lives in `custom_components/groq/`.

Important modules:

- `config_flow.py`: account setup, reauthentication, options, and service subentry flows
- `flow_schemas.py`: Probatio form schemas, model-capability filtering, and conditional Structured Outputs fields
- `api.py`: shared async Groq API client
- `model_registry.py`: model capability discovery and fallback metadata
- `feature_registry.py`: feature definitions
- `services.py`: Home Assistant response services
- `conversation.py`: Text Generation and Assist support
- `ai_task.py`: AI Task support
- `chat.py`: shared Home Assistant chat adapters and tool validation
- `streaming.py`: streamed response and tool-call assembly
- `structured.py`: local structured-result validation without remote schema fetching
- `text_generation.py`: shared generation option resolution and validation
- `citations.py`: provider source normalization
- `sensor.py` and `usage.py`: push-based, per-service diagnostic measurements
- `stt.py`: Speech-to-Text entity
- `tts.py`: Text-to-Speech entity, Long TTS, playback conversion, and audio processing
- `audio_files.py`: temporary audio file ownership and bounded subprocess I/O
- `compound_tools.py`: Compound built-in tool allow-list validation
- `prompt_cache.py`: local text-generation response cache
- `repairs.py`: Home Assistant repair flow support
- `diagnostics.py`: redacted diagnostics

Tests live under `tests/components/groq/`.

See the repository's [architecture notes](https://github.com/barneyonline/ha-groq/blob/main/docs/architecture.md) for request flows, lifecycle ownership, and resource limits.

## Test harness

Run these commands from a clone of the integration repository. Tests run in the pinned Home Assistant Docker harness:

```bash
scripts/test
```

Run a targeted test command:

```bash
scripts/test python -m pytest tests/components/groq -q
```

The wrapper reuses a per-worktree container and rebuilds only when resolved Docker inputs change. Use `scripts/test --prepare` to prepare it without running tests and `scripts/test --stop` to remove it.

The primary and minimum-version environments currently both use Home Assistant `2026.10.0` with `pytest-homeassistant-custom-component==0.13.371`. The minimum environment remains a separate container with its own requirements file:

```bash
scripts/test --minimum python -m pytest tests/components/groq -q
scripts/test --minimum --stop
```

Both environments verify the installed Core and test-helper versions. An `HA_IMAGE` override must match its helper dependencies; incompatible environments fail before tests run.

The disposable Docker test image removes the unrelated bundled `surepy` package because its Rich dependency conflicts with the Home Assistant test helper. Dependency validation remains enabled. This adjustment applies only to the test image.

## CI parity checks

```bash
scripts/test pre-commit run --all-files
scripts/strict-typing
scripts/test python scripts/check_ha_typing.py
scripts/test --minimum python scripts/check_ha_typing.py
scripts/test python scripts/validate_quality_scale.py
scripts/test python scripts/importtime_profile.py --strict-integration-warnings
scripts/test python -m pytest --cov=custom_components.groq --cov-report=term-missing --cov-report=xml --cov-fail-under=100 --junitxml=junit.xml -o junit_family=legacy
git diff --check
```

Keep the 100% integration and changed-module coverage gates. CI reuses full-suite coverage data for changed-file enforcement. Strict typing checks the installed Home Assistant source, with positive and negative contract probes and separate caches for different environments.

The Docker environments and pre-commit hook use Black `26.10.1` on the current main branch, updated after v2.1.0 in [PR #66](https://github.com/barneyonline/ha-groq/pull/66). CI coverage and test-result uploads use OIDC, including Dependabot runs, while retaining fork restrictions and failure gates. Release branches rely on pull-request checks and main-branch checks after merge; separate release-branch push triggers were removed to avoid duplicate runs.

## Home Assistant API contracts

Groq v2.1.0 requires Home Assistant 2026.10. Config forms, action validation, AI Task structures, and tool descriptions use Probatio directly. Assist uses Home Assistant's prepared ChatLog prompt and current tool-result data, preserving error flags in both Assist and AI Tasks. Older serializer and chat API compatibility paths have been removed.

Structured Outputs schema fields use Home Assistant's conditional visibility markers when available, with ordinary Probatio optional fields on 2026.10. Tests cover the visibility-marker contract with a test double, saved settings when hidden fields are omitted, validation retries, model changes, and real 2026.10 flows. The pinned harness does not verify Home Assistant 2026.11 frontend rendering.

Packaged action descriptions are parsed once per Home Assistant instance. Refreshes rebuild configured service choices once per service type and copy the cached descriptions before applying them. Streaming uses the completed assistant content returned by Home Assistant without buffering every text delta a second time.

## Performance measurements

Use fresh-process import samples to distinguish cold startup from incremental integration imports:

```bash
scripts/test python scripts/importtime_profile.py --runs 5 --preload-home-assistant --strict-integration-warnings
scripts/test python scripts/benchmark_tts_rate_limit.py --scenario steady-state
scripts/test python scripts/benchmark_tts_rate_limit.py --scenario expired-prune
scripts/test python -m pytest scripts/benchmark_runtime.py -q -s
```

Import profiling reports median duration across fresh processes; omit `--preload-home-assistant` to include Home Assistant bootstrap imports. The rate-limit scenarios separate normal checks from expired-history cleanup. The runtime benchmark uses mocked provider I/O and measures warmed integration overhead, not live Groq latency.

TTS timing distinguishes network-only API latency, full synthesis, post-processing, and cache hits. Compare like-for-like measurements on the same environment.

## Development notes

- Keep network calls async and non-blocking.
- Do not log API keys, prompts, image bytes, audio bytes, or sensitive Home Assistant data.
- Prefer Home Assistant-native entity surfaces where they exist: `conversation`, `ai_task`, `stt`, and `tts`.
- Use response services for one-shot operations that return generated data.
- Add tests for config validation, network error paths, model gating, response services, and service subentry behavior.
- Exercise real Home Assistant flows, service schemas, entity and issue registries, lifecycle callbacks, and ChatLog tool execution; mock external I/O at its boundary.
- Cover STT WAV metadata and OGG passthrough, real ffmpeg output, cache invalidation, fragmented streams, cancellation, and unload behavior with observable assertions.
- Enforce caller media permissions, bounded reads and responses, and cleanup of temporary files, shared speech requests, and subprocesses.

The repository's Platinum quality-scale label is self-assessed. It does not represent Home Assistant project review, security auditing, or support. See [contributor guidance](https://github.com/barneyonline/ha-groq/blob/main/CONTRIBUTING.md) for the complete workflow.

## Related pages

- [Account and Service Setup](Account-and-Service-Setup)
- [Text Generation](Text-Generation)
- [Troubleshooting](Troubleshooting)
