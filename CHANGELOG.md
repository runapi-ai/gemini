# Changelog

## [v0.3.1](https://github.com/runapi-ai/gemini/releases/tag/v0.3.1) - 2026-12-09

### Fixed
- Update Gemini CLI environment variables, SSE query parameter, streamGenerateContent-only model rules, and OpenAI/Anthropic compatibility protocol coverage.


## [v0.3.0](https://github.com/runapi-ai/gemini/releases/tag/v0.3.0) - 2026-11-30

### Added
- Document gemini-4-argon Chat Completions and native streaming with chat-only, thinking, context, and media boundaries.
- Document gemini-4-carbon for Chat Completions and native Gemini streaming, including single-turn tools and the chat-only capability boundary.
- Document gemini-4-hydrogen with native buffered and streaming output, Chat JSON and SSE, four thinking levels, a ten-file media limit, and single-turn function declarations.
- Document gemini-4-neon Chat Completions and native streaming with chat-only, thinking, context, and media boundaries.

### Changed
- State Hydrogen restrictions for hosted search, tool-result history, continuation, and agent workflows.


## [v0.2.17](https://github.com/runapi-ai/gemini/releases/tag/v0.2.17) - 2026-10-15

### Added
- The supported model table now lists gemini-2.5-flash-lite for text-only requests through Gemini contents and the OpenAI, Responses and Anthropic Messages compatibility protocols; image, audio and file input are rejected.
- The supported model table now lists gemini-3.1-flash-lite for text-only requests through Gemini contents and the OpenAI, Responses and Anthropic Messages compatibility protocols; image, audio and file input are rejected.


## [v0.2.16](https://github.com/runapi-ai/gemini/releases/tag/v0.2.16) - 2026-09-30

### Added
- List gemini-3.5-flash-lite for text requests through Chat Completions and native Gemini content generation.
- Gemini 3.8 Flash (gemini-3.8-flash) is now listed as an available text-only Gemini model with function calling.


## [v0.2.15](https://github.com/runapi-ai/gemini/releases/tag/v0.2.15) - 2026-08-21

### Added
- Document Gemini 3.7 Flash native streaming and OpenAI-compatible streaming with terminal usage verification.


## [v0.2.14](https://github.com/runapi-ai/gemini/releases/tag/v0.2.14) - 2026-08-12

### Changed
- Document Gemini authentication, request, result verification, and stop boundaries in the primary recipe, with compatibility protocols loaded only when required.


## [v0.2.13](https://github.com/runapi-ai/gemini/releases/tag/v0.2.13) - 2026-08-10

### Changed
- Complete marketplace distribution for the RunAPI Gemini skill.


## [v0.2.12](https://github.com/runapi-ai/gemini/releases/tag/v0.2.12) - 2026-08-04

### Added
- Document gemini-3.6-flash for OpenAI-compatible Chat and Gemini native content streaming.


## [v0.2.11](https://github.com/runapi-ai/gemini/releases/tag/v0.2.11) - 2026-07-22

### Removed
- Remove `gemini-3-pro-preview` from the supported Gemini model list.
  Migration: Choose another currently supported model ID; no replacement alias is provided.


## [v0.2.10](https://github.com/runapi-ai/gemini/releases/tag/v0.2.10) - 2026-07-08

### Changed
- Publish the Gemini skill v0.2.10 release with refreshed RunAPI routing metadata.

## [v0.2.9](https://github.com/runapi-ai/gemini/releases/tag/v0.2.9) - 2026-07-02

### Changed
- Supported models table simplified to model + capabilities; protocol support (OpenAI-compatible + Gemini contents) is described in the request-styles section.

## [v0.2.8](https://github.com/runapi-ai/gemini/releases/tag/v0.2.8) - 2026-07-02

### Changed
- Supported models table is now generated from the RunAPI catalog.
- Corrected `gemini-3.5-flash` Chat Completions support and refreshed model ordering.

## [v0.2.7](https://github.com/runapi-ai/gemini/releases/tag/v0.2.7) - 2026-06-24

### Changed
- Clarify Gemini contents support and native versus bridged streaming behavior.

## [v0.2.6](https://github.com/runapi-ai/gemini/releases/tag/v0.2.6) - 2026-06-18

### Changed
- Sync skill content with the latest API surface

## [v0.2.5](https://github.com/runapi-ai/gemini/releases/tag/v0.2.5) - 2026-06-01

### Changed
- Align skill with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints
