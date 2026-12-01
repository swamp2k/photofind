# AGENTS.md — PhotoFind Lite

Single source of truth for AI agents and contributors working in this repository.

## 1. Product direction & scope

PhotoFind Lite is a centrally hosted, browser-native photo finder and curator. The application is served statically from Cloudflare Pages, while photo files, indexing, analysis, and review decisions remain local in the user's browser against folders the user explicitly selects.

Core principles:

- Never upload original photos to scan, browse, analyse, score, cluster faces, group events, or curate.
- Keep the working index, review decisions, derived metadata, face observations/embeddings, people labels, event overrides, and analysis local in the browser.
- Treat source media as irreplaceable and read-only during indexing and analysis.
- Merge Google Takeout JSON/XMP sidecars logically in the local index; never rewrite originals.
- Keep technical quality separate from emotional or historical importance. A blurry but unique family photo must not be discarded because it loses a technical comparison.
- Face clusters, product-photo suggestions, and events are assistive and reversible; never use them for automatic destructive rejection or deletion.
- Keep the hosted app useful without accounts, login, a backend database, or a home server.
- Keep the primary UI a calm, photo-first family curator rather than an operations console (see `docs/visual-design.md`).

### Non-goals unless explicitly requested

Do not introduce opportunistically:

- server-side photo uploads, photo storage, or mandatory accounts/login;
- Cloudflare D1, R2, KV, or stateful backend databases;
- new Workers, Pages Functions, or other backends (only `functions/api/holidays.js` and `functions/api/hf-models/[[path]].js` are accepted; adding another requires an explicit task);
- automatic destructive rejection/deletion;
- demographic, emotion, attractiveness, or automatic real-world identity inference;
- multiuser/shared review or sync architecture before explicitly scoped;
- Electron, Node filesystem APIs, or Docker dependencies in the browser runtime;
- generative AI as a prerequisite for basic sorting, or unrequested roadmap features.

## 2. Active architecture & repository layout

```text
Cloudflare Pages (static dist/ + stateless /api/* Pages Functions)
  ├── Static React 18 / TypeScript / Vite app (src/renderer/)
  ├── Bundled local assets: dist/models/ (Human) & dist/onnx-wasm/ (ORT WASM)
  └── Stateless Pages Functions (functions/api/holidays.js, functions/api/hf-models/[[path]].js)
            |
            v
Desktop browser (capability-based: showDirectoryPicker or webkitdirectory fallback)
  ├── IndexedDB: `photofind-lite` (v4) & `photofind-thumbnails` (v1)
  ├── localStorage: batch queue (`photofind-batch-jobs`) & review settings
  ├── Web Workers: `quality.worker.ts`, `similarity.worker.ts`
  └── Opt-in local ML: `@vladmandic/human` (People) & `@huggingface/transformers` (Product photos)
            |
            v
Local user-selected photo folders (read-only)
```

Key active files and directories:

- `src/renderer/src/lite/` — Active browser-native application (`LiteApp.tsx`, `libraryDb.ts`, `thumbnailDb.ts`, `scanner.ts`, `fileAccess.ts`, `peopleAnalysis.ts`, `productPhotoAnalysis.ts`, `qualityAnalysis.ts`, `similarityAnalysis.ts`, `exporter.ts`, workers, and `*.test.ts`).
- `src/renderer/src/App.tsx`, `src/renderer/src/main.tsx`, `src/renderer/src/*.css`, `src/renderer/src/theme.css` — Root entry, providers, and semantic theme/layout styles.
- `src/renderer/public/_headers` — Cloudflare Pages CSP (`script-src 'self' 'wasm-unsafe-eval'`, `worker-src 'self' blob:`, `connect-src 'self' https://tile.openstreetmap.org`, `img-src 'self' blob: data: https://tile.openstreetmap.org`) and `Document-Isolation-Policy: isolate-and-credentialless`.
- `functions/api/` — Two stateless Cloudflare Pages Functions:
  - `holidays.js` — Same-origin `/api/holidays` proxy to `date.nager.at` (avoids browser CORS issues in `KnownDatesDialog.tsx`).
  - `hf-models/[[path]].js` — Same-origin `/api/hf-models/` proxy to Hugging Face for `Xenova/siglip-base-patch16-224` (`main` revision) in production.
  - Note: There is no `wrangler.toml`/`wrangler.jsonc`; Pages deploys via Git integration (`npm run build` -> `dist/`, root `/`, production branch `main`).
- `vite.web.config.ts`, `tsconfig.web.json`, `vitest.lite.config.ts` — Active Vite, TypeScript, and Vitest configs. Vite copies only the required Human face models (`blazeface.{json,bin}`, `faceres.{json,bin}`) into `dist/models/` and ONNX WASM files into `dist/onnx-wasm/`.
- `docs/` — `product.md`, `architecture.md`, `roadmap.md`, `visual-design.md`, `deployment/cloudflare-pages.md`, `handovers/`, and `AGENT_LOG.md`.

### Legacy code (frozen)

The earlier Electron / HTTP-server / SQLite / Docker implementation is frozen on branch `archive/container-milestone-1`. Legacy files still in the tree (`electron.vite.config.ts`, `tsconfig.node.json`, `src/application/`, `src/main/`, `src/preload/`, `src/persistence/`, `src/server/`, `src/services/`, `src/shared/`, `src/test/`, `src/renderer/src/components/`, `src/renderer/src/client.ts`) are excluded from `tsconfig.web.json`, `vite.web.config.ts`, and `vitest.lite.config.ts`. Do not edit them for Lite tasks or let them constrain browser-native work.

## 3. Authority & workflow

Follow instructions in this order:

1. The user's current request.
2. The active milestone/handover in `docs/handovers/`, when present.
3. This `AGENTS.md`.
4. `docs/product.md`, `docs/architecture.md`, `docs/roadmap.md`, and `docs/visual-design.md`.
5. `README.md` and existing code conventions.

`docs/visual-design.md` is the visual and interaction contract unless a task explicitly updates it first. If a requirement conflicts with the local-first privacy model or materially changes product direction, stop and report the conflict before proceeding.

### Session & delegation rules

- On session start, read `AGENTS.md` and `docs/AGENT_LOG.md` (if present) before exploring.
- Before finishing or handing off substantial work, append a concise entry to `docs/AGENT_LOG.md` (date, agent/role, summary of changes, gotchas/decisions, next steps) and update `AGENTS.md` if commands, bindings, or structure changed.
- When delegating: give workers a bounded scope, require reading affected files before editing, avoid unrelated refactors, and require tests + validation for changed logic.
- Parallel writers must own disjoint files; never assign two writers to the same file concurrently.
- Always inspect actual diffs and command output yourself—never treat a subagent summary as proof, and never claim a model, profile, or check ran unless verified.

## 4. Browser, media safety & privacy

- Request `read` permission on source folders unless an explicit export task requests writable destination access (`pickExportDirectory`).
- Treat File System Access permission loss and `webkitdirectory` reconnect mode as normal, never as a deleted library.
- Forgetting a library removes PhotoFind browser data (`photofind-lite`, `photofind-thumbnails` entries) only—never source media.
- Validate sidecar, EXIF, and HEIC parsing defensively (`heic-to` / `heic-to/next` in workers); malformed metadata must surface in Diagnostics rather than aborting the library silently.
- Release generated object URLs and `ImageBitmap` instances when no longer needed.
- Keep heavy parsing, hashing, similarity, quality, and ML off the UI thread (Web Workers or yielding incremental loops with abort/resume support and `globalProcesses` progress).
- Metadata-normalised export (`exporter.ts`, `exportMetadata.ts`) may write only to newly exported copies, must never overwrite existing destination files, must preserve originals, and must report whether metadata was embedded or written as an XMP sidecar.
- Represent browser security honestly: show/copy relative paths and filter to exact parent folders; never invent absolute paths or pretend to open OS file managers.
- Document external network boundaries honestly: OpenStreetMap tiles (`GeoMap.tsx`) expose the viewed map region; `/api/holidays` fetches public holiday calendars; `/api/hf-models/` (or Hugging Face directly in `vite` dev) downloads the opt-in semantic product-photo model weights.
- Tests must use synthetic/mock handles or disposable fixtures, never real personal photo folders.

## 5. People, smart categories & domain rules

- **People (`peopleAnalysis.ts`, `people.ts`)**: Explicit opt-in only. Uses same-origin `@vladmandic/human` models (`blazeface` + `faceres`). Store only normalized face boxes, embeddings, assignments, labels, and versioned status—never persistent face-crop files, and never infer age, gender, race, emotion, or real-world names. Support rename, merge, split, ignore/restore, confirm, and exclude; preserve user labels on reanalysis only when matching confidence is sufficient; never log embeddings or expose them in Diagnostics.
- **Product photos (`productPhotoAnalysis.ts`, `smartCategories.ts`)**: Explicit opt-in via `@huggingface/transformers` (`Xenova/siglip-base-patch16-224`, `q8` on ONNX WASM) combined with local heuristics and manual overrides.
- **Review states & shortcuts**: Canonical states are `unreviewed`, `keep`, `maybe`, `reject` (`K`, `M`, `R`, `U`, `←`/`→`, `Z`, `Esc`). Keep context, similarity, technical quality, people, events, and review decisions as distinct signals.
- **Events (`events.ts`, `eventOverrides.ts`)**: Deterministic derived views (plus local `eventOverrides` / `globalKnownDates` user edits); never reorganize source folders or mutate review decisions.
- **Navigation & UI**: Primary navigation in `LiteApp.tsx` covers `Library`, `Starred`, `Events`, `Map`, `AI filters` (`People` and `Product photos`), `Duplicates`, `Quality`, `Batch jobs`, `Review`, `Compare`, and `Selection`. Use progressive disclosure for filters, provenance, and Diagnostics; avoid KPI card clutter, decorative non-functional controls, or literal colour sprawl (use semantic CSS variables in `src/renderer/src/theme.css`). Preserve keyboard access, visible focus, mobile usability to 320px, and `prefers-reduced-motion`.
- **Diagnostics**: Unsupported files, unreadable files, ambiguous sidecars, preview/HEIC errors, analysis/model failures, and export failures must remain visible with actionable context. Never swallow errors into success-shaped results.

## 6. Engineering conventions

- Prefer explicit, straightforward TypeScript; keep pure matching/scoring/clustering/event/filter/export logic in `src/renderer/src/lite/*.ts` so it stays unit-testable in Node.
- Keep IndexedDB persistence behind `libraryDb.ts` and `thumbnailDb.ts`; plan schema upgrades deliberately without casually wiping user indexes.
- Keep large optional dependencies dynamically imported so they stay off the initial interaction path (`@vladmandic/human`, `@huggingface/transformers`).
- Copy only required model/WASM assets in `vite.web.config.ts`; never duplicate third-party model weights into Git.
- Avoid unnecessary dependencies, broad version bumps, mass formatting, Node `fs` APIs in browser runtime code, or Cloudflare-specific runtime APIs inside core `lite/` domain logic.

## 7. Environment, commands & validation

- **Runtime**: Node.js `>=22.12 <23` (`package.json` `engines`, `.github/workflows/lite-ci.yml` uses `22.12.0`). `.npmrc` sets `legacy-peer-deps=true` for dependency installation.
- **Commands**:

```bash
npm install
npm run dev         # vite --config vite.web.config.ts
npm run typecheck   # tsc --noEmit -p tsconfig.web.json
npm test            # vitest run --config vitest.lite.config.ts
npm run build       # vite build --config vite.web.config.ts (emits dist/)
```

Validation rules:

- Run `npm run typecheck`, `npm test`, and `npm run build` after code changes; never claim a command passed unless it actually ran and passed after the final edit. Report skipped checks and why.
- Add/update unit tests (`src/renderer/src/lite/*.test.ts`) for new or changed domain logic, and persistence/migration tests for IndexedDB changes.
- A static build does not prove browser permissions, IndexedDB handle persistence, HEIC decoding, workers, WebGL/WASM model loading, clustering quality, export metadata writing, or responsive layout. When UI, file access, ML, or Cloudflare Pages config/functions change, perform and report a focused real-browser / `dist/` / preview verification (using disposable fixtures) or explicitly mark what remains unverified.

## 8. Git & repository hygiene

- Preserve unrelated work and keep changes bounded to the active task.
- Never commit local indexes, caches, personal photo fixtures, exported user media, `node_modules/`, or `dist/` build/model artifacts.
- Do not rewrite shared history destructively, and do not merge to `main` or push unless explicitly instructed.
