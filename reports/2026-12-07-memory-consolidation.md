# Maintenance Report: memory-consolidation
date: 2026-12-07
trigger: heartbeat

## Context
Idle-overdue check-in: guard forced the run (last ran 171h ago; last 2 reports promoted nothing; idle fallback 168h).

## What happened
Started marker, archived TODAY.md into per-date daily logs (11-30 appended; 12-05, 12-07 created), found no [MEM]/[REMEMBER] tags and no new content, regenerated SUMMARY.md, appended consolidation-history record, deleted two 30+-day-old stub daily logs and four 30+-day-old reports. Reflection not due (2d < 3d). No Slack output (no ask).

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
- Actions: 8 KEEP (reviewed 2026-12-07; no newer evidence contradicts them)
- Oversized (>100 lines): 0 (max 93 lines); Split outcome: justified no-split — largest file flowbrew-platform-bugs-resolved.md is 93 lines, cohesive, under trigger
- Merges: 0

## LEARNINGS.md Reduction
Skipped — 4715 B under scaled cap 5000 B (Step 5c/5d not triggered).

## MEM_REGISTRY Archival / Promoted-Row Trim
mem-registry-archive.ts: no-op (no live REMOVED rows; 2 already archived). mem-registry-trim.ts: no promoted rows proposed (37/37 already pointers); previously rejected 0; contentCoverage empty.

## MISTAKES.md
80 B, under 5000 B — skipped.

## SUMMARY.md Reduction
- Previous final size: 8629 B; post-regeneration size S: 8636 B (date/pointer refresh only)
- Accepted relocations: none needed; budget 0 used / 0 allowed
- Final size 8636 B, remaining overage 0; stop reason: under cap
- Pointer reconciliation: daily/ and reports/ pointers updated to current files; core/semantic/episodic pointers unchanged and resolving; no rejected attempts

## CLAUDE.md Reduction
Skipped — 8151 B under 10000 B.

## Reduction Retry Cadence
```consolidation-retry-v1
{
  "version": 1,
  "targets": {
    "CLAUDE.md": {
      "status": "under-cap",
      "reason": "under cap",
      "lastAttemptAt": null,
      "nextEligibleAt": null,
      "inputFingerprint": null,
      "policyVersion": "reduction-retry-v1",
      "reviewReason": null
    },
    "memory/SUMMARY.md": {
      "status": "under-cap",
      "reason": "under cap",
      "lastAttemptAt": null,
      "nextEligibleAt": null,
      "inputFingerprint": null,
      "policyVersion": "reduction-retry-v1",
      "reviewReason": null
    }
  }
}
```

## Memory Catalog Audit
- Status: complete
- Measured at: 2026-12-07T03:31:12.922Z
- Index paths (memory-relative, attempted): "SUMMARY.md", "index.md"
- Total tier files: 13
- Catalogued files (observed): 13
- Uncatalogued: 0/13
- Missing paths:

## MEM Audit
- Total keys: 39 (37 live + MEM-1, MEM-37 archived)
- ACTIVE: 37, REMOVED: 2 (archived)
- New this cycle: 0; Obsoleted: 0
- Integrity: ✅ all ACTIVE keys found in content files; count unchanged vs prior run
- Sequence (legacy IDs only): ✅ gaps explained by archived REMOVED keys

## Memory Metrics
| File | Size (bytes) | Threshold | Status |
|------|-------------|-----------|--------|
| CLAUDE.md | 8151 | 10000 | :white_check_mark: |
| SUMMARY.md | 8636 | 9000 | :white_check_mark: |
| LEARNINGS.md | 4715 | 5000 (scaled, 12 entries) | :white_check_mark: |
| MEM_REGISTRY.md | 7622 | 7531 (scaled, 37 rows) | :warning: 91 B over (3 rows with unrecognized pointer encoding, lines 22-24) |
| PREFERENCES.md | 93 | 5000 | :white_check_mark: |
| MISTAKES.md | 80 | 5000 | :white_check_mark: |
| TODAY.md | 55 | — | — |

## Rescue Branches
git ls-remote origin 'refs/heads/conflict/01KPRZA75X8YGX2QPSB2344N6W-*' exited 0, no refs: count 0, no escalation; no ledger exists/changed. push-health: 3 unpushed local commits (maintenance checkpoints, expected pre-push).

## Skills
brain-skills status/report: 6 not-discovered (local/flowbrew-mcp, shared/*); no sync needed. `lint` flags the same not-discovered entries (unchanged).

## Daily Log Compliance
- Coverage (last 7d): 3/3 (100%) session-days logged (2026-11-30, 12-05, 12-07) ✅
- Today's log: no user sessions before this consolidation — not applicable
- Continuous appends: n/a (idle brain; maintenance entries only)
- Retention: today + yesterday (12-06 had no sessions) preserved ✅
- Empty/trivial logs: 0 non-trivial-by-design (maintenance stubs; idle brain)
- Gaps: none; 12-05 daily file did not exist until Step 0 archived TODAY.md (TODAY.md accumulates between consolidations by design)
- @ imports: @memory/SUMMARY.md and @memory/TODAY.md present in CLAUDE.md ✅

## Changes
- MODIFY memory/TODAY.md, memory/SUMMARY.md, memory/daily/2026-11-30.md, memory/episodic/archive/consolidation-history-2026-H2.md
- CREATE memory/daily/2026-12-05.md, memory/daily/2026-12-07.md
- DELETE memory/daily/2026-10-31.md, memory/daily/2026-11-02.md (30+ days old)
- DELETE reports/2026-10-24-memory-reflection.md, 2026-10-26-memory-consolidation.md, 2026-10-31-memory-reflection.md, 2026-11-02-memory-consolidation.md (30+ days old, preserved in git history)

## Decisions
Deleted memory/daily/2026-10-31.md and 2026-11-02.md because they held only maintenance stub lines (no promotable content); 2026-11-07 is exactly 30 days and kept. Kept all 8 semantic files (reviewed, still accurate). Left MEM_REGISTRY 91 B over cap: excess is structural pointer-encoding allowance on rows 22-24, not trimmable narrative.

## Consequences
- ✅ Memory catalog complete (0/13 uncatalogued); SUMMARY stays under cap (8636 B).
- ⚠️ MEM_REGISTRY.md remains 91 B over its scaled cap until pointer encoding on rows 22-24 is normalized.
- ⚠️ Idle brain: last 5 consolidations promoted nothing; cycles are check-ins only.

Commit: see git log (checkpoint `steps 10-12`)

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
      "count": 28,
      "bytes": 134871,
      "files": [
        {
          "path": "episodic/archive/consolidation-history-2026-H2.md",
          "bytes": 1215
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
  "totalFiles": 41,
  "totalBytes": 173775
}
```
