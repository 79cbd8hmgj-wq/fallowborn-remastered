# Fallowborn Remastered — development policy

Owner-approved 2026-12-12. Applies only to `79cbd8hmgj-wq/fallowborn-remastered`.

## Standing authorization

Within an owner-approved objective or development batch, agents may:
- Inspect, edit, commit and push related code, tests, documentation and data.
- Create development branches as needed and integrate scoped, reviewed batches; default to main for documentation-only work.
- Run existing GitHub Actions and inspect results; correct defects and failed tests related to the approved batch without repeating the commit/push approval cycle.
- Create, classify, update and close GitHub issues for verified findings and agreed work; distinguish hypotheses from confirmed defects.
- Maintain the roadmap and evidence ledger.

This is permission to perform requested work during active sessions, not authorization for unattended work. New major gameplay mechanics, fundamental design changes, destructive Git operations, paid services, public releases, external deployment, and changes to permissions or credentials require separate owner approval. Do not modify upstream repositories. Preserve upstream notices and the PolyForm Noncommercial 1.0.0 license. No commercial use without appropriate rights.

## Engineering and integration

The original engineering rules in AGENTS.md, docs/TESTS.md and system design documents remain in force except for the explicit remaster authorization above. Keep the vanilla baseline commit reachable and unchanged. Never force-push or rewrite history. Use a dedicated branch for broad or risky work; avoid merging unresolved failures or claiming success without evidence. Documentation-only changes may land directly on main without a runtime version bump or artificial gameplay tests. All shipped changes require relevant regression coverage, version/changelog integration and compatibility review under existing rules.

Use existing GitHub Actions; no agent-run local browser harness, dependency installation or profiling. No paid infrastructure. If CI is unavailable, mark runtime validation pending and keep risky changes isolated. Never treat a static check as runtime certification. Manual device acceptance remains with the owner. Preserve deterministic RNG, save migration, file-origin operation, and zero runtime dependencies. No automatic publishing or use of upstream deployment targets.

## Issue tracking

One issue per independently actionable confirmed defect or approved improvement. Include source/version, reproduction or static proof, expected and observed behavior, impact, severity, evidence status, proposed regression coverage and dependencies. Use an investigation issue for hypotheses; never call an untested hypothesis a confirmed runtime bug. Search for duplicates and link related issues. Close only when the agreed acceptance criteria are met, recording the fixing commit and validation evidence; otherwise leave validation pending.

## Workflow

Locate the owning design and relevant tests; read targeted source ranges; record evidence; add a focused regression; implement the smallest coherent change; review cross-system contracts; run CI where available; integrate within authorized scope and report commit and actual validation status. Keep correction, balance, expansion and refactoring batches distinct. Do not manufacture new infrastructure where existing tools suffice.
