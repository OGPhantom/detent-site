# detent-site

Public pages for the iOS app Detent: the landing page, a features page, the
privacy policy and the support page. Served by GitHub Pages from the `main`
branch root.

- `index.html` — landing page
- `features.html` — every feature on the real app screens
- `assets/` — styles and scripts shared by the two pages above (live phones,
  step-by-step scrolling, feature demos)
- `img/` — app screens, the icon and the link preview image (`share.png`, the same picture as the LinkedIn cover)
- `privacy.html` — privacy policy (App Store Connect › App Privacy › Privacy Policy URL)
- `support.html` — support page (App Store Connect › version › Support URL)
- `style.css` — styles for the privacy and support pages

Since 2026-11-24 both main pages show Apple's "Pre-order on the App Store"
badge, untouched, on a bone plate with the date ("Out 1 December"); the whole
plate links to the App Store page. Keep 13 px (a quarter of the badge's
height) clear round the badge. From 2026-12-01, release day, `assets/detent.js`
swaps it by the visitor's own date for the "Download on the App Store" badge
(`img/download-badge.svg`, same link) and "Out now". Once the release is
past, the swap can become plain markup.

The app's code lives in a separate, private, local-only repository. Keep the
privacy policy true to what the app does: if Detent ever starts collecting
data, change this page before the app ships it.
