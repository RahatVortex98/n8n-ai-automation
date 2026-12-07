# Bikrify AI Chatbot: Supabase, Postgres and Website Integration Guide

## Overview

The Bikrify chatbot is two n8n workflows that share one Supabase Postgres database: the first loads your FAQ into a searchable table, the second answers customers by searching that table.

```mermaid
flowchart LR
    GH[FAQ file on GitHub] -->|downloads| W1[Workflow 1: load FAQ]
    W1 -->|writes| DB[(Supabase Postgres<br/>bikrify_faq<br/>n8n_chat_histories)]
    V[Website visitor] <-->|question and reply| W2[Workflow 2: chatbot]
    W2 <-->|reads FAQ, saves chat| DB
    W2 -->|leads| GS[Google Sheet]
    W1 -.->|text to numbers| GM[Google Gemini]
    W2 <-.->|numbers and replies| GM
```

Workflow 1 writes the FAQ into Supabase. Workflow 2 reads it, keeps the chat memory there, and sends leads to a Google Sheet. Gemini does the language work for both.

| Workflow | Job | Starts from | Database tables used |
| --- | --- | --- | --- |
| Bikrify RAG FAQ knowledge | Loads the FAQ into the database | Manual button (Execute workflow) | Writes `bikrify_faq` |
| Bikrify memory (the chatbot) | Answers customers, remembers the chat, saves leads | Public chat (Chat Trigger) | Reads `bikrify_faq`, writes `n8n_chat_histories` |

The two workflows never call each other. They meet only in the database, so three things must match in both: the same Postgres credential, the same table name `bikrify_faq` (lowercase), and the same embedding model (Embeddings Google Gemini).

**What each part does, in plain words**

- **GitHub raw file:** the FAQ text lives in `knowledge/bikrify-faq.md` in your repository. Workflow 1 downloads it with an HTTP Request node.
- **Character Text Splitter:** cuts the FAQ at every `---` line into blocks. Your last run produced 6 blocks.
- **Embeddings Google Gemini:** turns each block (and later each customer question) into a list of numbers that represents its meaning.
- **Postgres PGVector Store:** saves those numbers in Supabase (workflow 1) and searches them by closeness of meaning (workflow 2).
- **AI Agent:** the chatbot's brain. It decides when to search the FAQ, when to save a lead, and writes the reply.
- **Postgres Chat Memory:** keeps the last 10 messages of each conversation in Supabase, so the bot remembers the chat even after n8n restarts.
- **addLead (Google Sheets):** appends Name, Phone, Email and Interested In to your Bikrify\_lead sheet.

## Supabase from zero

Supabase gives you a hosted Postgres database in the cloud, free for small projects. You create one account, one organization and one project, then switch on the `vector` extension.

1. **Sign in.** Go to supabase.com and sign in with GitHub. Use the same GitHub account every time. Different GitHub accounts are different Supabase accounts, with different projects. Your Bikrify project lives under the RahatVortex98 login.
2. **Create an organization.** An organization is the folder that holds your projects. Yours is called Bikrify. Choose the Free plan.
3. **Create a project.** Click New project and fill in:
   - **Name:** any name (yours is "RahatVortex98's Project").
   - **Database password:** choose a strong one and save it in a password manager now. n8n needs it later, and Supabase never shows it again.
   - **Region:** pick the region closest to your users and to your n8n server. Yours is ap-southeast-1.
   - Wait a few minutes until the project says it is ready.
4. **Turn on vector.** Open Database, then Extensions, search for `vector`, and switch it on. This is what lets Postgres store and search meaning. Your project runs pgvector 0.8.2.
5. **Check which project is open** before every task. The project name sits at the top left of the dashboard. Writing into the wrong project looks exactly like writing nothing.

**Where things are in the dashboard**

| Area | What it is for | You will use it to |
| --- | --- | --- |
| Table Editor | A spreadsheet view of your tables | Check that `bikrify_faq` has rows |
| SQL Editor | Type SQL commands and run them | Clear the table, count rows, run searches |
| Database, Extensions | Switch features on or off | Enable `vector` |
| Connect button (top bar) | Shows the connection details | Copy host, user and port for n8n |
| Project Settings, Database | Database password and network settings | Reset a lost password |

**Free plan limits (as published on the Supabase pricing page):** 500 MB database size, 2 active projects, and free projects are paused after 1 week of inactivity. A paused project stops answering, so the chatbot would fail until you restore the project from the dashboard. Your FAQ (6 stored blocks) is well under 1 MB, so size is not a problem. The pause is the real risk for a customer-facing bot; see Security and costs.

## Connecting n8n to Supabase

For n8n, use the **Session pooler** connection. It works over IPv4, keeps one connection open for the whole session, and is the mode Supabase recommends when your network has no IPv6.

Supabase offers three ways in. Copy the real values from the Connect button at the top of your project, because the pooler host contains a cluster number that cannot be guessed.

| Mode | Host and port | Works on IPv4 (free plan) | Use it for |
| --- | --- | --- | --- |
| Direct connection | `db.[PROJECT-REF].supabase.co:5432` | No, IPv6 only | A server that has IPv6, migrations, backups |
| Shared pooler, session mode | `aws-[INDEX]-[REGION].pooler.supabase.com:5432` | Yes | **n8n**, desktop tools, any always-on app on an IPv4 network |
| Shared pooler, transaction mode | `aws-[INDEX]-[REGION].pooler.supabase.com:6543` | Yes | Serverless and edge functions. Prepared statements are not supported here |

**Fill the n8n Postgres credential like this**

| n8n field | Value |
| --- | --- |
| Host | The session pooler host from Connect, ending in `.pooler.supabase.com` |
| Database | `postgres` |
| User | `postgres.[PROJECT-REF]` (the dot and your project reference are required for the pooler) |
| Password | The database password you chose when creating the project |
| Port | `5432` |
| SSL | Leave the default that already works. If you see an SSL error, set SSL to Require |

To find these values: open your project, click Connect, choose the **Session pooler** tab and copy the host and user. Name the credential so you can recognize it later, for example `Supabase Bikrify ap-southeast-1`, and use the **same credential** in both workflows.

**Typical errors and what they mean**

| Error you see | Likely cause | Fix |
| --- | --- | --- |
| Timeout, `ENOTFOUND` or `ECONNREFUSED` on `db.xxxx.supabase.co` | Direct connection needs IPv6 and your network is IPv4 only | Switch to the session pooler host |
| `password authentication failed` | Wrong password, or the user is `postgres` instead of `postgres.[PROJECT-REF]` | Reset the password in Project Settings, Database, and fix the user |
| `Tenant or user not found` | The project reference or region in the host and user do not match one project | Copy host and user together from the same Connect dialog |
| `type "vector" does not exist` | The `vector` extension is off | Database, Extensions, switch on `vector` |
| Workflow shows success but the table stays empty | The credential points to a different project or account than the one you are looking at | Compare the user's project reference with the project open in the dashboard |

## Postgres and pgvector explained

Postgres is the database engine, and pgvector is an add-on that lets it store and compare meaning as numbers. Supabase runs both for you.

**Postgres in four words.** A *database* holds *tables*. A table has *columns* (the fields) and *rows* (the records). You talk to it with SQL. Everything in this project lives in the `public` schema, the default folder for tables.

**What is stored in `bikrify_faq`.** n8n created this table itself on the first insert. Each row is one FAQ block:

| Column | Type | What it holds |
| --- | --- | --- |
| `id` | uuid | A unique id for the row |
| `text` | text | The FAQ block in plain words, for example the Orders and delivery questions |
| `metadata` | jsonb | Extra facts n8n adds, such as which lines of the file the block came from |
| `embedding` | vector | The meaning of the text as a long list of numbers |

**How the search works.** When a customer asks a question, Gemini turns it into the same kind of number list. Postgres then finds the rows whose `embedding` is closest to it. Close numbers mean close meaning, so "how long does shipping take" finds the delivery block even though the words differ. pgvector has three distance operators: `<=>` (cosine distance, the usual choice for text), `<->` (straight-line distance) and `<#>` (negative inner product). Smaller distance means a better match.

**Indexes.** An index makes search fast on big tables. Supabase recommends HNSW indexes over IVFFlat in most cases. HNSW supports up to 2,000 dimensions for the `vector` type. With 6 rows you need no index at all. Add one only when you store thousands of blocks.

**SQL you will actually use** (SQL Editor in Supabase):

```sql
-- how many FAQ blocks are stored (expect 6 after one clean load)
select count(*) from public.bikrify_faq;

-- read what is stored, first 80 characters of each block
select id, left(text, 80) as preview from public.bikrify_faq;

-- how many numbers each embedding has (depends on the embedding model)
select vector_dims(embedding) from public.bikrify_faq limit 1;

-- empty the FAQ table before loading a new version
truncate table public.bikrify_faq;

-- last 20 chat memory rows, once the chatbot has been used
select * from public.n8n_chat_histories order by id desc limit 20;
```

If `vector_dims` returns more than 2,000, an HNSW index on that column will be refused. That does not affect a 6-row table, but check it before you scale.

## Workflow 1: loading the FAQ

"Bikrify RAG FAQ knowledge" reads the FAQ file from GitHub, cuts it into blocks, turns each block into numbers and saves them in Supabase. It is a one-button workflow: nothing starts it except you.

| Node | Setting that matters | Why |
| --- | --- | --- |
| When clicking Execute workflow | Manual trigger | You decide when the FAQ is reloaded |
| Github Repo (HTTP Request) | GET `https://raw.githubusercontent.com/RahatVortex98/n8n-ai-automation/main/knowledge/bikrify-faq.md`, response format Text | Downloads the file. The text arrives in a field called `data` |
| Default Data Loader | Type of Data JSON, Mode Load Specific Data, Data `{{ $json.data }}`, Text Splitting Custom | Takes the downloaded text as the document. The earlier Binary setting found nothing and produced an empty list |
| Character Text Splitter | Separator `---`, chunk size and overlap left at the defaults | Cuts the file at each `---` line, one block per FAQ section |
| Embeddings Google Gemini | Your Gemini credential | Turns each block into numbers |
| Postgres PGVector Store | Operation Mode Insert Documents, Table Name `bikrify_faq` | Saves text, metadata and numbers. Creates the table if it does not exist |

A good run shows 1 item leaving the GitHub node and 6 items entering the PGVector node, and 6 rows in the table.

**Every run adds rows; it never replaces them.** Running the workflow twice gives 12 rows, with each block stored twice. The bot then wastes search slots on duplicates.

**Safe way to update the FAQ**

1. Edit `knowledge/bikrify-faq.md` in GitHub and commit. Keep `---` between sections.
2. Wait about 5 minutes, because GitHub's raw links are cached for a short time.
3. In Supabase SQL Editor, run `truncate table public.bikrify_faq;`
4. Run workflow 1 once.
5. Check the count with `select count(*) from public.bikrify_faq;`
6. Ask the chatbot a question that only the new text can answer.

**Optional: make every run replace the old data.** Add a Postgres node (operation Execute Query) between the GitHub node and the PGVector node with this query. It clears the table only if the table already exists, so the first run does not fail. Test it once before relying on it.

```sql
DO $$ BEGIN
  IF to_regclass('public.bikrify_faq') IS NOT NULL THEN
    TRUNCATE TABLE public.bikrify_faq;
  END IF;
END $$;
```

A node that runs a query returns no rows, which can stop the flow before the next node. If that happens, open that node's Settings and switch on Always Output Data.

## Workflow 2: the chatbot

"Bikrify memory" is the live bot. A visitor's message enters at the Chat Trigger, the AI Agent decides which tools to use, and the reply goes back to the chat. This is how your exported file is set up today.

| Part | Current setting | What it does |
| --- | --- | --- |
| When chat message received | Public chat on, Allowed Origins empty | Receives the visitor's message |
| AI Agent | Custom system message (below) | The brain: reads the message, calls tools, writes the reply |
| Google Gemini Chat Model | models/gemini-3.5-flash | The language model that writes the reply |
| Postgres Chat Memory | Context window 10 | Remembers the last 10 messages of each chat in Supabase |
| Postgres PGVector Store (tool) | Retrieve Documents (As Tool for AI Agent), table `bikrify_faq`, description set | Lets the agent search the FAQ |
| Embeddings Google Gemini | Same model as workflow 1 | Turns the visitor's question into numbers for the search |
| addLead (Google Sheets tool) | Append row to the Bikrify\_lead sheet, tab Lead list; Name, Phone, Email, Interested In filled by the AI | Saves a lead |

**Why the bot now answers from the FAQ.** Before the FAQ tool was attached, the agent had nothing to search and answered from the model's general knowledge, which invented a different company. The system message now forces a search first, and the PGVector tool supplies the answer.

**Likely cause of the duplicate leads.** The system message tells the agent to call addLead "whenever customer gives their information". A customer usually gives a name first, then a phone number, then an email, so the agent may append one row per message. An Append operation never updates an existing row. Two fixes, best used together:

1. Tell the agent to call addLead once, after it has the name and phone (prompt below).
2. In the addLead node, change the operation from Append Row to **Append or Update Row** and match on the `Phone` column. A second call with the same phone then updates the row instead of adding another.

**Suggested system message** (replace the current one; it also drops the sentence about opening hours, which is not part of Bikrify's FAQ):

```text
You are the Bikrify assistant. You help visitors learn about Bikrify's online stores, order dashboard, courier integration, plans and demo.

Rules:
1. For every question about Bikrify, call the bikrify_faq tool first and answer only from what it returns. Never use outside knowledge.
2. If the tool has no answer, say: "I don't have that information, our team will help you." Then ask for the person's name and phone number.
3. Keep answers short and friendly, 2 to 4 sentences. Reply in the language the visitor writes in.
4. After you have answered one or two questions, politely ask for name, phone, email and what they are interested in. Ask for one thing at a time.
5. Call the addLead tool exactly ONE time per person, only after you have at least their name and phone. Put everything you know into that single call. Never call it again for the same person.
6. Never invent prices, delivery times or promises.
```

In the PGVector tool, your exported file has no explicit Name. If the agent ever skips the tool, set Name to `bikrify_faq` and keep the description that says to use it for any question about Bikrify, its store, orders, delivery, plans, pricing or contact.

**Test before you show anyone**

| Ask | Good result |
| --- | --- |
| What is Bikrify? | A software company that builds online stores and order dashboards, in the FAQ's words. Logs show a PGVector tool call |
| Does it work with couriers? | Yes, courier integration is included |
| Do I need technical knowledge? | No, the team sets up the store |
| Do you sell mobile phones? | "I don't have that information" and a request for name and phone |
| Give your name and number in two separate messages | One new row in the Lead list sheet, not two |

Open the AI Agent's Logs after each question. If no tool call appears for a Bikrify question, the agent answered from its own head.

## Adding the bot to a website or any software

The bot lives behind one web address, so anything that can show a chat box or send an HTTP request can use it. There are four ways in, from easiest to most flexible:

| Way | Best for | Effort | Control |
| --- | --- | --- | --- |
| 1. n8n chat widget (paste a script) | Any website: HTML, WordPress, Shopify, Laravel Blade, React | 5 minutes | Low |
| 2. Hosted chat page in an iframe or link | A quick demo, a link in a message | 2 minutes | Low |
| 3. Your own backend calls n8n (Laravel, Python, Node) | A custom chat box, a mobile app, other software, per-user rules | 1 to 2 hours | High |
| 4. Messaging channels (WhatsApp, Telegram, Messenger) | Customers who already chat there | Half a day, plus account approval | Medium |

### Way 1: the n8n chat widget

Three things must be true first: the workflow starts with a **Chat Trigger** node, the trigger's **Allowed Origins (CORS)** field contains your website's address so only your site can use the bot, and the workflow is **Active** (published). Use the **production** webhook URL from the Chat Trigger, never the test URL.

Paste this before the closing `</body>` tag of any page, with your own production URL:

```html
<link href="https://cdn.jsdelivr.net/npm/@n8n/chat/style.css" rel="stylesheet" />
<script type="module">
  import { createChat } from 'https://cdn.jsdelivr.net/npm/@n8n/chat/chat.bundle.es.js';
  createChat({
    webhookUrl: 'https://YOUR-N8N-DOMAIN/webhook/YOUR-ID/chat',
    initialMessages: ['Hi! I am the Bikrify assistant. How can I help?'],
    showWelcomeScreen: false
  });
</script>
```

If either file returns 404, add `/dist/` before the file name in both addresses (older package versions keep the files there).

Useful options from the package page: `mode` is `'window'` (a chat bubble that opens a window, the default) or `'fullscreen'` (fills a container you name with `target`); `chatSessionKey` renames the session field; `initialMessages` sets the opening lines; `i18n` changes the interface text, and only English is supported. Colours and sizes are changed with CSS variables such as `--chat--color-primary` and `--chat--window--width`.

**Where to paste it**

| Your site | Where the snippet goes |
| --- | --- |
| Plain HTML | Before `</body>` in each page, or in the shared footer |
| Laravel | `resources/views/layouts/app.blade.php`, before `</body>` |
| WordPress | A "header and footer scripts" plugin, or the theme's footer file |
| Shopify | Online Store, Themes, Edit code, `theme.liquid`, before `</body>` |
| React or Vue | `npm install @n8n/chat`, then call `createChat` once in a mount hook |

Your site must run on **HTTPS**. Browsers block an HTTPS page from calling an `http://` address, so the n8n address must be HTTPS too (see the VPS section).

### Way 2: hosted chat page

The Chat Trigger can also serve its own chat page at a URL, which you can open in a browser or place in an `<iframe>`. It needs no script on your site, but it has far fewer styling options than the widget, so use it for demos and for sharing a link.

### Way 3: your own backend calls n8n

Use this for a custom chat box, a mobile app, a desktop program, or when you want to add login, limits and logging in your own code. Your app sends a message to an n8n **Webhook** and receives the bot's reply as JSON. This is the contract you control, so it does not depend on the widget.

**On the n8n side**

1. Add a **Webhook** node: method POST, a path such as `bikrify-chat`, **Respond: Using Respond to Webhook Node**, and Authentication set to **Header Auth** with a secret you invent.
2. In the AI Agent, set **Source for Prompt** to *Define below* and the text to `{{ $json.body.message }}`.
3. In Postgres Chat Memory, set the Session ID to *Define below* with `{{ $('Webhook').item.json.body.sessionId }}`, so each visitor keeps their own memory.
4. After the AI Agent add a **Respond to Webhook** node, Respond With JSON, body `{{ { reply: $json.output } }}`.
5. Publish the workflow and use the **production** URL.

Keep the model, memory, FAQ tool and addLead exactly as they are now. Only the entrance and exit change.

**Laravel (your main stack).** Call n8n from your server, so the n8n address and secret never reach the browser, and add Laravel's rate limit:

```php
// routes/api.php
Route::post('/chatbot', [ChatbotController::class, 'send'])->middleware('throttle:20,1');

// app/Http/Controllers/ChatbotController.php
public function send(Request $request)
{
    $data = $request->validate([
        'message'    => 'required|string|max:1000',
        'session_id' => 'required|string|max:100',
    ]);

    $res = Http::timeout(60)
        ->withHeaders(['X-Bikrify-Key' => config('services.n8n.key')])
        ->post(config('services.n8n.chat_url'), [
            'message'   => $data['message'],
            'sessionId' => $data['session_id'],
        ]);

    return response()->json(['reply' => $res->json('reply')]);
}
```

Put `N8N_CHAT_URL` and `N8N_KEY` in `.env` and map them in `config/services.php` under `n8n` as `chat_url` and `key`. The header name must match the Header Auth credential in n8n.

**Python (FastAPI or any script):**

```python
import requests, os

def ask_bot(message: str, session_id: str) -> str:
    r = requests.post(
        os.environ["N8N_CHAT_URL"],
        json={"message": message, "sessionId": session_id},
        headers={"X-Bikrify-Key": os.environ["N8N_KEY"]},
        timeout=60,
    )
    r.raise_for_status()
    return r.json()["reply"]
```

**Browser JavaScript** works the same way with `fetch`, but call your own Laravel or Python endpoint, never n8n directly, or the secret is visible to every visitor.

Generate one `session_id` per visitor (for example a random string saved in the browser) and send the same one with every message. That is how memory knows who is who.

### Way 4: messaging channels

The same agent, memory and FAQ tool can sit behind a messaging app. Only the trigger and the reply node change.

| Channel | n8n trigger and reply | What you need | Note |
| --- | --- | --- | --- |
| Telegram | Telegram Trigger, Telegram node | A bot token from @BotFather | The easiest to try first |
| WhatsApp | WhatsApp Trigger, WhatsApp node | A Meta business account and WhatsApp Business Cloud API access | Approval takes time; outbound messages outside the reply window need approved templates |
| Messenger and Instagram | A webhook plus the Meta Graph API | A Meta app and a connected page or account | App review is needed before real customers can use it |

These channels are not tested in your project yet. Start with the web widget, prove the answers are right, then add one channel.

### Selling this to other businesses

To give each client their own bot, copy both workflows per client and change four things: the FAQ file (a new file in the repository), the table name (for example `acme_faq`), the system message, and the Allowed Origins. A separate table per client keeps their data apart and is the simplest to reason about. Use one Supabase project for all your own clients while you are small, and move a client to their own project when they ask for it or grow.

## Production on a VPS

Run n8n on a small VPS with Docker, put it behind HTTPS on your own domain, keep the editor private and expose only the chat webhook. Supabase stays where it is, so moving n8n does not move your data.

**Order of work**

1. **Domain.** Point a subdomain such as `n8n.bikrify.xyz` at the VPS with an A record.
2. **Server.** A small Ubuntu VPS with 2 GB of RAM is a common starting size (a rule of thumb, not a published minimum). Install Docker and the Compose plugin. Open only ports 22, 80 and 443 in the firewall.
3. **Run n8n in Docker**, bound to localhost so only your reverse proxy can reach it.
4. **Reverse proxy with HTTPS.** Nginx plus a free Let's Encrypt certificate, or Caddy, which gets certificates automatically.
5. **Move the workflows.** Export each workflow as JSON, import it on the VPS, then recreate the credentials there.
6. **Publish the chatbot workflow** and put its production URL in your website.

**docker-compose.yml**

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      - N8N_HOST=n8n.bikrify.xyz
      - N8N_PROTOCOL=https
      - N8N_PORT=5678
      - N8N_WEBHOOK_URL=https://n8n.bikrify.xyz/
      - N8N_PROXY_HOPS=1
      - NODE_ENV=production
      - GENERIC_TIMEZONE=Asia/Dhaka
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    volumes:
      - n8n_data:/home/node/.n8n
volumes:
  n8n_data:
```

Three settings decide whether the chat works on a VPS:

- **`N8N_WEBHOOK_URL`** is the public address n8n shows and registers for webhooks. Without it, n8n builds `http://localhost:5678/...` addresses, and your website would call its own computer. The n8n docs say this variable replaces `WEBHOOK_URL` from version 2.35.0, and is available from 2.30.0. On an older n8n, use `WEBHOOK_URL`. Keep the trailing slash.
- **`N8N_PROXY_HOPS=1`** tells n8n it sits behind one reverse proxy. The proxy must also pass the `X-Forwarded-For`, `X-Forwarded-Host` and `X-Forwarded-Proto` headers.
- **`N8N_ENCRYPTION_KEY`** encrypts the credentials stored in n8n. Choose a long random value once, store it in your password manager, and never change it. If you lose it, every saved credential becomes unreadable.

**Nginx: public chat, private editor.** The widget needs only the `/webhook/` path. Everything else, including the editor, is limited to your own address:

```nginx
server {
  listen 443 ssl;
  server_name n8n.bikrify.xyz;
  # ssl_certificate lines are added by certbot

  location /webhook/ {
    proxy_pass http://127.0.0.1:5678;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;
    proxy_read_timeout 300s;
  }

  location / {
    allow YOUR.OFFICE.IP.ADDRESS;
    deny all;
    proxy_pass http://127.0.0.1:5678;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

Get the certificate with `sudo certbot --nginx -d n8n.bikrify.xyz`. A home internet address often changes, which would lock you out of the editor. If yours does, reach the editor through an SSH tunnel or a VPN instead of an IP allow list.

**What does not move automatically**

| Item | What to do on the VPS |
| --- | --- |
| Workflows | Export JSON from the old n8n, import into the new one. Your repository already holds copies |
| Credentials (Gemini, Postgres, Google Sheets) | Create them again in the new n8n. Copy the Postgres values from Supabase Connect again |
| Google Sheets sign-in | In Google Cloud Console, add the new redirect address `https://n8n.bikrify.xyz/rest/oauth2-credential/callback` to your OAuth client, then reconnect the credential |
| Chat history table | Stays in Supabase, nothing to move |

**Backups.** Supabase's Free plan does not include automatic backups, but your FAQ is rebuildable from GitHub in one run of workflow 1, and leads go to a Google Sheet. What you must back up yourself: the `n8n_data` volume and the `N8N_ENCRYPTION_KEY`.

**Watching it.** Set an Error Workflow in n8n so failures email you (you already built one), and add a free uptime monitor that checks your website's chat page. Check the Executions list weekly.

## Security and costs

A public chatbot is open to everyone on the internet, so decide what a stranger can reach and what they can spend. Five rules cover most of the risk.

1. **Only the webhook address is public.** Your database password, Gemini key and Google credentials stay inside n8n. Never paste them in website code.
2. **Set Allowed Origins** on the Chat Trigger to your website address. Your current export has it empty, which accepts requests from anywhere.
3. **Limit abuse.** Anyone who finds the address can send thousands of messages and use up your Gemini quota. Cap message length (the Laravel example limits it to 1,000 characters), add rate limits in Laravel or Nginx, and set a spending or quota limit on the Gemini key in your Google account.
4. **Give a public bot only safe tools.** Visitors can try to talk the bot into breaking its rules. Your bot can read the FAQ and add a row to one sheet, which is a small blast radius. Do not give a public agent tools that send email, delete data or run free-form SQL.
5. **Lock the tables in Supabase.** Tables in the `public` schema can also be reached through Supabase's built-in web API. Chat history contains visitors' names and phone numbers, so switch on Row Level Security for both tables. n8n connects with the `postgres` role, which bypasses these rules, so the bot keeps working:

```sql
alter table public.bikrify_faq enable row level security;
alter table public.n8n_chat_histories enable row level security;
```

Run the SQL after the chat table exists (it is created on the first chat message), then send one test message to confirm the bot still answers.

Tell visitors in one line that the chat is saved, and keep the lead sheet private to your team.

**What it costs**

| Item | Cost and limits | Note |
| --- | --- | --- |
| Supabase Free | $0. 500 MB database, 2 active projects, no automatic backups | Projects are paused after 1 week of inactivity |
| Supabase Pro | From $25 per month. 8 GB disk, no pausing | Move here before real customers depend on the bot |
| n8n self-hosted | The software is free | You pay for the VPS; prices vary by provider |
| Gemini API | Pay per use after any free allowance | Check current pricing and set a quota in your Google account |
| Domain and HTTPS certificate | Domain per year; Let's Encrypt is free | You already own bikrify.xyz |

**The pause risk in plain words.** On the Free plan, if nobody uses the project for a week, Supabase pauses it, and the bot starts failing until you restore the project in the dashboard. A busy bot is rarely idle, but a demo bot can be. A scheduled n8n workflow that runs a trivial query such as `select 1` each day is a common workaround, though Supabase does not promise it counts as activity. The reliable fix is the Pro plan, once a paying client depends on the bot.

## Troubleshooting

When something fails, check three places in this order: the node's output in the n8n execution (how many items came out), the table in Supabase (are there rows), and the AI Agent's Logs (did it call a tool). "Succeeded" in n8n only means no node crashed, not that data was saved.

| What you saw | Real cause | Fix |
| --- | --- | --- |
| Workflow 1 "succeeded" but Supabase has no table | The Default Data Loader passed an empty list, so the PGVector node had nothing to insert (its output said "No output data returned") | Set Type of Data to JSON, Mode to Load Specific Data, Data to `{{ $json.data }}` |
| Same symptom, loader is correct | The Postgres credential points to a different Supabase project or account than the one you are viewing | Compare the credential's user (`postgres.[PROJECT-REF]`) with the project open in the dashboard |
| Same symptom, errors about `vector` | The `vector` extension is off | Database, Extensions, switch on `vector` |
| Table exists twice, or the bot cannot find it | `Bikrify_faq` and `bikrify_faq` are different tables, because Postgres keeps the capital letter in quoted names | Use lowercase `bikrify_faq` in both workflows |
| 12 rows instead of 6 | Workflow 1 was run twice, and each run adds rows | `truncate table public.bikrify_faq;` then run once |
| Bot describes a different company | The FAQ tool was not attached, so the model answered from general knowledge | Attach the PGVector tool and use the system message from the chatbot section |
| Bot never calls the FAQ tool | Weak tool description or no name | Set Name `bikrify_faq` and a clear description; keep rule 1 in the system message |
| Two rows per lead in the sheet | addLead was called on each message as details arrived | Call it once (prompt rule 5) and use Append or Update Row matching on Phone |
| Memory seems to forget | A different session ID is sent each time | Widget: leave the default. Custom backend: send the same `sessionId` for one visitor |
| Webhook URL shows `http://localhost:5678/...` on the VPS | n8n does not know its public address | Set `N8N_WEBHOOK_URL` (or `WEBHOOK_URL` on older versions) and restart |
| "Webhook not registered" or 404 | Workflow not published, the test URL was used, or the tunnel (ngrok) is down | Publish the workflow and use the production URL |
| Widget works in n8n but not on your site | Allowed Origins does not match your domain, or the page is HTTPS while the n8n address is HTTP | Add the exact site address to Allowed Origins and serve n8n over HTTPS |
| Bot suddenly fails after days of quiet | The free Supabase project was paused | Restore it in the dashboard; consider the Pro plan |
| Google Sheets tool fails after moving n8n | The OAuth redirect address changed with the domain | Add the new `/rest/oauth2-credential/callback` address in Google Cloud Console and reconnect |
| Browser shows no project, or a different one | You are signed in to Supabase with another GitHub account | Sign out and sign in with the account that owns the Bikrify organization |

**Habit that prevents most of these.** After any change to workflow 1, run `select count(*) from public.bikrify_faq;` and ask the bot one question that only the new data can answer.

## Checklist and next steps

**Fix before showing the bot to customers** (found in your two exported workflows and the FAQ run):

- [ ] Replace the placeholder phone number in the FAQ (`+880 181000000`, listed for both phone and WhatsApp) with your real number, commit, then reload workflow 1.
- [ ] Decide about Facebook in the FAQ. You told me Bikrify's branding should avoid Facebook, but two answers still mention it (who Bikrify is for, and taking orders from Facebook).
- [ ] Confirm `select count(*) from public.bikrify_faq;` returns 6 after one clean load.
- [ ] Paste the new system message into the AI Agent.
- [ ] Set Name `bikrify_faq` on the PGVector tool.
- [ ] Change addLead to Append or Update Row, matching on Phone.
- [ ] Fill Allowed Origins on the Chat Trigger with your website address.
- [ ] Switch on Row Level Security for `bikrify_faq` and `n8n_chat_histories`.
- [ ] Run the five test questions from the chatbot section and read the Logs.
- [ ] Publish the workflow and copy the production webhook URL.

**Then put it live**

- [ ] Paste the widget snippet into the bikrify.xyz layout, with the production URL.
- [ ] Test on your phone, on mobile data, in a private browser window.
- [ ] Record the demo video from the real bot, not an animation.
- [ ] Move n8n to a VPS with HTTPS when real customers depend on it.
- [ ] Move Supabase to the Pro plan when a paying client depends on it.

**Later**

- [ ] A second channel (Telegram first, then WhatsApp).
- [ ] A Laravel version of the chat box that calls n8n from your server (Way 3).
- [ ] A Python version of the same bot, with LangChain or FastAPI, as a standalone application.

When you change a live workflow, copy it first and test the copy. A broken live bot costs leads.

## Sources

Details about your own setup come from your two exported workflows and the n8n and Supabase screens you shared. Product facts come from these pages, read on 2026-12-07. Plans and prices change, so check the pricing page before you decide.

- [Supabase: connect to your database (modes, hosts, ports, IPv4 and IPv6)](https://supabase.com/docs/reference/postgres/connection-strings)
- [Supabase pricing (Free and Pro limits, pausing, backups)](https://supabase.com/pricing)
- [Supabase: pgvector extension (enable in the dashboard)](https://supabase.com/docs/guides/database/extensions/pgvector)
- [Supabase Vector overview (HNSW recommended, 2,000 dimension limit)](https://supabase.com/vector.md)
- [Supabase: HNSW versus IVFFlat](https://supabase.com/blog/increase-performance-pgvector-hnsw)
- [n8n chat widget package (embed code, options, prerequisites)](https://www.npmjs.com/package/@n8n/chat)
- [n8n: webhook URLs behind a reverse proxy](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/configure-webhook-urls-with-reverse-proxy.md)
- [n8n: Postgres credentials](https://docs.n8n.io/integrations/builtin/credentials/postgres)
- [n8n: Postgres PGVector Store node (four modes)](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstorepgvector/)
- [SSD Nodes: self-host n8n on a VPS with Docker and HTTPS](https://www.ssdnodes.com/learn/self-host-n8n-vps-docker-https)

Not verified against a source or in your project: the Nginx and Laravel examples, the Telegram, WhatsApp and Messenger steps, the "Append or Update Row" fix for duplicate leads, and the daily keep-alive query. Test each one before you rely on it.
