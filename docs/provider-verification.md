# Provider compatibility

This page explains how provider compatibility is checked and what the results mean for a
configuration.

## Compatibility levels

The switcher distinguishes three levels of evidence:

1. **Endpoint handling** - the provider base URL answers an OpenAI-compatible route. A `400`, `401`,
   `403` or `429` proves the route exists; it says nothing about whether a key works.
2. **Catalog** - the switcher fetched and ranked the provider's model list with an API key.
3. **End-to-end** - Copilot CLI ran through the router against the provider and completed a
   tool-using task.

## Copilot CLI compatibility

| Feature | Supported behavior |
| --- | --- |
| Local router via `COPILOT_API_URL` | Honored by Copilot CLI 1.0.79 and 1.0.105. The router appends configured models to `GET /models`, forwards provider calls and passes GitHub traffic through. `COPILOT_API_URL` remains undocumented by the CLI; `--native-byok` is the supported alternative. |
| Reasoning effort to BYOK | Forwarded by current CLI releases when the model entry advertises levels. Configure `reasoningEffort` per model or provider when the CLI does not forward it. |
| Native `providers.json` registry | Loaded by Copilot CLI 1.0.105, the verified minimum for `--native-byok`; model ids use `provider/model`. |
| Legacy provider environment variables | `COPILOT_PROVIDER_*` variables, including `COPILOT_PROVIDER_HEADERS`, `COPILOT_PROVIDER_MODEL_ID` and `COPILOT_PROVIDER_API_KEY_COMMAND`, are passed through. `apiKeyCommand` providers require Copilot CLI 1.0.84 or newer and are reported as legacy-only elsewhere. |
| Data residency | When `COPILOT_GH_HOST` or `GH_HOST` names a `*.ghe.com` tenant, the router derives `copilot-api.<tenant>.ghe.com` instead of the public Copilot hosts. |
| Extensions | The `/byok` command uses the Copilot CLI extension SDK and remains experimental. |

## Provider endpoints

Built-in providers are listed in [providers.md](providers.md) with their base URLs and authentication
modes. OpenAI-compatible providers expose `GET /models` for live discovery; providers that do not
publish a model catalog rely on pinned or cached lists. A provider can set `authRequired: false` for
intentionally authless local services or `modelsAuth` for a cross-origin catalog.

## What is not verified

- No live data-residency tenant is used in automated checks; the host derivation is covered by unit
  tests.
- Extension flows remain experimental and are not part of the automated end-to-end suite.
- Provider quotas, billing and model availability are governed by each provider and can change
  without notice.
