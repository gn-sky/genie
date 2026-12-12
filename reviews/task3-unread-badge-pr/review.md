# Review: PR #311 feat(inbox): unread notifications badge

Verdict up front: **request changes**. I found one blocker and three majors. I reproduced all four with probe specs under fake timers (see Evidence).

## 1. Findings

| # | Severity | How often (in the usage described) | Finding |
|---|---|---|---|
| F1 | **Blocker** | On every navigation to Inbox or Projects, so many times a day per user. The cost adds up all day | Each badge mount starts another poll that never stops |
| F2 | **Major** | Every session opened from an email link in a background tab ("many" users) | A tab opened in the background never polls after it becomes visible |
| F3 | **Major** | Every session, whenever the user switches to another tab (all-day open tabs) | Polling does not pause when the tab is hidden after start |
| F4 | **Major** | A few times a day (each deploy), across every open tab | One 503 permanently kills polling and raises an unhandled error |
| F5 | Minor | The first badge mount of each session (and each mount after F2 or F4 leaves `count` at null) | The first count only arrives after 30 s |
| F6 | Nit | Only when the user has exactly 99 unread | 99 shows "99+" instead of "99" |

### F1: Each badge mount starts another poll that never stops (Blocker)
- **Where:** `src/notification-badge.component.ts:19-21` and `src/unread-count.service.ts:19-27`.
- **What:** The service is `providedIn: 'root'` (line 6), so it is a singleton. `start()` creates a new `interval` subscription on every call and keeps no reference to it. The component calls `start()` in `ngOnInit`, throws away the returned `Subscription`, and has no `ngOnDestroy`.
- **Scenario:** The user goes Inbox, Projects, Inbox, Projects, Inbox (5 mounts). I verified this: after 5 mounts, one 30 s window made **5** requests, and the next hour made **600** requests instead of 120. After 50 navigations in a working day, one tab sends 50 requests every 30 s, which is 6,000 an hour. The count stays correct (all subscriptions write the same signal), so nobody notices the bug in the UI. It shows up as server load and battery drain, which is exactly what the PR claims to save.
- **Fix:** Make `start()` idempotent: keep one private subscription and return early if it exists. Or start polling once in the service, for example with a lazily shared observable, instead of from the component. If per-component lifetime is wanted, the component must unsubscribe on destroy (`takeUntilDestroyed` / `DestroyRef`), with ref-counting in the service.

### F2: A tab opened in the background never starts polling (Major)
- **Where:** `src/unread-count.service.ts:20-22`.
- **What:** The service checks visibility once, at `start()`. If the tab is hidden then, it returns `undefined` and never polls again, even after the tab becomes visible.
- **Scenario:** The user clicks an email link, the app opens Inbox in a background tab, and later they switch to it. I verified this: `start()` returned `undefined`, and after the tab was visible for 5 minutes there were **0** calls, `count()` was `null`, and the label was `""`. The badge is missing until the user navigates to another page with the badge. A user who only reads the Inbox never gets one. A missing badge looks like "no unread notifications", so the user is told something false and nothing shows an error.
- **Fix:** Check visibility on each tick instead of once (e.g. `filter(() => !this.visibility.isHidden())` before the `switchMap`). Better still, react to `visibilitychange` so the count refreshes as soon as the tab is shown. That would need an event from `PageVisibility`, which currently only exposes `isHidden()`.

### F3: Polling does not pause when the tab is hidden later (Major)
- **Where:** `src/unread-count.service.ts:18-27`.
- **What:** Nothing in the pipeline reads `isHidden()` after `start()`, so a tab that goes into the background keeps polling.
- **Scenario:** The user opens the app, then switches to another tab for the rest of the morning. I verified this: with the tab visible at `start()` and then hidden, there were **10** calls in 5 minutes, the same as a visible tab. With F1, every leaked subscription keeps polling while the tab is hidden too. This is the headline claim of the PR (see section 2).
- **Fix:** The same per-tick filter as F2 fixes both. I checked a sketch (below) that made 0 calls while hidden.

### F4: One 503 permanently stops polling (Major)
- **Where:** `src/unread-count.service.ts:24-26`.
- **What:** There is no `catchError` inside the `switchMap`, so an HTTP error from `unreadCount()` errors the whole `interval` chain. The subscription closes, and because `subscribe` has no error callback, RxJS reports it as an unhandled error.
- **Scenario:** A deploy makes one request return 503. I verified this: after a good poll (count 3), one failing poll, and then 10 more periods with the API healthy and returning 7, there were **2** calls in total, `count()` stayed at **3** (stale), the subscription was `closed=true`, and `config.onUnhandledError` received `Error: 503 Service Unavailable`. In production, every open tab (people keep it open all day) stops updating at each deploy and shows a stale count until the user navigates. It also logs an uncaught error each time. F1 partly hides this bug, because each navigation starts a fresh poll. Once F1 is fixed, F4 would leave the badge frozen for the rest of the day, so the two must be fixed together.
- **Fix:** `switchMap(() => this.api.unreadCount().pipe(catchError(() => EMPTY)))`, possibly with a log. Keep the last good count on error.

### F5: The first count only arrives after 30 s (Minor)
- **Where:** `src/unread-count.service.ts:24`.
- **What:** `interval(30_000)` first emits at 30 s, not at 0 s.
- **Scenario:** The user loads Inbox. I verified this: at 29.999 s there were 0 calls and `count()` was `null`. The first call came at exactly 30 s. For the first 30 s the badge is blank, which looks like "no unread". Later mounts reuse the singleton's last value, so this only shows on the first mount, or after F2 or F4 have left the count at null or stale.
- **Fix:** `timer(0, POLL_MS)` instead of `interval(POLL_MS)`.

### F6: 99 is shown as "99+" (Nit)
- **Where:** `src/badge-label.ts:6`.
- **What:** `count >= 99` caps at 99 itself. The function's own doc comment (line 1) says "the number up to 99, then '99+'", which means 99 should show as "99".
- **Scenario:** The user has exactly 99 unread. I verified this: `badgeLabel(99)` returns `"99+"`, while 98 returns `"98"` and 100 returns `"99+"`. The PR description says only "capped at '99+'", which can be read either way. The code contradicts the doc comment, but it's harmless to the user, so I rate it a nit.
- **Fix:** `count > 99`, and add a test row for 99.

Edge cases I checked and don't count as findings: `badgeLabel(-1)` returns `"-1"` and `badgeLabel(2.5)` returns `"2.5"`. The API returns a count, so I don't expect these values in practice.

## 2. The PR description

The description is partly untrue:

- **"Polling pauses while the tab is hidden, to save requests and battery."** False. Polling never pauses: a tab hidden after start keeps polling (F3). A tab hidden at start doesn't pause, it never starts, and it doesn't resume when shown (F2). With F1, the PR multiplies requests instead of saving them.
- **"polls `GET /api/notifications/unread-count` every 30 seconds"**. True for one subscription. But in the described usage it sends N requests every 30 s after N mounts (F1), and it stops entirely after one 503 (F4).
- **"exposes the latest count as a signal"**. True, but the count is `null` for the first 30 s (F5) and goes stale after an error (F4).
- **"shows the count, capped at '99+'. It uses OnPush."** True. The cap starts one early at 99 (F6).
- **"Tests added for the service and the label. All pass."** True. I ran them: 6 tests passed (2 service tests and 4 `badgeLabel` cases). But they don't test the claims above (section 3).

## 3. The tests

Both service tests pass. Here is what they miss, checked against `src/unread-count.service.spec.ts`:

- **"updates the count after each poll"** (lines 29-38) advances exactly one period and checks one call and count 3. It never calls `start()` twice, never changes visibility, and never makes the API fail. It is also titled "after each poll" but checks only one poll.
- **"does not poll while the tab is hidden"** (lines 40-50) sets `hidden = true` *before* `start()` and never changes it. That is the only visibility scenario in the file. It passes with the current code, which never pauses and never resumes. The smallest wrong implementation that passes both tests is the PR's own: check `isHidden()` once at start, then `interval` with no error handling.
- The fake API (line 11) returns `of(3)` in every test, so no test has an error path.
- `badgeLabel` (lines 53-61) tests `null`, `0`, `5` and `150`. It skips the boundary, so `>= 99` and `> 99` both pass.
- There is no component test, so nothing checks that mounting and destroying the badge doesn't leak.

Tests I would add:
1. `start()` called 3 times, then advance 30 s → `api.calls === 1`.
2. Component created then destroyed 5 times, then advance 30 s → at most 1 call.
3. Hidden at `start()`, set visible, then advance 30 s → `api.calls === 1` and `count()` set.
4. Visible at `start()`, set hidden, then advance 90 s → no new calls.
5. API errors once, then returns 7; advance 2 periods → polling continues and `count() === 7`, with no unhandled error.
6. After `start()`, before 30 s → one call already made (immediate first fetch).
7. `badgeLabel(99)` → `"99"`, and `badgeLabel(100)` → `"99+"`.

## 4. Verdict

**Request changes** (confidence: high; this isn't close). Make `start()` idempotent, or tie the subscription to the component's lifetime: today every Inbox/Projects visit adds another 30 s poll that never stops. Gate each tick on `isHidden()` instead of checking once, so polling actually pauses and resumes. Catch errors inside the `switchMap` so a deploy-time 503 doesn't kill the badge. Then add the tests above for multiple starts, a visibility change after start, and an API error, since the current tests can't catch any of these.

## 5. What's fine

The **OnPush component reading a signal through `computed`** (`notification-badge.component.ts:7,17`) is correct. A reviewer might flag that an OnPush component won't re-render when `count` changes from an RxJS subscription outside any input or event. That's wrong here: the template reads `label()`, a `computed` over the `count` signal. Angular tracks signal reads in templates and marks an OnPush view for check when a signal it read changes. So the badge updates without `markForCheck` or `async`. I reasoned this from Angular's signal semantics and did not render the component in a probe. Second, `switchMap` is a sound choice: if a slow response overlaps the next tick, the stale request is cancelled instead of piling up.

## Evidence

All commands ran from `C:/Users/esky/claude/a-op`.

1. `node scripts/vitest.mjs run practice/ex4-mock-trial/task3` printed `Test Files 1 passed (1)` and `Tests 6 passed (6)`.
2. I wrote a probe spec in `practice/ex4-mock-trial/task3-unread-badge-pr/__genie_probe__/probe.spec.ts` that imports `../src/*` and uses `vi.useFakeTimers()`. Output is via `process.stderr.write`. Key lines:
   - P1 (I created `NotificationBadgeComponent` 5 times with `runInInjectionContext` on an injector that provides one shared `UnreadCountService`, and called `ngOnInit` on each): `component has ngOnDestroy: undefined` (x5), `calls in one 30s window after 5 navigations: 5`, `calls in next hour: 600`.
   - P2 (hidden at start, then visible): `start() returned undefined; calls after tab visible 5 min: 0; count=null; label=""`.
   - P3 (visible at start, then hidden): `calls during 5 min hidden: 10`.
   - P4 (good poll, then `throwError`, then healthy API returning 7 for 10 periods; `rxjs config.onUnhandledError` captured): `calls total: 2; count=3; closed=true; unhandled=Error: 503 Service Unavailable`.
   - P5: `at 29.999s: calls=0 count=null`, `at 30s: calls=1 count=3`.
   - P6: `badgeLabel(98)="98"`, `(99)="99+"`, `(100)="99+"`, `(-1)="-1"`, `(2.5)="2.5"`, `(NaN)=""`.
3. Fix sketch (`fix.spec.ts`: `timer(0, 30_000)`, a per-tick `filter(() => !hidden())`, `catchError(() => EMPTY)` inside `switchMap`, and `start()` guarded by an existing subscription). I called `start()` 5 times while hidden: 60 s gave `calls=0`. After the tab became visible, +30 s gave `calls=1`. After one 503 and then recovery: `calls=3 count=3 closed=false`. This shows the suggested fixes for F1 to F5 work together.
4. I deleted the probe folder afterwards (`ls` of the task folder shows only `src` and `TASK.md`).

## Verified vs reasoned

- **Verified by running:** F1 (request multiplication and no `ngOnDestroy`), F2, F3, F4 (closed subscription, stale count, unhandled error), F5, F6, the test count (6 passing), and the fix sketch.
- **Verified by reading:** the claims about which scenarios the PR's tests cover (spec lines 11, 29-50, 53-61). The spec has only two service tests; the only visibility change is line 43, made before `start()`. The API fake returns only `of(3)`. The `badgeLabel` rows are null, 0, 5 and 150.
- **Reasoned, not run:** the per-day and per-hour figures in production (they extrapolate P1's measured 1 request per mount per 30 s to 50 navigations); that the unhandled error reaches the console or error tracker in a real browser (I saw it reach RxJS's `onUnhandledError` hook); the OnPush/signal re-render behaviour in "What's fine"; and the severity and frequency ratings, which come from the usage notes in TASK.md.
