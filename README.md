# Email → Discord Notifier

A Python bot that monitors a Gmail inbox for LMS notification emails and forwards them to a Discord channel via webhook.

## Features

- **Two parsing modes**: Handles both "Your Updates" digest emails and standard announcements
- **Categorized output**: Groups items by type (Assessments, Assignments, Quizzes, Announcements, etc.)
- **Allowed senders**: Only processes emails from configured addresses
- **Duplicate prevention**: Tracks seen items to avoid repeat notifications
- **Discord embeds**: Rich formatting with colors, links, and timestamps

## Prerequisites

- Python 3.8+
- Gmail account with **App Password** (not regular password)
- Discord server with **Webhook URL**

## Setup

### 1. Create a Gmail App Password

1. Enable 2-Step Verification on your Google Account
2. Go to [App Passwords](https://myaccount.google.com/apppasswords)
3. Generate an app password for "Mail"
4. Save the 16-character password

### 2. Create a Discord Webhook

1. Open Discord → Server Settings → Integrations → Webhooks
2. Click "New Webhook"
3. Choose the channel for notifications
4. Copy the Webhook URL

### 3. Configure Environment Variables

Create a `.env` file (or set in your deployment platform):

```bash
EMAIL=your-email@gmail.com
PASSWORD=your-16-char-app-password
DISCORD_WEBHOOK=https://discord.com/api/webhooks/...
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## Usage

### Run Locally

```bash
python bot.py
```

The bot will:
1. Connect to Gmail IMAP
2. Check for unread emails from allowed senders every 60 seconds
3. Parse and send to Discord
4. Mark emails as read

### Deploy to Heroku

```bash
# Login and create app
heroku login
heroku create your-app-name

# Set config vars
heroku config:set EMAIL=your-email@gmail.com
heroku config:set PASSWORD=your-app-password
heroku config:set DISCORD_WEBHOOK=https://discord.com/api/webhooks/...

# Deploy
git push heroku main

# Scale worker
heroku ps:scale worker=1
```

The `Procfile` defines: `worker: python bot.py`

## Configuration

Edit `bot.py` to customize:

| Constant | Description |
|----------|-------------|
| `IMAP_SERVER` | IMAP server (default: `imap.gmail.com`) |
| `CHECK_INTERVAL` | Polling interval in seconds (default: `60`) |
| `ALLOWED_SENDER` | Tuple of allowed sender emails (lines 24-27) |

### Allowed Senders

Default senders (placeholders - replace with your own):
- `your-email@domain.com`
- `sender@domain.com`

Add your own by editing the `ALLOWED_SENDER` tuple.

## Email Formats Supported

### Scenario A: "Your Updates" Digest
Categorized summary emails with sections like:
- Assessments
- Assignments
- Tests / Quizzes
- Announcements
- Grades
- Course Content
- Calendar, Blogs, Discussions

Output: Single Discord embed with bold category headers and linked items.

### Scenario B: Standard Announcement
Individual course announcements with:
- Course code and name
- Full HTML body (converted to text)
- "View" link to LMS

Output: Discord embed with course title, description, and footer timestamp.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Missing env var" | Ensure all three env vars are set |
| IMAP login failed | Use App Password, not regular password; enable IMAP in Gmail settings |
| No emails processed | Check `ALLOWED_SENDER` matches sender exactly; verify emails are unread |
| Discord 400/404 | Verify webhook URL is correct and channel exists |
| Duplicate notifications | Bot marks emails as SEEN after sending; check IMAP flags |

## Logs

Output includes:
- `Sent to Discord successfully.` — Success
- `Discord webhook error: <code> <response>` — Webhook failed
- `Error: <exception>` — Unhandled exception (bot continues running)

## License

MIT License - see [LICENSE](LICENSE) for details.