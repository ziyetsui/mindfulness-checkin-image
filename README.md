# Mindfulness Check-in Image Skill

Codex skill for two related workflows:

- Turn a short Chinese sentence into a vertical 3:4 mindfulness check-in image.
- Rewrite a longer article or passage into WeChat 贴图文字 under 1000 Chinese characters, with a title and three image-ready quote lines.

## Install

Clone this repository directly into your skills folder:

```bash
git clone https://github.com/ziyetsui/mindfulness-checkin-image.git \
  "$HOME/.agents/skills/mindfulness-checkin-image"
```

Restart your agent session so the skill is discovered.

## Image Generation

Set one API key before generating images:

```bash
export APIYI_API_KEY="..."
# or
export YI_API_KEY="..."
```

Run the bundled script directly:

```bash
python3 scripts/generate_mindfulness_image.py \
  --text "商业里的信任，不是关系好，而是降低对方的不确定性。" \
  --translation "Trust reduces uncertainty."
```

For a no-cost request preview:

```bash
python3 scripts/generate_mindfulness_image.py \
  --text "我允许自己慢下来。" \
  --translation "I allow myself to slow down." \
  --dry-run
```

## Output

Default generated images are saved to:

```text
$HOME/Desktop/正念打卡/generated
```

The final image is resized to `1080x1440`.
