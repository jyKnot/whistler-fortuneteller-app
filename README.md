# Magic in the Mountains — The Oracle

A browser-based fortune teller for the *Magic in the Mountains* holiday party. Guests scan a QR code, interact with the oracle, and receive a personalized fortune through a magical crystal ball experience.

**Production:** https://jyknot.github.io/whistler-fortuneteller-app/

**Testing:** https://whistler-oracle-testing.netlify.app/

**Development branch:** feature/oracle-selfie

## How it plays

1. **Introduction:** The oracle greets guests through animated dialogue, with randomized observations that give the oracle a warm, mysterious and playful personality.
2. **The reflection:** Guests are invited to take a selfie, choose an existing photo or continue without a photo.
3. **The crystal ball:** If a photo is provided, the guest's reflection magically appears inside the crystal ball. A comet lands on the mountain peak, inviting the guest to touch the orb.
4. **The reading:** A wand animation appears, followed by a randomized oracle reaction. Celestial particles gather around the signature North Star.
5. **The fortune:** An engraved gold frame reveals a single fortune, accompanied by celestial detailing.
6. **The farewell:** "Until our paths cross again…" gently appears, followed by the Magic in the Mountains wordmark and the option to seek another fortune.

The pacing is deliberate, balancing the cinematic experience with the time needed to comfortably read the fortune.

On subsequent readings, the oracle greets guests with different dialogue.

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

## The Oracle's Reflection

An optional selfie experience that allows guests to see their reflection magically appear inside the crystal ball before receiving their fortune.

### Implemented

- Front-facing camera integration.
- Option to choose an existing photo.
- Option to continue without a photo.
- Photo preview, approval and retake functionality.
- Portrait-oriented photo preview.
- Natural image proportions within the crystal ball.
- Soft image blending and atmospheric lighting.
- Integrated oracle dialogue and animated transitions.
- Local-only photo processing.

### To be developed

- A way to securely collect and store guest images for a themed photo album on TWIT following the holiday party.
- Guest consent for photo collection and inclusion in the internal album.
- Mobile camera and browser compatibility testing.

The approach to image storage is open for discussion. Currently, images are processed locally in the browser and are not uploaded or permanently stored.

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
- The decks are saved in the phone's localStorage and are never shared between devices.
- All fortunes are positive, evergreen and appropriate for a workplace holiday celebration.
- Only the main fortune is displayed. The secondary line of advice remains in the data but is no longer shown.

To add or edit a fortune, change the `fortunes` array. Each entry contains a `category`, `text` and `second` field.

Add `"rare": true` to make it a Golden prophecy.

## QR codes

All guests access the Oracle using the same QR code and URL:

https://jyknot.github.io/whistler-fortuneteller-app/

The production URL must remain unchanged to maintain compatibility with the printed event stickers.

## Technical notes

- **One file:** Everything is in `index.html`, including HTML, CSS, JavaScript and images embedded as base64. There is no build step and nothing to install.
- **Mobile-first:** Designed primarily for guests accessing the app on their phones.
- **Fonts:** EB Garamond, Cinzel, Cinzel Decorative and Allura, all from Google Fonts.
- **Accessibility:** With Reduce Motion turned on, animations are skipped or reduced and the reading wait is removed.
- **Camera:** Camera access requires guest permission and a compatible browser running in a secure context, such as HTTPS or localhost.

## Privacy

- Participation in the selfie experience is entirely optional.
- Guests can receive a fortune without providing a photo.
- Images are currently processed locally in the browser.
- No guest photos are uploaded or permanently stored.
- The application does not use analytics.
- Fortune deck data is stored locally in the guest's browser.
- Fonts are loaded externally from Google Fonts.

The privacy information will need to be updated if centralized photo storage is introduced.

## Running it locally

Open `index.html` in a browser, or serve the folder using:

    npx serve .

Camera functionality should be tested using localhost or an HTTPS-enabled environment.

For mobile testing, use the Netlify testing URL.

## Development and deployment

The application has two separate environments.

### Production — GitHub Pages

**URL:** https://jyknot.github.io/whistler-fortuneteller-app/

**Branch:** main

This is the live application accessed through the printed event QR codes.

Changes pushed to main are automatically deployed to GitHub Pages.

### Testing — Netlify

**URL:** https://whistler-oracle-testing.netlify.app/

**Branch:** feature/oracle-selfie

This environment is used to develop and test the experimental selfie functionality, including mobile camera access and browser compatibility.

Changes pushed to the feature branch automatically trigger a new deployment to Netlify. Once the deployment is successful, the updated application is available at the testing URL.

The testing environment is configured for public access without requiring a login.

### Development workflow

- Pull the latest changes before starting development.
- Develop and test new functionality on the feature branch.
- Commit and push changes to update the testing environment.
- Test functionality and compatibility on mobile devices.
- Merge into main once the functionality is ready for production.

Changes to the feature branch do not affect the production application.

The existing production URL and printed QR codes must remain unchanged.