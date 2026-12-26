BITEZY — responsive installable app prototype

Included:
- Mobile-first restaurant discovery for Bengaluru, initially showing Electronic City.
- Search, category filters, sample restaurant pages, menu item add buttons, cart quantities and address form.
- UPI QR image copied from the user's VYRO-website ZIP (assets/vyro-upi-qr.jpeg).
- PWA manifest and service worker for browser installation.

IMPORTANT LIMITATIONS:
- This is a front-end prototype, not a production food-delivery service.
- Menu items/prices are illustrative placeholders, not complete or live official menus.
- The app does not send orders to Domino's, Pizza Hut, KFC or any other restaurant.
- It does not verify UPI payments. The QR is shown as a prototype asset only; payment collection, account ownership, business/legal compliance and restaurant agreements must be handled by a parent/guardian and authorised partners before any real launch.
- No customer data is sent to a server; the demo order summary stays in the browser.

RUN:
1. Extract the ZIP.
2. Serve this folder with any static web host (Netlify works) or local web server.
3. Open index.html. For PWA install/offline support, use HTTPS hosting.

ANDROID / IOS:
This is an installable web app prototype. A native Android/iOS release requires a Flutter/Capacitor wrapper, platform SDKs, testing and store developer setup. iOS app builds require macOS and Xcode.
