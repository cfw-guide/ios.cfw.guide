---
lang: en_US
title: "Copilot SDK BYOK"
description: Use the Copilot SDK with API keys from OpenAI, Azure, Anthropic, Ollama, Foundry Local, or another OpenAI-compatible provider.
permalink: /copilot-sdk-byok
---

BYOK (bring your own key) lets an application use a model provider directly instead of GitHub Copilot authentication. It is useful when your deployment manages its own provider credentials or requires direct provider billing.

## Supported providers

| Provider | `type` | Notes |
| --- | --- | --- |
| OpenAI | `openai` | OpenAI API and OpenAI-compatible endpoints |
| Microsoft Foundry / Azure OpenAI | `openai` or `azure` | Use `openai` for `/openai/v1/`; use `azure` for native Azure endpoints |
| Anthropic | `anthropic` | Claude models |
| Ollama | `openai` | Local models through an OpenAI-compatible API |
| Microsoft Foundry Local | `openai` | Local models through an OpenAI-compatible API |
| Other OpenAI-compatible providers | `openai` | Providers such as vLLM or LiteLLM |

## Microsoft Foundry example

Set `FOUNDRY_API_KEY` in the application environment, then configure the session provider:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-5.2-codex",
    provider: {
        type: "openai",
        baseUrl: "https://<resource-name>.openai.azure.com/openai/v1/",
        wireApi: "responses",
        apiKey: process.env.FOUNDRY_API_KEY,
    },
});

await session.sendAndWait({ prompt: "What is 2+2?" });
await client.stop();
```

Use `"completions"` for broad compatibility with older models. Use `"responses"` when the selected model supports the Responses API and you need features such as tool namespacing or reasoning support.

## Provider configuration

A provider configuration can include these fields:

| Field | Description |
| --- | --- |
| `type` | `openai`, `azure`, or `anthropic` |
| `baseUrl` / `base_url` | Required API endpoint |
| `apiKey` / `api_key` | API key; optional for local providers |
| `apiKeyCommand` / `api_key_command` | Command that obtains a fresh key before a provider request |
| `bearerToken` / `bearer_token` | Static bearer token |
| `bearerTokenProvider` / `bearer_token_provider` | Callback that acquires a bearer token on demand |
| `wireApi` / `wire_api` | `completions` or `responses` |
| `azure.apiVersion` / `azure.api_version` | Azure API version |

Keep provider keys in environment variables or a secret manager. Do not commit API keys or log them.

## OpenAI

```typescript
provider: {
    type: "openai",
    baseUrl: "https://api.openai.com/v1",
    apiKey: process.env.OPENAI_API_KEY,
}
```

## Native Azure OpenAI

Use `type: "azure"` for native Azure endpoints.

```typescript
provider: {
    type: "azure",
    baseUrl: "https://my-resource.openai.azure.com",
    apiKey: process.env.AZURE_OPENAI_KEY,
    azure: {
        apiVersion: "2024-10-21",
    },
}
```

## Anthropic

```typescript
provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY,
}
```

## Ollama

Start Ollama, then point the SDK at its local OpenAI-compatible endpoint:

```typescript
provider: {
    type: "openai",
    baseUrl: "http://localhost:11434/v1",
}
```

Verify that Ollama is running with:

```bash
curl http://localhost:11434/v1/models
ollama serve
```

## Microsoft Foundry Local

Foundry Local uses a dynamic port. Run `foundry service status` to find the active port, then start with:

```bash
winget install Microsoft.FoundryLocal
foundry model list
foundry model run phi-4-mini
foundry service status
```

Configure the reported port in the provider URL:

```typescript
provider: {
    type: "openai",
    baseUrl: "http://localhost:<PORT>/v1",
}
```

## Troubleshooting

- **Model not specified:** BYOK sessions require an explicit `model`.
- **Wrong Azure type:** use `type: "azure"` for native Azure endpoints and `type: "openai"` for OpenAI-compatible `/openai/v1/` endpoints.
- **Authentication failed:** verify that the key is valid and not expired, and confirm that `baseUrl` matches the provider format.
- **Connection refused:** ensure Ollama or Foundry Local is running and update the port in `baseUrl`.
- **Provider unavailable:** BYOK model availability depends on the provider, and usage is billed by that provider rather than Copilot premium-request quotas.

## Next steps

- [Configure GitHub OAuth authentication](/en/copilot/how-tos/copilot-sdk/setup/github-oauth)
- [Set up backend services](/en/copilot/how-tos/copilot-sdk/setup/backend-services)
- [Configure Azure Managed Identity](/en/copilot/how-tos/copilot-sdk/setup/azure-managed-identity)
