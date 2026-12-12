# Workflow summaries

What each exported workflow does, in the order I built them.

## 01 Airtable form to record
**Flow:** Form submission, create Airtable record.
A public form ("Which room do you like?") collects a name and a room type (single, double bed, king size).
The answers are saved as a new record in an Airtable table.
**Learned:** form trigger, field mapping into Airtable, Airtable token credential.

## 02 Airtable search and export
**Flow:** Schedule (every minute), search Airtable, convert to file, write to disk.
Reads the `Room` field from Airtable records, turns it into a text file and writes it to a local folder.
**Learned:** schedule trigger, search operation, binary files and the Read/Write Files node.

## 03 Google Sheets spreadsheet
**Flow:** Manual run, create a spreadsheet.
Creates a new Google spreadsheet from n8n.
**Learned:** Google OAuth credentials, Google Sheets node basics.

## 04 Order notification email
**Flow:** Airtable trigger, Gemini writes the email, Code node parses it, Gmail sends it.
Checks Airtable every minute for new orders. Gemini turns the order details into a clear summary email
signed "Customer Success Team" and returns a subject and body. A Code node extracts `email_subject` and
`email_content` from the model output (with a fallback parser), and Gmail sends it to the team.
An OpenAI node is also on the canvas but not connected, since I used the free Gemini API.
**Learned:** polling trigger, prompting for structured output, JavaScript Code node, Gmail node.

## 05 Sentiment analysis
**Flow:** Form, Gemini classifies, merge, log to Sheets and email.
A review form takes a name and a review. A Basic LLM Chain (Gemini) answers with one word:
Positive, Negative or Neutral. Merge combines the form data with the AI answer by position, then the result
is appended as a row in Google Sheets and sent as an HTML table by Gmail.
**Learned:** Basic LLM Chain, system prompt for one-word output, Merge node, branching one output to two nodes.

![Sentiment analysis workflow](../screenshots/05-sentiment-analysis.png)

## 06 Open-source LLM agent
**Flow:** Chat trigger, AI Agent, Ollama chat model.
A chat window backed by an AI Agent that runs a local open-source model through Ollama.
No API key or paid subscription needed.
**Learned:** AI Agent node, chat model sub-node, running models locally.

## 07 RAG ingestion
**Flow:** Drive trigger, download file, data loader, Gemini embeddings, Pinecone.
Watches a Google Drive folder for new files. A new PDF is downloaded, the Default Data Loader (PDF loader)
turns it into chunks, Gemini creates embeddings, and the Pinecone Vector Store node inserts them into the
`n8n-rag-v2` index (namespace `n8n-rag`). In my test run, one PDF produced 74 items (chunks).
**Learned:** RAG ingestion, embeddings, vector databases, matching index dimension to the embedding model
(see [troubleshooting](troubleshooting.md)).

![RAG ingestion workflow](../screenshots/07-rag-ingestion.png)

## 08 RAG chatbot
**Flow:** Chat trigger, AI Agent. The agent has a Gemini chat model, Simple Memory and one tool.
The tool, "Answer questions with a vector store", combines the Pinecone Vector Store
(index `n8n-rag-v2`, Gemini embeddings) with its own Gemini chat model.

How a question is answered:
1. The Chat trigger passes the message to the AI Agent.
2. The agent reads its prompt and the memory (recent messages) and decides whether it needs the documents.
3. It calls the Q&A tool, which embeds the question, finds the closest chunks in Pinecone, and a Gemini model writes an answer from them.
4. The agent replies, and Simple Memory saves the exchange.

In my test run the tool was called 3 times and the embeddings node produced 9216 values (3 searches at 3072 dimensions).

**Agent prompt as exported:** answer from the Q3 and Q4 reports only, concise, with numbers, and name the quarter each fact comes from.

**Stricter version I plan to use (cleaned up, with "always call the tool"):**
```
You are an AI assistant specialized in analyzing Tesla's quarterly financial reports.
Answer questions accurately and precisely using the vector database, which contains the uploaded reports.

ALWAYS call the vector store tool before answering. Only provide information you retrieve from the documents.
If the information is not in the documents or is unclear, say: "I don't have this information in the uploaded reports."
Never answer from your own knowledge.

Response format:
- Concise and to the point
- Specific numbers and facts when available
- Say which quarterly report each fact comes from
```

**Learned:** AI Agent vs fixed workflow, tools, memory vs vector store, chunks and embeddings, handling Gemini 503 errors
with Retry On Fail and a stable model (see [troubleshooting](troubleshooting.md)).

![RAG chatbot workflow](../screenshots/08-rag-chatbot.png)

**Settings in the export:** both Gemini chat models are `gemini-3.5-flash-lite`, Simple Memory keeps the last 10 messages,
and the Pinecone node uses index `n8n-rag-v2` with no namespace set.

**Check:** the ingestion workflow (07) writes to namespace `n8n-rag`, but the chatbot's Pinecone node has no namespace.
The namespace must be the same in both workflows, or the chatbot searches an empty namespace and finds nothing.

Workflow file: [`workflows/08-rag-chatbot.json`](../workflows/08-rag-chatbot.json)

## 09 Docs to Pinecone
**Flow:** Manual run, Google Docs "Get a document", Pinecone insert. Embeddings (Gemini) and the Default Data Loader plug into the Pinecone node.
Reads one Google Doc (a list of contacts and emails), turns it into chunks, embeds them and stores them in index `n8n-rag-v2`, namespace `n8n docs`.
**Learned:** the Pinecone node must be in **Insert Documents** mode for the Document connector to appear; the loader must be connected to it.

## 10 Mail agent
**Flow:** Chat trigger, AI Agent with Gemini, Simple Memory and two tools.
- **Pinecone Vector Store** in "retrieve as tool" mode (same index and namespace `n8n docs`) finds a person's email address.
- **Send mail** is a Call n8n Workflow tool that runs workflow 11.

The agent prompt says: search first, send only when exactly one address matches, ask when several match, and never guess an address.
**Learned:** an agent can use several tools, tool descriptions and exact tool names in the prompt matter, and Pinecone can be attached straight to the agent with no Q&A node.

## 11 Send mail sub-workflow
**Flow:** Executed by another workflow (inputs `to`, `subject`, `message`) then Gmail Send a message.
The workflow the mail agent calls as a tool to send an email. The Gmail fields map to `{{ $json.to }}`, `{{ $json.subject }}` and `{{ $json.message }}`.
**Learned:** a workflow used as an agent tool must be **published**, otherwise it fails with "Workflow is not active and cannot be executed". Its trigger must define the input fields, or the agent sends everything as one `input` blob. Field names are case-sensitive, so the agent prompt must use lowercase `to`, `subject`, `message`.

## 12 Email agent
**Flow:** Chat trigger, AI Agent with Gemini (`gemini-3.5-flash-lite`), Simple Memory and a **Gmail "Send a message" tool**.
The agent drafts and refines an email, confirms the details with the user, and sends only after approval. The Gmail tool's To, Subject and Message are filled by the model (`$fromAI`).
**Learned:** a built-in app tool (Gmail) is the simplest way to give an agent an action, with no sub-workflow to publish. The "never send without approval" rule in the system message is a basic human-in-the-loop guard. Free-tier Gemini Pro models have a quota of 0, so use a Flash model.

## 13 Daily email summary
![Daily email summary](../screenshots/13-daily-email-summary.png)

**Flow:** Schedule trigger (01:00, Asia/Dhaka) → Gmail Get many messages (`newer_than:1d`) → Aggregate into one item → Gemini (`gemini-3.5-flash-lite`) → Gmail Send a message.
Gemini ranks the day's emails and returns an HTML fragment (priority summary and action items). The Gmail node wraps it in a styled HTML template and sends it as a digest.
**Learned:** Aggregate turns many items into one so the model gets all emails in a single call, and asking for an HTML fragment only (no markdown fences) lets it drop straight into an email template. No agent or RAG is needed, since the steps are fixed.
**Tips:** use the Gmail filter `in:inbox newer_than:1d` so sent mail is excluded. The Subject field must be in Expression mode to show the date, and the footer time should match the trigger time.

## 14 Sponsorship email automation
![Sponsorship email automation](../screenshots/14-sponsorship-email-automation.png)

**Flow:** Gmail Trigger (polls every minute) → Edit Fields (`context` = From + Subject + snippet) → AI Agent with **Structured Output Parser** (`isSponsership` boolean + `reasoning`) → If → true: Gemini drafts a reply (channel rates in the prompt) → Gmail **Reply to a message**; false: No Operation.
**Learned:** the Structured Output Parser makes the model return real fields, so the If node can test `{{ $json.output.isSponsership }}` instead of matching words. Edit Fields builds one text block for the prompt, and later nodes can read earlier ones with `$('Edit Fields').item.json.context`.
**Known risks and improvements:**
- The reply is sent automatically with no approval. For real use, create a draft or add a human approval step.
- The trigger has no filter. Use `in:inbox` (and exclude your own address) so the workflow cannot react to its own sent replies.
- A Gmail tool is attached to the Message a model node but is not needed, since the Reply node sends the mail.

## 15 WhatsApp AI assistant
![WhatsApp AI assistant](../screenshots/15-whatsapp-ai-assistant.png)

**Flow:** WhatsApp Trigger (`messages`) → AI Agent (Gemini, Simple Memory keyed by the sender's number, tools: Wikipedia, Calculator, Gmail send) → WhatsApp Send message.
The agent prompt is `{{ $json.messages[0].text.body }}` and the reply text is `{{ $json.output }}`. The workflow runs on a local n8n made reachable by an ngrok tunnel
(see [ngrok guide](ngrok-local-webhooks.md)) and uses a Meta test number (see [WhatsApp credentials](whatsapp-credentials.md)).
**Learned:** the app must be subscribed to the WhatsApp Business Account to receive messages, expressions must be in Expression mode, and published runs appear in the Executions tab.
**Known risks and improvements:**
- The export has a hard-coded recipient. It should reply to the sender with `{{ $('WhatsApp Trigger').first().json.contacts[0].wa_id }}`, otherwise every answer goes to one number.
- The Gmail tool lets anyone who messages the number make the agent send email from my account. Remove it or add an approval step and a sender allow-list before real use.
- Phone number ID and recipient are replaced with placeholders in the export.

## 16 Telegram AI assistant
![Telegram AI assistant](../screenshots/16-telegram-ai-assistant.png)

**Flow:** Telegram Trigger (`message`) → AI Agent (Gemini, Simple Memory keyed by `chat.id`, tool `search_agent`) → Telegram Send a text message.
The agent prompt is `{{ $json.message.text }}`, the memory key is `{{ $json.message.chat.id }}`, and the reply goes to `{{ $('Telegram Trigger').item.json.message.chat.id }}`.
The `search_agent` tool calls workflow 17 for web, Wikipedia and Hacker News questions.
**Learned:** Telegram needs only a bot token from @BotFather (no Meta-style app review), but it still needs a public HTTPS webhook, so the local n8n runs behind ngrok
(see [ngrok guide](ngrok-local-webhooks.md)). One active trigger per bot.
**Improvement:** define input fields on the tool (for example `query`) so the agent passes the question explicitly instead of one `input` blob (see troubleshooting 10).

## 17 Telegram research sub-workflow
![Telegram research sub-workflow](../screenshots/17-telegram-research-sub-workflow.png)

**Flow:** Executed by another workflow → AI Agent (Gemini) with three tools: Wikipedia, Hacker News (get article) and **SerpApi Google search**.
A specialised "research agent" that the main assistant calls, the multi-agent pattern: one agent delegates to another.
**Learned:** SerpApi needs its own API key credential. A workflow used as a tool must be published. The pinned test data (`query`) is only for testing in the editor.
**Known issue:** the agent's prompt is fixed text and does not include the incoming query. Use `{{ $json.query }}` (and define `query` as a trigger input) so the research agent actually sees the question.

## 18 Telegram text and voice assistant
![Telegram text and voice assistant](../screenshots/18-telegram-text-and-voice-assistant.png)

**Flow:** Telegram Trigger → Switch (`Text` if `message.text` exists, `Voice` if `message.voice.file_id` exists).
- Text branch: **For Text** (Edit Fields, `text` = `{{ $json.message.text }}`) → AI Agent.
- Voice branch: **Get a file** (downloads the audio) → **Transcribe a recording** (Gemini audio) → **For Voice** (Edit Fields, `text` = `{{ $json.content.parts[0].text }}`) → AI Agent.
- AI Agent (Gemini, Simple Memory keyed by chat ID, tools `Gmail_Summary` and `Gmail_send`) → Telegram Send a text message.

**Learned:** both branches must hand the agent the same field name, so each ends with an Edit Fields node that outputs `text` and the agent prompt is just `{{ $json.text }}`.
Naming the voice field `Voice` instead of `text` caused "No prompt specified" (see [troubleshooting 16](troubleshooting.md)).
**Risk:** `Gmail_send` can send mail with no approval step. Keep the workflow unpublished when not testing, or tell the agent to show a draft and wait for "yes" before sending.

## 19 to 23 Ghost: one main agent and four sub-agents
![Ghost main agent](../screenshots/19-ghost-main-agent.png)

**Main agent (19):** Telegram Trigger → Switch (text or voice) → Edit Fields (`text`) → AI Agent with Simple Memory, Wikipedia, Hacker News and four **Call n8n Workflow** tools → Telegram reply. Voice goes through Get a file and Gemini transcribe first (as in workflow 18).

| Workflow | Job | Trigger field | Tools |
|---|---|---|---|
| 20 Calendar Agent | create, find, update, delete events | `query` | Google Calendar (getEvent, createEvent, updateEvent, deleteEvent) |
| 21 Mail Agent | read, summarize, send, label mail | `query2` | Gmail (sendEmail, getEmail, markRead, markUnread, labelEmails) |
| 22 Store Agent | save and find notes | `query3` | Google Sheets (savePost = append, get rows) |
| 23 Lead Agent | save and find leads | `query4` | Google Sheets (addLead = append, getLead = read) |

![Calendar agent](../screenshots/20-ghost-calendar-agent.png)
![Mail agent](../screenshots/21-ghost-mail-agent.png)
![Store agent](../screenshots/22-ghost-store-agent.png)
![Lead agent](../screenshots/23-ghost-lead-agent.png)

**Learned:** each sub-agent has a short prompt and its own tools; the main agent only chooses who to call. Sub-agents have no chat memory, so the main agent sends complete requests. See the README section "The main agent must know every sub-agent".
**To import:** replace every `REPLACE_WITH_YOUR_CREDENTIAL_ID`, `REPLACE_WITH_SPREADSHEET_ID`, `REPLACE_WITH_WORKFLOW_ID` and `YOUR_CALENDAR_ID@gmail.com`, then re-select the sub-workflow in each Call tool and publish the sub-workflows before the main one.
**Known leftovers in these exports:** the main agent has an unused **Basic LLM Chain** (a "roast" experiment) after the AI Agent; the Calendar agent carries a Call tool for the mail agent and the Mail agent one for the store agent (both unnecessary and risky because they let one sub-agent trigger another).

## 28 Bikrify Support Bot: Telegram + Facebook Messenger
![Bikrify Support Bot](../screenshots/28-bikrify-support-bot-telegram-facebook.png)

**Flow:** Telegram Trigger or Facebook webhook (POST `fb_bot`) → Edit Fields (`channel`, `user_id`, `text`) → AI Agent (Gemini, Groq fallback, Postgres memory keyed `channel:user_id`, pgvector FAQ tool, `save_lead` tool) → If (`isExecuted` on the Telegram Normalize node) → Telegram reply or Graph API reply.
**Lead chain:** `save_lead` calls the same workflow through an Execute Workflow Trigger → Google Sheets append → If (email contains `@`) → Gmail to customer → Gmail to owner → returns `saved`.
**Learned:** one shared agent needs one shared input shape; Meta verification needs a **published** workflow; skip echo events or the bot answers itself; roles for an app owned by a business are added in Business settings.
**Full guide:** [bikrify-support-bot-telegram-facebook.md](bikrify-support-bot-telegram-facebook.md)
