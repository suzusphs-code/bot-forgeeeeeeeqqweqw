# BotForge Web — Vercel Landing Page

A sleek landing page for the BotForge Discord bot generator.

## Deploy to Vercel

### Option A — Vercel CLI (recommended)

```bash
npm i -g vercel
cd botforge-web
vercel
```

Follow the prompts. Your site will be live at a `.vercel.app` URL.

### Option B — GitHub + Vercel Dashboard

1. Push this folder to a GitHub repo
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your repo
4. Set **Root Directory** to `botforge-web` (or `/` if the repo root is this folder)
5. Click **Deploy** — done!

### Option C — Drag & Drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the `botforge-web` folder onto the page
3. Done

## Project Structure

```
botforge-web/
├── public/
│   └── index.html     ← The entire site (single file)
├── vercel.json        ← Vercel routing config
└── README.md
```

## Customisation

All customisation is in `public/index.html`:

- **Bot invite link** — add your Discord bot OAuth2 URL to the hero CTA
- **Brand colours** — edit `:root` CSS variables at the top
- **Template list** — update the `TEMPLATES` array in the `<script>` block
- **Server invite** — replace `#templates` href with your Discord invite

## No backend required

The site is 100% static HTML/CSS/JS. The config helper modal collects
values client-side and copies them to the clipboard — no data is ever
sent to any server.
