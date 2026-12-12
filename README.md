# n8n AI Automation: course projects

My hands-on workflows and notes from the Udemy course
**"AI Automation: Build LLM Apps & AI Agents with n8n & APIs"**.
Backend developer (Laravel / Django) adding AI automation, RAG and agents to the toolbox.

🎓 Course completed Dec 2026: [Certificate of Completion](https://ude.my/UC-248164f3-8b5a-43c1-9799-7434824f2fe3) (Udemy, 14.5 hours).

## Workflows

| # | Workflow | Flow | Tools |
|---|----------|------|-------|
| 01 | [Airtable form to record](workflows/01-airtable-form-to-record.json) | Form submission, create Airtable record | Form, Airtable |
| 02 | [Airtable search and export](workflows/02-airtable-search-export-file.json) | Schedule, search Airtable, convert to file, write to disk | Schedule, Airtable |
| 03 | [Google Sheets spreadsheet](workflows/03-google-sheets-create-spreadsheet.json) | Manual run, create a Google spreadsheet | Google Sheets |
| 04 | [Order notification email](workflows/04-order-notification-email.json) | New Airtable order, AI writes the summary (OpenAI or Gemini), code node parses JSON, Gmail sends it to the team | Airtable, OpenAI, Gemini, Code, Gmail |
| 05 | [Sentiment analysis](workflows/05-sentiment-analysis.json) | Form, Gemini classifies sentiment, merge, log row in Sheets, Gmail alert | Form, Gemini, Merge, Sheets, Gmail |
| 06 | [Open-source LLM agent](workflows/06-open-source-llm-ollama-agent.json) | Chat trigger, AI Agent running a local Ollama model | Chat, AI Agent, Ollama |
| 07 | [RAG ingestion](workflows/07-rag-ingestion-pinecone.json) | New PDF in Drive, download, chunk, Gemini embeddings, store in Pinecone | Drive, Gemini, Pinecone |
| 08 | [RAG chatbot](workflows/08-rag-chatbot.json) | Chat trigger, AI Agent (Gemini) with Simple Memory and a Pinecone Q&A tool; answers only from the stored reports | Chat, AI Agent, Gemini, Memory, Pinecone |
| 09 | [Docs to Pinecone](workflows/09-docs-to-pinecone.json) | Manual run, read a Google Doc, chunk, Gemini embeddings, insert into Pinecone (namespace `n8n docs`) | Google Docs, Gemini, Pinecone |
| 10 | [Mail agent](workflows/10-mail-agent-pinecone.json) | Chat trigger, AI Agent finds an email address in Pinecone, then calls a Send mail tool | Chat, AI Agent, Gemini, Memory, Pinecone |
| 11 | [Send mail sub-workflow](workflows/11-send-mail-sub-workflow.json) | Called by the mail agent as a tool; sends the email with Gmail | Execute Workflow trigger |
| 12 | [Email agent](workflows/12-email-agent.json) | Chat agent that drafts an email, asks for approval, then sends it with a Gmail tool | Chat trigger, AI Agent, Gemini, Simple Memory, Gmail tool |
| 13 | [Daily email summary](workflows/13-daily-email-summary.json) | Every night, reads the last day of Gmail, has Gemini summarise it with action items, and emails an HTML digest | Schedule trigger, Gmail, Aggregate, Gemini, Gmail |
| 14 | [Sponsorship email automation](workflows/14-sponsorship-email-automation.json) | Reads new Gmail, classifies sponsorship emails with structured output, drafts a reply with Gemini and sends it | Gmail Trigger, Edit Fields, AI Agent + Structured Output Parser, If, Gemini, Gmail reply |
| 15 | [WhatsApp AI assistant](workflows/15-whatsapp-ai-assistant.json) | Replies to WhatsApp messages with a Gemini agent that has memory, Wikipedia, a calculator and a Gmail tool | WhatsApp Trigger, AI Agent, Gemini, Simple Memory, tools, WhatsApp send |
| 16 | [Telegram AI assistant](workflows/16-telegram-ai-assistant.json) | Telegram bot answered by a Gemini agent with memory; calls workflow 17 as a research tool | Telegram Trigger, AI Agent, Simple Memory, Call n8n Workflow tool, Telegram send |
| 17 | [Telegram research sub-workflow](workflows/17-telegram-research-sub-workflow.json) | Research agent with Wikipedia, Hacker News and SerpApi Google search | Execute Workflow trigger, AI Agent, Wikipedia, Hacker News, SerpApi |
| 18 | [Telegram text and voice assistant](workflows/18-telegram-text-and-voice-assistant.json) | Telegram bot that understands typed and voice messages, reads and sends Gmail | Telegram Trigger, Switch, Get a file, Gemini transcribe, Edit Fields, AI Agent, Simple Memory, Gmail tools |
| 19 | [Ghost - Main Agent](workflows/19-ghost-main-agent.json) | Telegram text and voice bot that routes each request to a specialist sub-agent (calendar, mail, store, lead) | Telegram Trigger, Switch, Gemini transcribe, Edit Fields, AI Agent, Simple Memory, Call n8n Workflow tools |
| 20 | [Ghost - Calendar Agent](workflows/20-ghost-calendar-agent.json) | Sub-agent that creates, finds, updates and deletes Google Calendar events | Execute Workflow trigger, AI Agent, Google Calendar tools |
| 21 | [Ghost - Mail Agent](workflows/21-ghost-mail-agent.json) | Sub-agent that reads, summarizes, sends, labels and marks Gmail messages | Execute Workflow trigger, AI Agent, Gmail tools |
| 22 | [Ghost - Store Agent](workflows/22-ghost-store-agent.json) | Sub-agent that saves and looks up notes in a Google Sheet | Execute Workflow trigger, AI Agent, Google Sheets tools (append, get rows) |
| 23 | [Ghost - Lead Agent](workflows/23-ghost-lead-agent.json) | Sub-agent that saves and looks up leads (name, email, contact number) in a Google Sheet | Execute Workflow trigger, AI Agent, Google Sheets tools (append, get rows) |
| 24 | [Stock news webhook to Sheets](workflows/24-stock-news-webhook-to-sheets.json) | Webhook (POST) receives a ticker and price from Flowise, appends a row to a Google Sheet | Webhook, Google Sheets |
| 25 | [Flowise: Stock news finder](workflows/25-flowise-stock-news-finder-agentflow.json) | Flowise multi-agent flow: Supervisor, Research_Agent (SerpAPI) and Sheets_Agent (custom tool that calls workflow 24) on Gemini | Flowise, Gemini, SerpAPI, Custom Tool |
| 26 | [MCP server (n8n tools)](workflows/26-mcp-server-n8n-tools.json) | MCP Server Trigger that exposes tools: Gmail send, Google Sheets (read, append), Google Calendar (create, get), Calculator | MCP Server Trigger, Gmail, Sheets, Calendar |
| 27 | [MCP client chatbot](workflows/27-mcp-client-chatbot.json) | Chat trigger, AI Agent (Gemini) that gets its tools from the MCP server in workflow 26 through an MCP Client Tool node | Chat trigger, AI Agent, Gemini, MCP Client Tool |
| 28 | [Bikrify Support Bot: Telegram + Facebook](workflows/28-bikrify-support-bot-telegram-facebook.json) | One AI agent (Gemini + Groq fallback, FAQ vector search, memory) answers customers on Telegram and a Facebook Page; saves leads to Sheets and emails the customer and owner | Telegram Trigger, Webhook (Meta), Edit Fields, If, AI Agent, PGVector tool, Postgres memory, Call n8n Workflow tool, Google Sheets, Gmail, HTTP Request (Graph API) |

Exported JSON files live in [`workflows/`](workflows/). Personal IDs and emails are replaced with `YOUR_...` placeholders; add your own after importing.

Full descriptions: [docs/workflow-summaries.md](docs/workflow-summaries.md)

### Screenshots

**07 RAG ingestion** (one PDF became 74 chunks in Pinecone)

![RAG ingestion](screenshots/07-rag-ingestion.png)

**05 Sentiment analysis**

![Sentiment analysis](screenshots/05-sentiment-analysis.png)

**08 RAG chatbot** (AI Agent with memory and a Pinecone tool)

![RAG chatbot](screenshots/08-rag-chatbot.png)

## RAG pipeline (workflows 07 and 08)

```mermaid
flowchart LR
  subgraph Ingestion
    A[Google Drive: new PDF] --> B[Download file]
    B --> C[Default Data Loader and chunking]
    C --> D[Gemini embeddings]
    D --> E[(Pinecone index)]
  end
  subgraph Query
    Q[User question] --> F[Gemini embeddings]
    F --> E
    E --> G[Top chunks]
    G --> H[LLM answers with sources]
  end
```

## Bikrify: RAG lead-generation chatbot (Supabase + n8n)

A website chatbot for my business, **Bikrify**. It answers visitor questions from a FAQ stored in Postgres (pgvector on Supabase), remembers the chat, and saves leads (name, phone, email, interest) to Google Sheets.

```mermaid
flowchart LR
    GH[FAQ file on GitHub] -->|download| W1[Workflow 1: load FAQ]
    W1 -->|embed and write| DB[(Supabase Postgres<br/>bikrify_faq<br/>n8n_chat_histories)]
    V[Website visitor] <-->|question and reply| W2[Workflow 2: AI Agent]
    W2 <-->|search FAQ, save chat| DB
    W2 -->|addLead tool| GS[Google Sheet]
    W1 -.-> GM[Gemini]
    W2 <-.-> GM
```

| Part | Setup |
|------|-------|
| Knowledge | [`knowledge/bikrify-faq.md`](knowledge/bikrify-faq.md), split on `---`, one chunk per Q&A |
| Workflow 1 (load FAQ) | HTTP Request (GitHub raw), Default Data Loader, Character Text Splitter, Gemini embeddings, Postgres PGVector Store (Insert) |
| Workflow 2 (chatbot) | Chat Trigger, AI Agent (Gemini), Postgres Chat Memory, PGVector tool (Retrieve As Tool), Google Sheets `addLead` tool |
| Database | Supabase Free, `vector` extension on, Session pooler connection (IPv4) for n8n |

Lessons from building it:
- A loader set to Binary writes **nothing** and still shows green. Use JSON with `{{ $json.data }}`.
- Running workflow 1 twice doubles the rows. Run `truncate table public.bikrify_faq;` first.
- Without a FAQ tool and a strict system message the agent invents answers. Force a FAQ search first.
- Call `addLead` once per person, or the sheet fills with duplicates.

Full guide (Supabase setup, connection modes, Postgres and pgvector, adding the bot to any website or software, VPS, security, troubleshooting): [docs/bikrify-supabase-postgres-guide.md](docs/bikrify-supabase-postgres-guide.md)

## Bikrify Support Bot: one AI agent on Telegram and a Facebook Page

![Bikrify Support Bot](screenshots/28-bikrify-support-bot-telegram-facebook.png)

The Bikrify FAQ bot from the section above, now answering on **Telegram** and **Facebook Messenger** with the same agent. Each door turns its message into `channel`, `user_id`, `text`; the agent replies and a router sends the answer back to the right door. New leads go to a Google Sheet and trigger a thank-you email to the customer and an alert to the owner.

| Chain | What it does |
|---|---|
| 1 FAQ loader | Drive file changed, download, split on `---`, embed, store in pgvector |
| 2 Chat brain | Agent with FAQ tool, per-chat memory, `save_lead` tool, Gemini with Groq fallback |
| 3 Save lead + emails | Sheet append, `@` check, Gmail to customer and owner |
| 4 Facebook verify | The Meta webhook handshake (GET) |
| 5 Facebook messages | Real messages (POST), echo filter, normalize, send reply through the Graph API |

Step by step (Telegram bot, Meta app, webhook verification, Page token, tester roles, going public, every error I hit): [docs/bikrify-support-bot-telegram-facebook.md](docs/bikrify-support-bot-telegram-facebook.md)

## Stack

n8n (self-hosted, local), Google Gemini (chat and embeddings), OpenAI, Ollama, Pinecone (vector DB),
Google Drive, Google Sheets, Airtable, Gmail.

## Run a workflow

1. In n8n: **Workflows, Import from file**, choose a JSON from `workflows/`.
2. Open each node that shows a credential warning and add **your own** credentials.
3. Create the Pinecone index first (see [`scripts/create-pinecone-index.ps1`](scripts/create-pinecone-index.ps1)).
4. Execute the workflow.

Exports contain credential names only, never secrets. Keys go in n8n credentials or a local `.env`, never in this repo.

## Start n8n for webhook bots (WhatsApp, Telegram)

Webhook triggers need a public HTTPS URL, so n8n runs locally behind an ngrok tunnel
(setup: [ngrok guide](docs/ngrok-local-webhooks.md)). Use two PowerShell windows every time.

**Window 1: tunnel.** Wait until it shows `online`.
```powershell
ngrok http 127.0.0.1:5678 --url https://YOUR-DOMAIN.ngrok-free.dev
```

**Window 2: n8n.**
```powershell
$env:WEBHOOK_URL="https://YOUR-DOMAIN.ngrok-free.dev"
n8n start
```

Then open n8n and **Publish** the workflow. Test URLs (`/webhook-test/`) work only while the editor is listening;
the production URL (`/webhook/`) works after Publish. Older ngrok versions use `--domain=` instead of `--url`.

## Connecting two workflows (sub-workflow as a tool)

The same pattern is used in workflows 10 and 11 (mail agent and send mail), 16 and 17 (Telegram assistant and research agent) and the calendar agent. A main agent calls another workflow as one of its tools.

**In the sub-workflow**
1. The trigger is **When Executed by Another Workflow**, with **Input data mode** set to *Define using fields below*.
2. Add one field per input, with lowercase names (for example `query`, or `to`, `subject`, `message`). Type: String.
3. The sub-workflow's AI Agent reads the input in its prompt, in Expression mode: `{{ $json.query }}`. Role and rules go in **Options, System Message**.
4. Save and **Publish** the sub-workflow. An unpublished one fails with "Workflow is not active".

**In the main workflow**
1. Add the **Call n8n Workflow** tool to the main AI Agent and select the sub-workflow.
2. Click **refresh** in Workflow Inputs so the fields appear, then click the sparkle on each field so the AI fills it.
3. Write a clear tool **Description** (what it does and when to use it).

**Common mistakes**
- No input fields defined, so the agent sends one `input` blob and gets "Required at ..." errors.
- The sub-workflow prompt is fixed text and never reads the incoming field, so the sub-agent gets no request.
- Field names differ in case between the prompt, the trigger and the tool.
- The sub-workflow is not published.
- Testing the sub-workflow by running it directly. It receives no data, so test from the main agent's chat.

See [troubleshooting entries 10 and 11](docs/troubleshooting.md).

## Architecture: one main agent, one sub-workflow per job

Instead of one huge agent with every tool, the main agent only decides **which specialist to call**. Each job (calendar, mail, sheets, research) is its own sub-workflow with its own small agent, tools, prompt and model.

```
Telegram (text or voice)
        |
   Ghost - Main Agent  (memory, Wikipedia, Hacker News)
    |-- call calendar agent --> Ghost - Calendar Agent  (field: query)
    |-- call mail agent     --> Ghost - Mail Agent      (field: query2)
    |-- call store agent    --> Ghost - Store Agent     (field: query3)  notes -> Google Sheets
    '-- call lead agent     --> Ghost - Lead Agent      (field: query4)  name, email, contact number -> Google Sheets
```

See the full example below: [Ghost](#ghost-a-multi-agent-ai-assistant-on-telegram-text--voice).

**Rule: one new sub-workflow means one new "Call n8n Workflow" tool in the main agent.**

For every new sub-workflow:
1. Trigger **When Executed by Another Workflow** with one String input field (its own name, for example `query3`). The field names can differ between sub-workflows, but each tool must match its own target.
2. The sub-agent prompt reads that field (`{{ $json.query3 }}`). Role and rules go in the System Message.
3. Add its tools, turn on Retry On Fail, and **Publish** it.
4. In the main workflow add a Call n8n Workflow tool, choose the sub-workflow, click refresh in Workflow Inputs, click the sparkle on the field, and write a clear Description.
5. Add a short rule for it to the main agent's System Message ("for email, call the mail tool with the full request"), then Publish the main workflow.

**Why this works well**
- Each sub-agent has a short, focused prompt, so it makes fewer mistakes.
- A failure in one job (for example calendar) does not break the others.
- Every job can be tested and improved on its own, and reused in other workflows.
- Risky actions (sending email) get their own safety rule, such as "show the draft and wait for yes".

**Tips**
- The Descriptions decide which tool the main agent picks, so make them clearly different from each other.
- Keep the main agent to about 5 or 6 tools. Beyond that, group related jobs or add a router agent.
- Sub-agents have no memory of the chat, so the main agent must send complete requests (title, exact date and time, recipient, and so on).
- Always test from the main chat, not by running the sub-workflow directly.

## The main agent must know every sub-agent

Adding the tool is not enough. The main agent only picks the right sub-agent if its **System Message lists all of them**. Without this list the bot guessed: it once sent a "save this" request to the **mail** agent and emailed it.

Add a section like this to the main agent's System Message and update it every time you add a sub-agent:

```
# Agents you can use
You are the main agent. You have these sub-agents as tools. Pick exactly one by the job:
1. call calendar agent: create, find, update or delete calendar events.
2. call mail agent: read, summarize, draft or send emails. Only when I say email or mail.
3. call store agent: save or find notes and general information (not people).
4. call lead agent: save or look up leads, meaning a person's name, email and contact number.
Rules: send each sub-agent the complete request with all details, because they have no memory of this chat. Never use the mail agent to save data. Only say a job is done after the sub-agent confirms success. If it fails, tell me it failed.
```

Why each part matters:
- **One line per agent with a clear boundary.** Store (notes) and Lead (people) both write to Google Sheets, so the boundary must be explicit or the model mixes them up.
- **"Only when I say email or mail".** Stops the mail agent from being used for anything that just sounds like sending.
- **"Only say done after the sub-agent confirms".** Agents otherwise answer "saved!" even when no write tool ran. Put the same rule in every sub-agent: "call the append tool, and only say saved after it succeeds".
- **Match the tool Description to this list.** The Description on each Call tool and this list should say the same thing.
- **Publish both.** Publish the sub-workflow first, then the main workflow. Only published versions run for Telegram.

## Ghost: a multi-agent AI assistant on Telegram (text + voice)

**Ghost** is a Telegram bot you can talk to by text or voice. One **main agent** understands the request and hands it to the right **specialist agent**. Each specialist is its own n8n workflow with its own tools. Workflows 19 to 23.

| Agent | Job | Tools |
|---|---|---|
| **Main** (19) | Understands text and voice, keeps chat memory, picks the specialist | Simple Memory, Wikipedia, Hacker News, 4 Call n8n Workflow tools |
| **Calendar** (20) | Create, find, update, delete Google Calendar events | Google Calendar |
| **Mail** (21) | Read, summarize, send, label Gmail | Gmail |
| **Store** (22) | Save and look up notes | Google Sheets |
| **Lead** (23) | Save and look up leads (name, email, contact number) | Google Sheets |

**What you can say**
- "Meeting with Rahim tomorrow at 3 PM" (voice or text) creates a calendar event.
- "Summarize my last 3 emails" or "Send a mail to ... saying ..." uses Gmail.
- "Save a note: ..." adds a row to the notes sheet.
- "Add lead: name, email, phone" adds a row to the leads sheet.

**Main agent** (Telegram in, text or voice, then the specialists as tools)

![Ghost main agent](screenshots/19-ghost-main-agent.png)

**Calendar agent**

![Ghost calendar agent](screenshots/20-ghost-calendar-agent.png)

**Mail agent**

![Ghost mail agent](screenshots/21-ghost-mail-agent.png)

**Store agent** (notes to Google Sheets)

![Ghost store agent](screenshots/22-ghost-store-agent.png)

**Lead agent** (leads to Google Sheets)

![Ghost lead agent](screenshots/23-ghost-lead-agent.png)

**Why it is built this way**
- The main agent only decides who should do the job, so its prompt stays short and it picks the right tool more often.
- A failure in one specialist (for example Google Sheets) does not break the others.
- Each specialist can be tested, fixed and reused on its own.
- Adding a new skill means one new workflow plus one new tool in the main agent (see the architecture section above).

**Set it up:** import workflows 19 to 23, replace the placeholders (`REPLACE_WITH_YOUR_CREDENTIAL_ID`, `REPLACE_WITH_SPREADSHEET_ID`, `REPLACE_WITH_WORKFLOW_ID`, `YOUR_CALENDAR_ID@gmail.com`), re-select the sub-workflow in each Call tool, publish the specialists first and the main agent last, then start n8n for webhooks (section above). Problems and fixes are in [docs/troubleshooting.md](docs/troubleshooting.md).

## Calendar agent: Telegram to Google Calendar (main agent + sub-workflow)

A Telegram bot (text or voice, see workflow 18) that creates, reads, updates and deletes Google Calendar events.
The main agent calls a second workflow, the calendar agent, as a tool (pattern above). The calendar agent has four Google Calendar tools: `getEvent`, `createEvent`, `updateEvent`, `deleteEvent`.

**What made it work**
- The sub-workflow trigger defines a `query` input, and the calendar agent's prompt is `{{ $json.query }}`. Its role and rules are in the System Message.
- The System Message holds `Current date and time: {{ $now }}` and `User timezone: Asia/Dhaka (UTC+06:00)`, so "tomorrow at 3 PM" becomes a real date.
- `createEvent` needs **Start**, **End** and **Summary** (the title) filled by the model (sparkle on each field). Without them Google creates an empty event.
- `getEvent` should use **Get Many** (search by date) so the agent can find an event ID before it updates or deletes.
- Gemini **preview** models are often overloaded ("Service unavailable", "too many requests"). Use `gemini-3.5-flash-lite` and turn on **Retry On Fail** (3 tries, 3000 ms) on the agent.
- The bot only uses the **published** version of the sub-workflow, so click Publish after every change.
- Google sign-in "Access blocked, 403 access_denied": add your Gmail address under **Test users** of the OAuth consent screen.

Details and fixes: [troubleshooting entries 17 to 20](docs/troubleshooting.md).

## Flowise: Stock news finder (Supervisor + workers, calls n8n)

A Flowise multi-agent flow on Gemini. The **Supervisor** calls **Research_Agent** (SerpAPI) once for the ticker, price and news, then **Sheets_Agent** once, which calls a Flowise Custom Tool that POSTs to an n8n webhook ([workflow 24](workflows/24-stock-news-webhook-to-sheets.json)) that appends a row to Google Sheets.

![Flowise flow](screenshots/25-flowise-stock-news-finder.png)
![n8n webhook workflow](screenshots/24-stock-news-webhook-to-sheets.png)

Setup, the Custom Tool code and the problems I hit: [docs/flowise-stock-news-finder.md](docs/flowise-stock-news-finder.md)

## MCP: one tool server, many clients

Workflow 26 is an **MCP server**: the tools live in one workflow behind an MCP Server Trigger. Workflow 27 is an **MCP client**: its agent discovers and uses those tools. The same server also works from Claude Desktop (added as a custom connector), so the tools are built once and reused.

![MCP server](screenshots/26-mcp-server-n8n-tools.png)
![MCP client](screenshots/27-mcp-client-chatbot.png)

Setup and lessons: [docs/mcp-n8n.md](docs/mcp-n8n.md)

## Notes

- [Workflow summaries](docs/workflow-summaries.md)
- [RAG and vector databases](docs/rag-and-vector-db.md)
- [Fine-tuning vs RAG](docs/fine-tuning-vs-rag.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Lessons learned](docs/lessons-learned.md)
- [ngrok: hosting a local n8n for WhatsApp webhooks](docs/ngrok-local-webhooks.md)
- [WhatsApp credentials: Meta app setup](docs/whatsapp-credentials.md)
- [Flowise stock news finder](docs/flowise-stock-news-finder.md)
- [MCP with n8n (server, client, Claude Desktop)](docs/mcp-n8n.md)
- [Bikrify FAQ (knowledge base for the RAG lead bot)](knowledge/bikrify-faq.md)
- [Bikrify chatbot guide: Supabase, Postgres, n8n and website integration](docs/bikrify-supabase-postgres-guide.md)
- [Bikrify Support Bot on Telegram and Facebook Messenger (Meta setup, step by step)](docs/bikrify-support-bot-telegram-facebook.md)

## Roadmap

- [x] Basic automation (forms, Airtable, Google Sheets, Gmail)
- [x] LLM steps with OpenAI, Gemini and a local Ollama model
- [x] RAG ingestion from Google Drive into Pinecone
- [x] RAG chatbot: AI Agent + memory + Pinecone tool (next: sources and a strict "I don't know" rule)
- [ ] Finish the mail agent: add the Gmail send step to the sub-workflow and define its inputs
- [ ] AI agent with tool calling (own Laravel/Django API as a tool)
- [ ] Lead capture, AI qualification, CRM, email follow-up
- [ ] Order/invoice processing with AI extraction
- [ ] Demo videos for each project

## Author

Md. Raisul Islam, backend developer (Laravel, Django, PostgreSQL). GitHub: [@RahatVortex98](https://github.com/RahatVortex98)
