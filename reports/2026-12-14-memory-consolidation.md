# Maintenance Report: memory-consolidation
date: 2026-12-14
trigger: heartbeat

## Context
Idle-overdue check-in: guard forced the run (last ran 171h ago; last 2 reports promoted nothing; idle fallback 168h).

## What happened
Started marker, archived TODAY.md into per-date daily logs (12-07 appended; 12-12, 12-14 created), found no [MEM]/[REMEMBER] tags and no new content, regenerated SUMMARY.md, appended consolidation-history record, deleted three 30+-day-old daily logs. Reflection not due (2d < 3d). No HEARTBEAT.md / PENDING_ISSUES.md. No Slack output (no ask).

## Changes
- MODIFY memory/TODAY.md, memory/daily/2026-12-07.md; CREATE memory/daily/2026-12-12.md, memory/daily/2026-12-14.md
- MODIFY memory/SUMMARY.md (timestamp + daily/reports/reflection pointers), memory/episodic/archive/consolidation-history-2026-H2.md
- DELETE memory/daily/2026-11-07.md, 2026-11-09.md, 2026-11-13.md

## Decisions
- Archived memory/TODAY.md to memory/daily/2026-12-12.md and 2026-12-14.md (new) and 2026-12-07.md (appended stub line) — one file per date section.
- Deleted memory/daily/2026-11-07.md, 11-09, 11-13 (30+ days old; contained only maintenance stubs, no promotable content; preserved in git history).
- Skipped promotions: the only daily content since 2026-12-07 is maintenance stub lines; no MEM tags.
- Kept all 8 semantic files (stale by age, reviewed 2026-12-14; no contradicting evidence, max 93 lines).
- Did not hand-trim MEM_REGISTRY.md (91 B over scaled cap): archive script no-op, trim script proposes nothing (37/37 already pointers).

## Tier Coverage
- core/ (corrections, preferences, lessons): No new content — confirmed ✅
- semantic/ (facts, knowledge): No new content — confirmed ✅
- episodic/ (significant events): No significant events — confirmed ✅
- procedural/ (workflows): No new workflows — confirmed ✅

## [MEM] Promotions
No [MEM] tags found.

## [MEM] Lifecycle
No changes (no contradictions; no OBSOLETE rows).

## Semantic Lifecycle
- Files scanned: 8
- Stale (30+ days): 8 (last modified 2026-08-11 .. 2026-09-25)
- Actions: 8 KEEP (reviewed 2026-12-14)
- Oversized (>100 lines): 0 (max 93 lines); Split outcome: justified no-split — largest file flowbrew-platform-bugs-resolved.md is 93 lines, cohesive, under trigger
- Merges: 0

## LEARNINGS.md Reduction
Skipped — 4715 B under scaled cap 5000 B (Step 5c/5d not triggered).

## MEM_REGISTRY Archival / Promoted-Row Trim
mem-registry-archive.ts: no-op (no live REMOVED rows). mem-registry-trim.ts: no promoted rows proposed (37/37 already pointers); previously rejected 0; contentCoverage empty. Registry 7622 B vs scaled cap 7531 B (91 B over; 3 rows with unrecognized pointer encoding get 150 B allowance) — unchanged from prior cycle.

## MISTAKES.md
80 B, under 5000 B — skipped.

## SUMMARY.md Reduction
- Previous final size: 8636 B; post-regeneration size S: 8573 B
- Accepted relocations: none needed; budget 0 used / 0 allowed
- Final size 8573 B, remaining overage 0; stop reason: under cap
- Pointer reconciliation: daily/, reports/ and reflection pointers updated to current files; other pointers unchanged and resolving; no rejected attempts

## CLAUDE.md Reduction
Skipped — 8151 B under 10000 B.

## Reduction Retry Cadence
```consolidation-retry-v1
{
  "version": 1,
  "targets": {
    "CLAUDE.md": {"status": "under-cap", "reason": "under cap", "lastAttemptAt": null, "nextEligibleAt": null, "inputFingerprint": null, "policyVersion": "reduction-retry-v1", "reviewReason": null},
    "memory/SUMMARY.md": {"status": "under-cap", "reason": "under cap", "lastAttemptAt": null, "nextEligibleAt": null, "inputFingerprint": null, "policyVersion": "reduction-retry-v1", "reviewReason": null}
  }
}
```

## Daily Log Compliance
- Coverage (last 7d): 3/3 (100%) session-days logged (12-07, 12-12, 12-14) ✅
- Today's log: no user sessions before this consolidation — not applicable
- Continuous appends: archived days each hold distinct timestamped entries ✅
- Retention: today + yesterday-or-latest preserved; TODAY.md has today's header ✅
- Empty/trivial logs: 0 empty (logs are maintenance stubs, expected for an idle brain)
- @memory/SUMMARY.md and @memory/TODAY.md imports present in CLAUDE.md ✅
- Gaps: none

## MEM Audit
- Total keys: 37 live rows (+2 archived)
- ACTIVE: 37, OBSOLETE: 0, REMOVED: 0 live
- New this cycle: 0; Obsoleted this cycle: 0
- Integrity: ✅ all ACTIVE keys found in content files (registry rows are pointers; no decrease vs prior run)
- Sequence (legacy IDs only): ✅ no unexplained gaps (archived MEM-1, MEM-37)

## Memory Catalog Audit
- Status: complete; measured 2026-12-14T03:31:14.878Z; index paths attempted: SUMMARY.md, index.md
- Total tier files: 13; catalogued 13; uncatalogued 0/13; missing paths: none

## Memory Metrics
| File | Size (bytes) | Threshold | Status |
|------|-------------|-----------|--------|
| CLAUDE.md | 8151 | 10000 | :white_check_mark: |
| SUMMARY.md | 8573 | 9000 | :white_check_mark: |
| LEARNINGS.md | 4715 | 5000 (scaled, 12 entries) | :white_check_mark: |
| MEM_REGISTRY.md | 7622 | 7531 (scaled, 37 rows) | :warning: 91 B over |
| PREFERENCES.md | 93 | 5000 | :white_check_mark: |
| MISTAKES.md | 80 | 5000 | :white_check_mark: |
| TODAY.md | 55 | — | — |

## Rescue Branches / Push Health
git ls-remote for own conflict/ refs succeeded: 0 refs. Push health: 3 unpushed commits at query time (pre-push, normal), upstream present. Skills report: 6 not-discovered (shared/local submodule layout), lint reports nested-skill notices; no sync candidates.

## Consequences
- ✅ SUMMARY.md fresh, under cap; daily logs continuous 12-07..12-14; three expired stub logs retired.
- ⚠️ MEM_REGISTRY.md remains 91 B over scaled cap with no mechanical reduction available; FLOWBREW_API_TOKEN workspace-mismatch blocker still awaits a human owner.
- ⚠️ Consolidation has promoted nothing for 3 consecutive cycles; no user sessions since 2026-09-25.

Commit: fb2ded4835664b4d5fbb315250697e0d1cb5ee49

## Tier Inventory

```json
{
  "version": 1,
  "tiers": [
    {
      "tier": "core",
      "status": "present",
      "count": 3,
      "bytes": 4888,
      "files": [
        {
          "path": "core/LEARNINGS.md",
          "bytes": 4715
        },
        {
          "path": "core/MISTAKES.md",
          "bytes": 80
        },
        {
          "path": "core/PREFERENCES.md",
          "bytes": 93
        }
      ]
    },
    {
      "tier": "semantic",
      "status": "present",
      "count": 8,
      "bytes": 31247,
      "files": [
        {
          "path": "semantic/flowbrew-platform-bugs-open.md",
          "bytes": 5178
        },
        {
          "path": "semantic/flowbrew-platform-bugs-resolved.md",
          "bytes": 6131
        },
        {
          "path": "semantic/flowbrew-platform-codegen-gaps.md",
          "bytes": 2814
        },
        {
          "path": "semantic/flowbrew-platform-mcp-and-sdk.md",
          "bytes": 5040
        },
        {
          "path": "semantic/flowbrew-platform-reference.md",
          "bytes": 2758
        },
        {
          "path": "semantic/sst-stepfunctions-deploy-gotchas.md",
          "bytes": 4251
        },
        {
          "path": "semantic/sst-stepfunctions-iam-and-map.md",
          "bytes": 2295
        },
        {
          "path": "semantic/sst-stepfunctions-jsonata.md",
          "bytes": 2780
        }
      ]
    },
    {
      "tier": "episodic",
      "status": "present",
      "count": 29,
      "bytes": 136144,
      "files": [
        {
          "path": "episodic/archive/consolidation-history-2026-H2.md",
          "bytes": 1521
        },
        {
          "path": "episodic/archive/learnings-2026-H2.md",
          "bytes": 1905
        },
        {
          "path": "episodic/flowbrew-email-to-slack-approval-gate-2026-09-23.md",
          "bytes": 5228
        },
        {
          "path": "episodic/flowbrew-email-to-slack-campaign-2026-09-22.md",
          "bytes": 5342
        },
        {
          "path": "episodic/flowbrew-onboarding-2026-09.md",
          "bytes": 24601
        },
        {
          "path": "episodic/flowbrew-subworkflow-testing-2026-09-18.md",
          "bytes": 7137
        },
        {
          "path": "episodic/orphaned-consolidation-2026-09-20.md",
          "bytes": 2156
        },
        {
          "path": "episodic/reflection-2026-04-21.md",
          "bytes": 469
        },
        {
          "path": "episodic/reflection-2026-04-24.md",
          "bytes": 1669
        },
        {
          "path": "episodic/reflection-2026-04-27.md",
          "bytes": 2583
        },
        {
          "path": "episodic/reflection-2026-08-11.md",
          "bytes": 3912
        },
        {
          "path": "episodic/reflection-2026-08-14.md",
          "bytes": 5023
        },
        {
          "path": "episodic/reflection-2026-08-18.md",
          "bytes": 6321
        },
        {
          "path": "episodic/reflection-2026-08-21.md",
          "bytes": 6799
        },
        {
          "path": "episodic/reflection-2026-09-13.md",
          "bytes": 6876
        },
        {
          "path": "episodic/reflection-2026-09-16.md",
          "bytes": 7046
        },
        {
          "path": "episodic/reflection-2026-09-19.md",
          "bytes": 9371
        },
        {
          "path": "episodic/reflection-2026-09-23.md",
          "bytes": 9277
        },
        {
          "path": "episodic/reflection-2026-10-17.md",
          "bytes": 1726
        },
        {
          "path": "episodic/reflection-2026-10-24.md",
          "bytes": 1174
        },
        {
          "path": "episodic/reflection-2026-10-31.md",
          "bytes": 1167
        },
        {
          "path": "episodic/reflection-2026-11-07.md",
          "bytes": 1060
        },
        {
          "path": "episodic/reflection-2026-11-14.md",
          "bytes": 959
        },
        {
          "path": "episodic/reflection-2026-11-21.md",
          "bytes": 928
        },
        {
          "path": "episodic/reflection-2026-11-28.md",
          "bytes": 902
        },
        {
          "path": "episodic/reflection-2026-12-05.md",
          "bytes": 949
        },
        {
          "path": "episodic/reflection-2026-12-12.md",
          "bytes": 967
        },
        {
          "path": "episodic/sst-stepfunctions-test-campaign-2026-08-11.md",
          "bytes": 3126
        },
        {
          "path": "episodic/stepforge-multi-team-distribution.md",
          "bytes": 15950
        }
      ]
    },
    {
      "tier": "procedural",
      "status": "present",
      "count": 2,
      "bytes": 2769,
      "files": [
        {
          "path": "procedural/flowbrew-mcp-via-curl.md",
          "bytes": 792
        },
        {
          "path": "procedural/sst-stepfunctions-smoke-test-tiers.md",
          "bytes": 1977
        }
      ]
    }
  ],
  "totalFiles": 42,
  "totalBytes": 175048
}
```
