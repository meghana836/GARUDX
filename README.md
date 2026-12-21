# GARUDX Technologies

Customer-facing app storefront and custom development enquiry site.

## Pages
- `index.html` — public storefront and product catalogue.
- `custom-build.html` — customer project enquiry page; submissions open WhatsApp for the customer to review and send.
- `admin.html` — catalogue workbench for preparing a new `store-config.js` file.
- `store-config.js` — public product catalogue and WhatsApp contact number.

## Update products
1. Open the Store Manager page on the deployed site.
2. Add, edit or delete products.
3. Select **Download store-config.js**.
4. Replace the repository's `store-config.js` with the downloaded file and commit it to `main`.
5. Wait for GitHub Pages to publish the change.

## Hosting and security limitations
This project is hosted as a static GitHub Pages site. GitHub Pages does not provide a private server, database, secure owner login, private enquiry inbox, order database, payment processing, or paid-download access control. The Store Manager is deliberately labelled as a non-private browser-side workbench; it does not pretend to authenticate an owner. Do not put passwords, private customer details, payment data, or API secrets in this repository.

Custom project enquiries are sent to WhatsApp only after the customer chooses to submit and review the message. They are not stored in a database.

For secure admin authentication, persistent product management, enquiry/order records, and online payments, add a backend service or serverless functions with access policies. Do not store service-role keys or GitHub tokens in browser JavaScript.

## GitHub Pages
In repository Settings → Pages, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save. GitHub Pages URL: https://meghana836.github.io/GARUDX/
