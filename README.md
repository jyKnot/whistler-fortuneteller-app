# Magic in the Mountains — The Oracle

A browser-based fortune teller for the *Magic in the Mountains* holiday party. Guests scan a QR code, the oracle greets them, and a touch of the crystal ball reveals their fortune.

**Live:** https://jyknot.github.io/whistler-fortuneteller-app/

## How it plays

1. **Introduction:** The oracle types four short screens ("Ah… I've been expecting you."). Randomized dialogue gives the oracle a warm, mysterious and playful personality. Guests can tap **Skip introduction**.
2. **The crystal ball:** A comet lands on the mountain peak inside the orb, and a glowing star invites the guest to touch it.
3. **The reading:** A wand animation appears, followed by a randomized oracle reaction. Celestial particles gather around the signature North Star, accompanied by three celestial rings.
4. **The fortune:** An engraved gold frame reveals a single fortune. A decorative star flashes approximately 2.8 seconds into the reveal.
5. **The farewell:** "Until our paths cross again…" gently appears after approximately 8 seconds, followed by the Magic in the Mountains wordmark and **Seek Another Fortune**. The button unlocks after approximately 11.4 seconds.

The pacing is deliberate, balancing the cinematic experience with the time needed to comfortably read the fortune.

On subsequent readings, the oracle greets the guest with different dialogue ("Back so soon? I do admire curiosity.").

## Branding and visual identity

The Oracle shares its visual identity with the Magic in the Mountains Sorting Hat app and printed event materials.

- Original Magic in the Mountains wordmark.
- Signature North Star artwork.
- Three celestial rings.
- Antique gold detailing and engraved borders.
- Alpine forest green, amethyst and burgundy atmospheric lighting.
- Golden styling for rare prophecies.
- Celestial particles and animated light effects.
- Vintage-inspired serif typography.

The Oracle maintains a darker, more intimate atmosphere than the parchment-based Sorting Hat app, while remaining part of the same magical alpine world.

The opening is intentionally unbranded to preserve the immersive storytelling experience.

## Fortunes

The `fortunes` array in the script holds 253 fortunes.

| Category | Count |
|---|---:|
| Adventure | 40 |
| Connections | 40 |
| Serendipity | 40 |
| Light-hearted | 38 |
| Mountain magic | 36 |
| Wisdom | 26 |
| Bright horizons | 23 |
| Whistler magic | 5 |
| **Golden prophecy** | 5 |
| **Total** | **253** |

- Each draw has a **2.5% chance** of being a Golden prophecy, which receives its own gold styling and oracle dialogue.
- Normal and rare fortunes are dealt from separate shuffled decks to prevent repeats until the respective deck is exhausted.
- The decks are saved in the phone's `localStorage` (`oracle-fortune-decks-v56`) and are never shared between devices.
- All fortunes are positive, evergreen and appropriate for a workplace holiday celebration.
- Only the main fortune is displayed. The secondary line of advice remains in the data for backwards compatibility but is no longer shown.

To add or edit a fortune, change the `fortunes` array. Each entry contains a `category`, `text` and `second` field.

Add `"rare": true` to make it a Golden prophecy.

## QR codes

All guests access the Oracle using the same QR code and URL:

https://jyknot.github.io/whistler-fortuneteller-app/

**The production URL must remain unchanged to maintain compatibility with the printed event stickers.**

## Technical notes

- **One file:** Everything is in `index.html`, including HTML, CSS, JavaScript and images embedded as base64. There is no build step and nothing to install.
- **Mobile-first:** Designed primarily for guests accessing the app on their phones.
- **Hosting:** GitHub Pages serves the `main` branch. Changes pushed to `main` are deployed automatically.
- **Fonts:** EB Garamond, Cinzel, Cinzel Decorative and Allura, all from Google Fonts.
- **Accessibility:** With Reduce Motion turned on, animations are skipped or reduced and the reading wait is removed.
- **Privacy:** The app does not collect personal information or use analytics. Fortune deck data is stored locally in the guest's browser. Fonts are loaded externally from Google Fonts.
- **Camera and photo storage:** Version 75 does not access the camera, collect photos or upload guest content.

## Running it locally

Open `index.html` in a browser, or serve the folder using:

    npx serve .

To test on a phone, use the GitHub Pages URL. Some browser features, such as vibration, may require HTTPS and compatible hardware.

## Development workflow

The `main` branch contains the production version of the Oracle.

Experimental features should be developed on separate feature branches and tested before being merged into `main`.

Before making changes, pull the latest production version:

    git pull origin main

Test changes locally and on mobile devices before deploying.

The existing production URL must be preserved throughout development.



