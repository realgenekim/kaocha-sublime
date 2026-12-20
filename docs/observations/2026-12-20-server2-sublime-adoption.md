# Observation: `reddit-scraper-fulcro/server2` Sublime Adoption (2026-12-20)

- **Date:** 2026-12-20
- **Host:** laptop (`skiff`, 8-core Apple Silicon)
- **Repository:** `realgenekim/reddit-scraper-fulcro` (`server2/`, branch `red2/missions-stack`, Slice 1 `e810e8a4`)
- **Runner:** `kaocha-sublime` (`bb03b2e`), `:test:sublime` alias, 15m idle timer, 300 MiB metaspace recycle
- **Metered Sublime score:** **8 / 10** (`d4=9`, `d3=8`, `d6=8`; up from **5 / 10** on 2026-11-17)

## What Changed

1. Added a `:sublime` alias to `server2/deps.edn` (test extras + Guardrails/heap opts only; no local `kaocha-sublime` path).
2. Added `sublime-up`, `sublime-status`, `sublime-check`, `sublime-down`, and `sublime-stats` targets to `server2/Makefile` invoking the shared `sublime-loop`.
3. Added `dev-dynamic-handler` to `server2.server/create-app-dev` so editing routes (`server2.server`) or handlers (`server2.handlers`) rebuilds the Reitit router automatically on reload with O(1) steady-state checks and zero JVM restarts.

## Metered Results (`sublime-loop stats --root server2`)

| Metric | 2026-11-17 baseline (`skiff`) | 2026-12-20 (`kaocha-sublime`) |
|---|---|---|
| Overall Sublime score | 5 / 10 (`d4=5`, `d6=4`) | **8 / 10** (`d4=9`, `d3=8`, `d6=8`) |
| Cold warm-JVM boot (`sublime-up`) | — | **3.97–4.79 s** |
| Warm leaf check (`server2.browse-filter-test`, 9 tests / 48 assertions) | 32.9 s median | **1.27 s** steady-state (1.61 s first warm, 0 leaks) |
| Warm root check (`server2.server-reload-dirs-test`, 125 namespaces) | — | **3.30 s** steady-state (8.60 s first compile, 0 leaks) |
| Session `sublime-loop stats` (11 warm JVM checks) | 32.9 s median / 40.3 s max | **2.314 s median / 4.107 s p90** |
| Stray warm JVMs after `sublime-down` | — | **0** (`sublime-loop list` → `runners: []`) |
| Dev route/handler edits | Full JVM restart | **0 restarts** (`dev-dynamic-handler`) |

## Babashka Census & Remaining Gap to 9 / 10

- `sublime-loop bb-census --root server2` (`bb 1.13.230`): **44 / 229 namespaces loadable (19.2%)**, **136 / 1,108 tests (12.3%)**; top blockers: `jvm-only-library: 182`, `unresolved-symbol: 2`, `missing-namespace: 1`.
- `sublime-loop parity --root server2` exited 2 (`unrecognized arguments: <ns>` across all 22 eligible namespaces on `bb03b2e`), so `.bb-first` was left off (JVM default).
- **Path to 9 / 10:** Land Slice 1 (`e810e8a4`) into `reddit-scraper-fulcro` `main` via the Anvil lander, and resolve the `sublime-loop parity` argument bug so the 44 Babashka-loadable namespaces can run in `shadow`/`auto` (`~0.18 s`).
