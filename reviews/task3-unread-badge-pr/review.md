# Review: Task 3, PR #311 `feat(inbox): unread notifications badge`

**Verdict: request changes.** Confidence: high. I reproduced every major finding below by running the PR's code under fake timers.

**Deciding reason:** `start()` is called every time the badge is created, and nothing ever stops it. A user who opens the Inbox and Projects pages 40 times in a day ends up with 40 pollers running in parallel. The headline claim, "polling pauses while the tab is hidden", is not implemented: visibility is checked once, at start. One 503 during a deploy stops polling for good.

---

## Evidence

I ran everything from `C:/Users/esky/claude/a-op` with Vitest 4.1.12, unless a finding is marked *reasoned*.

1. **PR tests:** `node scripts/vitest.mjs run practice/ex4-mock-trial/task3` gave 6 passed, 0 failed (2 service tests, 4 `badgeLabel` cases). This matches the PR description.
2. **Probe:** I wrote a temporary spec at `a-op/_probe/task3.probe.spec.ts` and deleted it after the run. It drove `UnreadCountService` with a fake API and a fake visibility, under `vi.useFakeTimers()`. `POLL_MS` is 30,000 ms. Output:

| Probe | Setup | Result |
|---|---|---|
| Probe P1 | `start()` called 5 times (5 badge mounts), advance 30 s | **5** API calls in one interval |
| Probe P2 | hidden at `start()`, then visible, advance 10 min | **0** calls, `count()` stays `null` |
| Probe P3 | visible at `start()`, then hidden, advance 10 min | **20** calls while hidden |
| Probe P4 | 2nd response is an error, then healthy, advance 5 min | **2** calls in total, subscription `closed = true`, error thrown uncaught |
| Probe P5 | `start()`, advance 29.999 s | `count()` is still `null` |
| Probe P6 | `badgeLabel(98 / 99 / 100)` | `98` / **`99+`** / `99+` |
| Probe P7 | real component created; count arrives at t = 30 s; a second component created at t = 45 s | first component: `""` at 0 s, `"3"` at 30 s. Second: **`"3"` immediately** |

Probe P7 was a second temporary spec (`a-op/_probe/task3-remount.probe.spec.ts`, deleted after the run). It constructs the real `NotificationBadgeComponent` inside `runInInjectionContext`, calls `ngOnInit`, and reads `label()`. It does not render the template or go through the router.

---

## 1. Findings

Most severe first.

### F1. Every badge mount starts another poller, and none is ever stopped. **Blocker**

- **Files:** [notification-badge.component.ts:19-21](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/notification-badge.component.ts) and [unread-count.service.ts:19-27](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/unread-count.service.ts).
- **Code:** `UnreadCountService` is `providedIn: 'root'`, so one instance lives for the whole tab. `ngOnInit` calls `this.unread.start()`, which subscribes to a new `interval` each time. The component throws away the returned `Subscription`, and it has no `ngOnDestroy`. Nothing in the service checks whether a poller is already running.
- **Scenario:** the user moves between Inbox and Projects. Each visit creates the badge and so starts one more interval, and leaving destroys the component but not the interval. Probe P1 shows 5 mounts producing 5 requests per 30 s.
- **Frequency:** every navigation to Inbox or Projects, for every user. The task says users switch "many times a day" and keep the tab open all day. After 40 switches, one tab sends 40 requests every 30 s (80 per minute) instead of 2 per minute. The cost grows without bound until the tab is closed, and the time pollers fire at drifts apart, so the badge also updates at irregular moments.
- **Why blocker:** it hits every user, every day, and one tab's request rate keeps growing for as long as the tab stays open (40 visits → 80 requests a minute). It also defeats the PR's stated goal of saving requests.
- **Fix:** make `start()` idempotent: keep one shared poller with a reference count, or start it once in the service. Also stop it when the last badge is destroyed (`DestroyRef` / `takeUntilDestroyed`).

### F2. A tab that is hidden when the badge mounts never polls. **Major**

- **File:** [unread-count.service.ts:20-22](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/unread-count.service.ts).
- **Scenario:** a user clicks an email link and the app opens in a background tab on the Inbox page. `start()` sees `isHidden() === true` and returns `undefined`. Nothing subscribes to visibility changes, so when the user switches to the tab, nothing restarts polling. Probe P2 shows 0 calls over 10 minutes after the tab became visible, and `count()` stays `null`.
- **What the user sees:** no badge at all. That looks the same as "0 unread", so the user is told there's nothing new when there may be. It lasts until they navigate to another page that has the badge, and that navigation calls `start()` again while visible.
- **Frequency:** every time the app is opened in a background tab. The task says that's how "many" users open it.
- **Fix:** the visibility stream from F4. Polling starts the moment the tab becomes visible.

### F3. One failed request ends polling for the rest of the visit. **Major**

- **File:** [unread-count.service.ts:24-26](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/unread-count.service.ts).
- **Code:** there's no `catchError` on the inner `this.api.unreadCount()`, and no `error` handler in `subscribe`. An HTTP error travels through `switchMap` and terminates the outer `interval`.
- **Scenario:** a deploy causes a 503. Probe P4 shows exactly 2 calls, `closed = true`, and the error rethrown as unhandled. In a browser that's an uncaught error in the console or error tracker. The badge then freezes on its last value and stops updating, with no sign that it's stale.
- **Frequency:** "a few times a day" for each deploy, and it hits every open tab at the same moment, so nearly every all-day user several times a day. The badge stays frozen until the user next mounts a badge. Someone who stays on the Inbox all afternoon is frozen for the whole afternoon. This one masks F1 somewhat: a deploy kills all the leaked pollers at once.
- **Fix:** `switchMap(() => api.unreadCount().pipe(catchError(() => EMPTY)))`, so one failed poll is skipped and the next tick retries.

### F4. Polling never pauses once the tab is hidden. **Major**

- **File:** [unread-count.service.ts:18-27](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/unread-count.service.ts).
- **Scenario:** the user opens the app, works, then switches to another tab and leaves this one in the background for hours. Visibility is only read inside `start()`, and the interval never checks it again. In probe P3 I started the service while the tab was visible, set it to hidden, and advanced the fake clock 10 minutes (20 periods). It made 20 calls, one every 30 s, the same rate as when visible. A working pause would give 0. With F1 on top, it's N times that.
- **Frequency:** every user, for most of the day, given "people keep the app open in a tab all day".
- **Why major and not minor:** each request is cheap. But this is the PR's headline feature ("pauses while the tab is hidden, to save requests and battery"), and it does nothing in the most common case. F2 and F4 are the two halves of one root cause: visibility is a one-time check, not a stream. I list them separately because the user-visible effects differ. F2 shows a wrong badge; F4 wastes requests.
- **Fix:** drive polling from visibility changes (`visibilitychange` → `switchMap` to `timer(0, POLL_MS)` when visible and `EMPTY` when hidden). That fixes F2 and F4 together, and gives an immediate refresh when the tab comes back.

### F5. The first count arrives 30 s after start. **Minor**

- **File:** [unread-count.service.ts:24](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/unread-count.service.ts).
- **Code:** `interval(POLL_MS)` emits for the first time after one full period. Probe P5: `count()` is `null` at 29.999 s.
- **Scenario:** the user opens the app on the Inbox page. For the first 30 s there's no badge, even with unread items.
- **Frequency:** once per tab session, on the first badge mount. The root service keeps `count` across navigations, and nothing resets it, so later mounts show the last value right away. Probe P7 confirms this: a second badge created at t = 45 s shows "3" immediately.
- **Fix:** `timer(0, POLL_MS)` instead of `interval(POLL_MS)`, as in the F4 fix.

### F6. A count of exactly 99 shows "99+". **Minor**

- **File:** [badge-label.ts:6](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/badge-label.ts).
- **Code:** `count >= 99 ? '99+'`. The doc comment on line 1 says "the number up to 99, then '99+'", and the usual convention is that 99 shows as "99". Probe P6: `99 → "99+"`.
- **Scenario:** a user with exactly 99 unread sees "99+", which suggests more than 99.
- **Frequency:** rare. It only happens while the count is exactly 99. The tests don't cover the boundary: they jump from 5 to 150.
- **Why minor:** the badge shows a wrong label, but only at exactly 99.
- **Fix:** `count > 99`.

**Things I checked and do not count as findings:** `switchMap` cancels a request that's still in flight when the next tick fires. With a cheap endpoint and a 30 s period, that's the right choice. A negative count would render as "-1", but the API has no reason to return one (*reasoned*, not tested).

---

## 2. The PR description

The description doesn't match the code:

- **"Polling pauses while the tab is hidden, to save requests and battery."** Not true. Polling is skipped if the tab is hidden at the moment `start()` runs, and then it never starts (F2). If the tab is visible at start, it keeps polling while hidden (F4). In neither case is anything paused and then resumed.
- **"polls `GET /api/notifications/unread-count` every 30 seconds"**: true for one mount. In real use it's N requests every 30 s after N page visits (F1). Polling also stops completely after the first error (F3).
- **"exposes the latest count as a signal"**: after a 503 the signal holds a stale count for good (F3). Before the first response, it holds `null` for 30 s (F5).
- **"capped at '99+'"**: true, but the cap starts at 99 rather than 100 (F6). That's a small mismatch.
- **"Tests added for the service and the label. All pass."**: true. I ran them and got 6/6 passing. But the hidden-tab test only covers the trivial case (see §3), so "pauses while hidden" is claimed and looks tested when it isn't.

---

## 3. The tests

The two service tests in [unread-count.service.spec.ts](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/unread-count.service.spec.ts) pass, but each one checks only its easiest case:

- `updates the count after each poll` (lines 29-38) advances exactly one period and checks 1 call. It never advances a second period. It never calls `start()` twice, so it can't see F1. It never returns an error, so it can't see F3.
- `does not poll while the tab is hidden` (lines 40-50) sets `hidden = true` before `start()` and never changes it. **The smallest wrong implementation that passes it is the PR's own code:** check visibility once and return early. It cannot tell "pauses while hidden" apart from "never starts if hidden". Even `start() { return undefined; }` passes this test, and only the first test catches that.
- Nothing tests the component, its lifecycle (mount, destroy, mount again), or the label boundary at 99/100.

Tests I would add:

1. `start()` twice (or mount, destroy, mount) → exactly 1 call per 30 s.
2. The last badge is destroyed → 0 calls after that.
3. Hidden at start, then visible → polls (right away, ideally), and `count()` gets set.
4. Visible, then hidden for 3 periods → 0 calls while hidden. Visible again → polling resumes.
5. One response errors, the next succeeds → polling continues, `count()` updates, and no unhandled error.
6. `start()` → `count()` set without waiting a full 30 s (first poll immediate).
7. Two periods advanced with different responses → `count()` holds the latest one. The current test name says "after each poll" but checks one poll.
8. `badgeLabel(99)` → `"99"`, and `badgeLabel(100)` → `"99+"`.

---

## 4. Verdict

**Request changes.**

To the author: the service needs one shared poller that the badge component cannot multiply. Make `start()` idempotent, or own the poller in the service, and tie its teardown to `DestroyRef`. Visibility should be a stream that pauses and resumes polling, not a check made once at start, and a failed request should skip that tick (`catchError` inside `switchMap`) rather than end polling. Please add the lifecycle, visibility-toggle and error tests from §3, which fail against the current code, and change the description so it doesn't claim pausing until the code does it.

This isn't a close call. F1 through F4 each happen daily in the usage described.

---

## 5. What's fine

**Using OnPush with a signal in the template is correct, though a reviewer might wrongly flag it.** The count changes from a timer outside any component input, and with OnPush the usual worry is "the view won't update". But the template reads `label()`, a `computed` over the service's `count` signal ([notification-badge.component.ts:9-10, 17](../../../a-op/practice/ex4-mock-trial/task3-unread-badge-pr/src/notification-badge.component.ts)). Angular tracks signals read in a template and marks an OnPush view for check when they change. No `markForCheck`, `async` pipe or zone work is needed. Putting `count` in the root service is also right in itself: the badge shows the last known value immediately each time it's created on Inbox or Projects. The bug is how polling starts and stops, not where the state lives. *I reasoned the OnPush part from Angular's signal semantics and did not render the component. Probe P7 confirms that a newly created badge's `label()` holds the last value.*

---

## Verified vs reasoned

- **Verified by running:** that the 6 PR tests pass. F1 (probe P1), F2 (probe P2), F3 (probe P4: stops, closes, error unhandled), F4 (probe P3), F5 (probe P5, and probe P7 for its frequency), F6 (probe P6).
- **Reasoned, not run:** rendering the template, mounting through Angular's router, and how OnPush picks up the signal. That a browser surfaces the F3 error as an uncaught console error (under fake timers, Vitest rethrew it from `advanceTimersByTime`). The request-rate arithmetic in F1 (40 visits → 80 requests per minute) is extrapolated from probe P1's one-request-per-mount-per-period result.

## Model failure note

- **Model:** unspecified ("an AI coding agent").
- **Pattern:** a headline feature was claimed and backed by a test that only covers its trivial case. "Pauses while hidden" is tested only as "hidden from the very start". "All pass" is true and was offered as evidence for behavior the tests never check.
- **Related pattern:** a lifecycle-blind design. `start()` returns a `Subscription` the caller is expected to manage, while the only caller is a component that is created and destroyed over and over.
