# WhatsApp credentials for n8n (Meta developer app)

n8n needs two different credentials for WhatsApp, both from the same Meta app:

| Node | Credential type | What you need |
|---|---|---|
| **WhatsApp Trigger** (receive messages) | WhatsApp OAuth API | App ID (Client ID) and App Secret (Client Secret) |
| **WhatsApp Business Cloud** (send messages) | WhatsApp API | Access Token and WhatsApp Business Account ID |

The trigger also needs a public HTTPS webhook URL. See [ngrok-local-webhooks.md](ngrok-local-webhooks.md).

## 1. Create the Meta developer account and app
1. Go to **developers.facebook.com** and finish registration (this creates the Meta developer account).
2. Click **Create App**.
3. Choose **Business messaging** → **Connect with customers through WhatsApp**.
4. Select an existing Business Page/portfolio, or create one when asked.
5. Click **Create**.

## 2. Get the App ID and App Secret (for the WhatsApp Trigger)
1. In the app, go to **Settings → Basic**.
2. Copy the **App ID** and the **App Secret** (click Show).
3. In n8n, create a **WhatsApp OAuth API** credential and paste them as **Client ID** (App ID) and **Client Secret** (App Secret).

## 3. Get the Access Token and Business Account ID (for sending messages)
The new Meta dashboard has no "WhatsApp" menu. WhatsApp is a **use case**:
1. In the app dashboard, open **Customize the Connect with customers through WhatsApp use case** (or **Use cases → Customize**).
2. Go to **Basic setup → Step 1. Try it out**. Do not continue to Step 2 or 3 (they need a real phone number, payment and business verification).
3. In the **Test number** box you will see:
   - the test phone number,
   - **Phone Number ID** (used in the send node, not in the credential),
   - **Messaging account ID**: this is the **Business Account ID (WABA ID)** that n8n asks for,
   - **Access token**: click **Generate token** and copy it.
4. Under "Send a message from your test number", open **Recipient**, add my own WhatsApp number and verify it. Send the sample template once to check.
5. In n8n, create a **WhatsApp API** credential with the Access Token and the Business Account ID.
6. In the WhatsApp Business Cloud node, choose the test number (Phone Number ID) as the sender.
The generated test token expires after about a day. A long-lived token needs a System User in Business Settings.

## 4. Connect the webhook (receive messages)
1. Start the ngrok tunnel and n8n with `WEBHOOK_URL` set (see the ngrok guide).
2. Create the **WhatsApp OAuth API** credential (section 2) and add the **WhatsApp Trigger** node with `messages` selected.
3. **Publish** the workflow. n8n registers the webhook with Meta by itself. I did not need to type the Callback URL or Verify token
   in Meta's "Configure Webhooks" form.
4. Subscribe the app to the WhatsApp Business Account (section 6). This step is what finally made incoming messages arrive.

## Notes
- Never commit the App Secret or Access Token. They belong only in n8n credentials.
- The Meta test number can message only phone numbers I add and verify as recipients.

## 5. Daily checklist (local n8n + ngrok)
1. **Window 1:** `ngrok http 127.0.0.1:5678 --url https://YOUR-DOMAIN.ngrok-free.dev` (wait for `online`).
2. **Window 2:** `$env:WEBHOOK_URL="https://YOUR-DOMAIN.ngrok-free.dev"` then `n8n start`.
3. Meta: Basic setup → Step 1 → **Generate token** (the test token expires after about a day). Update the n8n **WhatsApp API** credential.
4. Publish the workflow in n8n, then message the test number **from the verified phone, inside the chat the test number started**.
5. Check runs in the workflow's **Executions** tab (published runs do not show on the canvas).

## 6. What was needed to receive messages (the hard part)
Sending worked first. Receiving needed all of these:
- **The app must be subscribed to the WhatsApp Business Account (WABA).** The webhook URL alone is not enough.
  Check with `GET https://graph.facebook.com/v25.0/<WABA_ID>/subscribed_apps` (Bearer token). Only Meta's own
  "WA DevX Webhook Events 1P App" was listed, so my app got no message events. Fix: `POST` to the same URL
  (`success: true`). Never send a DELETE to `subscribed_apps`.
- **Use the same Meta app everywhere.** I had two Meta apps. The OAuth credential in n8n (Client ID / Client Secret)
  must belong to the app that owns the test number and token.
- **One WhatsApp Trigger per Meta app.** n8n's error "already has a webhook subscription" means an old subscription
  exists. List it with `GET /<APP_ID>/subscriptions` using the app access token `APP_ID|APP_SECRET`, and remove it with
  `DELETE /<APP_ID>/subscriptions?object=whatsapp_business_account` if needed, then publish again.
- **Test URL vs production URL.** "Listen for test event" registers `/webhook-test/...` with Meta. Publishing registers
  `/webhook/...`. Publish again after testing.
- **Agent prompt** was empty. Use `{{ $json.messages[0].text.body }}` in Expression mode.
- **Simple Memory key:** `{{ $('WhatsApp Trigger').first().json.contacts[0].wa_id }}`.
- **Send message text:** `{{ $json.output }}` must be in **Expression** mode, otherwise the user receives the literal text.
- The new Meta dashboard has no "WhatsApp → Configuration" menu. Everything is under Use cases → Customize → Basic setup.
- Debug tip: open ngrok's inspector at `http://127.0.0.1:4040`. A `POST` to `/webhook/...` means Meta delivered the message.
