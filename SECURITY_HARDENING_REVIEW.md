# ReservHotel PMS — Security hardening review

Status: review branch only. This document records verified risks in the current `index.html` and the Firebase Realtime Database rules supplied by the project owner. It is not a claim that the application is production-secure.

## Verified frontend/database coupling

- `loadSaasRegistry()` reads the whole `/saas_registry` node.
- `pushSaasRegistry()` writes a patch at `/saas_registry.json`, including tenant registry, email map, CEO settings, broadcast and global Telegram bot configuration.
- The online booking sync writes a multi-field object to `/public_booking/{hotelId}`.
- Public booking reads `info`, `rooms` and `busy` without Firebase Authentication.
- Guest support QR tickets are written by the public guest portal; hotel staff read the support collection.
- The public booking info currently includes `wifiPass`; this is exposed by the public read rule.
- CEO/tenant role and PIN-related state is present in browser JavaScript. Client-side checks must not be treated as authorization.

## Risks in the supplied Realtime Database rules

1. `/saas_registry/.read: auth != null` grants every authenticated user access to the entire registry; descendant rules cannot revoke this parent grant.
2. `/public_booking/{hotelId}/support/{ticketId}/.read: true` exposes all support tickets publicly.
3. `/saas_registry/updatedAt/.write: auth != null` lets any signed-in account modify the registry stamp.
4. `/public_booking/{hotelId}/.write` grants broad tenant-level writes to the public booking subtree.
5. Tenant self-registration and email-map role assignment require stronger validation and careful atomicity.
6. Public request validation does not fully validate date order, field types, room eligibility, or allowed status transitions.
7. Public support validation should check types and lengths for every optional field, and only allow create-only guest submissions.

## Safe remediation sequence

1. Keep production Firebase rules and the `main` branch unchanged while reviewing.
2. Refactor the browser app to stop depending on a whole-registry read/write. Move privileged SaaS operations (CEO, tenant creation, role assignment, global bot secrets) behind a trusted server such as Cloud Functions with verified Firebase ID tokens and server-side authorization.
3. Separate public booking display data from private hotel settings. Never publish Wi-Fi passwords, guest contact details, or staff-only fields under a publicly readable node.
4. Keep guest support ticket creation public only with strict validation; allow reads only to authorized hotel staff and the CEO.
5. Add Firebase Emulator tests for anonymous guest submissions, cross-tenant reads/writes, staff roles, owner/admin role changes, and CEO-only operations.
6. Only after the app and rules pass those tests should a reviewed pull request be merged and production rules be published.

## Important

Do not deploy a restrictive ruleset before the frontend migration is complete: current frontend operations rely on broad registry access and broad public-booking writes. Tightening the rules alone can break login, tenant management, online booking updates, or support handling.
