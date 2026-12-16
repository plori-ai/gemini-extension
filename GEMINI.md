# plori

Gemini CLI connects to Plori's remote MCP server at `https://api.plori.ai/mcp`.
On first use, sign in through your browser with OAuth 2.1 or use a Plori API key.

## What you can do

The server exposes 8 tools.

- `get_credits` shows your prepaid balance and available credit packs.
- `x_search` finds public X posts by topic, author or date.
- `reddit_search` finds public Reddit posts across communities or in one subreddit.
- `prepare_video` provides the HTML scene guide, speech rates and a private upload form.
- `speech_generate` turns text into a WAV file with word timings for captions.
- `render_video` renders an HTML scene as an MP4 and returns a job ID.
- `get_media_result` checks the job status and returns links to the MP4 and contact sheet.
- `image_generate` creates an image from a description and returns a download link and file ID.

## Notes

Balance checks, video preparation, rendering and result checks are free.
Each search tool allows 1,000 free calls per account per UTC day.
Plori charges your prepaid balance at cost for speech and image generation.

> Show my Plori prepaid balance and available credit packs.

- More for agents: https://plori.ai/agents.md and https://plori.ai/llms.txt
