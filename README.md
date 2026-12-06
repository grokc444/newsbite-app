# NewsBite

A personal news reader for learning English. Drop in a news link and NewsBite:

- pulls the article and strips the ads and clutter (or cleans up pasted text)
- underlines **phrasal verbs** (green), **idioms** (wavy amber), **collocations** (dotted purple), **reporting verbs** (double pink), **linking words** (dashed teal) and **core sentences** (blue highlight); plus **key words** (indigo) for useful news vocab; each type can be toggled on or off
- gives each phrase a plain-English meaning and Traditional Chinese
- turns the story into bite-size cards with a 2-question quiz
- flags slanted wording with a one-line spin check

Saved phrases go into a **deck** with spaced-repetition review. XP, levels, a 50 XP daily goal and a streak keep it addictive.

## Use it

1. Open https://grokc444.github.io/newsbite-app/ on your phone.
2. Add it to your home screen (Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen). It opens full screen like an app.
3. **Add** tab → paste a link → **Read it**. That's it: free mode needs no key.

## Two engines (Settings → Engine)

- **Free · built-in (default):** runs on your phone with a built-in dictionary of ~250 phrasal verbs, ~80 idioms, ~80 collocations, ~35 reporting verbs, ~35 linking words and ~150 key news words, picks core sentences automatically, and builds bites and a fill-the-gap quiz. Links are fetched through the free [Jina Reader](https://jina.ai/reader/) service (`r.jina.ai`); some sites (like ABC News) only work with a free Jina key (Settings → Link reader key; sign up at jina.ai/reader). If a site still blocks it, copy the article and paste it instead. Core sentences get a "Translate to Chinese" link.
- **Claude · API key:** smarter. Claude retells linked stories in clear English, catches any phrasal verb or idiom, writes Chinese for every core sentence, and adds a spin check. Needs a key from [console.anthropic.com](https://console.anthropic.com/settings/keys) and uses paid API credits (a few cents per article).

## Notes

- **Your key (Claude mode) stays on your device.** It's saved in the browser's local storage and only sent to `api.anthropic.com`. Don't use this on a shared device.
- **Costs:** free mode costs nothing. In Claude mode, each new article is one API call; Haiku is cheaper than Sonnet.
- **Your data lives in the browser.** Use Settings → Download backup now and then, and Restore on a new phone.
- Link mode retells the story in Claude's own words. For the original wording, open the article, copy all, and use "paste the full text".

## Files

- `index.html` – the whole app (no build step)
- `manifest.webmanifest`, `sw.js`, icons – home-screen install and offline shell

## Deploy

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save. The site appears at `https://grokc444.github.io/newsbite-app/` in about a minute.

## claude-ai/

`claude-ai/index.html` is the version that runs as a Claude artifact on claude.ai (synced progress, Claude built in, links processed through chat). It only works inside claude.ai; it's here as a backup.
