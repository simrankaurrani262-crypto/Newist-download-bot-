# TG-YTDLP Bot

A Telegram bot that downloads videos from YouTube, Instagram, TikTok, Twitter/X, Facebook, VK, and 1000+ other sites using yt-dlp.

## How to run

The bot starts automatically via the **Start application** workflow (`bash start.sh`), which runs `python3 magic.py`.

Required secrets (set via Replit Secrets): `API_ID`, `API_HASH`, `BOT_TOKEN`, `BOT_NAME`, `ADMIN_IDS`

## Stack

- Python 3.12
- [pyrotgfork](https://github.com/TelegramPlayGround/pyrogram) (Pyrogram fork) — Telegram MTProto client
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — video downloading engine
- ffmpeg — video/audio muxing
- FastAPI + Uvicorn — optional dashboard (port 5555)
- Firebase or local JSON mode for user data

## Project layout

```
magic.py            — entry point, routes Telegram messages
CONFIG/             — bot configuration (config.py, limits.py, messages.py, ...)
COMMANDS/           — command handlers (/settings, /format, /audio, /proxy, ...)
DOWN_AND_UP/        — download engine (down_and_up.py, yt_dlp_hook.py, ...)
URL_PARSERS/        — URL detection and normalization per platform
HELPERS/            — shared utilities (logging, proxy, POT token, ...)
DATABASE/           — Firebase / local JSON persistence
services/           — stats, auth, system services
TXT/                — runtime text files (cookies, etc.)
```

## YouTube download fix

`extractor_args` for YouTube includes `'youtube': {'player_client': ['tv,web']}` in both the format-detection path (`DOWN_AND_UP/yt_dlp_hook.py`) and the actual download path (`DOWN_AND_UP/down_and_up.py`). This prevents the "Sign in to confirm you're not a bot" error that YouTube shows to generic HTTP clients.

## User preferences

- Keep all non-YouTube features unchanged
- Only modify YouTube download behaviour when fixing YouTube-specific issues
