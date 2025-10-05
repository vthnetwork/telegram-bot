# Telegram Selling Bot (Railway-ready)

## Run locally
1) Python 3.11 recommended  
2) `pip install -r requirements.txt`  
3) Create `.env` (see template in repo)  
4) `python bot.py`  
   - Polling mode starts if `WEBHOOK_URL` is empty  
   - Webhook mode starts if `WEBHOOK_URL` is set

## Deploy on Railway
- Push to GitHub
- Railway → New Project → Deploy from GitHub
- Add Variables:
  - BOT_TOKEN (required)
  - ADMIN_ID (required, integer)
  - Optional: UPI_ID, SALES_CHANNEL, ADMIN_CHANNEL_ID, etc.
  - For webhook: set `WEBHOOK_URL=https://<your-app>.up.railway.app`
- Use Procfile:
  - Polling: `worker: python bot.py`
  - Webhook: `web: python bot.py`
- (Optional) Persistence: add a Volume and set `DATABASE_URL=sqlite:////data/bot.db`

## Notes
- Make the bot admin in any channel you log to.
- If you switch to webhook, redeploy after setting `WEBHOOK_URL`.
