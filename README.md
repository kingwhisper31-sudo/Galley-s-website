# Galley's Lounge & Bar — Website

A responsive, single-page website concept for Galley's Lounge & Bar, Sasa, Ibadan.

## Deploy on Vercel (your GitHub workflow)
1. Download and unzip this project.
2. Create a new GitHub repository.
3. Upload the **contents** of this folder (index.html, styles.css, app.js, assets/) to the repository root.
4. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
5. Framework preset: **Other**. Build command: leave empty. Output directory: `.` (the repository root).

## Required before public launch
- Open `app.js` and replace `CONFIG.whatsappNumber` with Galley's real WhatsApp number, digits only, including country code (e.g. `2348012345678`).
- Replace the demo photos with Galley's own venue, food, drinks, events and rooms photos/videos.
- Confirm menu items/prices, event names/dates, room details and reservation policies.
- Test the booking form on a phone after setting the WhatsApp number.

## Notes
- The 3D ship/ocean hero is generated in Three.js in the browser.
- Scroll reveal effects and responsive navigation are included.
- External photos currently load from Unsplash and Google Fonts load from Google Fonts; internet access is needed for those remote assets.
- The 3D scene and motion respect reduced-motion preferences where applicable.
- This is a front-end website. It does not yet include a database-backed admin dashboard or payment processing.
