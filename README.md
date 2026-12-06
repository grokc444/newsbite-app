# NewsBite

A personal news reader for learning English. Drop in a news link and Claude:

- reads the article and retells it in clear English (or cleans up pasted text and keeps the original wording)
- underlines **phrasal verbs** (green), **idioms** (wavy amber) and **core sentences** (blue)
- gives each phrase a plain-English meaning, a new example, and Traditional Chinese
- turns the story into bite-size cards with a 2-question quiz
- flags slanted wording with a one-line spin check

Saved phrases go into a **deck** with spaced-repetition review. XP, levels, a 50 XP daily goal and a streak keep it addictive.

## Use it

1. Open https://grokc444.github.io/newsbite-app/ on your phone.
2. Add it to your home screen (Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen). It opens full screen like an app.
3. Tap the gear → paste your Claude API key from [console.anthropic.com](https://console.anthropic.com/settings/keys).
4. **Add** tab → paste a link → **Read it**.

## Notes

- **Your key stays on your device.** It's saved in the browser's local storage and only sent to `api.anthropic.com`. Don't use this on a shared device.
- **Costs:** each article is one Claude API call (pay-as-you-go on your Anthropic account). Haiku is cheaper than Sonnet; switch in Settings.
- **Your data lives in the browser.** Use Settings → Download backup now and then, and Restore on a new phone.
- Link mode retells the story in Claude's own words. For the original wording, open the article, copy all, and use "paste the full text".

## Files

- `index.html` – the whole app (no build step)
- `manifest.webmanifest`, `sw.js`, icons – home-screen install and offline shell

## Deploy

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save. The site appears at `https://grokc444.github.io/newsbite-app/` in about a minute.

## claude-ai/

`claude-ai/index.html` is the version that runs as a Claude artifact on claude.ai (synced progress, Claude built in, links processed through chat). It only works inside claude.ai; it's here as a backup.
