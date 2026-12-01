# WiFiPass API prototype

Node/Express API starter. Install with `npm install`, copy `.env.example` to `.env`, then `npm start`. Deploy from this folder as a Render web service (root directory `WiFiPass/api`).

Endpoints:
- `GET /health` service + database health
- `GET /api/v1/hotspots` active hotspots from database or explicitly labeled demo data
- `GET /api/v1/plans` illustrative pricing only
- `GET /api/v1/status` integration stage

This scaffold is not yet an access gateway or payment system. No hotspot is live and no payment/access should be represented as functional. Next work: user authentication, provider onboarding, signed/idempotent M-Pesa callback processing, and router/RADIUS integration with a participating provider.

Database schema in `schema.sql`. Apply to a dedicated PostgreSQL database after review. Use environment variables for secrets; never commit production secrets.
