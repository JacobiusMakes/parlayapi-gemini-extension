# ParlayAPI sports odds

Base URL https://parlay-api.com. Full reference: https://parlay-api.com/llms.txt

- Key goes in the X-API-Key header, read from a server side variable (PARLAY_API_KEY). Never put it in browser code.
- Odds: GET /v1/sports/{sport}/odds?regions=us&markets=h2h,spreads,totals
- Player props: GET /v1/sports/{sport}/props?markets=player_points&bookmakers=draftkings,fanduel
- Keys: basketball_nba, americanfootball_nfl, icehockey_nhl, baseball_mlb, soccer_epl
- Name the books and markets you need; full props responses are large.
- Without a key, /v1/try/{sport}/odds returns a small sample (shared limit, 60 an hour per address).
- Free 1,000 credits a month, no card. Starter $5 for 20,000 credits.
- Each response reports its credit cost in x-requests-last.
