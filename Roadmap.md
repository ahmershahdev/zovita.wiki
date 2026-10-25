# Roadmap

## Shipped in v1.0.0

- Two-step sign-in (TOTP or e-mailed codes) and staff roles (owner, pharmacist, support)
- E-mail automation: sign-in codes, passwordless sign-in, confirmation, sign-in alerts, order and refund e-mails
- Card payments with signed webhooks, automatic expiry and refunds
- Refill reminders and drug-interaction warnings
- Inertia SSR, Redis-ready rate limits and bans, ClamAV scanning
- A/B variants that survive sign-in

## Ideas

- JazzCash / Easypaisa wallets, Apple / Google Pay
- Passkeys (WebAuthn) and "trusted for 30 days" devices
- Live order tracking; SMS/WhatsApp order and refill updates
- Pharmacist chat handoff; dosage calculators for children
- Reviews and Q&A with verified-purchase badges; back-in-stock alerts
- Installable PWA with offline bag and push notifications
- Admin CSV export, bulk stock and price edits, audit-trail viewer
- Field-level encryption for phone and address; prescription retention job
- CSP reporting, Subresource Integrity, `composer audit` / `npm audit` / gitleaks in CI
- Active-ingredient landing pages, `Drug` schema, image sitemap, `/ur/...` URLs, Lighthouse CI budget
