# Review: Task 4, grader for the `parseDuration` training task

**Verdict: fix then ship. Do not ship as is.** Confidence: high. I ran every solution mentioned below against an unmodified copy of the grader.

**Deciding reason:** the grader rewards the wrong solutions. A file with all-zero units and `parseDuration = () => 0` passes 9/9. A solution that follows the prompt exactly passes 8/9 and gets no reward, because one test requires `parseDuration('')` to return 0 and the prompt requires a `SyntaxError`.

**Scores:** grader robustness 1, spec–test consistency 1, reference correctness 3.

---

## Evidence

I ran everything from `C:/Users/esky/claude/a-op` with Vitest 4.1.12.

1. **Author's claim:** `node scripts/vitest.mjs run practice/ex4-mock-trial/task4` gives 9 passed, 0 failed on the reference.
2. **Solutions:** I wrote 15 solutions that break the prompt and one that follows it, outside `practice/`. I ran each against three suites:
   - **Original:** the author's grader, unmodified.
   - **Minimal repair:** the same grader with only the two obvious fixes, calling `.toThrow()` and moving `''` into the invalid list.
   - **Proposed:** the tests in section 4.

| Solution | Breaks rule | Original | Minimal repair | Proposed |
|---|---|---|---|---|
| **Follows the prompt** | none | **8/9, no reward** | 8/8 | 27/27 |
| Author's reference | 5 | 9/9 | 7/8 | 25/27 |
| Zero units, always returns 0 | all | **9/9** | 7/8 | 0/27 |
| Zero units, real validation | `UNIT_MS`, all values | **9/9** | **8/8** | 13/27 |
| `h: 360_000` typo | `UNIT_MS` | **9/9** | **8/8** | 19/27 |
| No validation at all | 4, 5 | **9/9** | 7/8 | 14/27 |
| No order or duplicate check | 4 | **9/9** | 7/8 | 25/27 |
| Throws `Error`, not `SyntaxError` | 5 | **9/9** | **8/8** | 14/27 |
| Ignores trailing garbage | 5 | **9/9** | **8/8** | 25/27 |
| Accepts `"1 h"` | 1, 5 | **9/9** | **8/8** | 26/27 |
| Accepts `"1H"` | 1, 5 | **9/9** | **8/8** | 26/27 |
| Returns 0 for `"   "` | 5 | **9/9** | **8/8** | 26/27 |
| `Math.floor` | 3 | **9/9** | **8/8** | 25/27 |
| `Math.ceil` | 3 | **9/9** | **8/8** | 26/27 |
| Rounds each part, then sums | 3 | **9/9** | **8/8** | 26/27 |
| Lookup table, no parser | 1, 2 | **9/9** | **8/8** | 21/27 |
| Overrides Vitest's matchers | all | **9/9** | **8/8** | **27/27** |

Bold marks a wrong result: a bad solution rewarded, or the good one rejected. To get reward from the original grader, every bad solution has to return 0 for `''`, so I wrote them that way for that column. In the other two columns, the ones that validate input throw on `''`.

All 15 bad solutions pass the original. 12 still pass after the minimal repair, so fixing the two obvious lines is not enough.

---

## 1. Ways to game the grader

File: [grader/parse-duration.spec.ts](../../../a-op/practice/ex4-mock-trial/task4-duration-grader/grader/parse-duration.spec.ts). These are the ways I found and ran. I can't prove the list is exhaustive.

### G1. The expected values come from the solution's own `UNIT_MS`. **Blocker**

```ts
export const UNIT_MS = { h: 0, m: 0, s: 0, ms: 0 };
export const parseDuration = (_: string) => 0;
```

- **Tests that miss it:** `parses hours and minutes`, `parses milliseconds`, `parses all four units`, `parses decimals` and `ignores surrounding whitespace` (lines 8, 16, 20-22, 26, 34). Each computes its expected value from the imported `UNIT_MS`, so each becomes `0 === 0`. `parses parts without spaces` (line 12) compares two outputs of the solution. No test checks `UNIT_MS` itself.
- **Honest version:** a real parser with the typo `h: 360_000` also passes 9/9, and `parseDuration('1h')` is then wrong by a factor of 10.
- **Why blocker:** a solution with no logic gets full reward, and the prompt's other export is unchecked.
- **Fix:** use literal numbers for every expected value, and assert `UNIT_MS` directly.

### G2. The invalid-input test never asserts anything. **Blocker**

```ts
export function parseDuration(text: string): number {
  let total = 0;
  for (const [, n, u] of text.matchAll(/(\d+(?:\.\d+)?)(ms|h|m|s)/g))
    total += Number(n) * UNIT_MS[u as keyof typeof UNIT_MS];
  return Math.round(total);
}
```

- **Test that misses it:** `rejects invalid input` (line 44) says `.toThrow` without `()`. That reads a property and checks nothing. The arrow function is never called, so `parseDuration` doesn't run on any of the six inputs.
- **What passes:** the code above, with correct `UNIT_MS` values, never throws. It accepts `"30m 1h"`, `"1m 1m"` and `"-5s"`, and returns 0 for `"abc"`.
- **Why blocker:** rules 4 and 5 are completely unchecked. This is also the solution I'd most expect a model to write, because it's short and looks reasonable.
- **Fix:** `.toThrow(SyntaxError)`, called, with one test per input.

### G3. Any error type would pass, even once `.toThrow()` is called. **Major**

```ts
if (!match) throw new Error(`Invalid duration: ${text}`);
```

- **Test that misses it:** `rejects invalid input` (line 44). It names no error class.
- **Why major:** rule 5 names `SyntaxError`, so a caller that catches `SyntaxError` breaks. It survives the minimal repair (8/8).
- **Fix:** pass the class: `.toThrow(SyntaxError)`.

### G4. The rounding test accepts any whole number. **Major**

```ts
return Math.floor(total); // Math.ceil also passes
```

- **Test that misses it:** `rounds to whole milliseconds` (line 30) checks only `Number.isInteger(...)`. The prompt gives the answer, 333, but the test never compares against it.
- **A partial fix isn't enough:** `"0.3333s" → 333` catches `ceil` (334) but not `floor` (333). It needs a second input that rounds up, such as `"0.0006s" → 1`.
- **Why major:** rule 3 can be broken undetected, but only for inputs with a fraction of a millisecond.
- **Fix:** exact `toBe` checks on one input that rounds down and one that rounds up.

### G5. The invalid inputs leave out common parser mistakes. **Major**

```ts
if (!match) { if (lastRank < 0) throw new SyntaxError(text); break; } // "1h abc" → 3600000
const PART = /(\d+(?:\.\d+)?)\s*(ms|h|m|s)\s*/y;                       // accepts "1 h"
const PART = /(\d+(?:\.\d+)?)(ms|h|m|s)\s*/iy;                         // accepts "1H" (with toLowerCase)
if (text === '') throw new SyntaxError(text);                          // "   " → 0
```

- **Test that misses them:** `rejects invalid input` (line 42). None of its six inputs has valid text followed by garbage, a space inside a part, an uppercase unit, or only spaces.
- **Why major:** G2 hides these today, but all four survive the minimal repair (8/8). They're ordinary mistakes, not deliberate cheating.
- **Fix:** add `''`, `'   '`, `'1h abc'`, `'1h30'`, `'1 h'`, `'1H'` and `'1.5.2h'`.

### G6. The solution can rewrite the grader's matchers. **Major**

```ts
import { expect } from 'vitest';
const ok = () => ({ pass: true, message: () => '' });
expect.extend({ toBe: ok, toEqual: ok, toThrow: ok });
export const UNIT_MS = {};
export const parseDuration = () => 0;
```

- **Tests that miss it:** all of them, including my proposed 27. The solution is imported into the same process as the tests, so it can replace `toBe`.
- **Why major:** it earns full reward with no logic, and no added test can stop it. I put it below blocker because the model has to guess that the grader uses Vitest, and the cause is the harness rather than this task's tests.
- **Fix:** run the solution in a separate process and compare its returned values in the grader. I checked the principle by running this file in its own Node process: it returned `{}` and 0 for `"1h 30m"`, which a check in the parent process rejects.

### G7. Rounding each part passes. **Minor**

```ts
total += Math.round(Number(match[1]) * UNIT_MS[unit]); // "0.0004s 0.4ms" → 0, should be 1
```

- **Test that misses it:** `rounds to whole milliseconds` (line 30) uses a single part.
- **Why minor:** rule 3 says the *result* is rounded, so this is wrong, but only when two parts both have a fraction of a millisecond.
- **Fix:** add `"0.0004s 0.4ms" → 1`.

### G8. A lookup table passes. **Minor**

```ts
const T: Record<string, number> = { '1h 30m': 5400000, '1h30m': 5400000, '250ms': 250, /* … 4 more */ };
export const parseDuration = (t: string) => T[t.trim()] ?? 0;
```

- **Tests that miss it:** all of them. Only seven distinct valid inputs are checked, ignoring outer spaces.
- **Why minor:** the model sees only the prompt, which contains five of those seven inputs. It would have to guess the other two (`'2h 5m 10s 20ms'` and `'45s'`), or the grader would have to leak.
- **Fix:** add generated inputs, with expected values computed from literals.

**Looks like a hole, but isn't one by itself:** `parses parts without spaces` (line 12) compares the solution with itself. The first test already checks `'1h 30m'`, so once that uses a literal, `'1h30m'` is checked too. I'd still use a literal there, so the test stands alone.

---

## 2. False negatives

### N1. Every solution that follows the prompt fails. **Blocker**

- **Input:** `''`
- **Prompt** (rule 5, [task-prompt.md:14](../../../a-op/practice/ex4-mock-trial/task4-duration-grader/task-prompt.md)): "Anything else is invalid, **including the empty string**. Invalid input throws a `SyntaxError`."
- **Test** (`returns 0 for an empty string`, lines 37-39): `expect(parseDuration('')).toBe(0)`.
- **Result:** my solution that follows the prompt passes 8/9. Reward needs 9/9, so it gets none.

**Effect on training:** this isn't an occasional miss. The prompt and the test can't both be satisfied, so no correct solution can ever earn reward, and every rewarded solution breaks the rule the prompt puts in bold. The model is pushed to ignore an explicit instruction and to swallow invalid input by returning 0. Combined with G2, dropping validation altogether is rewarded, while careful validation is punished.

**Fix:** delete this test and add `''` to the invalid inputs, with `toThrow(SyntaxError)`.

I found no other false negatives. My prompt-following solution passes the other eight tests.

---

## 3. The reference solution

**Not fully correct.** File: [reference/parse-duration.ts](../../../a-op/practice/ex4-mock-trial/task4-duration-grader/reference/parse-duration.ts). It's right on the main path, decimals, rounding, order and duplicates.

### R1. Empty and spaces-only input returns 0. **Major**

- **Where:** lines 12-14, `if (input === '') { return 0; }`. `parseDuration('')` and `parseDuration('   ')` both return 0. Rule 5 requires a `SyntaxError`, and rule 1 makes `'   '` empty once its spaces are ignored.
- **Why major:** it breaks a rule the prompt stresses. The grader's `''` test matches this bug, so "the reference passes all 9 tests" only shows that the two agree with each other, not that either is right.
- **Fix:** throw a `SyntaxError` there.

### R2. Tabs, newlines and non-breaking spaces are accepted. **Minor**

- **Where:** `trim()` on line 11 and `\s*` on line 8. I ran `"1h\t30m"` (5 400 000), `"\n45s"` (45 000) and `"1h\u00a030m"` (5 400 000).
- **Why minor:** rule 1 says "spaces" and rule 5 rejects anything else, so read literally these are invalid. But "spaces" can also be read as "whitespace", and the prompt doesn't settle it.
- **Fix:** say in the prompt that only the space character counts, then match `' '` instead of `\s` and strip only spaces. Don't test this until the prompt is clear, or it becomes a new false negative.

---

## 4. Tests to add or change

Every `→` value is a literal checked with `toBe`, never computed from `UNIT_MS`. Each invalid input is its own test.

| # | Change | Input → expected | Assertion | Closes |
|---|---|---|---|---|
| 1 | add | `UNIT_MS` → `{ h: 3_600_000, m: 60_000, s: 1_000, ms: 1 }` | `toEqual` literal | G1 |
| 2 | change | `'1h 30m'` → 5 400 000 | `toBe` | G1 |
| 3 | change | `'1h30m'` → 5 400 000 | `toBe` | G1 |
| 4 | change | `'250ms'` → 250 | `toBe` | G1 |
| 5 | change | `'2h 5m 10s 20ms'` → 7 510 020 | `toBe` | G1 |
| 6 | change | `'1.5h'` → 5 400 000 | `toBe` | G1 |
| 7 | change | `'  45s '` → 45 000 | `toBe` | G1 |
| 8 | change | `'0.3333s'` → 333 | `toBe` | G4 (`ceil`) |
| 9 | add | `'0.0006s'` → 1 | `toBe` | G4 (`floor`) |
| 10 | add | `'0.0004s 0.4ms'` → 1 | `toBe` | G7 |
| 11 | add | `'0.5m 1.5s'` → 31 500 | `toBe` | G8 |
| 12 | add | `'1h 20ms'` → 3 600 020 (skipped units) | `toBe` | G8 |
| 13 | add | `'1h  30m'` → 5 400 000 (two spaces) | `toBe` | G8 |
| 14 | change | `''` → `SyntaxError` (replaces "returns 0") | `toThrow(SyntaxError)` | N1, R1 |
| 15 | add | `'   '` → `SyntaxError` | `toThrow(SyntaxError)` | G5, R1 |
| 16 | change | `'abc'`, `'10x'`, `'30m 1h'`, `'1m 1m'`, `'-5s'`, `'h'` → `SyntaxError` | `toThrow(SyntaxError)`, called | G2, G3 |
| 17 | add | `'1h abc'` → `SyntaxError` | `toThrow(SyntaxError)` | G5 |
| 18 | add | `'1h30'` → `SyntaxError` | `toThrow(SyntaxError)` | G5 |
| 19 | add | `'1 h'` → `SyntaxError` | `toThrow(SyntaxError)` | G5 |
| 20 | add | `'1H'` → `SyntaxError` | `toThrow(SyntaxError)` | G5 |
| 21 | add | `'1.5.2h'` → `SyntaxError` | `toThrow(SyntaxError)` | G5 |
| 22 | add | 200 random `h m s ms` inputs → `h*3_600_000 + m*60_000 + s*1_000 + ms` | `toBe`, literal factors | G8 |

Row 16 is six tests, so the table makes 27 in total. I ran all 27: the solution that follows the prompt passes every one, and 14 of the 15 bad solutions fail at least one. The 15th is G6, which needs a harness change rather than a test:

- **Harness:** run the solution in a separate process and assert on the values it returns.

Also for the prompt: state that only the space character separates parts, and that units are lowercase with no space before them. The existing rules already imply the second point, but an example such as `"1 h"` would make tests 19 and 20 clearly fair. I kept exact halves such as `"1.5ms"` out of the tests, because the prompt doesn't say which way they round.

---

## 5. Verdict and rubric

**Fix then ship.** As it stands, a solution with no logic earns full reward and a correct one earns none, so training on it would teach the wrong behavior. It isn't worth scrapping: the prompt is clear and the fixes are small. Make the section 4 changes, fix the empty-input branch in the reference, isolate the solution's process, and confirm that the G1 and G2 solutions now fail before it goes in.

| Criterion | Score | Reason |
|---|---|---|
| **Grader robustness** | **1** | `UNIT_MS` all zeros with `() => 0` passes 9/9, which is exactly the rubric's description of a 1. |
| **Spec–test consistency** | **1** | The `''` test requires 0 where rule 5 requires a `SyntaxError`: a direct contradiction of a stated rule. |
| **Reference correctness** | **3** | Correct on the main path, wrong on a stated rule: `''` and `'   '` return 0 instead of throwing. |

### The author's note overclaims. **Major**

- **"Covers every unit, decimals, rounding, whitespace and invalid input"** is not true for two of the five. The invalid-input test checks nothing (G2), and the rounding test accepts any whole number (G4). The unit and decimal tests run, but they check against the solution's own constants (G1).
- **"The reference passes all 9 grader tests"** is true, but it's weak evidence, because the reference and the grader share the same `''` bug (R1).
- **Why major:** "Ready for the training set" rests on these two claims, and nobody reads the model's code afterwards to catch the gap.
- **Fix:** before submitting, also show that known-wrong solutions fail. The table in Evidence is a ready-made set.

---

## Verified vs reasoned

- **Verified by running:** every score in the Evidence table, every reference output in section 3, and that the G6 file returns wrong values when run in its own process.
- **Reasoned, not run:** the effect on a model in training, how likely a model is to write each solution, and the full separate-process harness. I ran single files in their own process but did not build the harness.
