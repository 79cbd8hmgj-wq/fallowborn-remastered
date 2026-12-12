# P1 — Vanilla audit: first source review and corrective backlog

Baseline: v1.189.22, 37d5fff4b94af40ac95280a4378ed6ff509ae4d3 (upstream-identical). Reviewed 2026-12-12. No runtime test or benchmark has been executed. All findings below are static or explicitly labelled hypotheses; the report is not a claim of exhaustive line-by-line or runtime certification.

## Evidence method and scope

Read the recursive baseline tree (213 Playwright specs), AGENTS.md, docs/TESTS.md, July systems-audit history and selected portions of system design docs. Retrieved and searched engine sources including save, util, main, mods, economy, population, treasury, market, world, lordships, technology, events, armies, model, actions, UI modals and UI misc; then inspected targeted control-flow ranges. Spec names were inventoried and selected test declarations read, not every assertion. Existing test coverage is a starting point, not a passing result. No repository-wide data enumeration or long-run numerical experiments were performed. Prior audit at v1.77.0 is historical; its six follow-up steps were already integrated and not automatically reopened.

Classification: **static defect** = demonstrable control-flow/contract failure under a stated condition, not reproduced in a browser. **Investigation** = suspected impact or balance question requiring evidence. High = possible loss/integrity or major availability impact; Medium = misleading behavior or recovery impairment. No claim of player data already lost. Findings on modding and malformed inputs are vanilla engine defects, not defects observed in ordinary unmodified play.

## Confirmed source-level findings

### FB-001 — Recover valid database save when local recovery bytes are damaged

Severity: High; workstream: P1-01; status: open, browser confirmation pending.

- Evidence: S.read chooses localSlot(name) before databaseSlots[name] and parses only that selected value; its catch returns null. Boot migration validates local JSON and skips invalid data (L789–801), but leaves the invalid local bytes in place. Therefore an intact database slot can be hidden by a malformed nonempty local recovery value. The local-first preference is intentional for VALID recovery copies. [Source](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/save.js#L1356).
- Reproduction/negative regression: Create a known valid IndexedDB slot, inject invalid local recovery bytes for the same slot, reload, and check Continue/read. Also cover decoded wrong-version local data and valid newer local data.
- Corrective acceptance: Read valid pending/local/database candidates independently, preserving valid-local precedence and reporting recovery errors without silently deleting damaged bytes.
- Existing tests to consult: boot.spec.js; concurrent-campaigns.spec.js; save-deletion.spec.js.

### FB-002 — Make failed save restoration transactional

Severity: High; workstream: P1-01; status: open, browser confirmation pending.

- Evidence: S.restore sets the live RNG, UID counter and FB.state at L1575–1577 before checking required world records at L1578–1581. G.loadData catches restoration failures and returns to the title (js/main.js L6466–6482) without restoring or clearing that candidate state. A rejected version-3 import can therefore replace global state even though the load fails. A later background autosave is a potential secondary risk, not proven data loss. [Source](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/save.js#L1566).
- Reproduction/negative regression: Start with a known state, RNG and UID; import a version-3 wrapper with missing required records and assert rejected load leaves the previous state/RNG/UID intact or enters a deliberately safe title state. Force a later repair/UI failure; background the page and check the prior durable slot.
- Corrective acceptance: Validate candidate before publication; define a transactional activation/rollback boundary including bookmark and caches. Prevent autosaving failed candidates.
- Existing tests to consult: boot.spec.js; determinism.spec.js; concurrent-campaigns.spec.js.

### FB-003 — Reject malformed mods without partially mutating the game catalogue

Severity: High; workstream: P1-05; status: open, browser confirmation pending.

- Evidence: validateBeforeApply (L1170–1199) does not validate all merge input shapes. M.apply merges buildings at L1398 before travelSites is merged via mergeById at L1459 (which expects an iterable at L149–157). A mod with a valid building override and travelSites:{} throws after the earlier override has already been applied. applyStored catches and ignores the exception at L1579–1580. Thus a failed mod can leave earlier mutations live. [Source](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/mods.js#L1250).
- Reproduction/negative regression: Use an isolated context with a copied existing building definition, alter a benign numeric field and include travelSites:{}; assert rejection and deep equality of the original catalogue, aliases and caches. Test a valid equivalent mod.
- Corrective acceptance: Preflight public collection shapes and perform atomic staging/rollback before publishing any mutation. Preserve documented currency fallback and valid legacy mod behavior.
- Existing tests to consult: mods.spec.js; data-driven-modding.spec.js.

### FB-004 — Show rejected mods and distinguish stored from applied mod identity

Severity: Medium; workstream: P1-05; status: open, browser confirmation pending.

- Evidence: M.store checks JSON parse and object type at L102–128 but does not check supported keys before persisting/reloading. applyStored ignores application errors. M.list and computeSig (L68–99) operate on stored text, not successful application; UI.showMods (js/ui_modals.js L31946–31976) labels those entries Active mods. A syntactically valid object with an unsupported top-level key is therefore stored, rejected, yet listed and fingerprinted. [Source](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/mods.js#L1567).
- Reproduction/negative regression: Import a named object with an unsupported top-level field through Mods, reload, inspect active listing, status, and save stamp. Check valid, invalid and replaced mods plus bundled order.
- Corrective acceptance: Expose per-mod load errors, validate before storage where possible, define actual applied-set identity and a backwards-compatible migration for existing save fingerprints. Do not strand old saves.
- Existing tests to consult: mods.spec.js; data-driven-modding.spec.js.

### FB-005 — Recover from malformed persisted mod-list shapes

Severity: Medium; workstream: P1-05; status: open, browser confirmation pending.

- Evidence: readAll/readEnabled return any successfully parsed JSON, not necessarily arrays. For example stored JSON null is returned successfully; M.count reads .length, computeSig calls readEnabled().slice, and applyStored iterates the result. Those operations throw rather than falling back to an empty or quarantined list. [Source](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/mods.js#L24).
- Reproduction/negative regression: Set the mod-list and bundled-id storage values independently to null, {}, a string, and arrays containing invalid members; reload. Verify boot and UI remain usable and a diagnostic explains the recovery.
- Corrective acceptance: Validate array/member shapes, isolate malformed records without destroying the original recoverable bytes, and preserve valid stored mods.
- Existing tests to consult: boot.spec.js; mods.spec.js.

### FB-006 — Do not report a copied save when the clipboard fallback fails

Severity: Medium; workstream: P1-05; status: open, browser confirmation pending.

- Evidence: The export copy handler calls document.execCommand('copy') and then unconditionally invokes done() (success toast) on both fallback branches. execCommand can return false; it can also throw. A player can wrongly believe an exported backup was copied. [Source](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/ui_modals.js#L31129).
- Reproduction/negative regression: Stub clipboard write rejection and execCommand returning false/throwing; use export-copy UI. Require failure guidance, selectable text and no success toast. Also test successful clipboard and fallback paths.
- Corrective acceptance: Check fallback return value and handle exceptions; leave text selected and offer manual copy or download. Check related copy handlers at L29015 and L29127 separately.
- Existing tests to consult: journeys.spec.js; UI save/export coverage.


## Investigations and balance experiments (not confirmed defects)

| ID | Workstream | Observation and source | Required evidence / decision |
|---|---|---|---|
| FB-I01 | P1-01/02 | Seasonal autosave at main.js:4089 occurs after annual world tick but before yearlyLife at 4091 and remaining daily work. The design explicitly intends pre-mortality snapshots. | Compare interrupted spring-boundary reload to uninterrupted play including education, births, death decisions, RNG and daily events. Decide checkpoint semantics without removing deliberate survival protection. |
| FB-I02 | P1-01 | Save restore accepts any version-3 wrapper in parseExport; restore coerces RNG and UID before full repair (save.js:1151,1566). | Test missing/invalid RNG, UID, dates, references, old and compact saves, repeated restoration and UID collision; distinguish migration from rejecting impossible data. FB-002 handles transactional publication first. |
| FB-I03 | P1-02 | Seasonal household income, necessities, education, upkeep and service run in a fixed order (main.js:4005–4089); service reconciles both before and after day advance (3953,4109), while actual work has lastWorkedTurn guard (economy.js:8156 onward). | Measure starting livelihoods across both bookmarks, no automation vs fixed scripted policy, survival at years 1/5/10, disposable income, time to freedom and wealth thresholds. Do not infer double wages merely from two reconciliation calls. |
| FB-I04 | P1-03 | Household hardship funds provisions first and adds capped mortality pressure (market.js:1323–1377), while finance and government obligations have different ordering. | Compare poor and prosperous households under shortages, debt, education, hired labor and recovery. Test no unexpected negative balances, false hardship or double charging; distinguish deliberate insolvency. |
| FB-I05 | P1-03 | Commodity trade quantity is stake/price (economy.js:7201–7270,7427–7478); take/deliver round county stock to tenths (market.js:44,1107–1124). | Quantify cumulative rounding drift using actual trade and military stock calls. Check whether sub-unit stock losses/creation exceed the intended tolerance. No evidence of significant exploit yet. |
| FB-I06 | P1-03/04 | Observe mode advances market, treasury and world but revalues treasury with ratio 1 (main.js:3976–3997); campaign annual price random walk and revaluation occur in financeYear (economy.js:7800–7850). | Establish whether Observe promises economic equivalence or intentionally different behavior; compare matched seeds controlling for player inputs, then decide whether observer benchmarking is valid for real campaigns. |
| FB-I07 | P1-04 | County transfer writes owner/holder, retires empty realms, merges technology, reparents vassals, relocates capitals and synchronizes player liege (world.js:5491–5576). | Test repeated conquest, escheat, capital loss, surviving vassals, simultaneous wars and succession. Require acyclic lieges, valid capitals and province ownership, no retired-realm hosts or lost records. Existing war/capital/succession tests are primary reuse. |
| FB-I08 | P1-04 | Treasury distinguishes public/private counterparty flows, accrued military bills and compulsory payments (treasury.js:50–94,464 onward); AI debt behavior was changed in v1.189.21. | Compare cohorts over 10/25/50 years; measure debt frequency, treasury distribution, mobilization failures, war survival and recovery after peace. Preserve deliberate external sources/sinks and avoid double-counting. |
| FB-I09 | P1-05 | Event resolver checks technology/fiscal locks and special contextual requirements, not all ordinary ready failures (events.js:11968–11985); normal UI paths check ready (ui_modals.js:520,1379,1580). | Audit all non-UI resolver callers and intentional default-option behavior before enforcing a universal guard. Regression for stale option, missing resource, valid fallback, automation and multi-event chain. No ordinary UI bypass established. |
| FB-I10 | P1-05 | Tech season distributes pool across projects and carries surplus in reserve (technology.js:875–985,1362–1388). | Verify research conservation with project completions, switching, empty slots, changing costs, diffusion, realm absorption and protection. Compare automation choices versus manual choice, tech dates and rate distributions; no evidence of a universal overpowered strategy yet. |
| FB-I11 | P1-05 | Culture and faith definitions, event options, historical bookmarks and locale catalogs have extensive data dependencies. | Run existing data validation, enumerate references/reachability and compare translated vs English decision semantics, including keyboard/touch and unavailable choices. Do not modify generated locales without explicit regeneration request. |
| FB-I12 | P1-02/04/05 | Existing 8ms fast-forward frame budget and up to six days per frame (main.js:4140–4220), huge UI source and evolving long-running campaign records. | Use existing season-timing CI and owner profiler; benchmark early/mid/late game and annual boundary with matched seed/workload, save size, elapsed and self-time, RAM pressure on reference Chromebook. No measured bottleneck yet. |

Source links for investigations: [main.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/main.js#L3919), [economy.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/economy.js#L7201), [market.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/market.js#L1107), [world.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/world.js#L5491), [treasury.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/treasury.js#L50), [events.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/events.js#L11968), [technology.js](https://github.com/79cbd8hmgj-wq/fallowborn-remastered/blob/37d5fff4b94af40ac95280a4378ed6ff509ae4d3/js/technology.js#L875).

## Workstream coverage and exit gates

| P1 scope | Static review completed in this pass | Outstanding |
|---|---|---|
| 01 Boot/saves/determinism | RNG primitives, persistence precedence, import/restore, save migration ordering, autosave lifecycle | Full save fixture matrix, late DB/cross-tab failure injection, deterministic save/resume comparison, boot/service-worker runtime |
| 02 Time/progression/household | Calendar, annual ordering, service guard, household finance ordering | All-start trajectories, career/life-path formula audit, mortality and succession statistics |
| 03 Population/settlement/economy | Population transfer floor and invariant, treasury transfer, price and stock boundaries, loan and hardship paths | Detailed balance and conservation across all commodities, county growth, credit, enterprises, settlement grants |
| 04 Realm/AI/war | Realm ownership/cache/transfer boundaries, army public functions, fiscal flows | War/peace and succession transition matrix, AI multi-seed long runs and allocation checks |
| 05 Events/tech/faith/UI/mods | Event eligibility boundary, research lifecycle, mod loader and export UI | Complete event/data reachability, all religious doctrine paths, accessibility/locale review and browser matrix |
| 06 Consolidation | Prioritized static ledger and corrective acceptance criteria | Runtime evidence, numerical results, expansion approval decisions |

## Corrective roadmap

1. **P2-A persistence integrity:** FB-001 and FB-002, focused failure-injection regression and positive save migration/restore; verify original good slot preserved. Add copy fallback fix FB-006 as a separate small change if useful. No save-format bump unless migration genuinely requires it.
2. **P2-B mod integrity:** FB-003 through FB-005. Shape validation, atomicity, error disclosure and compatibility migration; test invalid mixed mods and current valid mods. Never auto-delete unknown mod or save data.
3. **P2-C simulation evidence:** FB-I01–I11. Reproduce first; create independent corrective issues only for demonstrated defects. For balance, publish current numerical baseline and proposed changes before tuning. Preserve original gameplay until evidence justifies changes.
4. **P3 performance:** FB-I12. Run built-in season measurement and owner Chromebook benchmark, compare same workload, fix measured problems without altering deterministic ordering.
5. **P4 expansions:** defer major redesign to owner-approved scope after correction and balance evidence.

## Runtime validation plan

Use existing CI, no local agent-run harness. First execute syntax and support checks, boot + determinism + targeted save/mod cases; then full existing browser matrix. Add regressions in the implementation commit. For balance, pre-register fixed seeds (at least five per bookmark for initial exploration), representative starts, scripted policies, checkpoints at 1/5/10 years; AI long runs at 25/50 years if tractable. Use paired comparisons, median/range and explicit failed/stalled scenarios, not cherry-picked examples. Distinguish observe from campaign, avoid treating a compatibility subset as full-browser parity. Collect compact JSON summaries rather than massive per-day logs.

## Completion judgment

The initial source-based audit and consolidation cover all six workstreams at the stated depth. **P1 is not fully certified**: no runtime results, full data/schema sweep, full system formula review, or quantitative balance baseline. CI run access/dispatch and owner device acceptance remain prerequisites. No game source, test, workflow or version changes in this audit batch. No numerical balance claims without experiments.
