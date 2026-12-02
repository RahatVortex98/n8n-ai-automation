# Troubleshooting log

## 1. "models/text-embedding-004 is not supported" (Gemini embeddings node)
Google retired `embedding-001` and `text-embedding-004`. It is not a subscription issue.
Use `gemini-embedding-2` (or `gemini-embedding-001`) with a Google AI Studio API key.
Default output is 3072 dimensions; flexible 128 to 3072 (768, 1536, 3072 recommended).

## 2. "expected 768 dimensions, not 3072"
The vector index dimension and the embedding model output must match, and the **same**
embedding model must be used for ingestion and for the chatbot.

## 3. "gemini-embedding-2 is not available on the Starter plan" (Pinecone)
That is Pinecone's own integrated-embedding list. Not needed: n8n's Gemini node makes the
vectors, Pinecone only stores them. Create a plain dense index instead.

## 4. "This index has a document schema, so writes must go through the documents API"
n8n's Pinecone node writes through the older vectors API, which document-schema indexes
reject. Create a plain dense index through the control-plane API:
see [`scripts/create-pinecone-index.ps1`](../scripts/create-pinecone-index.ps1)
(uses `X-Pinecone-Api-Version: 2025-10`, dimension 3072, cosine).

## 5. Pinecone 401 "Invalid API key"
Placeholder left in the command, or key copied wrongly. Never paste a real key into chats,
issues or commits. If one leaks, delete it in the Pinecone console and create a new one.

## 6. Gemini 503 "model is currently experiencing high demand"
Google's servers are overloaded. It happens on preview and stable models alike. Turn on
**Retry On Fail** (5 tries, 5000 ms) on the AI Agent and every Gemini model node, switch to a less busy
stable model (for example a Flash-Lite model), or add a fallback model. Local Ollama is a good backup.

## 7. Gemini 404 "model is no longer available to new users"
Google limits the 2.5 models (such as `gemini-2.5-pro` and `gemini-2.5-flash`) to accounts that used them before.
Use a current model such as `gemini-3.8-flash` or `gemini-3.5-flash-lite`, and change **every** Gemini model node
(the agent's and the one inside the Q&A tool).

## 8. Agent says "I am ready. Please provide..." and ignores the question
The prompt was in the AI Agent's user-message field (`promptType: define`), so the agent never saw the chat text.
Set the prompt source to **Connected Chat Trigger Node** and put the instructions in
**Options → System Message**.

## 9. "Workflow is not active and cannot be executed" (Call n8n Workflow tool)
A workflow used as an agent tool must be **published**. Publish the sub-workflow, then reopen the tool in the
agent. The model may report this as "the mail service is inactive", so check the tool's **Output** in the chat Logs.

## 10. Sub-workflow tool gets one `input` blob, or "Required at to, subject, message"
- The sub-workflow trigger must use **Define using fields below** (here `to`, `subject`, `message`, all String),
  otherwise the agent sends everything as a single `input` field.
- Field names are case-sensitive. If the system prompt says "To, Subject, Message" the model sends capitals
  and the schema check fails. Use lowercase names in the prompt, the trigger and the tool.
- Click ✨ on each field in the tool node, and start a new chat session so old failed calls are not copied.

## 11. Gmail "Invalid email address ''" in the sub-workflow
`to` arrived empty. Either the sub-workflow was executed directly (no data is passed), or the tool is not
passing its fields (see 10). Test from the agent's chat, not from the sub-workflow.

## 12. Gemini 429 "limit: 0" on a Pro model
Pro models (for example `gemini-3.1-pro`) have a free-tier quota of **0**, so waiting does not help.
Switch every Gemini node to a Flash model (`gemini-3.6-flash`, `gemini-3.5-flash-lite`).

## 13. Expression not evaluated (shows `{{ ... }}` as text)
A field must be in **Expression** mode (its value starts with `=`). Plain text with `{{ }}` is sent literally.
Example: the subject of the daily email summary.

## 14. WhatsApp Trigger never fires (no POST in ngrok)
The app is not subscribed to the WhatsApp Business Account, or the n8n credential belongs to a different Meta app.
See [whatsapp-credentials.md](whatsapp-credentials.md), section 6.

## 15. WhatsApp reply shows `{{ $json.output }}` as text
The Send message field was in Fixed mode. Switch it to Expression and republish the workflow.

## 16. AI Agent "No prompt specified" in a text + voice Telegram bot
**Setup:** one Telegram Trigger, a Switch that splits text and voice messages, then one AI Agent.

**Cause:** the two branches produce different data shapes.
- Text message: `{{ $json.message.text }}`
- Voice message: Get a file → Transcribe a recording, so the transcript is at `{{ $json.content.parts[0].text }}`

The AI Agent has a single prompt field, so it can only read one field name. If a branch does not produce
that name, the prompt resolves to `undefined` and the agent stops with "No prompt specified".

**Fix: add one Edit Fields (Set) node at the end of each branch**, and give both the same field name:

| Branch | Edit Fields node | Field name | Value |
|---|---|---|---|
| Text | `For Text` | `text` | `{{ $json.message.text }}` |
| Voice | `For Voice` | `text` | `{{ $json.content.parts[0].text }}` |

Then the AI Agent prompt is `{{ $json.text }}` for both branches. The agent does not need to know whether the
message was typed or spoken.

**Why the voice field must be renamed to `text`:** the transcript arrives nested inside `content.parts[0].text`.
The Edit Fields node copies it to a top-level field called `text`, which is the name the prompt reads.
I first named the voice field `Voice`, so the voice branch gave the agent a `Voice` field and no `text`,
and the prompt was empty. Field names are case-sensitive: `Voice` is not `text`.

**Notes**
- Edit Fields keeps only the fields it sets (unless "Include Other Input Fields" is on). That is fine here,
  because the Send a text message node reads the chat ID from the trigger with `$('Telegram Trigger')`.
- The prompt preview shows `undefined` for a branch that did not run in the current execution. Test each
  branch with a fresh message.

## 17. Sub-workflow agent never receives the request
The calendar agent's prompt was fixed text (role, tools, date) and did not contain the user's message.
Fix: define a `query` field on the trigger (Define using fields below), set the agent prompt to `{{ $json.query }}` (Expression mode)
and move the role text into **Options, System Message**. In the main workflow, refresh the Call n8n Workflow tool so `query` appears and click the sparkle on it.

## 18. Calendar event has no title, wrong date or wrong time
- `createEvent` had empty Additional Fields. Set **Start** and **End** to be defined by the model, and add **Summary** (the title) the same way.
- Add a description to Start and End: `ISO 8601 date-time with +06:00 offset, for example 2026-12-02T19:30:00+06:00`.
- Put `Current date and time: {{ $now }}` and the user timezone in the System Message.
- Publish the sub-workflow. The production run uses the published version, not the draft (a yellow dot on Publish means unpublished changes).
- Use **Get Many** (not Get) on `getEvent`, otherwise the agent cannot look up an event ID for update or delete.

## 19. "Service unavailable" or "too many requests" from the agent
The sub-workflow's Gemini node used a **preview** model (`gemini-3-flash-preview`), which is often overloaded on the free tier.
Switch to `gemini-3.5-flash-lite` and turn on **Retry On Fail** (Max Tries 3, Wait 3000 ms) in the agent's Settings.
One chat message can cause several Gemini calls (main agent, sub-agent, each tool step), so wait about a minute between tests.
The Executions tab of the failing workflow shows the real error.

## 20. Google sign-in: "Access blocked ... has not completed the Google verification process" (403 access_denied)
The OAuth app is in Testing mode and only listed test users can sign in. In Google Cloud Console open the OAuth consent screen
(Google Auth Platform, Audience), add your Gmail address under **Test users**, and sign in again from n8n.
Also enable the Google Calendar API and check the redirect URI matches the one shown in the n8n credential.
Testing-mode sign-ins expire after 7 days.

## 21. Calendar agent cannot update or delete events ("can't find the event")
`getEvent` was set to **Get** (one event by ID), so the agent could not search and never got an event ID for `deleteEvent` or `updateEvent`.
Fix:
1. `getEvent`: change Operation to **Get Many**.
2. Its **After** and **Before** default to `{{ $now }}` and one day or one week ahead, which misses past or later events.
   Click the sparkle on both so the model sets the range, and describe the format (ISO 8601 with +06:00 offset).
3. Sub-agent System Message: "To update or delete an event, first call getEvent for that day to find its ID, then use that ID."
   Also: "Before creating an event, check with getEvent that the same title and time does not already exist."
4. The sub-agent has no memory of the chat, so tell the main agent (System Message) to always send full details: title, exact date and time.
5. Publish both workflows. Result: "Delete the event Make a CRM at home tomorrow at 4pm" is deleted.
Note: Retry On Fail can re-run the agent after a tool already succeeded, which can create duplicate events. The duplicate check in step 3 reduces that.
Also set Google Calendar's own time zone (Settings, Time zone) to Bangladesh Time, otherwise a 3 PM event looks like 9 AM in a GMT view.

## 22. Bot says "saved" but nothing is in the sheet
The Store agent only had a Google Sheets **Get Row(s)** (read) tool, so it could not write. The model still answered "saved!".
Fix: add an **Append Row** tool with the sparkle on every column, and add a System Message rule: "Call the append tool to save anything. Only say saved after it succeeds. If it fails, say so." Always check the sheet, not just the chat reply.

## 23. Google Sheets "Document" dropdown is empty or says "Google Drive API has not been used in project ..."
The "From list" picker uses the Google **Drive** API. Enable Google Drive API (and Google Sheets API) in the same Google Cloud project as the OAuth client, wait a few minutes and reconnect the credential.
Workaround without Drive: set Document to **By URL** and paste the spreadsheet link, and set Sheet to a fixed name. Do not leave Sheet as "Defined automatically by the model" (the model guesses the tab name and fails).

## 24. The main agent sends a request to the wrong sub-agent
"Save this to the store agent" was answered "sent to the store agent via email" because the main agent had no list of what each sub-agent does and the mail agent matched the word "send".
Fix: add an "Agents you can use" list to the main System Message (one line per sub-agent, with boundaries), write clear Descriptions on every Call tool, and tell the mail agent to be used only when the user says email or mail.
