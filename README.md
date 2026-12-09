# V8 — UPI and Cash on Delivery only

In /admin → Payment settings, enable Direct UPI, enter your real merchant UPI ID and registered payee name, and save. Customers choose Direct UPI at checkout, then My Orders → Scan & pay / Submit reference. The QR is generated locally with the exact order total; mobile customers may use the UPI app link. Customers submit a 12-digit UPI reference. Admin must check actual bank credit, recipient, amount and reference before clicking Verify bank credit. No automatic verification, refund, reference correction or direct-UPI cancellation workflow is provided; reconcile these cases manually before launch. Direct UPI pending orders reserve stock. Use a merchant UPI account approved for your business. No real payment has been tested.

# Guru Auto Spare Parts
A runnable full-stack e-commerce starter for Indian motorcycle and scooter spare parts. Node.js 22.13+ (built-in HTTP server and SQLite), HTML/CSS/JavaScript. No third-party packages required.

## Start on Windows
1. Install Node.js 22 LTS or newer from https://nodejs.org/.
2. Extract this ZIP, open the extracted folder in VS Code, and open Terminal.
3. Run `npm start`.
4. Open http://localhost:3000.
5. The first startup prints a randomly generated admin password and the admin email `admin@guru.local`. Save the password securely. Sign in at http://localhost:3000/admin.

To choose your own admin password before first startup in PowerShell:
```powershell
$env:ADMIN_EMAIL = 'admin@example.com'
$env:ADMIN_PASSWORD = 'ChooseYourOwnStrongPassword!'
npm start
```
These only apply when the database has no admin. Data is persisted in `data/store.db`. Do not delete this file to reset a real shop. `PORT`, `DB_PATH` and `SECURE_COOKIE=1` are optional environment variables. For production use HTTPS and secure cookies.

## Test
Run `npm test` for isolated API integration tests. The test database is temporary and does not affect shop data.

## Working features
- Customer registration/login/logout, hashed passwords, server-side session cookies, admin role checks.
- Search, brand/model/category filters, price sorting, product details, persistent browser cart, wishlist, verified-purchase reviews.
- COD checkout with Indian PIN and phone format validation, server-side pricing and inventory checks, transaction-based stock updates, flat ₹79 shipping below ₹999.
- Customer order history, status/tracking reference, cancellation, return request, print receipt.
- Admin inventory/product create/edit/deactivate, image URL, customer list, sales summary, low-stock count, order fulfillment and tracking updates.
- SQLite persistence; sample catalogue with illustrative SVGs. Product fitment, prices, tax treatment and stock are samples only.

## Before public launch
This is not a production-certified or hosted service. Add a real verified catalogue, product photos, OEM fitment and SKU mapping, business contact details, legal/returns/privacy pages, tax/GST configuration, proper tax invoices, payment reconciliation and refund procedures, shipping provider APIs and serviceability, email/SMS notifications, password recovery and verification, rate limiting, security review, backup/restore procedures, observability, load and browser testing. The current tracking is manual and COD refunds are manually handled. Do not automatically restock damaged returned goods; inspect them before confirming Returned. The current implementation assumes returned goods can be restocked. Use persistent storage and a single server process; migrate to PostgreSQL for scaled multi-instance deployment. No real payment or courier API is enabled.

## Version 2: OTP and homepage
- Full-bleed homepage banner, Newly Arrived (most recently added product IDs), Popular Products (units ordered, excluding cancelled and returned orders; featured fallback before sales), searchable catalogue.
- Customers can create an account and sign in with an Indian mobile number or email. These are separate identities; linking them is not implemented. Existing email customers can sign in with email OTP. Admins retain password login.
- Local mode: `npm start`, open http://localhost:3000, select signup or sign-in, request OTP and read the six digits from the terminal. No real SMS/email is sent. Codes expire in five minutes, are single use, limited to five verification attempts, and resend is limited to once per minute and five per hour per contact. IP requests are also limited. Restarting invalidates pending codes unless a stable OTP_SECRET is supplied.
- Production: set NODE_ENV=production, SECURE_COOKIE=1, OTP_DELIVERY=webhook, OTP_SECRET (a long random secret), OTP_WEBHOOK_URL (HTTPS), OTP_WEBHOOK_TOKEN. The webhook must be implemented or configured by your business to accept POST JSON `{channel,contact,code,expiresIn}` with a bearer token and actually send the message via an SMS/email provider. Return HTTP 2xx on success. No provider account or live delivery is included. In production OTP requests fail closed without configuration; unverified password registration is disabled, and customer password login is disabled. Local legacy password endpoints remain for backward compatibility/testing. Never deploy local mode publicly. Indian SMS may require DLT registration and approved templates. Use HTTPS, replace admin credentials, and conduct security review before launch.
- Upgrade: stop the old server, back up `data/store.db` (and any WAL files), extract this version into a new directory and copy the backed-up database into its `data/` directory. Schema changes are applied on startup. Do not overwrite an existing database.
- Test: `npm test` verifies existing commerce workflows and OTP API signup/signin, wrong code, replay and cooldown. Browser visual testing and actual provider delivery have not been performed.

## Administrator access
Run `npm run reset-admin` if you need a new administrator password. Open `/admin` directly.

## Version 4: private-entry administration
The storefront contains no administrator login or dashboard link. Open `/admin` directly (locally http://localhost:3000/admin; after configuring the domain and HTTPS, https://guruautospareparts.com/admin). Admin logout stays in the admin portal. Customer OTP login remains on the storefront. Admin API authorization remains enforced. Hiding links is not itself a security control.

## Version 6 — Shipment dispatch and tracking
Admin: open `/admin`, confirm and pack the order, then select Shipped and enter courier and AWB. Optionally enter a courier HTTPS tracking link and expected delivery date. Save; later select Out for delivery and Delivered. Customers open My orders and Refresh tracking to see the staff-managed timeline and courier link. No live courier API or automatic dispatch booking is configured. Existing databases are migrated on startup; old events are not fabricated. Back up data/store.db before upgrading. Dates in history are UTC. Only direct UPI and COD are offered for new orders. Historical gateway orders are preserved; reconcile any outstanding legacy payments externally before upgrading. No gateway credentials are needed.
