<p align="center">
  <a href="https://github.com/runapi-ai/gemini">
    <h3 align="center">Gemini API Skill for RunAPI</h3>
  </a>
</p>

<p align="center">
  Configure Gemini or OpenAI-compatible clients to use Gemini models on RunAPI.
</p>

<p align="center">
  <a href="https://runapi.ai/models/gemini"><strong>Model Reference</strong></a> · <a href="https://github.com/runapi-ai/gemini"><strong>Skill Repo</strong></a> · <a href="https://runapi.ai/models"><strong>All Models</strong></a>
</p>

<div align="center">

[![skills.sh](https://www.skills.sh/b/runapi-ai/gemini)](https://www.skills.sh/runapi-ai/gemini/gemini)
[![ClawHub](https://img.shields.io/badge/ClawHub-runapi--gemini-111827)](https://clawhub.ai/runapi-ai/runapi-gemini)
[![License](https://img.shields.io/github/license/runapi-ai/gemini)](https://github.com/runapi-ai/gemini/blob/main/LICENSE)

</div>
<br/>

Call the Gemini API through RunAPI with either the OpenAI SDK or Gemini
`contents` clients -- point any OpenAI-compatible client at
`https://runapi.ai/v1`, send a supported Gemini 2.5, 3, or 4 model (see Supported models
below), or call Gemini `contents` paths when an existing
client expects `generateContent` / `streamGenerateContent`, and pay through one
RunAPI balance. This skill teaches Claude Code, Codex, Gemini CLI, Cursor, and
50+ agents how to wire a Gemini API client up against RunAPI.

The canonical agent file is `skills/gemini/SKILL.md`.

## Install the skill

```bash
npx skills add runapi-ai/gemini -g
```

Or paste this prompt to your AI agent:

```text
Install the gemini skill for me:

1. Clone https://github.com/runapi-ai/gemini
2. Copy the skills/gemini/ directory into your
   user-level skills directory (e.g. ~/.claude/skills/
   for Claude Code, ~/.codex/skills/ for Codex).
3. Verify that SKILL.md is present.
4. Confirm the install path when done.
```

## Use the Gemini API on RunAPI

Use Gemini `contents` as the primary protocol for new Gemini integrations, or
use OpenAI/Anthropic compatibility endpoints when an existing client expects
those request shapes:

1. **Gemini contents (primary)** — `POST /v1beta/models/<model>:generateContent`
   or `:streamGenerateContent?alt=sse` (`gemini-3.7-flash` and `gemini-4-carbon`
   accept `:streamGenerateContent` only).
2. **OpenAI Chat Completions** — `POST /v1/chat/completions`. Drop-in for
   existing OpenAI SDK clients across all callable Gemini models.
3. **OpenAI Responses & Anthropic Messages** — `POST /v1/responses` and
   `POST /v1/messages` for compatible Gemini models (excluding
   `gemini-4-hydrogen`, `gemini-4-carbon`, and `gemini-3.7-flash`).

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_RUNAPI_TOKEN",
    base_url="https://runapi.ai/v1",
)

response = client.chat.completions.create(
    model="gemini-2.5-flash",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_RUNAPI_TOKEN",
  baseURL: "https://runapi.ai/v1",
});

const response = await client.chat.completions.create({
  model: "gemini-2.5-flash",
  messages: [{ role: "user", content: "Hello!" }],
});
console.log(response.choices[0].message.content);
```

```bash
curl -X POST "https://runapi.ai/v1/chat/completions" \
  -H "Authorization: Bearer YOUR_RUNAPI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-2.5-flash",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

Get a RunAPI API Key at <https://runapi.ai/api_keys>.

For `gemini-4-hydrogen`, `gemini-4-carbon`, `gemini-4-neon`, `gemini-4-argon`,
`gemini-3.8-flash`, `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.5-flash`,
`gemini-3.5-flash-lite`, and `gemini-3-flash-preview`, RunAPI uses the native
Gemini `streamGenerateContent` route. For other callable Gemini models, RunAPI
accepts Gemini `contents` requests and bridges them to the OpenAI-compatible
chat request format. Prefer Gemini `contents` for new Gemini-native
integrations, and use OpenAI Chat Completions, OpenAI Responses, or Anthropic
Messages when an existing client expects those request shapes (`gemini-4-hydrogen`,
`gemini-4-carbon`, and `gemini-3.7-flash` do not support Responses or Messages).

## Connect Gemini CLI itself

```bash
export GOOGLE_GEMINI_BASE_URL=https://runapi.ai
export GEMINI_API_KEY=YOUR_RUNAPI_TOKEN
export GEMINI_MODEL=gemini-2.5-flash
gemini
```

Set `security.auth.selectedType` to `"gemini-api-key"` in
`~/.gemini/settings.json` so Gemini CLI uses your RunAPI key rather than a
cached Google login.

Gemini 4 Carbon uses `streamGenerateContent` for native output and Chat
Completions for synchronous or streaming output. It supports single-turn tool
declarations, with `low`, `medium` and `high` reasoning levels. The default is
`medium`. Agent loops, stateful continuation and tool-result replay are
unsupported. Send at most 10 input files.

[Pricing](https://runapi.ai/models/gemini/4-carbon)

## Supported Gemini models

| Model ID | Capabilities |
|---|---|
| `gemini-4-hydrogen` | Native buffered/streaming output and Chat JSON/SSE; up to 10 media files, four thinking levels, single-turn function declarations |
| `gemini-4-carbon` | Multimodal chat and native SSE with single-turn tools; agent loops and tool-result replay are unsupported |
| `gemini-4-neon` | Chat Completions with synchronous or streaming output and native Gemini streaming; chat only, agent use unverified |
| `gemini-4-argon` | Chat Completions with synchronous or streaming output and native Gemini streaming; chat only, agent use unverified |
| `gemini-3.8-flash` | Text-only `contents` and OpenAI-compatible chat with function calling; image, audio, and file input are rejected |
| `gemini-3.7-flash` | Streaming `contents` and OpenAI-compatible chat; native `functionDeclarations`, the empty-object `googleSearch` tool, and `thinkingConfig` are protocol-specific |
| `gemini-3.6-flash` | Streaming `contents` and OpenAI-compatible chat, multimodal, function calling |
| `gemini-3.5-flash` | Streaming `contents` requests, multimodal, function calling, thoughts |
| `gemini-3.5-flash-lite` | Chat Completions and native Gemini content streaming |
| `gemini-3.1-pro-preview` | Chat, multimodal, structured output, reasoning effort |
| `gemini-3.1-flash-lite` | Text-only `contents` and OpenAI-compatible chat; image, audio, and file input and hosted tools such as Google Search are rejected |
| `gemini-3-flash-preview` | Chat, multimodal, function calling, structured output, reasoning effort |
| `gemini-2.5-pro` | Chat, multimodal, Google Search, structured output, reasoning effort |
| `gemini-2.5-flash` | Chat, multimodal, Google Search, structured output, thoughts |
| `gemini-2.5-flash-lite` | Text-only `contents` and OpenAI-compatible chat; image, audio, and file input and hosted tools such as Google Search are rejected |

`gemini-flash-latest` is an alias for `gemini-3-flash-preview`.

Hydrogen defaults to `high` thinking and also accepts `low`, `medium`, and
`xhigh`. Native requests use `generationConfig.thinkingConfig.thinkingLevel`;
Chat uses `reasoning_effort`. Hydrogen supports text and media questions plus
single-turn custom function declarations. Hosted search, tool-result history,
continuation, and agent workflows are unsupported. See the skill and its
compatibility reference for the exact media fields.

Neon shares 1,048,576 tokens across input, thinking, and output. Its default
65,536-token output budget includes thinking. Thinking supports `low`, `medium`,
`high`, and `xhigh`, defaulting to `high`; `minimal` is ignored. Sampling controls
have no effect. A request accepts at most ten media files, using `image_url` in
compatible messages and `file_data` or `inline_data` in native parts. Function
tools, search, and agent workflows require separate verification.

Argon shares 1,048,576 tokens across input, thinking, and output, with a default
65,536-token synchronous output budget including thinking. Thinking supports `low`
and `high`. A request accepts at most ten media files, using `image_url` in
compatible messages and `file_data` or `inline_data` in native parts. Function
tools, search, and agent workflows require separate verification.

## Routing

- Gemini API on RunAPI: <https://runapi.ai/models/gemini>
- Gemini API docs: <https://runapi.ai/docs/api/gemini/generate-content>
- Provider page: <https://runapi.ai/providers/google>
- Browse the full RunAPI catalog: <https://runapi.ai/models>
- Skill repository: <https://github.com/runapi-ai/gemini>

## Agent rules

- Keep API keys in `GEMINI_API_KEY` / `OPENAI_API_KEY` (or your secret
  manager); never inline them in commits or shell history.
- Prefer Gemini `contents` for new Gemini-native integrations. Use OpenAI Chat
  Completions, OpenAI Responses, or Anthropic Messages when an existing client
  expects those request shapes.
- Stream long responses (`stream: true`) so the agent can release the
  terminal/IO loop early.
- For `gemini-3.7-flash`, use native search grounding only with the
  `googleSearch` tool and an empty object payload. OpenAI-compatible requests
  accept function tools plus `include_thoughts` and `reasoning_effort` (`low`
  or `high`), but reject hosted search tools and tool-control fields before a
  task is created.
- For pricing, rate-limit, and commercial-usage answers, link to
  <https://runapi.ai/models/gemini> rather than this README.

## License

Licensed under the Apache License, Version 2.0.
