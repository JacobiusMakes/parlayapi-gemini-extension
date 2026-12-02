# ParlayAPI sports board for Gemini CLI

How many NBA events does the public sports board list right now? Use
`/parlay:board` in Gemini CLI to check before you build an odds integration.
The extension connects to ParlayAPI over HTTPS and enables a single read-only
tool. It works without a ParlayAPI account, API key or local Python install.

## Install

With [Gemini CLI](https://geminicli.com/) set up, run:

```sh
gemini extensions install https://github.com/JacobiusMakes/parlayapi-gemini-extension
```

Review the installation prompt, start a new Gemini CLI session, then enter:

```text
/parlay:board
```

The command asks Gemini to call `parlayapi_live_sports` once and read the
`event_count` for the exact `basketball_nba` row. Open the tool result
to check the answer. Here’s how to read three possible results.

| What the board returns | What you can report |
| --- | --- |
| An NBA row with a count of 4 | The board listed four NBA events when checked. |
| An NBA row with a count of 0 | The board listed zero NBA events when checked. |
| An absent NBA row, an unusable count or a failed request | The NBA event count is unknown from this check. |

These are illustrative outcomes. To inspect an actual event, bookmaker and price,
open the [public odds preview](https://parlay-api.com/try?utm_source=github&utm_medium=repository&utm_campaign=mcp_setup&utm_content=gemini_extension).
For another sport, ask Gemini to check the exact sport key you need. The
[ParlayAPI MCP project](https://github.com/JacobiusMakes/parlay-api-mcp) documents
the response and other client integrations.

## Remove

```sh
gemini extensions uninstall parlay-board
```
