---
name: agy-acp
description: Guides all agy use over ACP, including diagnostics, session reuse, model selection and failure handling.
---

# agy (ACP only)

Invoke `agy` only as `agy acp` with optional ACP flags.

- Diagnostics, scripts, wrappers and retries must also use `agy acp`. Never bypass permissions or fall back to another invocation. Check flags with `agy acp --help`.
- Prefer a client configured for `agy acp`. Otherwise use newline-delimited JSON-RPC over stdio with separate stderr. Call `initialize` once per connection for version and capabilities. Advertise only supported features.
- For related work with unchanged workspace and permissions, reuse the session or resume a known match if supported. Otherwise use `session/new` with the absolute workspace root and only required MCP servers.
- Read `configOptions` once and track updates. Use `session/set_config_option` only for changes. Honor requested model, thought level and mode. Report unavailable choices without silent substitution.
- Send one `session/prompt` at a time per session with the goal, constraints, paths and expected result. Follow up with changes only. Avoid repeated discovery, full transcripts, duplicate attachments and polling.
- Process `session/update` and permission requests within existing authorization until the matching response ID arrives. On interruption or timeout send `session/cancel` if connected. Check effects before retrying. Never automatically retry a write with unknown outcome.
- If ACP fails or is unavailable, report the step and sanitized diagnostic. Close finished sessions via `session/close` when supported. Release owned processes.

<!-- End of agy-acp -->
