# LoveTravel — Travel application and integration demo

**Engineering demo** — Standalone travel catalog, consultation and operational interfaces, adapted from the MAX TOUR v28 implementation. This repository has dedicated LoveTravel infrastructure and configuration.

[Open public demo](https://lovetravel.viiversion.com/) · [Source provenance](SOURCE_PROVENANCE.md) · [Security reporting](https://github.com/mirozdanie6v/viiversion/blob/main/SECURITY.md)

## Architecture

<img src="https://raw.githubusercontent.com/mirozdanie6v/viiversion/main/docs/assets/architecture/LoveTravel-.png?v=20261130.2" width="552" alt="LoveTravel- system overview">

[Editable Mermaid source](https://github.com/mirozdanie6v/viiversion/blob/main/docs/assets/architecture/LoveTravel-.mmd)

The deployment also declares Durable Object bindings; inspect `wrangler.jsonc` for the complete runtime configuration. Source packaging and inherited UI provenance are documented in `SOURCE_PROVENANCE.md` and `build.mjs`.

## Run and verify

Use Node.js 22 and npm. No live provider credentials are needed for the deterministic tests.

```bash
npm ci
npm test
npm run build
```

The build validates tour-media inputs and reconstructs packaged sources. Browser checks are available through `npm run test:client-v2:e2e`; install the matching Playwright browsers first. Cloud deployment requires authorized bindings and secrets and is a separate operation.

## Integration and demo boundaries

- `CLIENT_BOOKING_ENABLED=false` in the checked-in deployment configuration: do not present this as an operational reservation or payment system.
- `PUBLIC_ADMIN_DEMO=true` is a presentation mode. Do not enter real customer records into public administrative demonstrations. Review [admin setup](ADMIN_SETUP.md) before any operational deployment.
- AI and Bókun integration endpoints require their configured service and provider credentials. A documented endpoint is not proof that the live integration is enabled.
- Media is served from the dedicated R2 binding; see [tour media notes](TOUR_MEDIA_R2.md).
- Live money movement, customer-data rights, production authorization and integration readiness require separate verification.

## Quality evidence

[CI workflow](https://github.com/mirozdanie6v/LoveTravel-/actions/workflows/ci.yml) · [Workflow history](https://github.com/mirozdanie6v/LoveTravel-/actions)

Public visibility does not grant a reuse license. Confirm source, brand and media permissions with the rights holder.


<!-- viiversion-case-library -->
## Portfolio case

[Product purpose, user journey and engineering evidence](https://github.com/mirozdanie6v/viiversion/blob/main/docs/cases/lovetravel.md) · [All VIIVERSION cases](https://github.com/mirozdanie6v/viiversion/blob/main/docs/cases/README.md)
