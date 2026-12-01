# Ghost Complete

Ghost Complete is an [Obsidian](https://obsidian.md) community plugin that shows inline AI ghost text while you write Markdown, in the same spirit as GitHub Copilot in VS Code.

It is not affiliated with or endorsed by Dynalist Inc. Obsidian is a trademark of Dynalist Inc.

## Features

- By default, type three characters before suggestions start. Moving the cursor, accepting a suggestion, or leaving the editor starts a new count. Set **Minimum typed characters** to **0** for automatic suggestions while navigating a note.
- After a short pause (400ms by default), a grey suggestion appears at the cursor in the Markdown editor.
- **Tab** inserts the suggested continuation of the current line. Additional lines from the provider are discarded. **Right Arrow** inserts the next word. **Escape** dismisses it.
- Tab and Right Arrow keep their normal editor behavior when no suggestion is showing.
- Typing or moving the cursor dismisses the current suggestion and, after another pause, requests a new one.
- Providers: **OpenRouter** (default) and **Groq**. Each provider has its own base URL and its own API key. Link distinct secrets. The plugin blocks a shared secret ID and recognizable keys assigned to the wrong provider.
- The provider dropdown fills in that provider's suggested model. The model stays a text field, so you can change the id.
- Sends a limited window of text before the cursor and a smaller window after it. The prompt asks for the continuation only.
- Continuing to type discards stale replies. A request already sent can finish and incur charges. At most two network requests can be outstanding. Rate-limited endpoints pause for Retry-After, or 30 seconds if unspecified.
- A command, **Toggle autocomplete**, and a desktop status-bar indicator turn autocomplete on and off. Click the status item to toggle it.

## Use Ghost Complete on mobile

1. Open **Settings → Community plugins**, install **Ghost Complete**, and enable it.
2. Open **Settings → Ghost Complete**, choose OpenRouter or Groq, and link a saved secret containing that provider's API key. Tap **Test connection** to check the key and model.
3. Open **Settings → Interface → Configure mobile toolbar**. Find **Ghost Complete: Accept suggestion** and add it to the toolbar. Move its check mark near the front so you can reach it while typing.
4. Open a Markdown note in editing mode. With the default settings, type at least three characters and pause. When the gray suggestion appears, tap the **check mark** above the keyboard to insert it. To dismiss it, keep typing.

The **Ghost Complete: Toggle autocomplete** command pauses or resumes suggestions. The **Accept suggestion** command inserts the visible suggestion.

## Install for manual testing

This repository does not commit `main.js`. Build it, or download the three files from a GitHub Actions artifact (or from a release once a version tag has been published).

```bash
npm install
npm run build
```

`npm run build` writes `main.js` in the plugin root and typechecks the project.

Copy these files into your vault:

- `main.js`
- `manifest.json`
- `styles.css`

Destination:

```text
<vault>/.obsidian/plugins/ghost-complete/
```

Reload Obsidian (or restart it). The plugin needs Obsidian 1.13.2 or newer. Open **Settings → Community plugins**, turn off Restricted mode if it is on, and enable **Ghost Complete**.

## Set up a provider

Open **Settings → Ghost Complete**.

Autocomplete is on by default. Requests begin once the selected provider has a usable key. On desktop, the status bar shows **Ghost: no key** while a key is missing.

### OpenRouter

1. Create a key at [openrouter.ai/keys](https://openrouter.ai/keys).
2. Choose **OpenRouter**. The plugin calls `https://openrouter.ai/api/v1/chat/completions` and fills the model with `google/gemini-2.5-flash-lite` (a current low-latency, low-cost model; thinking is off by default).
3. Under **OpenRouter API key**, tap **Link…** (or **Change**) and follow the picker steps below.

### Groq

1. Create a key at [console.groq.com/keys](https://console.groq.com/keys).
2. Choose **Groq**. The plugin calls `https://api.groq.com/openai/v1/chat/completions` and fills the model with `openai/gpt-oss-20b` (Groq's current fast, inexpensive production chat model). `llama-3.1-8b-instant` is no longer the developer-tier default.
3. Under **Groq API key**, tap **Link…** (or **Change**). Use a separate secret for each provider.

### Choose or add a saved key

Obsidian opens its secret picker. Each row names a saved secret. You may recognize entries used by other plugins. Choose an entry only if you know it contains a key issued by the provider you selected.

1. **Already saved the right key?** Tap the circle beside its name. The **Selected** badge shows which entry you are linking.
2. **First time saving this key?** Tap **Add secret…**. Give it a recognizable name such as `ghost-complete-openrouter` or `ghost-complete-groq`. Paste your existing provider API key into the **secret** field and save the entry. Creating this entry stores a key you already have.
3. In the picker, confirm the intended entry shows **Selected**, then tap **Save**. Back in Ghost Complete settings, tap **Test connection**. A successful test shows that a key was found and the provider returned HTTP 200.

Under **Model presets**, OpenRouter users can choose Gemini 2.5 Flash Lite or DeepSeek V4.1 Flash 1017. You can also type a model ID. Changing the provider again replaces the model with that provider's suggested default.

Then open a note in Source mode or Live Preview and type. After the debounce, grey ghost text appears at the cursor.

| Key | When a suggestion is showing | Otherwise |
| --- | --- | --- |
| Tab | Insert the whole suggestion | Normal editor behavior |
| Right Arrow | Insert the next word | Move the cursor |
| Escape | Dismiss the suggestion | Normal editor behavior |

The status bar shows **Ghost on**, **Ghost…** while a request is in flight, **Ghost off**, **Ghost: no key**, or **Ghost: error**.

## What is sent to the provider

Ghost Complete needs a network connection because the suggestion is generated by the provider you select. It sends:

- the model id, a short instruction, and a window of note text around the cursor (default 2000 characters before and 400 after)
- the API key for the **selected** provider, in the `Authorization` header

OpenRouter can forward note text to an underlying model host. Retention depends on your provider and account settings. Add private folders under **Excluded folders**, one vault-relative path per line, to exclude their subfolders and notes. The plugin has no telemetry. Plugin data stores only the secret id. The plugin reads the selected secret into memory to authenticate requests. Ordinary autocomplete errors show local status messages. Recent suggestions and their surrounding text are cached in memory and cleared when settings change or autocomplete is disabled. If no secret resolves, no request is sent.

Debounce, max tokens, and the two context sizes are in the settings tab.

## Development

Use Node.js 22.13 or later in the 22.x line, or Node.js 24 LTS, for development.

```bash
npm install
npm test
npm run build
```

`npm test` covers suggestion post-processing, word-by-word accept, the in-memory cache, debounce, and cancellation of stale requests. `npm run dev` rebuilds `main.js` while you edit.

## Releasing

Bump `version` in `manifest.json` and add the same version to `versions.json` (minimum Obsidian version). You can use `npm version patch` after updating `minAppVersion`; `version-bump.mjs` updates both files.

Tag the commit with that version and **no** leading `v`:

```bash
git tag -a 0.1.0 -m "0.1.0"
git push origin 0.1.0
```

The GitHub Actions workflow builds the plugin on pulls and on `main`. On a version tag that matches `manifest.json`, it creates a draft GitHub release with `main.js`, `manifest.json`, and `styles.css` attached. Routine builds use a read-only repository token. A separate job attaches and attests the validated tag build with release permissions. Publish the draft after you add release notes.

The release tag must match `manifest.json` exactly. Obsidian's community list uses that tag, without a `v` prefix.

## License

[MIT](LICENSE) © James Hicks
