# ParlayAPI sports board for Gemini CLI

Which league has events on the board for your next integration test? Use
`/parlay:leagues` to compare the NBA, NFL and NHL in one public board response.
For just the NBA, use `/parlay:board`.

**Football 1X2** · [LaLiga en español](#laliga) · [Brasileirão em português](#brasileirão)

The extension connects to the hosted ParlayAPI MCP server. The live sports list, team and player search, board
preview, book coverage and pricing tools work without a key. For odds, player props and the full sports list, paste
your own saved key into the private extension setup prompt. New to ParlayAPI? [Free includes 1,000 credits a month, no card](https://parlay-api.com/signup?utm_source=gemini_cli&utm_medium=readme&utm_campaign=gemini_first_key&utm_content=setup). Starter includes 20,000 for $5 a month. The extension enables reading tools only.

**Check your Gemini CLI access first.** Since June 18, 2026, Gemini CLI no longer answers for free or Google AI Pro
and Ultra sign-ins. Google says it
[still works with a paid Gemini API key or a Code Assist Standard or Enterprise license](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).
On Antigravity CLI, Google's [migration guide](https://antigravity.google/docs/cli/gcli-migration) gives
`agy plugin import gemini` for installed Gemini CLI extensions. We have not tested this extension there.

For example, ask: "Which book has the best Knicks moneyline tonight?"

- Without a key, the public preview can show home and away prices with the quoting books. A listed book can be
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

Start a new session. Keep keys out of chat and project files. Seeing a tool in Gemini's list only confirms that
Gemini discovered it. If it reports a missing key, you can still have an active subscription. Use the command
above with your saved key. If you lost it, [sign in to the dashboard](https://parlay-api.com/dashboard) and
check what will happen to any other apps using that key before you replace it. For a rejected key, check the
setting privately. Changing plans won't configure the extension.

### From a league count to a price

Once configured, try this **one metered request** for a private NHL model. For a free sample instead,
pick hockey in the [public preview](https://parlay-api.com/try).

```text
Call parlayapi_get_odds once with {"sport_key":"icehockey_nhl","markets":"h2h","regions":"us","odds_format":"decimal","limit":1,"live":false}.
Use only that response. Give me the matchup and one book's prices for both teams for the same full-game moneyline, with any available timestamp. If the pair is missing, say what you found and stop. No further calls.
```

That example checks US books even if Toronto is playing. Confirm your source and settlement rules separately.
One event in an answer tells you nothing about the number of games you could get in a standard REST request.

**Running hockey and basketball together?** Say your private script makes one standard pregame REST request
per sport for moneylines in one region. Over 20 four-hour evenings, each refresh costs two credits.
[Every ten minutes](https://parlay-api.com/cost?sports=2&markets=1&regions=1&live=0&every=600&days=20&hours=4&utm_source=gemini_cli&utm_medium=readme&utm_campaign=gemini_two_boards&utm_content=ten_minutes)
uses 960 credits on Free. [Every minute](https://parlay-api.com/cost?sports=2&markets=1&regions=1&live=0&every=60&days=20&hours=4&utm_source=gemini_cli&utm_medium=readme&utm_campaign=gemini_two_boards&utm_content=one_minute)
uses 9,600 on Starter. Allow for other usage and retries. These are monthly REST estimates. An assistant can make several calls per question.

**Vous suivez la LNH et la NBA ?** Pour chaque ligue, comptez une requête par actualisation pour la victoire
d’une équipe avant le match, dans une seule région. À raison de quatre heures par soir pendant 20 soirs,
une actualisation toutes les dix minutes consomme 960 crédits. À la minute, comptez 9 600 crédits.
[Adapter le calcul à vos horaires](https://parlay-api.com/cost?sports=2&markets=1&regions=1&live=0&every=60&days=20&hours=4&utm_source=gemini_cli&utm_medium=readme&utm_campaign=gemini_two_boards_fr&utm_content=une_minute).
L’exemple interroge des bookmakers américains. Vérifiez la disponibilité de chaque opérateur canadien avant de choisir un forfait.

## LaLiga

Ejecuta `/parlay:laliga` sin clave de ParlayAPI. En la prueba del 29 de diciembre de 2026,
la vista previa del Real Madrid contra el Getafe mostraba una casa para el local y otra para el
visitante. ¿Y el empate? No aparecía en la ficha. Si el partido acaba 1-1, pierdes las dos apuestas
a ganador. [Practica con un 1X2 de la Premier League](https://parlay-api.com/tools/cuotas-futbol-1x2?utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_es&utm_content=lesson).

Para buscar las tres cuotas de una misma casa, configura la clave en la terminal como se indica en
[Install](#install). Pega solo esta consulta en Gemini (1 crédito). LaLiga indica la competición. El filtro `eu` selecciona casas europeas. Según el [informe de regiones](https://parlay-api.com/v1/meta/regions) del 31 de diciembre de 2026, el mercado español está fuera de la cobertura de ese filtro. Si necesitas una cuota local española, consulta el [catálogo español](https://parlay-api.com/v1/meta/book-catalog?class=es) antes de gastar créditos. El 31 de diciembre a las 20:21 UTC, ninguna de las seis claves españolas registraba actividad en las 24 horas anteriores según los recuentos disponibles. Comprueba el campo `live` de cada fila. El total global incluye otros países. [Revisa las fuentes de LaLiga sin clave](https://parlay-api.com/tools/la-liga-api?utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_es&utm_content=coverage).

```text
Consulta parlayapi_get_odds una sola vez con
{"sport_key": "soccer_spain_la_liga", "markets": "h2h", "regions": "eu", "odds_format": "decimal"}.
En el primer partido de LaLiga con un 1X2 completo, muestra partido, hora, casa
y cuotas decimales de local, empate y visitante de un único mercado h2h de esa casa.
Si no puedes comprobar los tres resultados, di qué falta. No reintentes.
```

Si consultas la API directamente durante 3 horas al día, 12 días al mes, cada 5 minutos son
[432 créditos al mes con Free](https://parlay-api.com/signup?utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_es&utm_content=free_300s). Cada 30 segundos son
[4.320 créditos con Starter por 5 USD al mes](https://parlay-api.com/signup?tier=starter&billing_interval=month&utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_es&utm_content=starter_30s). Cuenta una región, un mercado y un crédito
por consulta facturable. Suma por separado otras llamadas y reintentos facturables.

## Brasileirão

Use `/parlay:brasileirao` sem chave da ParlayAPI. No teste de 29 de dezembro de 2026, a prévia
voltou sem jogos. Isso só descreve aquela consulta. Para testar o cálculo agora, imagine +150 para o
mandante e +180 para o visitante. As probabilidades implícitas somam 75,7%. Parece arbitragem até
você lembrar que um empate derruba as duas apostas. [Veja os três resultados em um jogo da Premier League](https://parlay-api.com/tools/odds-futebol-1x2?utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_br&utm_content=lesson).

Para buscar o 1X2 do Brasileirão, configure a chave no terminal conforme a seção [Install](#install).
Cole apenas a pergunta abaixo no Gemini (1 crédito). Escolhemos a região europeia para consultar casas dessa região
em jogos do Brasil. O Brasileirão identifica a competição. Se você precisa de casas brasileiras, consulte o [catálogo brasileiro](https://parlay-api.com/v1/meta/book-catalog?class=br) antes de usar créditos. Em 31 de dezembro de 2026, o [relatório de regiões](https://parlay-api.com/v1/meta/regions) indicava que o filtro `br` não selecionava nenhuma casa específica do Brasil. Às 20:21 UTC desse dia, nenhuma das oito chaves brasileiras tinha atividade registrada nas 24 horas anteriores nas contagens disponíveis. Confira `live` em cada linha. O total geral inclui outros países.

```text
Chame parlayapi_get_odds uma só vez com
{"sport_key": "soccer_brazil_campeonato", "markets": "h2h", "regions": "eu", "odds_format": "decimal"}.
No primeiro jogo do Brasileirão com 1X2 completo, mostre os times, horário, casa
e odds decimais de mandante, empate e visitante de um único mercado h2h dessa casa.
Se não puder confirmar os três resultados, diga o que falta. Não repita a consulta.
```

Se você fizer a mesma consulta direto na API por 3 horas em cada um de 12 dias no mês, a cada 5 minutos
são [432 créditos por mês no Free](https://parlay-api.com/signup?utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_br&utm_content=free_300s). A cada 30 segundos são
[4.320 créditos no Starter por US$ 5 ao mês](https://parlay-api.com/signup?tier=starter&billing_interval=month&utm_source=gemini_cli&utm_medium=extension&utm_campaign=gemini_1x2_br&utm_content=starter_30s). A conta considera uma região, um mercado
e um crédito por consulta cobrada. Some outras chamadas e novas tentativas cobradas à parte.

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
- **No games or no prices for a league**: a successful empty list means zero rows for that request. An error or
  incomplete response leaves the count unknown.
- **`OUT_OF_USAGE_CREDITS` or `CREDIT_LIMIT_REACHED`** — Pause metered calls. You can have two credits left
  and still get refused on a three-credit request. Check usage for the key you used and the reset time, if shown.
  If a payment issue reduced your allowance, check billing first.
- **`BILLING_PAST_DUE_SOFT_CAP`** — Open [billing](https://parlay-api.com/dashboard/billing) privately to check the
  outstanding payment. Keep keys and invoice links out of chat.
- **ParlayAPI 429** — Slow down and wait for the indicated delay, if supplied. A rate limit says nothing about
  your remaining monthly credits. A generic 402 or 403 alone also leaves the cause unclear.

### Will my next month fit?

Take one sport, one moneyline market and one region at one credit per call. For three hours on each of 12 days,
[every five minutes](https://parlay-api.com/cost?sports=1&markets=1&regions=1&live=0&every=300&days=12&hours=3&utm_medium=extension&utm_campaign=gemini_allowance&utm_content=slow)
uses 432 credits and fits Free.
[Every 30 seconds](https://parlay-api.com/cost?sports=1&markets=1&regions=1&live=0&every=30&days=12&hours=3&utm_medium=extension&utm_campaign=gemini_allowance&utm_content=fast)
uses 4,320 and fits Starter. Count other calls, extra pages and billable retries separately.

If you need more room, [compare plans on your current account](https://parlay-api.com/upgrade).
You can also wait for the allowance to reset.

### Already installed?

Run `gemini extensions update parlay-board` and review any prompts. Check the version with
`gemini extensions list` (the account and two-league guidance requires 1.3.3 or newer). Start a new session after updating.

## Remove

```sh
gemini extensions uninstall parlay-board
```
