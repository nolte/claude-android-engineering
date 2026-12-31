---
artifact-type: issue-orchestration-analysis
repo: "nolte/claude-android-engineering"
issue: "51"
classification: "spec-change"
secondary-classes: [docs]
route: "direct"
status: approved
created: "2026-12-31"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Repository**: nolte/claude-android-engineering
- **Issue**: #51 — Work device-trial findings on background LAN access into the Android skills
- **URL**: https://github.com/nolte/claude-android-engineering/issues/51
- **Labels**: enhancement, spec, skills
- **Linked items**: none; no comments
- **Prior art checked**: no open PR, no PR mentioning the issue, no `project/features/` or `project/roadmap.md`
- **Trust**: the author is the repository owner and operator (`nolte`)
- **Requirements gate**: `project/requirements/android-engineering-skills.md`, `U_gate` 0.8, meets `τ_high` 0.8; REQ-16, REQ-19, REQ-20, and REQ-21 own the touched skills
- **Working copy**: `~/repos/.worktrees/claude-android-engineering/issue-51-lan-findings`, branch `feat/android-background-lan-findings` off `f8626d5`; detect=104; created via fallback `git worktree add -b`; ignore check: ignored=0 on `develop` (`.gitignore:5:/.audits/`), ignored=1 after P0, repair in this branch approved by the operator

## Classification

- **Primary class**: spec-change (confirmed by the operator)
- **Secondary class(es)**: docs
- **Rationale**: four specs gain normative rules; the skill references follow them (spec-first, REQ-6/REQ-17)
- **Asserted cause verified**:
  - Finding 1, timeout: **established**. The platform guide says "TCP Connections will typically result in a **timeout error**" and "Before attempting any local network access, applications must check if the permission has been granted" (developer.android.com/privacy-and-security/local-network-permission, read 2026-12-31). It names no Java exception class.
  - Finding 1, misclassification: **established**. `layer-templates.md` §2 maps `SocketTimeoutException` to `Timeout` and `IOException` to `Offline`; its workers answer both with `Result.retry()`.
  - Finding 1, *denied* on versions that don't know the permission: **established** by P1: AOSP `PermissionManagerServiceImpl.checkSinglePermissionInternalLocked` returns false without a recorded grant, and `ContextCompat` special-cases only `POST_NOTIFICATIONS`.
  - Finding 1, no separate background permission: **unestablished** as a platform guarantee. The guide doesn't mention background use; the trial observed it on one device.
  - Finding 2, "only `for bound-service` proves it": **refuted** as a general rule. The AOSP revision read (March 2025) defines `service` and has no `bound-service`; the spec matches the component `SystemJobService` instead.
  - Finding 2, wording: **established**. `runtime-diagnosis.md:55`, `SKILL.md:118`, and `adb-workflows` §D name `am kill` for state restoration only. They make no false claim; the recipe for a background start is missing.
  - Finding 3, gap: **established**. `ledger-and-verification.md:102-104` only enters and leaves Doze. The Doze guide confirms that jobs run in maintenance windows and that windows get rarer, but doesn't document `deviceidle step`; that command rests on the trial.
  - Finding 4: **established** that the WorkManager debugging guide documents `dumpsys jobscheduler` with required, satisfied, and unsatisfied constraints. The meaning of the two constraint sets rests on the trial; P2 checks AOSP.
  - Finding 5: **established**. §E allows exactly three delivery paths and defines `scheduled` as "the app knows in advance when to tell the user", which doesn't fit polling.

## Scope

- **In scope**: findings 1–5 in specs (en + de) and skill references; the `.gitignore` drift that blocks this artifact
- **Added beyond the issue text**: `spec/android/permissions/` §F, because the skill rule needs a spec behind it; `layer-templates.md`, so generated workers don't retry a missing permission forever
- **Out of scope**: everything the issue lists as not established (window spacing over a real night, periodic work, other vendors, other Android versions)

## Route

- **Decision**: direct
- **Rationale**: one coherent outcome, one PR strand, no roadmap item

## Work packages

### P0 — Make the artifact path trackable

- **Problem statement**: `/.audits/` ignores the orchestration artifact paths
- **Acceptance criteria**: `git check-ignore -q` exits 1 for `.audits/issue-orchestrate/51/analysis.md` and `.audits/issue-batch-integration/probe/analysis.md`, and 0 for another audit report
- **Touched files**: `.gitignore`
- **Specialist**: operator-approved inline repair, precondition of this artifact
- **Depends on**: none

### P1 — Specs: missing local network permission

- **Problem statement**: a missing `ACCESS_LOCAL_NETWORK` looks like an unreachable server, and no spec requires a check before the request or gives the state a place
- **Acceptance criteria**: `permissions` §F states the failure shape, the check before every LAN access (workers included), and the API-level guard; `backend-contract` §B states that the permission is a precondition, no request is sent without it, it's reported as its own state, and it never maps to offline or timeout; the eight cases stay; background use is marked as a trial observation; en and de match
- **Touched files**: `spec/android/permissions/{en,de}.md`, `spec/android/backend-contract/{en,de}.md`, `spec/README.md`
- **Specialist**: nolte-shared:spec
- **Depends on**: P0

### P2 — Spec: proving a background start, and waiting jobs

- **Problem statement**: `adb-workflows` §D covers state restoration but not proof that a job started a dead app, nor why a job is waiting
- **Acceptance criteria**: §D separates the two purposes, requires a `pidof` check after the kill and the `Start proc … for` reason as evidence, names `dumpsys jobscheduler` with the constraints from finding 4 and the quick-Doze trap; the acceptance criteria follow; en and de match
- **Touched files**: `spec/android/adb-workflows/{en,de}.md`, `spec/README.md`
- **Specialist**: nolte-shared:spec
- **Depends on**: P0

### P3 — Spec: maintenance window and polled delivery

- **Problem statement**: §H proves only that a job is held back; §E has no place for a row fed by polling a LAN server
- **Acceptance criteria**: §H requires a maintenance-window step with the command; §E keeps three paths and defines polling as the variant `scheduled (polled)` with its traits (interval is a target, nothing arrives away from home, a missing permission is silent); en and de match
- **Touched files**: `spec/android/notifications-alerting/{en,de}.md`, `spec/README.md`
- **Specialist**: nolte-shared:spec
- **Depends on**: P1

### P4 — Skills: permissions and feature implementation

- **Problem statement**: the skill references don't carry the rules from P1, and the templates retry a missing permission as offline or timeout
- **Acceptance criteria**: `gotchas.md` and `permission-decision-catalog.md` name the failure shape, the check, the guard, and the background observation; the templates and checklist check before the request and don't retry a missing permission; the Doze item points to the notification skill
- **Touched files**: `skills/android-permissions-derive/references/{gotchas,permission-decision-catalog}.md`, `skills/android-feature-implement/references/{layer-templates,flat-layer-checklist}.md`
- **Specialist**: nolte-claude-dev:claude-plugin-developer
- **Depends on**: P1, P3

### P5 — Skills: debugging and notifications

- **Problem statement**: the debugging and notification references lack the recipes from P2 and P3
- **Acceptance criteria**: `runtime-diagnosis.md` and the `SKILL.md` gotcha separate restoration from background start and carry the three-step recipe; `jobscheduler` and its constraints are named; `ledger-and-verification.md` has the maintenance-window step and the polled variant
- **Touched files**: `skills/android-debugging/SKILL.md`, `skills/android-debugging/references/runtime-diagnosis.md`, `skills/android-notification-derive/references/ledger-and-verification.md`
- **Specialist**: nolte-claude-dev:claude-plugin-developer
- **Depends on**: P2, P3

## Existing installations / upgrade / rollback

Health gate: none (Claude plugin). P0–P5: not applicable — touches no persisted state, consumer configuration key, invocation name or artifact path that an installed version reads. The ledger column `Delivery` gains a value; existing rows stay valid.

## Dependency ordering

P0 → P1 → P3 → P4; P0 → P2 → P5 (P5 also needs P3)

## Risks

- One device behind the measurements: recipes cite the trial with its date; a **MUST** on platform behaviour needs a primary source.
- Drift between en and de: `nolte-shared:spec` translates, `spec-readiness-reviewer` checks before the PR.
- The permissions spec is security-related: the diff review gets a security brief.

## Verification

- `task check` and `task docs`; spec readiness review over the four specs; independent diff review
- Kotlin template changes aren't compiled here: the repository has no Android project, and the report says so

## Open questions

none

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| a rejected row held back the rest; the resend notice covered one block reason only | diff review @ 67c1b94 | fixed directly | `layer-templates.md` §8, §2 `ContractMismatch` | none |
| exhausted rows could be drained and sent again in the same run | both re-reviews @ fe0ae88 | fixed directly, with a test | `layer-templates.md` §8 | none |
| comment promised an appended sync that isn't guaranteed | diff re-review @ fe0ae88 | fixed directly | `drainOverLan` | none |
| Doze scripts could pass without entering Doze | diff re-review @ fe0ae88 | fixed directly | `DeviceIdleController` force-idle branch | none |
| BLOCKING: the worker checked deadline and attempts before the permission | diff review @ b26cc1e | fixed directly | `layer-templates.md` §4 `doWork()` vs `backend-contract/en.md:61` | none |
| the deadline pause could extend retries of writes already sent, or restart on every foreground | diff review and security review @ b26cc1e | fixed directly: the deadline starts with the first send | `layer-templates.md:671-678` | none |
| stale permission flag; one-off refresh workers not re-enqueued | diff review @ b26cc1e | fixed directly | `layer-templates.md:655-679` | none |
| the `Start proc` read matched other apps and earlier runs | diff review and security review @ b26cc1e | fixed directly | `runtime-diagnosis.md:70` | none |
| the reason for the check was stronger than its source; the picker exemption was too broad | diff review N5, security review N6 @ b26cc1e | fixed directly | platform guide, `android_getnetworkblockedreason` | none |
| the process-death checklist item lacked `pidof` | diff review @ b26cc1e | fixed directly | `flat-layer-checklist.md:233` | none |
| Doze cleanup, log content limits, test-only `finishAndRemoveTask()`, TLS for LAN backends | security review N2, N4, N5, N7 @ b26cc1e | fixed directly | review file:line entries | none |
| the Doze checklist item named a SHOULD where §H says MUST; §E and §H disagreed | specialist result P4 | fixed directly | `flat-layer-checklist.md:297`, `notifications-alerting/en.md:113` vs `:146` | none |
| provenance lines denied any first-party measurement | specialist result P4 | fixed directly | `permissions/en.md:11` vs §F [R40] | none |
| §4's deadline would fail writes that were never sent | specialist result P4 | fixed directly in `backend-contract` §B and template §8 | `layer-templates.md` §4 `DEADLINE` check | none |
| closed delivery value list lacked the polled variant | specialist result P5 | fixed directly | `git show f8626d5:skills/android-feature-implement/SKILL.md`, line 157 | none |
| C1: the check would have blocked picker connections, which need no permission | readiness review @ a91f124 | fixed directly | `permissions/en.md:106` vs `:107` | none |
| C2: fewer than three sources per platform fact | readiness review @ a91f124 | dismissed | `adb-workflows/en.md` §References: one authoritative primary source per platform fact | none |
| W1–W8, S1–S4, I1: scope, precision, and coverage of the new rules | readiness review @ a91f124 | fixed directly | review file:line entries; `AppStateTrackerImpl.areJobsRestricted` for W7 | none |
| wrong inflection in `notifications-alerting/de.md` §H | readiness review @ a91f124 | fixed directly | `de.md:147` | none |
| unused reference entries in four specs; §E SHOULD overlaps §H MUST in `notifications-alerting` | readiness review @ a91f124 | dismissed: pre-existing, no wrong statement results | review list | none |
| `.gitignore` hid the orchestration artifact paths | precondition check | fixed directly (operator approval) | `git check-ignore -v` → `.gitignore:5:/.audits/` | none |

## Dispatch log

- 2026-12-31 P0 done inline — `git check-ignore -q`: 1, 1, 0 as required
- 2026-12-31 P1, P2, P3 done with nolte-shared:spec — en/de parity checked (headings, bullets, criteria, MUST counts equal)
- 2026-12-31 spec-readiness-reviewer — 2 Critical, 8 Warning, 4 Suggestion, 1 Info; triaged under Findings
- 2026-12-31 P5 done by nolte-claude-dev:claude-plugin-developer — validator 0 Critical; adb commands untested (no device)
- 2026-12-31 P4 done by nolte-claude-dev:claude-plugin-developer — §8 Kotlin type-checked and its test run against stubs, not in an Android project
