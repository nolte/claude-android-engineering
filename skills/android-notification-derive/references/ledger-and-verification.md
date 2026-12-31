# Notification ledger and verification

The persistent artifact and the proof. Distilled from `spec/android/notifications-alerting/`
§C (ledger), §E (delivery), §G (degradation), and §H (verification); the spec wins on any
conflict.

## Table of contents

- [The ledger](#the-ledger) — column contract, row template, retirement rows
- [Verification](#verification) — required states, delivery states, foreground-service rows,
  instrumented assertions, what does not count

## The ledger

Path: `project/notification-ledger.md`, alongside `project/permissions-ledger.md` and
`project/backend-requirements/`. One row per business event. **A row with an empty column is
not admitted, and no code is written for an event that lacks a row.**

A row whose outcome is **no channel** carries `none` in every column that presupposes one
(channel, category, visibility, delivery, grouping, dismissal, degradation) and is still complete: a
silence, presence, or ambient row on its classification, gate, in-app path, and test hook; a
refusal or gap row on its classification and gate alone, because nothing is implemented and
there is nothing to hook a test to.

### Column contract

| Column | Content |
|---|---|
| `Event` | the business event in one sentence, stated as something that happens to or for the user |
| `Classification` | all six axes (`SKILL.md` step 2), comma-separated |
| `Gate` | the gate that matched |
| `Rejected` | the cheaper gate *above* the matched one that was rejected **and the reason** — `n/a` for gates 1, 3, 8, and 9, which either are the cheap outcome (silence, presence) or produce nothing by policy (refusal, gap) |
| `Channel` | channel ID, user-visible name, and importance (or `none` for a no-channel outcome) |
| `Category` | the `setCategory()` constant |
| `Visibility` | lock-screen visibility — `PUBLIC`, `PRIVATE` with a public version, or `SECRET` — and the sensitivity classification (`spec/android/security/` §A) it applied |
| `Delivery` | `local`, `scheduled`, or `pushed`; a row fed by periodic polling is `scheduled (polled)` and states its traits below; where a server-rendered string is unavoidable, note it here with the language it was rendered in (§E) |
| `Presence behaviour` | what happens in each of the three presence cases |
| `Grouping` | group key plus summary behaviour (`GROUP_ALERT_*`, summary ID), or `single` where only one of this kind can be active |
| `Update key` | the stable notification ID or tag an update of the same event re-posts under (never a fresh notification per update); `n/a` only for a no-channel outcome |
| `Dismissal` | auto-cancel, timeout, or explicit cancel — and what makes the notification stale |
| `Degradation` | what the user sees when notifications are off or the channel is blocked |
| `In-app path` | where the same information lives in the app, independently of the notification |
| `Permissions` | those handed to `android-permissions-derive`, or `none` |
| `Test hook` | the test that proves this row |

A **`scheduled (polled)`** row (§E) states:

- **Always: the interval is a target, not a promise.** It is the *minimum* time between runs, never
  below 15 minutes; constraints and Doze delay or skip a run. The in-app path shows the time of the
  last successful poll.
- **Server in the local network: nothing arrives away from it.** The next successful poll catches
  up on what was missed.
- **Server in the local network: a missing `ACCESS_LOCAL_NETWORK` is silent**
  (`spec/android/permissions/` §F). The in-app path names the missing permission.
- **Server in the local network: a foreign network can reuse its private address for a stranger's
  device.** TLS with server validation applies unchanged (`spec/android/security/` §C).

If the event matched the interrupt gate, polling can't meet its minutes-scale claim: raise the
conflict per `spec/android/backend-contract/` §E.

### Row template

```markdown
| Column | Value |
|---|---|
| Event | Order shipped |
| Classification | third-party origination; out-of-app presence; soon; acknowledgement; mild inconvenience; point event |
| Gate | 6 — Await |
| Rejected | 3 — Presence: the event's relevance outlives the session in which it arrives, so it is not decided by where the user happens to be looking; 5 — Interrupt: a shipping update has no minutes-scale consequence, so the chain fell through to 6 |
| Channel | `orders_shipping` / "Shipping updates" / `IMPORTANCE_DEFAULT` |
| Category | `CATEGORY_STATUS` |
| Visibility | `VISIBILITY_PRIVATE` with a public version ("An order was updated") — order contents classified sensitive |
| Delivery | pushed (data message; a missed message is recovered by the order sync on next foreground; text rendered on device from event key + parameters) |
| Presence behaviour | on the order screen: inline state only, no notification. Elsewhere in the app: notification, silent. Out of app: notification with sound. |
| Grouping | `orders` group with a constant-ID summary; `GROUP_ALERT_SUMMARY` |
| Update key | notification ID derived from the order ID |
| Dismissal | auto-cancel on tap; cancelled when the order screen is opened; stale once delivered |
| Degradation | the order list shows the shipping state with a "notifications are off" hint and a settings route |
| In-app path | order detail screen, shipping section |
| Permissions | `POST_NOTIFICATIONS` — handed over 2026-08-16 |
| Test hook | `OrderNotificationTest#shippedEvent_postsToShippingChannel_andLandsOnOrderDetail` |
```

### Retirement rows

Importance is immutable after channel creation, so a reclassification is a **new** channel.
Record the retirement in the same file so a later reader does not resurrect it:

```markdown
| Column | Value |
|---|---|
| Event | Order shipped (retired 2026-08-16) |
| Retired channel | `orders_shipping_v1` / `IMPORTANCE_HIGH` |
| Reason | reclassified from interrupt to await: missing a shipping update within minutes has no safety, money, or data consequence |
| Successor | `orders_shipping` |
```

## Verification

Run all of these for every row before reporting the operation complete.

### Required states (rows that carry a channel)

| State | How to establish | Expected |
|---|---|---|
| granted, delivered | `adb shell pm grant <pkg> android.permission.POST_NOTIFICATIONS` | notification appears on the declared channel with the declared importance |
| permission denied | `adb shell pm revoke <pkg> android.permission.POST_NOTIFICATIONS` | no notification; the row's in-app path carries the information |
| channel blocked | set the channel to "None" in system settings, or read back `getImportance()` after the user disabled it | `notify()` succeeds silently; the app detects it and degrades per the row |

The permission-flag commands are owned by `spec/android/adb-workflows/` and specified for this
permission in `spec/android/permissions/` §I. `pm clear-permission-flags` returns the
permission to its never-asked state.

### Delivery states (scheduled and pushed rows)

Run each block below as one script file, not line by line: `trap … EXIT` fires when the script
ends, so it restores the device even when an assertion fails. In an interactive shell it fires
only when that shell closes.

```bash
#!/usr/bin/env bash
set -euo pipefail
pkg="$1"
trap 'adb shell dumpsys deviceidle unforce || true; adb shell am set-inactive "$pkg" false || true' EXIT
adb shell dumpsys deviceidle force-idle deep  # enter Doze
deep="$(adb shell dumpsys deviceidle get deep | tr -d '\r')"
[ "$deep" = IDLE ] || { echo "not in deep Doze: $deep" >&2; exit 1; }
# … trigger the event
adb shell dumpsys deviceidle unforce
# … assert the notification is late at most, not lost
adb shell am set-inactive "$pkg" true       # app standby
# … trigger the event
adb shell am set-inactive "$pkg" false
# … assert the same again
```

For every scheduled row on WorkManager (not `AlarmManager`), also open a maintenance window.
Entering and leaving Doze only shows that the job is held back, not that it runs while the
device stays idle:

```bash
#!/usr/bin/env bash
set -euo pipefail
trap 'adb shell dumpsys deviceidle unforce || true' EXIT
adb shell dumpsys deviceidle force-idle deep
deep="$(adb shell dumpsys deviceidle get deep | tr -d '\r')"
[ "$deep" = IDLE ] || { echo "not in deep Doze: $deep" >&2; exit 1; }
# … enqueue the work; assert it is held back
state=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  state="$(adb shell dumpsys deviceidle step deep)"
  case "$state" in *"Stepped to deep: IDLE_MAINTENANCE"*) break ;; esac
done
case "$state" in
  *"Stepped to deep: IDLE_MAINTENANCE"*) ;;
  *) echo "no maintenance window: $state" >&2; exit 1 ;;
esac
# … assert the waiting job runs
```

Both scripts check the state because `force-idle` only prints "Unable to go deep idle" when it
fails, and the assertions could then pass without Doze. The bound of ten is needed because, while
an alarm clock is upcoming, the step returns the device to its active or inactive state instead.

Check a polled row through a one-off request running the same worker, because a periodic job waits
in the window only once its interval has elapsed. The trial (one Pixel 7a, Android 17) covered a
one-off job only; how far apart real windows are stays untested.

The assertion is **not lost, only late**: a pushed row recovers a missed message by state sync
on next foreground, so the test drives the app to foreground and asserts the state is correct
even when the message never arrived.

### Foreground-service rows

```bash
adb shell cmd activity stop-app <pkg>       # simulates the Task Manager Stop
```

Stopping sends no callback; detect it afterwards via `ApplicationExitInfo` with
`REASON_USER_REQUESTED`, and assert no orphaned work remains. Where the type is `dataSync` or
`mediaProcessing`, make the six-hour budget testable in minutes:

```bash
adb shell am compat enable FGS_INTRODUCE_TIME_LIMITS <pkg>
adb shell device_config put activity_manager data_sync_fgs_timeout_duration <ms>
```

Assert that `onTimeout()` stops the service; failing to stop within a few seconds crashes the
app with a `RemoteServiceException`.

### Instrumented assertions

UI Automator is the only supported framework that sees system UI outside the app under test —
use it to assert the notification appears, carries its actions, and opens the right
destination. Where the assertion target is the app's own *decision* rather than the system
rendering, test the channel-selection function directly as a pure unit instead; it is faster
and it is the part that encodes the gate chain.

Verify the content intent's destination as a navigation test per
`spec/android/test-automation/`: a notification that opens the wrong screen fails silently in
production.

### What does not count

- A manual observation on one device is not coverage for a row whose classification claims a
  time-critical consequence.
- A green `notify()` call is not evidence of delivery: a blocked channel accepts it and shows
  nothing.
