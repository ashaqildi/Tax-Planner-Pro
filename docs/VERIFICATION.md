# Verification record — 2026-10-29

## Latest checkpoint: live Supabase transfer and app connection

Replit was inspected read-only with verified TLS. All 52 column definitions matched the exported app schema; database/schema.sql was updated from a live schema-only dump to preserve physical order too. Supabase received all 11 clients, 10 income records and 224 payment records in a committed transaction, with every row checksum, ID and sequence state verified before commit. RLS and browser-role restrictions were applied without changing server business logic. The source was not modified.

Both pooler connections, npm run db:check and a local production Next server were verified against Supabase. All 11 client IDs and all 11 read-only tax summaries matched original snapshot/engine results. The suite now passes 455 tests, including two pg TLS parsing regression tests; full TypeScript and optimized build passed. The official CA is bundled into the function, Vercel pool lifecycle handling is enabled and the region is iad1. See DATABASE_MIGRATION.md, database-transfer-verification.json and live-api-verification.json.

Still pending: actual Vercel environment/deployment checks, full CRUD/browser/report acceptance, and analyzer browser backup transfer. The earlier checkpoints below are historical and their missing-source/database limitations are superseded by the results above. npm audit currently reports seven entries; the added Vercel package dependency chain also references the already documented Zod advisory. No forced breaking dependency upgrade was applied.

## Follow-up: dashboard tools heading in capitals, 2026-12-16

User requested that the dashboard tools heading appear in full capitals as "ALL TAX PLANNING TOOLS". Matching the dashboard's other all-caps labels (Total Clients, PTE Elections, Current Tax Year), the heading text stays "All Tax Planning Tools" in the source and the Tailwind `uppercase` class was added to its h3 in client/pages/Home.tsx, so it displays in capitals while assistive technology reads the words normally. Card order, links and routes are unchanged. tests/home-dashboard.test.ts now also checks that the heading carries the uppercase style; it fails against the previous heading and passes with this change. A local headless Chrome check confirmed the rendered heading text is "ALL TAX PLANNING TOOLS". Home.tsx's original fingerprint is retained and its documented current fingerprint was updated. Calculation engines, API handlers and the database schema did not change.

## Follow-up: Next.js security update, 2026-12-16

Next.js 16.4.3 is in the range of seven moderate npm advisories, all fixed after 16.4.4: GHSA-mfr8-8qww-v76h, GHSA-vc7v-qv4w-wrv8, GHSA-rhh4-g77r-r9qj and GHSA-vvgp-ww4w-46vf ('use cache' and Cache Components data leaks or poisoning), GHSA-7qx7-33qx-rqx2 (SVG check bypass in image optimization), GHSA-f3mh-rxg3-f5g2 (HttpOnly cookie exposure on the Edge runtime) and GHSA-pc58-hwjq-p385 (cross-client response injection in self-hosted apps). Next.js 16.4.3 also stops `next build` and `next dev` with SecurityFatalError, so CI and Vercel builds could not complete. The app does not use 'use cache', unstable_cache, cacheComponents or the Edge runtime. package.json and package-lock.json move next and its @next/* platform packages from 16.4.3 to 16.4.6 only; no other dependency, lockfile field or line ending changed, and npm audit no longer flags next. Tests, typecheck and a clean production build pass, and the dashboard, client directory, S Corp Calculator and Tax Savings Analyzer routes were rendered in a local browser without a database. Calculation engines, API handlers and the database schema did not change. Rollback: revert the squash commit.

## Follow-up: dashboard tools heading, 2026-11-11

User requested renaming the dashboard tools heading from "Tax Planning Tools" to "All Tax Planning Tools". Only the heading text in client/pages/Home.tsx changed; card order, links and routes are unchanged. tests/home-dashboard.test.ts renders the real dashboard without a database and checks the new heading, the absence of the old one and the three cards in order; it fails against the previous heading and passes with the new one. Home.tsx's original fingerprint is retained and its documented current fingerprint was updated for this authorized change. Calculation engines, API handlers and the database schema did not change.

## Follow-up: separate client directory

User requested moving All Clients from the dashboard bottom to the third Tax Planning Tools card and a separate /clients route. Implemented and verified dashboard card order, absence of the bottom directory, and navigation to the new client directory in the browser. Existing directory markup, creation and delete workflows were moved intact; no live CRUD check is claimed without a database. Current regression suite passes 453 checks (375 original calculation outputs plus 78 unchanged source modules); Home.tsx is now an explicitly authorized UI change rather than an unchanged-source assertion. Original fingerprints are retained. TypeScript and the optimized production build passed. Supabase connection and transfer instructions were added to DEPLOYMENT.md; no credentials or data transfer have been supplied or executed.

## Passed

- Current stable npm dist-tag queried directly: Next.js 16.4.3, pinned in package.json and package-lock.json.
- Dependency installation completed. Existing direct runtime dependency versions were pinned from the supplied pnpm lockfile. New Next/PostCSS integration dependencies use the npm lockfile.
- 454 automated checks: 375 frozen original-engine output comparisons and 79 byte-integrity checks of unchanged retained source modules. All passed, none skipped.
- Full TypeScript check passed.
- Optimized Next.js production build passed, including TypeScript, page generation and output tracing. Both catch-all UI and API routes are present.
- Production server started locally. Nine HTTP smoke checks returned 200: /, /s-corp-calculator, /tax-savings-analyzer, /tax-savings-analyzer/new, /clients/1, /api/healthz, /favicon.svg, /images/logo.png and /images/brand.png. Health returned {"status":"ok"}; API cache control is no-store. HTML success confirms route delivery, not successful database retrieval or complete client interaction.
- Browser dev preview rendered the original cosmetic gate, accepted the local test code, opened dashboard and S-Corp calculator, and rendered comparison results for synthetic $200,000 gross income / $80,000 salary. A viewport screenshot was saved outside the project as calculator-preview.jpg. Browser tooling recovered from its initial connection timeout.

## Still required

- Replit URL classification and real external connectivity check. No operational DATABASE_URL was supplied in the archives. No live customer database was contacted or changed.
- Live PostgreSQL CRUD, payment persistence, source/target row counts, concurrency behavior, schema drift and data transfer verification. An attempted isolated local PostgreSQL initialization was blocked by the Windows execution sandbox; no existing PostgreSQL service was modified.
- Visual comparison with the original running Replit app, mobile and full browser acceptance, analyzer backup restoration, all dialogs and report comparisons. S-Corp PDF export automation timed out waiting for the download; export success is unverified, not counted as a pass.
- GitHub push and Vercel deployment after local acceptance. Neither has been performed. Production authentication/protection must be verified before connecting real taxpayer data.
- Runtime validation on Vercel's configured Node 24.x. The available system runtime used for these tests was Node 22.20.0, supported by Next but below the project's intended Node 24 engine. Windows sandbox denied os.userInfo for tool processes; a temporary runner-only fallback in work/ was used for the test/build commands. That fallback is not shipped and does not change application code.

## Dependency audit

npm audit reported four entries: high zod, moderate postcss-selector-parser and its dependent @tailwindcss/typography, and low esbuild (dev tooling). These findings were not silently fixed through a breaking upgrade because exact compatibility was requested. The supplied zod 3.25.76 includes zod/v4 usage; npm's proposed major upgrade requires separate validation. Audit results change over time; rerun npm audit before deployment. Do not use npm audit fix --force without reviewing behavior and repeating parity checks.

## Interpretation

All three calculation engines, strategy definitions, business handlers and schema are unchanged. The tests establish strong source/output compatibility for the covered scenarios. They do not establish exhaustive 100% operational parity or tax-law correctness. Complete TESTING.md against a copied database and the original running app before final cutover.
