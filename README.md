# Telegram Bot Hosting Package

## Files
- `bot.py` — application source
- `requirements.txt` — Python dependencies
- `Procfile` — web process command
- `runtime.txt` — Python runtime
- `.env.example` — environment variable template

## Deploy
1. Upload/extract this ZIP to a Python 3.11 hosting service.
2. Install dependencies with `pip install -r requirements.txt`.
3. Set `BOT_TOKEN` to a newly generated Telegram bot token.
4. Set `OWNER_ID` to the numeric Telegram user ID.
5. Optionally set `OPENROUTER_API_KEY` for AI file scanning.
6. Start with `python bot.py` (or the Procfile command).

Do not commit `.env` files or paste tokens into public chats.
The source was syntax-compiled during packaging. This does not prove that every
runtime feature, Telegram API call, or hosting-provider integration works.
