# ParlayAPI sports board for Gemini CLI

Which league has events on the board for your next integration test? Use
`/parlay:leagues` to compare the NBA, NFL and NHL in one public board response.
For just the NBA, use `/parlay:board`.
The extension connects to the hosted ParlayAPI MCP server. The live sports list, team and player search, board
preview, book coverage and pricing tools work without a key. For odds, player props and the full sports list, paste
a key when Gemini CLI asks ([free 1,000 credits a month, no card](https://parlay-api.com/signup); $5 a month for
20,000). It enables reading tools only.

**Check your Gemini CLI access first.** Since June 18, 2026, Gemini CLI no longer answers for free or Google AI Pro
and Ultra sign-ins. Google says it
[still works with a paid Gemini API key or a Code Assist Standard or Enterprise license](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).
On Antigravity CLI, Google's [migration guide](https://antigravity.google/docs/cli/gcli-migration) gives
`agy plugin import gemini` for installed Gemini CLI extensions. We have not tested this extension there.

For example, ask: "Which book has the best Knicks moneyline tonight?"

- Without a key, the public preview shows the best price for each side and the book that has it. That book can be
  outside the US. The odds tools answer that a key is needed.
- With a key, Gemini can compare US books for the game and name the best one. A moneyline request for US books costs
  1 credit. Each extra market or region adds to it, a page of player props costs 3, and the arbitrage and +EV tools
  cost 10.

For a different league, [find its exact sport key](https://jacobiusmakes.github.io/parlayapi-notebooks/league-key-finder/). Select **Load public board**, search by name and copy the MCP prompt. Once connected, paste it into Gemini CLI to check that key with the same public tool. The two snapshots can differ.

## Install

Open the [Gemini CLI gallery listing](https://geminicli.com/extensions/?name=JacobiusMakesparlayapi-gemini-extension) to inspect the extension. With [Gemini CLI](https://geminicli.com/) set up, run:

```sh
gemini extensions install https://github.com/JacobiusMakes/parlayapi-gemini-extension
```

Gemini CLI may ask whether you trust the current folder, then asks you to confirm the extension. Review both and
answer `y`. At the `ParlayAPI key` prompt, paste a key or press Enter. Without one, Gemini CLI warns that the
extension "has missing settings". That is expected, and the keyless tools still work. Then start a new session.

To add or change the key later:

```sh
gemini extensions config parlay-board PARLAY_API_KEY
```

## Compare three leagues

```text
/parlay:leagues
```

Open the tool result and check the three rows against `basketball_nba`,
`americanfootball_nfl` and `icehockey_nhl`. A reported 0 means the row was
present with a count of zero. A missing league has no row in that response.
Counts can include upcoming games. To check an actual price, choose the sport
in the [public odds preview](https://parlay-api.com/try?utm_source=github&utm_medium=repository&utm_campaign=mcp_setup&utm_content=gemini_leagues)
and inspect a named bookmaker and outcome.

## Check just the NBA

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

## Empty or refused answers

- **"No ParlayAPI key available for this call"**: the tool needs a key. Add it with the command under Install and
  start a new session. The message also shows setup steps for other clients, which you can skip here.
- **No games or no prices for a league**: nothing is listed for it right now, for example between seasons. Ask which
  sports have events now.
- **`OUT_OF_USAGE_CREDITS`**: this month's credits are used up. There is no automatic overage billing. Wait for the
  monthly reset or change plan in your [dashboard](https://parlay-api.com/dashboard).

## Remove

```sh
gemini extensions uninstall parlay-board
```
