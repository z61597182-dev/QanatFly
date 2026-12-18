# QanatFly

This repository contains the published QanatFly web app, including bundled pages, flight search and account endpoints.

## Deploy on Cloudflare Workers

1. Create a D1 database named qanatfly and run schema.sql on the new database.
2. Deploy worker.mjs as a Worker named qanatfly.
3. Add a D1 binding named DB and select that database.
4. Enable the workers.dev public URL, then verify flight search, registration and sign-in.

This repository contains the schema only. Existing account records, credentials and sessions are excluded. Flights are sample results.
