# ReservHotel PMS — free Firebase hardening plan

This branch is intentionally separate from the live GitHub Pages branch. No production code or Firebase rules have been published.

## Constraint: free-only backend

The project will use Firebase Authentication + Realtime Database Security Rules + GitHub Pages. No Cloud Functions, Cloud Run, paid server, or trusted server-side secret is assumed.

## What can be secured with free client + Realtime Database rules

- Require Firebase Authentication for all staff/private hotel data.
- Enforce tenant isolation at `/hotels/{hotelId}` using the authenticated user's email-to-hotel membership record.
- Deny public reads of guest requests and support tickets.
- Permit anonymous guest creation only at narrowly scoped request/ticket nodes, with strict field/type/length validation and create-only semantics.
- Make public booking display data a separate, intentionally public projection containing only room display fields and anonymized occupied date ranges.
- Keep Wi-Fi passwords and all guest/staff private fields out of publicly readable nodes.
- Remove broad parent grants: a parent `.read` or `.write` grant cannot be revoked by a more restrictive child rule.

## What cannot be made truly secure in a browser-only design

- A client-side CEO/master PIN, hash, hidden JavaScript variable, or localStorage flag is not a security boundary.
- A public static frontend cannot safely hold a Firebase Admin credential, Telegram bot token, or other server secret.
- Without a trusted server, privileged global operations such as creating arbitrary tenants, changing the CEO account, granting privileged roles, and sending Telegram messages with a secret token cannot be securely authorized. These operations must be disabled or redesigned to use only narrowly scoped Firebase rules.
- Firebase Rules can enforce data-path authorization and validation; they cannot verify business logic that is not represented in the database state (for example, real room availability across concurrent requests) without a trusted transaction/compute design.

## Safe implementation order

1. Back up the live Realtime Database data and export the currently published rules.
2. Update the frontend so it no longer reads or writes the entire `/saas_registry` tree. Load only the signed-in user's membership and the active tenant's data; CEO-only registry views need a separate design.
3. Split public hotel display data from private settings. The public object must not include `wifiPass`.
4. Change guest QR support so a guest can create a ticket and read only their own ticket using an unguessable ticket ID; hotel staff can read tickets only within their tenant. Never expose the whole support collection to anonymous users.
5. Replace the rules in the Emulator and test anonymous, staff, cross-tenant, owner, admin, and CEO cases.
6. Publish rules only after the app is confirmed compatible. Deploy app changes on a review branch first and open a pull request; do not push to `main` automatically.

## Current verified compatibility blockers

- The current frontend calls `GET /saas_registry.json` and expects hotels, emailMap and CEO configuration in one response.
- The current frontend patches the broad `/public_booking/{hotelId}` object, including `info.wifiPass`.
- Guest support creates tickets anonymously and later reads them by saved ticket IDs; changing read rules requires verifying that exact read flow.
- Staff support handlers update replies/status and delete tickets; rules must distinguish staff updates from guest create-only writes.

These dependencies must be refactored before strict rules can be safely published.
