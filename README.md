# Chatbot Demo

Two polished chatbot demos ready to deploy on Vercel.

## What's included

| Bot | File | Description |
|-----|------|-------------|
| General Assistant | `public/general.html` | All-purpose friendly assistant |
| Customer Support Bot | `public/support.html` | Order tracking, returns, billing |

## Deploy to Vercel (5 minutes)

### Option A — Vercel CLI (fastest)

```bash
npm install -g vercel
cd chatbot-demo
vercel
```

Follow the prompts. Your demo will be live at a `*.vercel.app` URL.

### Option B — GitHub + Vercel Dashboard

1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your repo
4. Set **Output Directory** to `public`
5. Click Deploy

## Share with your client

Once deployed, share these URLs:

- Landing page: `https://your-project.vercel.app/`
- General bot:  `https://your-project.vercel.app/general.html`
- Support bot:  `https://your-project.vercel.app/support.html`

## Customise

- **Bot name / persona** — edit `BOT_NAME` and `BOT_EMOJI` at the top of each HTML file
- **Responses** — edit the `RESPONSES` object in each file to match your product/brand
- **Colours** — tweak the CSS variables in `chat.css`
- **Quick replies** — update the `quick` arrays in each response handler

## Upgrade to live AI

To connect real Claude AI, replace the `getResponse()` function with a call to your backend that proxies the Anthropic API.
