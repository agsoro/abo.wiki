# Configuration – appsettings

ABO is designed to be completely independent of the AI backend in use. It can seamlessly switch between local inference servers, secure private cloud instances, or managed gateway providers. Configuration is handled via the standard .NET `appsettings.json` file.

---

## Table of Contents

- [appsettings.json](#appsettingsjson)
- [All Configuration Keys (Config Section)](#all-configuration-keys-config-section)
- [Setup Steps](#setup-steps)
- [LLM Traffic Log](#llm-traffic-log)

## `appsettings.json`

The AI backend is treated as a simple service endpoint:

```json
{
  "Config": {
    "ApiEndpoint": "https://your-internal-ai-gateway/v1",
    "ModelName": "custom-pm-model-v1",
    "CapableModelName": "anthropic/claude-3-5-sonnet",
    "DefaultLanguage": "de-de",
    "TimeoutSeconds": 30
  }
}
```

---

## All Configuration Keys (`Config` Section)

| Key | Type | Required | Description |
|---|---|---|---|
| `ApiEndpoint` | `string` | ✅ | The base URL of the REST-compatible AI model endpoint (OpenAI-compatible). |
| `ModelName` | `string` | ✅ | The default model name for most agents (e.g., `anthropic/claude-3-haiku`). |
| `CapableModelName` | `string` | ⚠️ Recommended | A more powerful model for complex agents (`SpecialistAgent`). If not set, `ModelName` is used as fallback. |
| `ReviewModelName` | `string` | ⚠️ Recommended | Model for QA/validation tasks. |
| `DefaultLanguage` | `string` | ⚠️ Recommended | Default language for all agent responses (e.g., `de-de`, `en-us`). |
| `TimeoutSeconds` | `int` | ✅ | Timeout in seconds for HTTP requests to the AI endpoint. |
| `MaxLogEntries` | `int` | ❌ | Max log entries for rolling window (default: 500). |

---

## Setup Steps

1. Set `ApiEndpoint` to the desired REST-compatible AI model API endpoint.
2. Set `ModelName` to the desired default model.
3. Optional: Configure `CapableModelName` for more demanding agents (Specialist roles).
4. Optional: Set `DefaultLanguage` to the desired output language (default: `de-de`).
5. Ensure the ABO infrastructure has network access to the `ApiEndpoint`.

No additional SDK configuration is needed since ABO exclusively uses the standard `HttpClient`.

---

## LLM Traffic Log

ABO automatically logs all AI API requests and responses to a JSONL file:

- **Path**: `Data/llm_traffic.jsonl`
- **Format**: One JSON object per line (JSONL), each with a timestamp, request, and response.
- **Usage**: Ideal for error analysis when unexpected agent behavior or API issues occur.
- **API**: Accessible via `GET /api/llm-traffic?limit=N` (returns newest entries first).
- **Warning**: This file can grow very large under heavy usage. It should **not** be checked into version control.

---

*See also: [Secrets & Integrations](./configuration-secrets) | [Environments Configuration](./configuration-environments)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
