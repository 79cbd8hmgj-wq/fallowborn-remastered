# Fallowborn Remastered — P0 development foundation

## Pinned vanilla reference

- Upstream: dli9431/fallowborn; the same commit was verified upstream.
- Commit: `37d5fff4b94af40ac95280a4378ed6ff509ae4d3`
- Tree: `2b160816ece1355bd161eb54080d2484390722e3`
- Version: 1.189.22 (2026-12-07).
- License: PolyForm Noncommercial 1.0.0. Retain license, notices and attribution.
- Compare against the SHA, not a moving branch. Use a separate disposable checkout for vanilla comparisons; never replace the active working tree.

The baseline is verified by Git metadata and recursive inventory, not by runtime execution. At this baseline: 52 engine JavaScript files, 49 data files, 80 documentation files, 213 Playwright specs and four workflow files.

## Architecture and source navigation

| System | Principal sources | Design references (docs/designs/) |
|---|---|---|
| Boot, ticks, progression | js/main.js, js/util.js | time.md, seeds.md |
| Characters, households, events | js/model.js, js/actions.js, js/events.js | characters.md, marriage.md, events.md |
| Economy, population | js/economy.js, js/market.js, js/treasury.js, js/population.js, js/settlement.js, data/economy.js | finance.md, holdings.md, markets.md, development.md |
| Realms and governance | js/world.js, js/lordships.js, js/institutions.js, js/politics.js, js/council.js, js/parliament.js | realms.md, council.md, parliament.md |
| War and diplomacy | js/armies.js, js/wars.js, js/logistics.js, js/intrigue.js, js/holywar.js | war.md, piety-intrigue-diplomacy.md |
| Technology and religion | js/technology.js, js/papacy.js, data/technology.js, data/cultures.js | tech.md, religions.md, doctrines.md |
| Persistence and mods | js/save.js, js/mods.js, js/messages.js | state-and-saves.md, mods.md |
| Interface | js/ui_misc.js, js/ui_panels.js, js/ui_topbar.js, js/ui_modals.js, js/mapview.js, css/style.css | ui.md, i18n.md |

Use actual call sites and fixed script load order, not the table as an exhaustive dependency graph. Retain FBDATA definitions, FB engine, deterministic saved RNG, classic scripts and file-origin operation. Consult docs/MODDING.md for data changes and use data mods where appropriate.

## Development and validation

Follow [DEVELOPMENT.md](DEVELOPMENT.md), AGENTS.md, docs/TESTS.md, docs/VERSIONS.md and the owning design documents. Reuse the existing Playwright 1.61.1 development-only harness: Chromium served broad coverage, Chromium file selected coverage, Firefox and WebKit compatibility subsets. Register focused runtime dependency edges with dependsOnRuntime, use existing leaf helpers, and avoid broad shared-helper changes.

Existing tests.yml supports changed, all and exact-spec runs, with target/base/projects/shards/request_id inputs. CI is the execution path; the owner may run local tests. Changed selection is not full-suite certification; exact-spec runs do not necessarily include boot and determinism canaries. Use existing season-timing and opt-in fast-forward profiling with comparable seed, save, season and workload; preserve runtime timing and cache semantics. Device smoke tests and visual/touch acceptance remain manual. No fork CI run was visible at the initial baseline inspection; runtime certification remains open.

Read targeted source ranges and tests. Tracked music is 195.5 MB, data 20.5 MB, engine 7.1 MB, tests 4.9 MB, docs 2.8 MB (decimal MB, excluding history). Avoid unnecessary music, generated translation or giant-source reads; do not remove shipped assets to reduce checkout size. Reuse the archived source-file-size and agent-ergonomics plan. No root package, build step or new runtime dependencies.

## P1 vanilla audit backlog

| ID | Scope | Evidence |
|---|---|---|
| P1-01 | Boot, saves, determinism, recovery | Fresh/legacy saves, negative cases, paired seed runs |
| P1-02 | Time, progression, household, livelihoods | Source formulas, boundaries, representative starts |
| P1-03 | Population, settlements, economy, finance | Conservation, long-run samples, bankruptcy and recovery |
| P1-04 | Realm AI, succession, governance, diplomacy, war | Rank/title consistency, transitions, cross-system effects |
| P1-05 | Events, technology, faith, interface | Eligibility, unreachable choices, localization, decision clarity |
| P1-06 | Consolidation | Deduplicated prioritized ledger and corrective batches |

The July 2026 audit targeted v1.77.0; its numbered follow-ups were integrated by v1.93.0. Reuse its evidence, but reproduce candidates against this baseline before marking current defects. Prioritize corruption and progression blockers. Separate confirmed static defects, reproduced runtime defects, balance observations, design preferences and hypotheses. Capture severity, source, baseline, expected/observed behavior, reproduction and proposed regression coverage. P1 discovery does not authorize major gameplay redesign. P0 runtime certification requires verified fork CI and owner device smoke testing.
