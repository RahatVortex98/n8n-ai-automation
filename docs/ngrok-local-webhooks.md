# Using ngrok as the host for a local n8n (WhatsApp and other webhooks)

n8n runs on my own PC (`localhost:5678`), but services such as the WhatsApp Cloud API send messages
to a **public HTTPS webhook URL**. A local n8n has no public URL, so I use **ngrok** as a tunnel.
No paid hosting is needed. Sending messages out works without it. Receiving messages needs it.

```mermaid
flowchart LR
  A[WhatsApp / Meta] -->|HTTPS webhook| B[ngrok free static domain]
  B -->|tunnel| C[ngrok agent on my PC]
  C --> D[n8n at localhost:5678]
```

## Setup (Windows)
1. **Create a free account** at ngrok.com. In the dashboard choose **Share Localhost**.
2. **Install ngrok** in PowerShell: `winget install ngrok.ngrok`. Open a **new** PowerShell window and check `ngrok version`.
   Keep it up to date (`ngrok update`), because old versions do not know the `--url` flag.
3. **Add the authtoken** (dashboard → Your Authtoken). Keep it private and never commit or paste it:
   ```
   ngrok config add-authtoken YOUR_TOKEN
   ```
4. **Find the free static domain**: dashboard → Domains. It looks like `YOUR-DOMAIN.ngrok-free.dev` and does not change between restarts.
5. **Window 1, start the tunnel** (n8n's port is **5678**, not the 8080 shown in the dashboard example):
   ```
   ngrok http 127.0.0.1:5678 --url https://YOUR-DOMAIN.ngrok-free.dev
   ```
   Wait for `Session Status online`. Leave this window open. On an older version use `--domain=YOUR-DOMAIN.ngrok-free.dev`.
6. **Window 2, start n8n with the public URL**:
   ```
   $env:WEBHOOK_URL="https://YOUR-DOMAIN.ngrok-free.dev"
   n8n start
   ```
7. **Check**: `http://localhost:5678` loads, then `https://YOUR-DOMAIN.ngrok-free.dev` loads too (click ngrok's "Visit Site" once).
   A Webhook or WhatsApp Trigger node should now show the ngrok URL, not `localhost`.
8. **Paste that webhook URL into the Meta developer app** (WhatsApp → Configuration → Webhook).

## Notes
- The PC, the ngrok window and n8n must all be running while testing. After a restart, repeat steps 5 and 6.
- The free plan has monthly data and request limits, which are plenty for testing.
- Anyone with the URL can reach the n8n login page, so use a strong password and stop the tunnel when not testing.
- Meta's free test number can message only numbers I verify. A real business number needs Meta business verification.

## Errors I hit
| Error | Meaning | Fix |
|---|---|---|
| `unknown flag: --url` | old ngrok version | `ngrok update`, or use `--domain=` |
| `ngrok` is not recognized | not installed, or PATH not refreshed | install with winget, open a new PowerShell |
| `ERR_NGROK_3200` endpoint is offline | the ngrok agent is not running | start it in its own window and leave it open |
| `ERR_NGROK_8012` connection refused | n8n is not running, wrong port, or IPv6 `[::1]` refused | start n8n, use port 5678, use `127.0.0.1:5678` |
| Forgot the n8n password | no SMTP for reset email | stop n8n, run `n8n user-management:reset`, create a new owner (workflows are kept; back up `.n8n` first) |
