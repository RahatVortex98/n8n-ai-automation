# Lessons learned

## Which pattern to use
- **Fixed workflow** when the steps are known (summary email, sentiment analysis). Cheaper, predictable, easy to debug.
- **RAG** when the answer lives in your own documents.
- **Agent** only when the steps cannot be predicted. Many "agents" are really fixed sequences.
- AI automation also needs: webhooks and HTTP/API calls, structured (JSON) output, error handling and retries,
  human approval before risky actions, and cost control. It is not only RAG and agents.

## Agents
- Put instructions in **System Message**, and set the prompt source to the chat trigger.
- Tool names and descriptions matter. Name them in the system message.
- Use lowercase field names consistently between prompt, tool and sub-workflow.
- A built-in app tool (for example the Gmail tool, workflow 12) is simpler than a sub-workflow tool (workflows 10 and 11).
- A sub-workflow used as a tool must be published and must define its input fields.
- Add "never send without approval" to the prompt for any action that cannot be undone.

## Gemini
- Use Flash models on the free tier. Pro models have a quota of 0.
- Turn on Retry On Fail for 503 overloads. Change the model in every Gemini node, not just one.

## Gmail
- Search filter for a daily digest: `in:inbox newer_than:1d`. Plain `newer_than:1d` also includes sent mail.
- Fields containing `{{ }}` must be in Expression mode.

## Security
- Never paste API keys into chats or commit them. Replace credential IDs and personal emails in exported JSON.

## Hosting
- No hosting plan is needed for learning. A local n8n plus an ngrok tunnel gives the public HTTPS URL that webhook services need.
  See [ngrok-local-webhooks.md](ngrok-local-webhooks.md).
- Save the n8n owner password in a password manager.

## Merging branches (Switch)
- Several branches feeding one AI Agent must all produce the **same field name**. Add an Edit Fields node at the end
  of each branch (text → `text`, voice transcript → `text`) so the agent prompt is just `{{ $json.text }}`.
- Renaming a nested value (for example `content.parts[0].text`) to a top-level field is the main job of Edit Fields.
- Field names are case-sensitive (`Voice` is not `text`).
- See [troubleshooting.md](troubleshooting.md), entry 16.

## Calendar and date handling
- Give the agent the current date, time and timezone in the System Message, and tell it to use ISO 8601 with the offset.
- Let the model fill every required field of the tool (Start, End, Summary) with the sparkle, and describe the format.
- Test and debug from the Executions tab: it shows the real error that the chat reply hides.
- Retry On Fail protects against temporary model overloads. Avoid preview models for anything you rely on.

## Multi-agent design
- One main agent plus one sub-workflow per job (calendar, mail, sheets) works better than one agent with every tool.
- A new sub-workflow always needs its own Call n8n Workflow tool in the main agent, a distinct Description, and a Publish of both workflows.
- Input field names may differ per sub-workflow, but each tool must match its own target workflow exactly.
- The main agent's System Message must list **every sub-agent and what it is for**. Without it the model guesses (a "save this" request was once sent to the mail agent and emailed). Keep boundaries explicit where two agents look alike (notes vs leads, both write to Google Sheets).
- An agent will say "saved!" even if no write tool ran. In every agent that writes data, add the rule: call the tool, and only say it worked after the tool succeeds. Check the actual sheet or inbox, not only the chat reply.
- A Google Sheets **read** tool cannot save anything. Saving needs an **Append Row** tool, with the sparkle on each column.
- Google's document dropdown needs the Drive API. If it is empty, paste the spreadsheet URL instead (By URL) and use a fixed sheet name, not a model-guessed one.
