# TwitchSync on the Debian home server: the runtime only. The app itself is not copied in:
# docker-compose.yml binds the checkout at /app, so `git pull` plus a container restart is an
# update, and the files TwitchSync writes beside server.py (folders.json, thumb-cache/,
# emote-cache/, chat-check.json, mute-scan.json, burned-chat.json) land in the checkout,
# where .gitignore already expects them.
FROM python:3.13-slim-trixie

# ffmpeg and ffprobe: thumbnails, the chat check and the muted-audio scan. TwitchSync runs
# without them, with those three features switched off.
RUN apt-get update \
 && apt-get install -y --no-install-recommends ffmpeg \
 && rm -rf /var/lib/apt/lists/*

ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
CMD ["python3", "server.py", "--no-open", "--port", "8710"]
