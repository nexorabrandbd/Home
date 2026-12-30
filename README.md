# Nexora Brand Bangladesh

A GitHub Pages storefront with Firebase Authentication + Firestore and direct Cloudinary image uploads.

## Included
- Brand storefront homepage: **Nexora Brand Bangladesh**
- Dynamic category sections (Clothing, Shoes, Books, and any categories created later by Admin)
- Product catalogue with price, description, badge, image, and customer order form
- Admin workspace: order overview/status management, product/category management, payment methods, banners/ads, customer profile management, and site settings
- Direct image upload through Cloudinary; no image URL paste required
- Browser favicon included (`favicon.svg`)

## Firebase
The project uses the Firebase project configured in `firebase-config.js` (`nexora-61412`). Enable Email/Password Authentication and create Firestore Database. Publish the supplied `firestore.rules`.

### First Admin
1. Create/sign in with the Admin account using the existing Nexora admin registration flow.
2. In Firestore, open `users/{AUTH_UID}` and set `role` to the string `admin` (or create that profile document with the same UID and role). This existing app uses the `users` profile role for admin routing.
3. Ensure the Admin account can read/write the collections covered by the rules. Never set a customer account's role to admin.

## Cloudinary
`firebase-config.js` currently contains cloud name `ayak4bfh` and upload preset `nexora_unsigned`. Confirm the preset exists and is set to **Unsigned** in Cloudinary. Admin product, ad and logo image uploads use this preset.

## GitHub Pages
Upload the contents of this folder to the repository root, commit, then enable GitHub Pages from the repository's Pages settings. Use HTTPS. If the site is already published, replace the existing files and hard refresh the browser.

## Data collections
- `users`
- `orders`
- `categories`
- `products`
- `paymentMethods`
- `ads`
- `settings/public`

## Important
- Product and package orders are requests stored in Firestore. Payment collection/verification and delivery fulfilment remain manual unless a trusted payment gateway/backend is integrated.
- User deletion in this browser-only Admin workspace deletes the Firestore profile, not the Firebase Authentication identity. Deleting Auth identities requires a trusted Admin SDK backend.
- Admin access is based on `users/{uid}.role == "admin"`; do not expose admin credentials or give this role to customers.


## Homepage structure update

## Nexora Brand Bangladesh
This build is the brand storefront only. Surprise/package sections, package ordering, and related admin navigation have been removed. Store categories, products, product orders, payments, ads, users, and settings remain.
