# Duplicate Telegram Bot — Koyeb + Render

This package keeps the existing bot modules and commands. Koyeb and Render both build the same Dockerfile. The Telegram bot and FastAPI health/web server run in one service.

## Required environment variables

- `BOT_TOKEN`: token from BotFather.
- `OWNER_ID`: numeric Telegram user ID.
- `TELEGRAM_API`: API ID from https://my.telegram.org.
- `TELEGRAM_HASH`: API hash from https://my.telegram.org.
- `DATABASE_URL`: MongoDB Atlas connection URI. MongoDB is strongly recommended for persisted settings, scan indexes and user data.
- `USER_SESSION_STRING`: optional Pyrogram user session. Set this to enable user-account operations (including user-session duplicate deletion). Treat it like a password.
- `HELPER_TOKENS`: optional helper bot tokens separated by spaces.
- `TIMEZONE`: optional; defaults to `Asia/Kolkata`.

Do not commit real tokens, session strings, or database credentials. Add them in the hosting dashboard's environment-variable settings.

## Koyeb

1. Push this folder to a GitHub repository.
2. In Koyeb, create an App and deploy from that repository.
3. Select Dockerfile as the builder (Dockerfile at repository root).
4. Add all required environment variables above.
5. Use an always-on instance suitable for a long-running Telegram bot.
6. Configure the service to expose HTTP port `8000` if Koyeb asks for a port; the app reads the injected `PORT` variable.
7. Health check path: `/health`.

## Render

1. Push this folder to GitHub.
2. Create a new Blueprint deployment using `render.yaml`, or create a Web Service manually and select Docker.
3. Add the environment variables marked `sync: false` in the Render dashboard.
4. Health check path: `/health`.
5. Use an always-on paid instance; free services can sleep and are unsuitable for reliable Telegram bot operation.

## Notes

- The Docker image uses Python 3.11 and installs dependencies from `requirements.txt`.
- `PORT` is provided by the hosting platform. Do not set a conflicting fixed port in the dashboard.
- MongoDB stores the bot's persisted application data. Files written only to the container filesystem are ephemeral on redeploy/restart.
- Run only one active deployment for a given bot token/session at a time to avoid Telegram session conflicts.
- User-session features require a valid `USER_SESSION_STRING`; without it the bot client still starts, but user-session-only commands report that the session is unavailable.
- This project uses PyMongo's async client. Use a MongoDB Atlas cluster compatible with the installed PyMongo driver and allow the hosting platform's outbound IP access (or configure Atlas network access appropriately).
