# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project uses
[Semantic Versioning](https://semver.org/). Version numbers before 1.0 are
provisional and may change without notice.

## [0.1.0] — 2026-12-31

Initial tagged preview of the fork.

### Added
- OpenAI-compatible FastAPI bridge (`server/api.py`) with `/v1/models`,
  `/v1/chat/completions` (streaming and non-streaming) and `/healthz`.
- Direct Python client (`DeepSeekClient`) for chat.deepseek.com with PoW
  solving via the bundled WASM module and `wasmtime`.
- Manual browser sign-in (`python -m deepseek.auth`) with persistent session
  storage, token refresh and a background session refresher.
- Account-safety guards: upstream pacing with jitter, hourly/daily budgets,
  cooldown after refusals and per-IP rate limiting.
- Conversation reuse across OpenAI requests, plus tool-call parsing with
  automatic continuation for truncated replies.
- Interactive terminal chat REPL (`chat.py`, `./ds`, `bin/ds-chat`).
- opencode tool-discipline plugin, bilingual READMEs (English/Russian) and
  runnable examples.
- Regression tests for interactive login navigation.

### Fixed
- Login no longer navigates twice and interrupts the human-check.
- English README clone instructions point to this fork.
- Rate-limit defaults in the docs match `RATE_LIMIT_PER_MINUTE=10`.

[0.1.0]: https://github.com/Tsuev/opencode-deepseek/releases/tag/v0.1.0
