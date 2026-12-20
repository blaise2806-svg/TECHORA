# TECHORA digital bookstore — starter prototype

## Open the website
1. Download and extract this ZIP file.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Click **Admin** to add books.
4. Add a title, category, USD price, description, PDF/EPUB file and optional cover image.
5. Your books will appear in the public catalogue on this browser.

## Important: prototype versus live store
This is a working front-end prototype. It uses the browser's IndexedDB storage, so uploaded files remain on the same browser/device. They are **not uploaded to an online server** and customers on other devices cannot see them. The Admin button is not protected by a real login. Checkout is a demonstration and does not collect money.

Before launching publicly, connect:
- A secure backend and cloud file storage for book uploads.
- Admin authentication and role-based access.
- A payment provider available for your business location and currency.
- Verified payment webhooks and protected, time-limited download links.
- Order records, customer accounts, email delivery and backups.

Do not upload confidential or commercially sensitive books to this prototype and do not accept real payments until those services are implemented.

## Publish a preview on GitHub Pages
Upload `index.html`, `styles.css`, `app.js`, `README.md` to the root of your repository. GitHub Pages can host this visual prototype, but it cannot provide the secure backend described above.
