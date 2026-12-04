# Flowise: Stock news finder (agents + webhook to n8n)

Flow: `chat -> Supervisor -> Research_Agent (SerpAPI) -> Sheets_Agent (Custom Tool) -> n8n webhook -> Google Sheets`

Files: [Flowise export](../workflows/25-flowise-stock-news-finder-agentflow.json), [n8n webhook workflow](../workflows/24-stock-news-webhook-to-sheets.json).

## Run Flowise locally
```
npm install -g flowise
npx flowise start
```
Open http://localhost:3000. The Supervisor/Worker nodes are under **Agentflows, V1 tab** (Multi Agents).

## Setup
- Credentials in Flowise: Google Gemini API key, SerpAPI key (from serpapi.com, not Google Cloud).
- Supervisor prompt must contain `{team_members}`. Worker prompts must contain **no** `{...}` placeholders, or Flowise says "Worker input variables values are not provided!".
- Supervisor prompt used: call Research_Agent once, then Sheets_Agent once with the ticker and price, then FINISH. Recursion limit 8 stops endless loops.
- Research_Agent replies `TICKER: <ticker> | PRICE: <number>` first, then a short news summary.

## Custom Tool `Create_Sheet`
Created under **Tools, Create**. Schema: `stockticker` (string, required), `price` (number, required). Schema names become `$stockticker` and `$price` in the code. The tool is not part of the agentflow export, so recreate it:

```js
const fetch = require('node-fetch');
const url = 'http://127.0.0.1:5678/webhook/stock-news'; // your n8n production webhook URL
try {
    const response = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ stock_ticker: $stockticker, stock_price: $price })
    });
    const text = await response.text();
    return 'STATUS ' + response.status + ': ' + text;
} catch (error) {
    return 'ERROR: ' + error.message;
}
```

## n8n side
Webhook (POST, path `stock-news`) then Google Sheets **Append row**. Use *Map Each Column Manually*: `{{ $json.body.stock_ticker }}` and `{{ $json.body.stock_price }}` (webhook data is under `body`; Map Automatically does not work). Publish the workflow.

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| `MODULE_NOT_FOUND` on start | incomplete global install | reinstall `flowise@latest` |
| "Tool not found" | empty Custom Tool node | create the tool, then select it |
| "Worker input variables values are not provided" | supervisor prompt pasted into a worker | worker prompts without `{}` |
| Agent loops on Research_Agent | loose supervisor prompt | one call per worker, then FINISH, recursion limit 8 |
| Webhook never hit | test URL used, variable names did not match schema | production URL, `$stockticker` / `$price` |
| Empty replies, 429 / 503 | Gemini free tier rate limits (one question = many calls) | wait, use a lighter model via *Custom Model Name*, or enable billing |

Flowise and n8n on the same PC: use `http://127.0.0.1:5678/webhook/...` (production URL, no ngrok). ngrok is only needed when something on the internet (Telegram) must reach local n8n.

**Status:** the n8n webhook to Sheets path is tested. The full agent chain still depends on Gemini free-tier limits, so it may time out under throttling.
