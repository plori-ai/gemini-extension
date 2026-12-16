# plori extension for Gemini CLI

This extension connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to [Plori](https://plori.ai) over MCP.
Search public X and Reddit posts.
Generate speech and images.
Render HTML scenes as MP4 videos.
Check your prepaid balance.

## Install

```sh
gemini extensions install https://github.com/plori-ai/gemini-extension
```

There is nothing else to run locally: the MCP server is hosted at
`https://api.plori.ai/mcp`. On first use you sign in with your email in the browser
(one-time code, no password).

## Try it

```
> Show my Plori prepaid balance and available credit packs.
> Find recent public Reddit posts about urban gardening.
```

The extension provides [8 tools](./GEMINI.md#what-you-can-do).
Balance checks, video preparation, rendering and result checks are free.
Each search tool allows 1,000 free calls per account per UTC day.
Plori charges your prepaid balance at cost for speech and image generation.
See [pricing](https://plori.ai/pricing) for details.

## Links

- Connect guide for every client: [plori.ai/mcp](https://plori.ai/mcp)
- For AI agents: [plori.ai/agents.md](https://plori.ai/agents.md)
- Privacy: [plori.ai/privacy](https://plori.ai/privacy) · Terms: [plori.ai/terms](https://plori.ai/terms)
- Questions: [dev@plori.ai](mailto:dev@plori.ai)
