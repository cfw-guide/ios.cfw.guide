---
lang: en_US
title: "Using the bundled Copilot CLI with an SDK"
description: Learn how Copilot SDKs provide or locate the CLI runtime, authenticate users, and manage sessions.
permalink: /copilot-sdk-bundled-cli
---

Copilot SDKs communicate with the Copilot CLI as a child process over standard input and output. Depending on the SDK, the CLI may be included with the package, downloaded separately, or provided by your application.

## How the CLI is provided

- **Node.js and .NET:** the SDK package includes the compatible CLI runtime.
- **Python:** after installing the SDK, download its runtime with `python -m copilot download-runtime`. If you skip this, the SDK can fetch it the first time it is needed.
- **Go:** the SDK can use an embedded CLI when available, or find `copilot` on `PATH`. To distribute an embedded runtime, follow the Go SDK's [bundling instructions](https://github.com/github/copilot-sdk/tree/main/go/README.md#distributing-your-application-with-an-embedded-github-copilot-cli).
- **Java:** install the CLI separately and configure its path, or connect to a running CLI server.

Bundled runtimes let the SDK choose a compatible CLI version. For Go and Java setup details, see the [Go SDK README](https://github.com/github/copilot-sdk/tree/main/go/README.md) and [Java SDK README](https://github.com/github/copilot-sdk/tree/main/java/README.md).

## Start a session

The SDK flow is similar across languages: create a client, open a session, send a prompt, then stop the client when finished. For example, in TypeScript:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({ model: "gpt-5.4" });
const result = await session.sendAndWait({ prompt: "Hello!" });

console.log(result?.data.content);
await client.stop();
```

See the SDK's README for language-specific installation steps, prerequisites, and complete examples:

- [Node.js](https://github.com/github/copilot-sdk/tree/main/nodejs/README.md)
- [Python](https://github.com/github/copilot-sdk/tree/main/python/README.md)
- [Go](https://github.com/github/copilot-sdk/tree/main/go/README.md)
- [Rust](https://github.com/github/copilot-sdk/tree/main/rust/README.md)
- [.NET](https://github.com/github/copilot-sdk/tree/main/dotnet/README.md)
- [Java](https://github.com/github/copilot-sdk/tree/main/java/README.md)

## Choose an authentication approach

You can use the user's existing Copilot sign-in, pass a GitHub token through the `COPILOT_GITHUB_TOKEN` environment variable, or configure a supported model provider with your own API key. Keep tokens and API keys in secure configuration; do not hardcode them in an application or commit them to source control.

For details, see the [GitHub OAuth setup](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/github-oauth) and [BYOK guide](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok).

## Resume sessions

For conversations users need to continue later, assign a stable session ID when creating the session and use that ID to resume it. Session data is stored locally under the user's Copilot session-state directory.

For more advanced deployment patterns, see the official guides for [backend services](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/backend-services) and [session persistence](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/session-persistence).
