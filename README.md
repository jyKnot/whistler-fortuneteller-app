# Magic in the Mountains — The Oracle

An immersive, browser-based fortune teller created for a themed holiday celebration. Guests interact with a mysterious Oracle, receive a fortune through a magical crystal ball experience and optionally contribute a portrait to a shared collection.

**Production:** https://jyknot.github.io/whistler-fortuneteller-app/

**Testing:** https://whistler-oracle-testing.netlify.app/

**Development branch:** `feature/oracle-selfie`

## How it plays

1. **Introduction:** The Oracle greets guests through animated dialogue, establishing a warm, mysterious and playful personality.
2. **The reflection:** Guests are invited to take a selfie, choose an existing photo or continue without a photo. The options gradually appear beneath the animated dialogue.
3. **The crystal ball:** If a photo is provided, the guest's reflection magically appears inside the crystal ball. A comet lands on the mountain peak, inviting the guest to touch the orb.
4. **The reading:** A wand animation appears, followed by a randomized Oracle reaction. Celestial particles gather around the signature North Star.
5. **The fortune:** An engraved gold frame reveals a single fortune, accompanied by celestial detailing. A Continue button appears shortly afterwards.
6. **The invitation:** The Oracle returns with "Before you go… Shall we preserve a little magic from this evening?"
7. **Enchanted Reflections:** Guests can optionally contribute their portrait, explore the collection, return to their fortune or say farewell.
8. **The farewell:** The Oracle closes the experience with "The magic is yours to keep. Enjoy the rest of your evening…" The dialogue gently fades, leaving the event wordmark and a softly twinkling star.

The pacing is deliberate, balancing the cinematic experience with the time needed to comfortably read the dialogue and fortune.

Guests receive one fortune per session and can revisit their original reading throughout the experience.

## Branding and visual identity

The Oracle shares its visual identity with the Magic in the Mountains Sorting Hat app and supporting event materials.

- Original Magic in the Mountains wordmark.
- Signature North Star artwork.
- Three celestial rings.
- Antique gold detailing and engraved borders.
- Alpine forest green, amethyst and burgundy atmospheric lighting.
- Golden styling for rare prophecies.
- Celestial particles and animated light effects.
- Vintage-inspired serif typography.
- Consistent gold-bordered buttons.
- Gold-framed portraits.

The Oracle maintains a darker, more intimate atmosphere than the parchment-based Sorting Hat app, while remaining part of the same magical alpine world.

The opening is intentionally unbranded to preserve the immersive storytelling experience.

## The Oracle's Reflection

An optional selfie experience that allows guests to see their reflection magically appear inside the crystal ball before receiving their fortune.

### Features

- Integrated animated dialogue and photo selection.
- Front-facing camera integration.
- Option to choose an existing photo.
- Option to continue without a photo.
- Photo preview, approval and retake functionality.
- Portrait-oriented image processing.
- Natural image proportions within the crystal ball.
- Soft image blending and atmospheric lighting.
- Optional photo sharing.
- Ability to add a portrait later in the experience.

Taking or selecting a photo does not automatically upload it.

## Enchanted Reflections

*Every face holds a little magic.*

A shared collection of portraits that grows throughout the evening.

Following their fortune, guests are invited to add a little of their magic to the collection.

### Features

- Responsive portrait grid.
- Consistent 3:4 portrait proportions.
- Antique gold portrait frames.
- Tap-to-enlarge individual portraits.
- Newest portraits displayed first.
- Automatic collection refresh.
- Optional participation.
- Ability to browse before contributing.
- Ability to return to the original fortune.
- Dedicated farewell experience.

Guests can explore the collection without sharing a photo or finish the experience without visiting the collection.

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

- Each draw has a **2.5% chance** of being a Golden prophecy, which receives its own gold styling and Oracle dialogue.
- Normal and rare fortunes are dealt from separate shuffled decks to prevent repeats until the respective deck is exhausted.
- Fortune decks are saved locally in the browser and are not shared between devices.
- All fortunes are positive and evergreen.
- Only the main fortune is displayed. The secondary line of advice remains in the data but is no longer shown.
- Guests receive one fortune per session. Refreshing the page can begin a new session.

To add or edit a fortune, change the `fortunes` array. Each entry contains a `category`, `text` and `second` field.

Add `"rare": true` to make it a Golden prophecy.

## QR codes

The application is accessible through a single QR code and production URL:

https://jyknot.github.io/whistler-fortuneteller-app/

The production URL must remain unchanged to maintain compatibility with existing printed QR codes.

## Technical notes

- **One file:** Everything is contained in `index.html`, including HTML, CSS, JavaScript and images embedded as base64.
- **Mobile-first:** Designed primarily for mobile devices.
- **Fonts:** EB Garamond, Cinzel, Cinzel Decorative and Allura, loaded from Google Fonts.
- **Accessibility:** Supports reduced-motion preferences, keyboard navigation and accessible dialog controls.
- **Camera:** Requires user permission and a compatible browser running in a secure context, such as HTTPS or localhost.
- **Image processing:** Portraits are cropped and resized locally using the HTML Canvas API.
- **Local storage:** Used to maintain shuffled fortune decks between sessions.
- **Dependencies:** No frontend framework, installation or build step is required.

## Privacy

- Photo participation is entirely optional.
- Guests can receive a fortune without providing a photo.
- Taking, selecting or approving a photo does not automatically upload it.
- Photos are processed locally unless the guest explicitly chooses to share.
- Shared photos can be viewed by anyone with their image URL.
- Guests can browse the collection without contributing.
- Guests can complete the experience without visiting the collection.
- The application does not use analytics.
- Fortune deck data is stored locally in the browser.
- Fonts are loaded externally from Google Fonts.

## Running it locally

Open `index.html` in a browser, or serve the folder using:

```bash
npx serve . -l 8080
```

Camera functionality should be tested using localhost or an HTTPS-enabled environment.

For mobile testing, use the Netlify testing URL.

## Development and deployment

The application has two separate frontend environments.

### Production — GitHub Pages

**URL:** https://jyknot.github.io/whistler-fortuneteller-app/

**Branch:** `main`

The live application is hosted through GitHub Pages.

Changes pushed to main are automatically deployed.

### Testing — Netlify

**URL:** https://whistler-oracle-testing.netlify.app/

**Branch:** `feature/oracle-selfie`

A separate environment for developing, previewing and testing the experience before deploying changes to production.

Changes pushed to the feature branch automatically trigger a new Netlify deployment.

Both environments use the same shared photo collection.

### Development workflow

1. Pull the latest changes before starting development.
2. Develop and test changes on the feature branch.
3. Commit and push changes to update the testing environment.
4. Test functionality and compatibility on mobile devices.
5. Merge into main once changes are ready for production.
6. Verify the GitHub Pages deployment.

Changes to the feature branch do not affect the production frontend.

The existing production URL must remain unchanged.