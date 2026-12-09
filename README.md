# forsale-draft

**Sell-It Ad Drafter** is a single-page app that writes for-sale ads for personal items you want to sell.

Fill in the item, condition, price, pickup area and details, choose a platform (Facebook Marketplace, Carousell, Mudah.my, Shopee, eBay, WhatsApp/Telegram, Instagram), a tone and a language (English, Bahasa Melayu, both, or Chinese). The app drafts a title, description and hashtags on an editable "for sale" flyer, which you can copy or save as a draft.

## How it drafts

- **Claude:** when the page is opened as a claude.ai artifact, Claude writes three versions and can use up to 4 photos of the item. The first use asks permission.
- **Any other AI (ChatGPT, Gemini, …):** press "Copy prompt for another AI", paste the prompt into that AI, then paste its reply back under "Paste a reply from another AI".
- **Offline:** if no AI is available, a simple template fills in a basic ad.

## Running it

`index.html` is self-contained. Open it in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Opened this way (outside claude.ai), the Claude button falls back to the template draft. Copying the prompt for another AI works the same everywhere.

Saved drafts and your last form entries are stored only in your browser's localStorage.

## Repo setup

Created from `claude-template`, which includes a portable Claude Code cloud setup:

- `.claude/settings.json`: allowed commands and the SessionStart hook
- `.claude/hooks/session-start.sh`: installs dependencies in cloud sessions

Secrets (API keys) go in the cloud environment's environment variables, never in this repo.
