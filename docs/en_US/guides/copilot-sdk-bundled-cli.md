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

### Configure telemetry

Set an OpenTelemetry Protocol (OTLP) endpoint in the client options to send telemetry to a collector, such as a local collector listening on port `4318`:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient({
    telemetry: {
        otlpEndpoint: "http://localhost:4318",
    },
});
```

For local JSON Lines output instead, configure the file exporter:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient({
    telemetry: {
        filePath: "./traces.jsonl",
        exporterType: "file",
    },
});
```

Keep trace files in a suitable location and handle them as potentially sensitive data.

See the SDK's README for language-specific installation steps, prerequisites, and complete examples:

- [Node.js](https://github.com/github/copilot-sdk/tree/main/nodejs/README.md)
- [Python](https://github.com/github/copilot-sdk/tree/main/python/README.md)
- [Go](https://github.com/github/copilot-sdk/tree/main/go/README.md)
- [Rust](https://github.com/github/copilot-sdk/tree/main/rust/README.md)
- [.NET](https://github.com/github/copilot-sdk/tree/main/dotnet/README.md)
- [Java](https://github.com/github/copilot-sdk/tree/main/java/README.md)

## Build a command-line app

Create an ES module project and install the TypeScript SDK and runner:

```bash
mkdir copilot-demo && cd copilot-demo
npm init -y --init-type module
npm install @github/copilot-sdk tsx
```

Create `index.ts`:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({ model: "auto" });

const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
console.log(response?.data.content);

await client.stop();
process.exit(0);
```

Run the app:

```bash
npx tsx index.ts
```

The response should include `4`.

### Stream responses

Set `streaming: true` and listen for message delta events so the response appears as it is generated:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "auto",
    streaming: true,
});

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});

session.on("session.idle", () => {
    console.log();
});

await session.sendAndWait({ prompt: "Tell me a short joke" });
await client.stop();
process.exit(0);
```

### Set system instructions

Pass `systemMessage` when creating a session to provide instructions that guide the assistant's responses throughout that session:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "auto",
    systemMessage: {
        content: "You are a helpful assistant for our engineering team. Always be concise.",
    },
});
```

You can also customize individual instruction sections by replacing, removing, or appending content:

```typescript
const customizedSession = await client.createSession({
    model: "auto",
    systemMessage: {
        mode: "customize",
        sections: {
            tone: {
                action: "replace",
                content: "Respond in a warm, professional tone. Be thorough in explanations.",
            },
            code_change_rules: { action: "remove" },
            guidelines: {
                action: "append",
                content: "\n* Always cite data sources",
            },
        },
        content: "Focus on financial analysis and reporting.",
    },
});
```

### Add a custom tool

Custom tools let Copilot call code from your application. This example defines a mock weather tool for Seattle and Tokyo; it generates sample values rather than querying a live weather service:

```typescript
import { CopilotClient, defineTool } from "@github/copilot-sdk";

const getWeather = defineTool("get_weather", {
    description: "Get the current weather for a city",
    parameters: {
        type: "object",
        properties: {
            city: { type: "string", description: "The city name" },
        },
        required: ["city"],
    },
    handler: async ({ city }) => {
        const conditions = ["sunny", "cloudy", "rainy", "partly cloudy"];
        const temperature = Math.floor(Math.random() * 30) + 50;
        const condition = conditions[Math.floor(Math.random() * conditions.length)];
        return { city, temperature: `${temperature}°F`, condition };
    },
});

const client = new CopilotClient();
const session = await client.createSession({
    model: "auto",
    streaming: true,
    tools: [getWeather],
});

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});

await session.sendAndWait({
    prompt: "What's the weather like in Seattle and Tokyo?",
});

await client.stop();
process.exit(0);
```

When Copilot decides to use the tool, it sends parameters such as `city`, the SDK runs the handler, and Copilot incorporates the returned result into its response.

### Build an interactive assistant

Combine the weather tool with a prompt loop to create an assistant that can handle multiple questions in one session. Save this example as `weather-assistant.ts`:

```typescript
import { CopilotClient, defineTool } from "@github/copilot-sdk";
import * as readline from "node:readline/promises";
import { stdin, stdout } from "node:process";

const getWeather = defineTool("get_weather", {
    description: "Get the current weather for a city",
    parameters: {
        type: "object",
        properties: {
            city: { type: "string", description: "The city name" },
        },
        required: ["city"],
    },
    handler: async ({ city }) => {
        const conditions = ["sunny", "cloudy", "rainy", "partly cloudy"];
        const temperature = Math.floor(Math.random() * 30) + 50;
        const condition = conditions[Math.floor(Math.random() * conditions.length)];
        return { city, temperature: `${temperature}°F`, condition };
    },
});

const client = new CopilotClient();
const session = await client.createSession({
    model: "auto",
    streaming: true,
    tools: [getWeather],
});
const readlineInterface = readline.createInterface({ input: stdin, output: stdout });

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});

try {
    console.log("Weather Assistant (type 'exit' to quit)");
    console.log("Try: What's the weather in Paris?\n");

    while (true) {
        const input = await readlineInterface.question("You: ");
        if (input.trim().toLowerCase() === "exit") {
            break;
        }

        process.stdout.write("Assistant: ");
        await session.sendAndWait({ prompt: input });
        console.log("\n");
    }
} finally {
    readlineInterface.close();
    await client.stop();
}
```

Run it with:

```bash
npx tsx weather-assistant.ts
```

### Connect to an MCP server

You can make an HTTP MCP server available to a session by adding it to `mcpServers` when creating the session:

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "auto",
    mcpServers: {
        github: {
            type: "http",
            url: "https://api.githubcopilot.com/mcp/",
        },
    },
});
```

Use an MCP endpoint you trust and configure any required authentication according to that server's instructions.

## Choose an authentication approach

You can use the user's existing Copilot sign-in, pass a GitHub token through the `COPILOT_GITHUB_TOKEN` environment variable, or configure a supported model provider with your own API key. Keep tokens and API keys in secure configuration; do not hardcode them in an application or commit them to source control.

For details, see the [GitHub OAuth setup](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/github-oauth) and [BYOK guide](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok).

## Resume sessions

For conversations users need to continue later, assign a stable session ID when creating the session and use that ID to resume it. Session data is stored locally under the user's Copilot session-state directory.

For more advanced deployment patterns, see the official guides for [backend services](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/backend-services) and [session persistence](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/session-persistence).

## Run the CLI in headless mode

Start the Copilot CLI in headless mode on port `4321`:

```bash
copilot --headless --port 4321
```

To listen on all network interfaces, specify a host:

```bash
copilot --headless --host 0.0.0.0 --port 4321
```

Binding to `0.0.0.0` can make the CLI reachable by other devices on the network. Use it only in a controlled environment with suitable network restrictions; do not expose it directly to the public internet.

Connect an SDK client to the headless CLI with `cliUrl`:

```typescript
import { CopilotClient, approveAll } from "@github/copilot-sdk";

const client = new CopilotClient({
    cliUrl: "localhost:4321",
});

const session = await client.createSession({
    onPermissionRequest: approveAll,
});
```

`approveAll` automatically approves permission requests. Use it only when you trust the session and its environment; do not use it with an untrusted or network-exposed CLI.
