# Discord MCP Server (Python)

## Architecture

Tool definitions and module layout live in `src/discord_mcp/server.py`. `__init__.py` and `logger.py`
carry their own reasons in place — why `main` imports `server` inside the function body, and why the
`discord_mcp` logger sets `propagate = False`.

The daily review captures that logger's stderr stream as its trace file, the only record of per-feed
counts and paging timings.

Paging and its three stop reasons, snowflake dating, why an empty extraction is a failure rather than
an answer, the voice-channel chat toggle, and row extraction — how a row's author, validity, and the
opening banner are read off a DOM Discord is free to change — are in `src/discord_mcp/client.py`'s
module and function docstrings. Read them before touching a selector.

## Reliability

Browser reuse, retry and locking: `_execute_with_persistent_client` in `src/discord_mcp/server.py`;
keep tool calls serialized through it.

## Login (cookie-only, always)

`README.md` carries the operator-facing story. Keep these invariants; the symbols in
`src/discord_mcp/client.py` explain them:

- **A stalled login probe raises `TransientLoginError`** (`_probe_login_state`, `_login`), so a timeout
  stays distinct from signed out.
- **Let `CookieExpiredError` propagate.** Its traceback escapes `../bin/discord_messages.py` for exit 1,
  and the daily review's `_last_error` lifts the final line, remedy included, into the report's
  `Discord prefetch failed:` line.
- **`reseed_cookie` waits on stdin, which keeps Discord's login markup out of this repo.** It is the
  cookie file's only writer.
- **To watch a selector fail against live Discord, pass `ClientState(headless=False)`.**

## Development workflow

Run `.github/workflows/pr-checks.yml`'s checks locally before opening a PR; use `uv run` (not
`uvx ruff`) to stay on the pinned dev-group version CI uses. No test suite: verify an affected MCP
tool by driving the client path directly against live Discord.

## Configuration

The cookie file is the server's whole configuration, and `_login` reports a missing one with the
reseed command. `../discord-mcp-launch`, the MCP server command, sets `PLAYWRIGHT_BROWSERS_PATH`
(`../CLAUDE.md` has why) and execs the server from the submodule beside it.
