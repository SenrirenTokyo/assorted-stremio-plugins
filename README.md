# Stremio Enhanced — Plugin Pack

A small set of plugins and a theme for [Stremio Enhanced](https://github.com/REVENGE977/StremioEnhanced), the Electron wrapper around Stremio's web UI that supports hot-loadable plugins and themes.

| File | Type | What it does |
|---|---|---|
| [`local-pfp.plugin.js`](./local-pfp.plugin.js) | Plugin | Custom, croppable local avatar in place of the default icon |
| [`calm-button.plugin.js`](./calm-button.plugin.js) | Plugin | Adds a "Calm" button that shows a short grounding message on click |
| [`custom.theme.css`](./custom.theme.css) | Theme | Dark theme with a purple accent, easily recolorable |

Nothing here makes network requests or touches your Stremio account — everything is local to your device.

## Installation

1. Make sure you're running [Stremio Enhanced](https://github.com/REVENGE977/StremioEnhanced).
2. Drop the `.plugin.js` files into your Stremio Enhanced `plugins` folder, and `custom.theme.css` into your `themes` folder.
3. Restart the app.
4. Enable the theme in Settings if it isn't picked up automatically.

You can use any of these independently — none of them depend on each other.

---

## Local Profile Picture

Adds a custom avatar image in place of Stremio's default account icon — cropped, zoomed, and saved entirely on your own device. Stremio has no built-in concept of a profile picture; this plugin doesn't add one to your account, it just swaps the icon shown in the UI, client-side only.

**Features**
- 🖼️ Upload button next to your account avatar
- ✂️ Built-in crop dialog — drag to reposition, scroll or use the slider to zoom (1x–4x)
- 💾 Stored locally via `localStorage` — never uploaded, never synced to your account
- 🔄 Persists across restarts and re-applies automatically as you navigate
- 🖱️ Right-click the upload button to reset to the default avatar

**Usage**
1. Click the small icon button next to your avatar in the top-right nav bar.
2. Pick an image from your device.
3. In the crop dialog: drag to reposition, scroll/slider to zoom, **Save** to apply or **Cancel** to back out.
4. Right-click the button any time to clear it and revert to default.

**How it works**
The plugin watches the DOM (`MutationObserver`) for the avatar element, since Stremio is a single-page app that re-renders on navigation. It inserts the upload button as a *sibling* of the avatar container rather than a child (the avatar box clips its own contents, so a child would be invisible). On upload, it opens an in-app crop modal, rasterizes the visible circular region onto a `<canvas>`, and saves a 512×512 PNG as a data URL in `localStorage`.

---

## Calm Button

Adds a small "Calm" button to the nav bar, next to your avatar, that shows a brief grounding message when tapped — a short breathing prompt, a grounding exercise, a reminder to pause. Purely a UI convenience; it doesn't track anything or send data anywhere.

**Usage**
- Click **Calm** in the nav bar.
- A message appears in the bottom-right corner and auto-dismisses after 12 seconds, or click the ✕ to close it early.

**How it works**
Anchored to the same avatar-container anchor point as the pfp button, so it stays correctly placed across every page in the app rather than depending on page-specific toolbar structures. Explicitly marked non-draggable (`-webkit-app-region: no-drag`) so it doesn't get swallowed by Electron's window drag region.

---

## Custom Dark Theme

A starter dark theme with a purple accent (`#a970ff`). Edit the CSS variables at the top of the file to make it your own:

```css
:root {
    --accent-color: #a970ff;
    --accent-color-hover: #c299ff;
    --background-color: #0e0e12;
    --surface-color: #1a1a22;
}
```

Covers global background, active/selected states, button hover, cards (catalog rows, meta panels), and scrollbar styling. Like the plugins, it uses partial-match selectors (`[class*="..."]`) since Stremio's web UI uses hashed, build-specific class names — this keeps the theme resilient across UI updates, though you may occasionally need to inspect an element and adjust a selector after a Stremio Enhanced update.

---

## Compatibility notes

All three rely on partial-match selectors rather than exact class names, since Stremio's UI classes are hashed/build-specific. If a future update to Stremio Enhanced changes the underlying DOM enough that something stops working, open an issue with a screenshot of the relevant DOM (Elements panel, avatar/nav area expanded) and it should be a quick selector fix.

## License

MIT — do whatever you want with it.
