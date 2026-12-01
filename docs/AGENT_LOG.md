# Agent Log

## 2026-11-30 — Agent Docs Consolidation (`chore/unify-agent-docs`)

- **Agent**: Antigravity (Gemini 4 Hydrogen)
- **Project state summary**:
  - Active product is **PhotoFind Lite** (`0.7.0`), a browser-native React 18 / TypeScript / Vite 7 application under `src/renderer/src/lite/`, deployed statically to Cloudflare Pages (`npm run build` -> `dist/`).
  - Implemented capabilities include recursive local indexing (`showDirectoryPicker` + `webkitdirectory` reconnect fallback), IndexedDB persistence (`photofind-lite` v4, `photofind-thumbnails` v1), EXIF/Google Takeout merging, MapLibre + OSM geographic browsing, Web Worker similarity & technical quality scoring, opt-in local face clustering (`@vladmandic/human`), opt-in semantic product-photo detection (`@huggingface/transformers` + ONNX WASM), derived/overridable Events with Known Dates & holiday lookup, resumable Batch Jobs, Review/Compare sessions, metadata-aware local export, and the PCWatch theme (`src/renderer/src/theme.css`).
  - Stateless Cloudflare Pages Functions live in `functions/api/holidays.js` and `functions/api/hf-models/[[path]].js`.
  - Legacy Electron/server/SQLite files from `archive/container-milestone-1` remain in the repo tree outside `tsconfig.web.json` / `vite.web.config.ts` / `vitest.lite.config.ts`.
- **Summary of changes**:
  - Consolidated and fact-checked `AGENTS.md` against `package.json`, `vite.web.config.ts`, `tsconfig.web.json`, `vitest.lite.config.ts`, `.github/workflows/lite-ci.yml`, `functions/api/*`, `src/renderer/public/_headers`, and `src/renderer/src/lite/`.
  - Created `CLAUDE.md` pointing solely to `@AGENTS.md`.
  - Created `docs/AGENT_LOG.md`.
- **Gotchas / flagged drift**:
  - `.node-version` and `.nvmrc` still specify `20.20.2`, whereas `package.json` (`>=22.12 <23`), `.github/workflows/lite-ci.yml` (`22.12.0`), and `README.md` (`22.12.x`) require Node 22.12+.
  - `docs/architecture.md` still lists IndexedDB version `2` (actual `libraryDb.ts` is `4` plus `photofind-thumbnails` v1) and states no Pages Functions are used, whereas `functions/api/holidays.js` and `functions/api/hf-models/[[path]].js` are active.
  - `docs/visual-design.md` / `docs/roadmap.md` still refer to `People` and `Groups` as top-level labels; `LiteApp.tsx` currently renders `Starred`, `AI filters` (`People` + `Product photos`), `Duplicates`, and `Batch jobs`.
  - `node_modules` is not installed in this fresh worktree, so `typecheck`/`test`/`build` were not executed here.
- **Next steps**:
  - Review and merge `chore/unify-agent-docs` when ready; optionally align `.node-version`, `.nvmrc`, `docs/architecture.md`, and `docs/visual-design.md` in a separate follow-up.

## 2026-11-30 — Supervisor review corrections
- **Agent used:** Claude Opus 5.5 (Supervisor)
- **Summary of changes:**
  - Owner accepted the two existing Pages Functions; restored the rule against adding new ones without an explicit task.
- **Gotchas/Decisions:** Applied after owner review; documentation only.
- **Next steps:** Review and merge `chore/unify-agent-docs`.
