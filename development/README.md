# Development Folder

The live, runnable DTOS application is placed at the **repository root** so that `npm run dev`, `npm run build`, `npm run lint`, and the preview server work directly without extra path configuration:

- `package.json`, `tsconfig.json`, `vite.config.ts`, `index.html`, `metadata.json`, `.env.example` — project configuration and entry files
- `server.ts` & `server/` — Express API, authentication, Google Sign-In verification, multi-tenant store, decimal billing math, timezone-aware subscription monitor, Super Admin v2 routes (`platformV2.ts`), and real-time SSE hub
- `src/` — React + TypeScript frontend (`components/`, `data/`, `views/`, `lib/`, `assets/`)
- `tests/` — automated unit, lifecycle, and API security tests (`npx tsx --test tests/dtos.test.ts tests/subscription.test.ts tests/superadmin_v2.test.ts firestore.rules.test.ts` — 32/32 passing)

Use this `development/` folder for development notes, sprint logs, or technical scratch documentation without splitting config files away from `src/` and `server/`.
