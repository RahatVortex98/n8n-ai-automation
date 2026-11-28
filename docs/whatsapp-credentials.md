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
1. In the app, go to **WhatsApp → API Setup**.
2. Copy the **WhatsApp Business Account ID** (not the Phone number ID) and generate an **Access Token**.
3. In n8n, create a **WhatsApp API** credential with the Access Token and Business Account ID.
4. In the WhatsApp Business Cloud node, the **Phone Number ID** from the same page is selected as the sender.
   The temporary test token expires after about a day, so a long-lived (system user) token is needed for anything permanent.

## 4. Connect the webhook
1. Start the ngrok tunnel and n8n with `WEBHOOK_URL` set (see the ngrok guide).
2. Add the WhatsApp Trigger node and copy its webhook URL.
3. Paste it in the Meta app under **WhatsApp → Configuration → Webhook**, and subscribe to **messages**.

## Notes
- Never commit the App Secret or Access Token. They belong only in n8n credentials.
- The Meta test number can message only phone numbers I add and verify as recipients.
