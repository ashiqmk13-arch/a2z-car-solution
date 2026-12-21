# A2Z Car Solution — Complete Website Package

Everything is included in this folder with zero external image dependencies:
- `index.html` — Full storefront, cart/checkout, policies & terms, WhatsApp contact, unified login/signup, first-time Admin registration, Admin portal, and all 381 pre-seeded transactions.
- `images/` — All 7 local product & hero images (`hero.jpg`, `seat.jpg`, `led.jpg`, `stereo.jpg`, `cam.jpg`, `mats.jpg`, `cover.jpg`).
- `firestore.rules` — Ready-to-publish Firestore Security Rules (optional, for when you add Firebase keys).

## Quick Deploy
### Netlify Drop (easiest)
1. Unzip this file to a folder.
2. Open https://app.netlify.com/drop and drag the folder onto the page.

### GitHub Pages
1. Unzip this file and upload `index.html` and the `images/` folder to the root of your **Public** repository (`main` branch).
2. Go to **Settings -> Pages**, choose `main` (`/ (root)`), and click **Save**.

## Optional: Connect Live Firebase Auth & Firestore
Open `index.html`, find `const FIREBASE_CONFIG`, and replace the 4 placeholder values (`apiKey`, `authDomain`, `projectId`, `appId`) with your Firebase project config.
