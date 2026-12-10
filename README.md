# News Digest Agent

Tell it in plain English which sites you read and when you want your news, and it emails you an AI-written digest on schedule.

## What it does

- Set everything up through chat: add or remove sources, pick a delivery time and timezone, review your list, unsubscribe.
- Confirms each source's URL with you before saving it.
- Scrapes your sources, summarizes them and composes one email.
- Sends a test digest on demand, or on your schedule.

## How it works

I kept it to two files: a FastAPI backend in `api/app.py` and a single-page React frontend in `index.html`. Each chat message goes to OpenAI, which works out what you meant (add a source, change the time and so on), and the backend updates your preferences. For a digest, Firecrawl fetches each source, OpenAI summarizes it, and Resend delivers the email. A scheduled job checks every minute whether it is delivery time in each user's timezone.

## Stack

Python, FastAPI, OpenAI, Firecrawl, Resend, React.

## Run it locally

```bash
git clone https://github.com/anishkganesh/news-digest-agent.git
cd news-digest-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then fill in your keys
python api/app.py
```

In a second terminal, from the same folder:

```bash
python -m http.server 8001
```

Open http://localhost:8001.

## Notes

- Preferences are stored in a local `users.json` file, not a database.
- Emails go out from Resend's test sender. Sending to the public needs your own verified domain.

## License

[MIT](LICENSE)
