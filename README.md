# Magic in the Mountains — The Oracle

A browser fortune teller for the *Magic in the Mountains* holiday party. Guests scan a QR code on the table decor, the oracle greets them, and a touch of the crystal ball reveals their fortune.

**Live:** https://jyknot.github.io/whistler-fortuneteller-app/

## How it plays

1. **Introduction:** the oracle types four short screens ("Ah… I've been expecting you."). Guests can tap **Skip introduction**.
2. **The crystal ball:** a comet lands in the orb and a cue invites the guest to touch it.
3. **The reading:** a wand animation, then the oracle reacts ("How curious…") and a star bursts open.
4. **The fortune:** an engraved gold frame shows the fortune, a second line of advice and, if the link includes one, the guest's table.
5. **Seek Another Fortune:** this button unlocks after about 13 seconds. The slow pacing is deliberate: it gives guests time to read and enjoy the moment.

On a return visit the oracle says something different ("Back so soon?").

## Fortunes

The `fortunes` array in the script holds 253 fortunes. Each one has a `category`, the main `text` and a `second` line:

| Category | Count |
|---|---|
| Adventure | 40 |
| Connections | 40 |
| Serendipity | 40 |
| Light-hearted | 38 |
| Mountain magic | 36 |
| Wisdom | 26 |
| Bright horizons | 23 |
| Whistler magic | 5 |
| **Golden prophecy** (`rare: true`) | 5 |

- Each draw has a **2.5 % chance** of being a Golden prophecy, which gets its own gold styling and oracle line.
- The fortunes are dealt from a shuffled deck, so a guest won't see a repeat until they have been through the whole deck. The deck is saved in the phone's `localStorage` (`oracle-fortune-decks-v56`) and is never shared between devices.

To add or edit a fortune, change the `fortunes` array:

```js
{
  "category": "Adventure",
  "text": "The main fortune.",
  "second": "A short line of advice."
}
```

Add `"rare": true` to make it a Golden prophecy.

## Table name in the link

Add `?table=` to the URL to show the guest's table under the fortune. A good use is one QR code per table:

```
https://jyknot.github.io/whistler-fortuneteller-app/?table=the+Emerald+Enchanters
```

This shows "Table of the Emerald Enchanters". If the value already starts with "Table of", it is shown as is. `?house=` works too. The value is capped at 90 characters and written as plain text, never as HTML.

## Technical notes

- **One file:** everything is in `index.html`, including the HTML, CSS, JavaScript and the images, which are embedded as base64. There is no build step and nothing to install.
- **Hosting:** GitHub Pages serves the `main` branch, so a push to `main` goes live within a minute or two.
- **Fonts:** EB Garamond, Cinzel, Cinzel Decorative and Allura, all from Google Fonts.
- **Accessibility:** with *Reduce motion* turned on, the app skips the animations and the wait.
- **Privacy:** the app collects nothing, sends nothing and has no analytics. The only thing it stores is the fortune deck, in the guest's own browser.

## Running it locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

To test on a phone, use the GitHub Pages URL. Some features, such as vibration, only work over HTTPS.
