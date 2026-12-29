# ParlayAPI sports odds

Base URL https://parlay-api.com. Full reference: https://parlay-api.com/llms.txt

- Key goes in the X-API-Key header, read from a server side variable (PARLAY_API_KEY). Never put it in browser code.
- Odds: GET /v1/sports/{sport}/odds?regions=us&markets=h2h,spreads,totals
- Player props: GET /v1/sports/{sport}/props?markets=player_points&bookmakers=draftkings,fanduel
- Keys: basketball_nba, americanfootball_nfl, icehockey_nhl, baseball_mlb, soccer_epl
- Name the books and markets you need; full props responses are large.
- Without a key, /v1/try/{sport}/odds returns a small sample (shared limit, 60 an hour per address).
- Free 1,000 credits a month, no card. Starter $5 for 20,000 credits.
- For metered REST calls, inspect x-requests-last when present. Tool results may omit response headers. Never infer the actual debit from a missing header.

## MCP tools in this extension

- No key needed: parlayapi_live_sports, parlayapi_live_search, parlayapi_live_command_center, parlayapi_book_coverage, parlayapi_source_quality, parlayapi_get_pricing. The other tools, parlayapi_list_sports included, need a key.
- If a tool says no key is available, tell the user to get one at https://parlay-api.com/signup, run `gemini extensions config parlay-board PARLAY_API_KEY` and start a new session. parlayapi_signup is not enabled in this extension.
- A successful empty list reports zero rows for that request. Missing fields, truncated answers and errors leave coverage unknown. Do not invent games, prices or reasons.
- On OUT_OF_USAGE_CREDITS, stop calling paid tools and tell the user the month's credits are used up.

## Football 1X2

- Public command center cards can have best_home and best_away at different books. Those fields alone tell you nothing about the draw price. Never treat two sides as a full 1X2, calculate a two-way probability from them or call a metered tool to fill the gap without permission.
- For a requested decimal 1X2 check, read events from parlayapi_get_odds. Require the exact sport and fixture, a single bookmaker and one h2h market with exactly one outcome each for the home team, Draw and the away team. Require finite numeric prices above 1. Skip partial, duplicate or ambiguous sets. Do not claim settlement rules match if unspecified.
