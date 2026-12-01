# WiFiPass — Portable Wi-Fi Roaming Platform

## Product
WiFiPass lets users purchase access once and roam across participating Wi-Fi hotspot providers. It is not a universal Wi-Fi unlocker: hotspot operators must provision access through supported routers/captive portals or an authentication backend.

## MVP
- Account registration/login (phone/email; OAuth later)
- Discover participating hotspot locations on a map/list
- Plans: time-based or data-based; prices configurable by operator
- Purchase and wallet/pass balance; M-Pesa integration planned (payment provider integration required)
- Captive portal: enter/scan WiFiPass token, backend verifies account/pass and provisions session
- Session monitoring: time/data usage, disconnect, usage history
- Hotspot operator portal: onboarding, router configuration, pricing, users, revenue/usage analytics
- Admin portal: operator approval, plans, payments, fraud controls, support
- Router integrations: MikroTik Hotspot/RADIUS first, then compatible captive portals and RADIUS vendors

## Proposed architecture
- Mobile-first web app/PWA initially; native Android/iOS wrappers after validation
- Frontend: React + TypeScript
- API: Node.js/Express
- Auth: secure session/JWT rotation, rate limiting, password hashing
- Data: PostgreSQL
- Network auth: RADIUS + operator integration; MikroTik API/RADIUS support
- Payments: M-Pesa Daraja integration; payment webhooks idempotent and verified
- Maps: provider abstraction (OpenStreetMap)
- Deploy: Render services, managed Postgres; secrets in environment variables

## Access flow
1. User buys a plan; payment is confirmed server-side by verified callback.
2. Backend creates an entitlement/pass with expiry and remaining quota.
3. At a participating hotspot, captive portal redirects to WiFiPass login/activation.
4. Backend checks entitlement and operator/network identity.
5. Backend issues a session authorization to the hotspot controller (RADIUS or supported router API).
6. Usage accounting updates pass limits; session is terminated when exhausted/expired.

## Security & abuse controls
- Never store Wi-Fi router passwords in the client app.
- Payment confirmation must be server-side, verified, and idempotent.
- Encrypt operator credentials; isolate tenants/operators.
- Rate limit login, portal activation, and voucher redemption.
- Audit logs, session limits, abuse detection, privacy-conscious usage records.
- Only grant access on participating networks; do not bypass third-party Wi-Fi security.

## MVP milestones
1. Build UI/API scaffold and database schema.
2. Auth, plan catalogue, pass/entitlement logic.
3. Operator onboarding and hotspot registration.
4. Captive-portal token and MikroTik/RADIUS integration in test environment.
5. M-Pesa sandbox payments and webhook verification.
6. Usage accounting, expiry/disconnect enforcement.
7. QA, security review, deployment and app store packaging.

## MVP launch requirements
Real router integration, credentials, payment sandbox/live credentials, legal/privacy terms, test hotspot, and security review are required before public launch.
