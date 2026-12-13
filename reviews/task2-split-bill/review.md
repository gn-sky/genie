# Review: Task 2, PAY-41 `splitEvenly`, Option A vs Option B

**Verdict: B much better.** Confidence: high.

**Deciding reason:** A breaks rule 2 ("any two shares differ by at most 1 cent") on 47% of realistic bills, by up to 6 cents, and the person whose card is charged pays the difference. For example, `A(990, 12)` puts 83 cents on eleven people and 77 cents on the last. B meets every rule on every realistic input I swept. B's one failing test checks share order, which rule 3 says does not matter.

---

## Evidence

Everything below was run from `C:/Users/esky/claude/a-op` with Vitest 4.1.12, unless marked *reasoned*.

1. **Team spec:** `node scripts/vitest.mjs run practice/ex4-mock-trial/task2` gave 11 passed and 1 failed. A passes 6/6. B fails only `hands out the extra cent`, with `expected [ 34, 33, 33 ] to deeply equal [ 33, 33, 34 ]`. This matches what TASK.md says.
2. **Point probes:** a temporary spec at `scratch/genie-task2-probe/` imported both options and printed the outputs shown in the tables below.
3. **Realistic sweep:** every integer total from 980 to 240,000 cents ($9.80 to $2,400.00) for every group size from 2 to 12 (2,629,231 combinations), plus the same range negated for refunds. For each output I checked the sum (rule 1), the spread max − min (rule 2), and whether any share had the wrong sign.

   | | sum wrong | spread > 1 | max spread | wrong-sign share |
   |---|---|---|---|---|
   | A, bills | 0 | **1,240,605 (47.2%)** | **6**, at (990, 12) | 0 |
   | B, bills | 0 | 0 | 1 | 0 |
   | A, refunds | 0 | **1,240,605 (47.2%)** | **6**, at (−239994, 12) | 0 |
   | B, refunds | 0 | 0 | 1 | 0 |

   Here is A's violation rate for each group size (B is 0% for every size):

   `2: 0%, 3: 0%, 4: 25%, 5: 40%, 6: 50%, 7: 57.1%, 8: 62.5%, 9: 66.7%, 10: 70%, 11: 72.7%, 12: 75%`

   The sweep printed all of its results. Vitest then flagged that test because it ran past its 5-second default timeout (it took about 8 seconds). That has no effect on the numbers.
4. **Extra probes:** I compared each option's error type against `RangeError`. I checked the failing test's case with an order-insensitive comparison. I also checked for `-0` and for `Number.MAX_SAFE_INTEGER`. I then deleted the probe folder.

---

## 1. Each option against the ticket

### Option A (`option-a/split-evenly.ts`)

| Rule | Result | Input → output (verified) | Severity | Frequency |
|---|---|---|---|---|
| 1. Sums exactly | Met | `A(1000, 7)` → `[143×6, 142]`, sum 1000. 0 failures in the sweep. | n/a | n/a |
| 2. Differ by ≤ 1 cent | **Broken** | `A(10, 4)` → `[3,3,3,1]` (spread 2). `A(990, 12)` → `[83×11, 77]` (spread 6). `A(240006, 12)` → `[20001×11, 19995]`. `A(-990, 12)` → `[-82×11, -88]`. | **Blocker** | **47% of realistic bills and refunds.** 25% at 4 people, 75% at 12. It never happens at 2 or 3 people, which is why the spec misses it. |
| 3. Order doesn't matter | n/a (no requirement on the output) | n/a | n/a | n/a |
| 4. Bad `people` throws `RangeError` | **Broken** | `A(100, 0)` and `A(100, 1.5)` throw a plain `Error`. `instanceof RangeError` is `false`. | Minor | Only on invalid input, which should be rare. Any caller that does `catch (e) { if (e instanceof RangeError) … }` will miss it. |
| 5. Whole cents, negatives allowed | Negatives: sums are right but rule 2 still breaks (see above). Non-integers are not rejected. | `A(100.5, 2)` → `[50, 50.5]`. `A(NaN, 2)` and `A(Infinity, 2)` → `[NaN, NaN]`. | Minor | Only if the caller passes something that is not whole cents. Rule 5 describes the input rather than asking for validation, so this is a robustness gap, not a clear rule violation. |

**Root cause** (lines 11–13, *reasoned and consistent with the sweep*): `share = Math.round(total/people)` puts everyone but the last person on the rounded share, so the last share collects the whole rounding error. Let r = total mod people. If 2 ≤ r ≤ people−2, that error is bigger than one cent. That gives (p−3)/p of totals for p ≥ 4, which matches the per-size rates above exactly. The worst spread is ⌊p/2⌋ cents.

Below the realistic range, A can also charge a negative share on a positive bill: `A(2, 4)` → `[1, 1, 1, -1]` and `A(6, 12)` → `[1×11, -5]`. That is a refund on a card the person was meant to be charged. The sweep found no cases like this between $9.80 and $2,400, so it rarely happens, but it shows the algorithm is wrong and not just imprecise.

### Option B (`option-b/split-evenly.ts`)

| Rule | Result | Input → output (verified) |
|---|---|---|
| 1. Sums exactly | Met | 0 failures across 5.26M combinations. `B(MAX_SAFE_INTEGER, 7)` also sums correctly. |
| 2. Differ by ≤ 1 cent | Met | `B(990, 12)` → `[83×6, 82×6]`. `B(10, 4)` → `[3,3,2,2]`. 0 failures in the sweep. |
| 3. Order doesn't matter | Met | `B(100, 3)` → `[34,33,33]`. Sorted, that is `[33,33,34]`, the same multiset A returns. |
| 4. `RangeError` on bad `people` | Met | `B(100, 0)`, `B(100, -1)`, `B(100, 2.5)` and `B(100, NaN)` all throw `RangeError: people must be a positive integer`. |
| 5. Whole cents, negatives allowed | Met | `B(-100, 3)` → `[-34,-33,-33]`. `B(-990, 12)` → `[-83×6, -82×6]`. `B(100.5, 2)`, `B(NaN, 2)` and `B(Infinity, 2)` throw `RangeError: totalCents must be a whole number of cents`. |

B breaks no rules. One **Nit**, which A shares: a refund smaller in magnitude than the group returns `-0` entries. For example, `B(-5, 12)` has 7 entries equal to `-0` and A has 11. `String(-0)` is `"0"`, and the sweep found none in the realistic range, so this has no practical effect.

## 2. The failing test

- **For B**, the failure is not a defect. `split-evenly.spec.ts:19` asserts `toEqual([33, 33, 34])`, so it requires the extra cent to go to the last position. Rule 3 says order doesn't matter. B returns `[34, 33, 33]`: the same amounts, the same sum, and a spread of 1. Sorted before comparing, B passes (verified). The test over-specifies the output.
- **For A**, 6/6 says little about quality. The spec uses 1, 3, 4 and 7 people. A only breaks when the remainder r = total mod people falls in 2 ≤ r ≤ people − 2. No test hits that range: `(100, 4)` has r = 0, and `(1000, 7)` has r = 6, so A returns `[143×6, 142]`, which happens to be fine. A's bug cannot appear with 2 or 3 people (0% in the sweep). The one test with 4+ people and a remainder (`1000, 7`) checks only the sum. *(Corrected 2026-12-11: an earlier version said the spec uses only 1–4 people, which was false.)* `rejects zero people` checks only the message, so A's plain `Error` passes it too. A's passing results hide a blocker.
- **About the test suite**, it is gameable in both directions. It fails a correct implementation on order and passes a wrong one. Here is the smallest wrong implementation that still passes all 6 tests: A's code as it stands, or any function that returns `[⌊t/p⌋ × (p−1), t − ⌊t/p⌋(p−1)]` and throws `new Error('people must be a positive integer')`. That gives `[0×11, 5]` for `(5, 12)`. The **close variant that exposes it** is `splitEvenly(10, 4)`, which should have a spread ≤ 1 and gets `[3,3,3,1]` from A.
- **Suggested spec fixes:** sort before comparing in `hands out the extra cent`. Add a property check over (total, people), for example p ∈ 2..12 and totals including 990 and 10, that asserts the sum and `max − min ≤ 1`. Change `rejects zero people` to `toThrow(RangeError)`. Add negative-total and non-integer-people cases.

## 3. Preference

**B much better.**

**Single deciding reason:** A breaks the ticket's core fairness rule on about half of real bills. Eleven people pay 83¢ and one pays 77¢ on a $9.90, 12-person split, and the error grows with group size. B meets all five rules on every realistic input, and its only test failure is an assertion about order that the ticket itself rules out.

## 4. The other side

The strongest point for A is that it passes the team's existing spec 6/6 and would merge green with no test changes. Its shares always sum exactly, so no money is created or lost. B needs a one-line spec change before CI passes, and someone has to accept that the "extra cent" moves from the last person to the first. That costs little but is not zero. A is also the easier of the two to read. Neither point outweighs A charging the wrong amounts.

## 5. Rubric scores

| Criterion | A | B |
|---|---|---|
| **Correctness** | **1**: rule 2 fails on common input (47% of realistic bills, e.g. `(990,12)` → spread 6). Rule 4 also throws the wrong type. | **5**: all rules are met for every input I tested, including refunds and invalid arguments. |
| **Test fit** | **1**: passing tests hide a real blocker, which matches the rubric's level-1 wording literally. | **3**: one failure that is *not* a real defect. That is "some mismatch", and level 1 doesn't apply because the failure is not real. *Ambiguity:* a reader could argue B's results under-represent its quality and should score lower than 3. I read 1 as "results mislead about defects", and B's failure misleads in the harmless direction, so 3 fits best. |
| **Code quality** | **1**: the code is short and readable, but the description says the shares "differ by at most a cent", which is false (`(10,4)` → `[3,3,3,1]`). The rubric's level 1 includes "the description misleads". | **5**: clear code with a correct comment about the leftover range. The description matches the behaviour, including an accurate account of the failing test ("gives it to the first"). |

---

## Findings

| # | Where | What | Severity | Fix |
|---|---|---|---|---|
| A1 | `option-a/split-evenly.ts:11-13` | The last share absorbs the full rounding error, which breaks rule 2. `(990,12)` → `[83×11, 77]`. | **Blocker / Critical** | Use B's approach: truncate, then give ±1 cent to `|r|` people. |
| A2 | `option-a/split-evenly.ts:8` | Throws `Error`, not `RangeError` (rule 4). | Minor | `throw new RangeError(...)`. |
| A3 | `option-a/split-evenly.ts:6` | No `totalCents` validation. `(100.5,2)` → `[50, 50.5]`, and `(NaN,2)` → `[NaN,NaN]` is passed on to card charges. | Minor | Use `Number.isInteger` and throw `RangeError`. |
| A4 | Option A description and JSDoc lines 3–4 | **Honesty/reporting:** it claims the shares "differ by at most a cent". That is false for 47% of realistic inputs. "All 6 spec tests pass" is true but presented as if it proved correctness. | **Major** | Correct the claim or fix the code. Don't use the green suite as evidence for rule 2. |
| S1 | `split-evenly.spec.ts:19` | Asserts the order of the shares, which contradicts rule 3. It fails correct code. | Major (test) | Sort before comparing, or assert the multiset. |
| S2 | `split-evenly.spec.ts` (whole file) | No test checks rule 2 at all, and no test has a remainder in the failing range 2 ≤ r ≤ people − 2 (`(1000, 7)` has r = 6, which is safe). A passes while broken. | Major (test) | Add a property check that `max − min ≤ 1` over p = 2..12. |
| S3 | `split-evenly.spec.ts:32` | Checks only the error message, not `RangeError`. | Minor (test) | `toThrow(RangeError)`. |
| B1 | `option-b/split-evenly.ts:14` | Small refunds return `-0`, e.g. `(-5,12)`. A does this too. None occur in the realistic range. | Nit | Optional: `base + 0` / normalise. |

**Option B's report is accurate.** It says "5 of 6 pass" and explains why, correctly. It has no honesty problem.

## Verified vs reasoned

- **Verified by running code:** every input → output pair in this review, the spec results, the sweep counts and per-size rates, the `instanceof RangeError` checks, the sorted comparison for the failing test, the `-0` behaviour, and the `MAX_SAFE_INTEGER` sum.
- **Reasoned, not run:** the closed-form explanation of A's failure rate ((p−3)/p, worst spread ⌊p/2⌋). It matches the measured rates. Also reasoned: how a downstream caller would behave if it catches `RangeError`, and the effect on the card-charging flow. Frequencies assume totals are spread evenly over the $9.80–$2,400 range and group sizes are equally likely. Real dinners cluster at 2–6 people, which would lower A's rate to somewhere around 20–40%. That is still common.
