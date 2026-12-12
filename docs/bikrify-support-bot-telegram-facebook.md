# Bikrify Support Bot: Telegram + Facebook Messenger on one n8n AI agent

One AI agent answers customers on **Telegram** and on a **Facebook Page (Messenger)**. It answers only from the Bikrify FAQ (vector search), remembers each conversation, and saves leads to a Google Sheet while emailing the customer and the owner.
WhatsApp is the next door; it uses the same Meta app and the same pattern.

![Bikrify Support Bot canvas](../screenshots/28-bikrify-support-bot-telegram-facebook.png)

Workflow file: [`workflows/28-bikrify-support-bot-telegram-facebook.json`](../workflows/28-bikrify-support-bot-telegram-facebook.json)
(personal IDs, emails, the verify token and the ngrok domain are replaced with placeholders).

```mermaid
flowchart LR
  T[Telegram message] --> TN[Telegram: Normalize]
  F[Facebook message] --> FH[FB: Message Hook] --> FE[FB: Skip Echo] --> FN[FB: Normalize]
  TN --> A[Bikrify Support Agent]
  FN --> A
  A <-->|FAQ search| DB[(Postgres + pgvector)]
  A <-->|memory per channel:user| DB
  A -->|save_lead tool| L[Chain 3: Sheet, emails]
  A --> R{Reply Channel?}
  R -->|Telegram| TS[Telegram: Send Reply]
  R -->|Facebook| FS[FB: Send Reply]
```

## The five chains on the canvas

| Chain | Name | Trigger | Job |
|---|---|---|---|
| 1 | FAQ Loader | Google Drive Trigger (file changed) | Download the FAQ, split on `---`, embed with Gemini, store in table `bikrify_faq` |
| 2 | Chat brain | Telegram Trigger or Chain 5 | The AI agent: FAQ tool, memory, `save_lead` tool, Gemini with Groq fallback, then reply to the right door |
| 3 | Save lead + emails | Execute Workflow Trigger (called by the `save_lead` tool) | Append to the Leads sheet, check the email has `@`, email the customer, email the owner, return `saved` |
| 4 | Facebook verify | Webhook GET `fb_bot` | The one-time Meta handshake that proves the URL is yours |
| 5 | Facebook messages | Webhook POST `fb_bot` | Receives real customer messages, ignores echoes, normalizes, sends them to the agent |

The idea that makes two doors share one brain: every door converts its own message into the same three fields, **`channel`, `user_id`, `text`**. The agent only reads those.
The memory key is `channel:user_id` (for example `telegram:123`, `facebook:456`), so users on different doors never share a conversation.

## Part 1: make n8n reachable from the internet

Telegram and Meta call your webhook, so n8n needs a public HTTPS URL. Locally I use ngrok: [ngrok guide](ngrok-local-webhooks.md).
Two rules that cost me time:
1. A webhook only exists on the **Production URL after you click Publish**. Before that, n8n answers `404 The requested webhook "GET fb_bot" is not registered`.
2. Every time you change a webhook node, Publish again.

## Part 2: Telegram, step by step

1. **Create the bot.** In Telegram, open `@BotFather`, send `/newbot`, choose a name and a username. BotFather gives you a token. Treat it like a password and never commit it.
2. **Add the credential in n8n.** Credentials, Create, Telegram API, paste the token.
3. **Trigger.** Add a **Telegram Trigger**, updates = `message`. Rename it `Telegram: Customer Message`.
4. **Normalize.** Add an **Edit Fields** node named `Telegram: Normalize` with three fields:
   - `channel` = `telegram`
   - `user_id` = `{{ $json.message.chat.id }}`
   - `text` = `{{ $json.message.text }}`
5. **Agent.** The AI Agent prompt is `{{ $json.text }}` (not the Telegram path), so any door can feed it. Memory session key: `{{ $json.channel }}:{{ $json.user_id }}`.
6. **Reply.** After the agent, a **Telegram** node (Send a text message):
   - Chat ID: `{{ $('Telegram: Customer Message').item.json.message.chat.id }}`
   - Text: `{{ $json.output }}`
   - Additional fields: Parse Mode `HTML`, Append n8n attribution **off**.
7. **Publish** and send the bot a message.

Why HTML parse mode: the model writes `*`, `_` and other Markdown characters, and Telegram's Markdown parser rejects them with `Bad Request: can't parse entities`. HTML mode plus a system prompt line "reply in plain text only" fixed it.

## Part 3: Facebook Page, step by step

### 3.1 Create the Meta app
1. Go to developers.facebook.com and sign in with the Facebook account that is an **admin of the Page**. Register as a developer if asked.
2. **My Apps, Create App.** Enter an app name and a contact email (the email only receives Meta notices, it does not decide who owns the app).
3. **Use cases:** tick **Engage with customers on Messenger from Meta**. I also ticked **Connect with customers through WhatsApp** (it asks for a business portfolio). Use cases cannot be removed after creation, so tick only what you will use.
4. **Business:** create or pick a business portfolio (I created one named Bikrify). It shows as "Unverified business"; that is fine while testing.
5. **Requirements** shows none for the use cases. Click Next, then **Create app**.
6. On the dashboard open **Use cases, Customize** for Messenger, then **Messenger API Settings**. That page holds the two things you need: **Configure webhooks** and **Generate access tokens**. (The "Permissions and features" page is not the one; do not click Add buttons there.)

### 3.2 Chain 4: answer Meta's handshake (build this before pressing Verify)
When you save a webhook URL, Meta sends a GET with `hub.mode`, `hub.verify_token` and `hub.challenge`. You must reply with the challenge as plain text, but only if the token matches the secret you invented.

| Node | Settings | Why |
|---|---|---|
| **Webhook** | Method `GET`, Path `fb_bot`, Respond = *Using 'Respond to Webhook' node* | The handshake is a GET. A custom reply is needed, so another node answers |
| **If** | `{{ $json.query['hub.verify_token'] }}` is equal to `YOUR_VERIFY_TOKEN` | Proves the caller knows your secret |
| **Respond to Webhook** (true) | Respond With *Text*, body `{{ $('Webhook').item.json.query['hub.challenge'] }}` | Meta wants its own number back, nothing else |
| **Respond to Webhook1** (false) | No data (a 403 is cleaner) | Strangers learn nothing |

Click **Publish**, then test locally before touching Meta:
```
curl "http://localhost:5678/webhook/fb_bot?hub.mode=subscribe&hub.challenge=123456789&hub.verify_token=YOUR_VERIFY_TOKEN"
```
It must print `123456789`.

### 3.3 Register the webhook in Meta
1. In Messenger API Settings, **Configure webhooks**:
   - Callback URL: `https://YOUR-DOMAIN.ngrok-free.dev/webhook/fb_bot`
   - Verify token: the same secret word
2. **Verify and save.** Then tick the **`messages`** field.
   If Meta says *"The callback URL or verify token couldn't be validated"*, first check the workflow is **Published**, ngrok is running and the token has no extra space.

### 3.4 Connect the Page and store the token safely
1. **Generate access tokens, Add or remove Pages**, pick the Page in Facebook's popup, then **Generate token**.
2. **Never paste the token into chat, a node field or Git.** In n8n create a credential **Header Auth**: Name `Authorization`, Value `Bearer <token>`, credential name `Facebook Page Token`.
3. Make sure the Page is subscribed to `messages`.

### 3.5 Chain 5: receive and answer real messages
Same path as chain 4, but customers arrive as **POST**.

| Node | Settings | Why |
|---|---|---|
| **FB: Message Hook** | Webhook, Method `POST`, Path `fb_bot`, Respond **Immediately** | Meta expects a quick 200 and retries if the AI is slow |
| **FB: Skip Echo** (If, AND) | `{{ $json.body.entry[0].messaging[0].message?.text }}` is not empty **and** `{{ $json.body.entry[0].messaging[0].message?.is_echo === true }}` is false | Ignores read receipts and Meta's copy of the bot's own replies, otherwise the bot answers itself forever |
| **FB: Normalize** (Edit Fields) | `channel` = `facebook`, `user_id` = `{{ $json.body.entry[0].messaging[0].sender.id }}`, `text` = `{{ $json.body.entry[0].messaging[0].message.text }}` | Same shape as Telegram |
| **Bikrify Support Agent** | the same node as Telegram | One brain |
| **Reply Channel?** (If) | `{{ $('Telegram: Normalize').isExecuted }}` is true | true sends to Telegram, false to Facebook |
| **FB: Send Reply** (HTTP Request) | POST `https://graph.facebook.com/v21.0/me/messages`, auth Header Auth `Facebook Page Token`, JSON body `{{ JSON.stringify({ recipient: { id: $('FB: Normalize').item.json.user_id }, messaging_type: 'RESPONSE', message: { text: $json.output } }) }}` | Facebook's reply API. `JSON.stringify` avoids broken JSON when the answer has quotes or line breaks |

GET and POST can share one path because the methods differ. Two nodes with the **same method and path** in one workflow make Publish fail with *"There is a conflict with one of the webhooks"*.

### 3.6 Testing while the app is in Development mode
- Only people with a **role on the app** (admin, developer, tester) get answers. Messages from anyone else never reach your webhook.
- You cannot add roles from the app's own *App roles* page when the app belongs to a business portfolio (error: *"Unable to add a user with a role on the app's owning business"*). Add people in **Business settings, Users, People**, assign the app asset with *Test app*, and they accept the invite.
- Test from a second Facebook account that has a role, not from the profile that owns the Page.

### 3.7 Letting everyone message the Page (not done yet)
Per Meta's docs, Standard Access (the default) limits data to people with a role. Everyone else needs **Advanced Access** for `pages_messaging`, which needs **Business Verification** and **App Review**. Meta's requirements include a data deletion URL, the Page published, a webhook that answers 200 quickly and a way for reviewers to test the bot (a privacy policy URL and a screencast are normally asked too); `business_management` is called out as a dependency of `pages_messaging`.
Plan: first move n8n from a local PC behind ngrok to an always-on server with a fixed HTTPS address, then submit, because reviewers test the live bot and a sleeping PC fails the review.

## Chain 3: save the lead and send the emails
The agent calls a **Call n8n Workflow** tool named `save_lead` that points at this same workflow. The entry is **Lead Start** (Execute Workflow Trigger with `customer_name`, `phone_number`, `email`, `inquiry`):
1. **Sheet: Save Lead** appends a row to the Leads sheet.
2. **Check: Has Mail**: the email contains `@`.
3. **Email: Customer** (Gmail, plain text, no n8n attribution): thank-you message.
4. **Email: Owner**: lead details to the owner(s), comma separated. In this export the false branch also goes here so the owner hears about leads that have no email.
5. **Lead: Return** sets `status = saved` so the agent can tell the customer.

The system prompt tells the agent to call `save_lead` once, only after it has all four fields, and to never promise trials, prices, discounts or logins unless the FAQ says so.

## Problems I hit and the fixes

| Symptom | Cause | Fix |
|---|---|---|
| Gemini 429 "too many requests" | Free-tier rate limits (a Gemini Pro app subscription does not give API quota) | Add a fallback chat model (Groq) in the agent: turn on *Enable Fallback Model* |
| Telegram `can't parse entities` | Markdown characters in the answer | Parse Mode HTML, plain-text system prompt |
| FAQ search returned junk like `0`, `user` | The data loader wrote JSON instead of the text | Truncate `bikrify_faq`, download the doc as `text/plain`, loader type Binary/Text, then reload |
| `404 ... is not registered` | Workflow not published, or published version lacks the node | Click Publish after every webhook change |
| Meta: callback URL could not be validated | Same: not published, or ngrok down | Test with curl locally first |
| Publish fails: webhook conflict | Two POST webhooks with the same path | Keep one, disable or delete the duplicate |
| Bot invented a "free trial login" | Nothing stopped the model | Rule in the system prompt, FAQ search first |
| Emails sent from the wrong Gmail | A Gmail credential sends as the Google account that was signed in, whatever the credential is named | Create a new credential and sign in with the right account |
| Facebook bot silent | Sender has no app role, or `messages` field not ticked | Add a tester via Business settings, tick `messages` |

## Importing the workflow
1. n8n, Workflows, Import from file, choose the JSON.
2. Replace every `REPLACE_WITH_YOUR_CREDENTIAL_ID` by re-selecting your credential on each node (Telegram, Gemini, Groq, Postgres, Google Drive, Google Sheets, Gmail, Facebook Page Token).
3. Replace `YOUR_VERIFY_TOKEN`, `YOUR_OWNER_EMAIL`, `YOUR_LEADS_SHEET_ID`, `YOUR_FAQ_FILE_ID` and the `YOUR-DOMAIN` URL.
4. Open **Tool: Save Lead** and re-select *this* workflow (the id inside the file is from my instance).
5. Create the vector table by running the FAQ chain once (see [the RAG guide](bikrify-supabase-postgres-guide.md)), then Publish.

## Security notes
- Tokens (Telegram, Page token, app secret, Groq, Gemini) live only in n8n credentials.
- The export contains credential names, never keys. Scan before committing:
  `grep -nEi "Bearer|api[_-]?key|@gmail|ngrok" workflows/28-*.json`
- The verify token is a shared secret, so keep a real one out of the repo.
