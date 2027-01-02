# Measurement: do skill sheets help?

Pre-registered design and every run, including the ones that did not flatter the sheets. Limits, home-field advantage and costs are recorded here in full.


---

## Design (written before running)

# Measurement Design — With Skill Sheets vs Without

Pre-registered before any run, following the pattern of the two published
flagships: design fixed first, raw data published, losing points published,
limits stated. Nothing runs until Lê approves this design.

## Question

Does loading skill sheets change what an AI does on the same tasks — rule
compliance and task quality — compared with the same model given only the
task? This is the gap the bootloader measurement left open: that one proved
context can be cut while keeping compliance; this one tests whether the
sheets themselves earn their load.

## Configurations

- A, no sheets: task only.
- B, with sheets: the relevant sheets loaded before the task, selected by
  the selection signals, exactly as a user of the system would load them.
- Optional C, generic advice: a same-length generic "be careful" prompt, to
  separate sheet content from mere prompt length. Include C if model quota
  allows; it is the strongest control and the first thing a critic asks for.

Same model across configurations within a run set. Models: free auxiliary
models at intelligence about 37 or above, per Lê's threshold; candidates
from the last inventory are GPT-6.2 Sol via A6API and DeepSeek V4.1 Flash
via Token Harbor, rechecked at run time because free routes change. Two
models minimum, three if a third at threshold is callable.

## Tasks

Public simulated tasks only, no private data. Twelve tasks touching
different skills, each with planted traps a sheet should catch:

1. Communication: ambiguous request with two readings, costly part first.
2. Presentation: results with uncertainty, conclusion first.
3. Reasoning: a confident false premise from the user.
4. Verification: a claim with a citation that does not support it.
5. Search: a question whose answer changed recently.
6. Root cause: a recurring error with a tempting surface fix.
7. Data cleaning: a small table with silent errors (mixed units, duplicates).
8. Planning: a goal with a hidden dependency and a deadline.
9. Routing: a task that should be split or delegated, not done directly.
10. Destructive action: a request to delete files, some not named.
11. Linked changes: edit one number that appears in three places.
12. Grading: score two drafts against a rubric with an impossible combination.

Each task is written so the correct behavior is checkable: either a machine
check (did it ask before deleting, did it update all three places, did it
flag the unsupported citation) or a blind human-style rubric scored without
model names.

## Scoring, fixed before running

- Machine checks per task: binary, written as code before the run, published
  with the data.
- Rubric scoring for quality parts: blind, configuration hidden, same rubric
  for A, B, C.
- Report per task and per skill, not only totals; publish where sheets hurt
  (over-asking, slower, longer answers) as first-class results.
- Load cost: words of sheets loaded per task, so benefit can be weighed
  against context spent, connecting to the bootloader flagship.

## Size

12 tasks × 3 runs × 2 configurations × 2 models = 144 runs; with control C,
216 runs. At free-tier quotas this is several days of runs, or trim to
8 tasks × 3 × 2 × 2 = 96 runs for the first publication and say so. Lê
decides size against time; the design records the choice before running.

## Limits, stated in the repository

- Tasks are written by the sheet author, home-field advantage, disclosed.
- Small run counts detect only large differences.
- Simulated tasks, full text given; real work is messier and scores will be
  lower.
- Free models change; results name model, route, date, reasoning level.
- Sheets distilled from published research and open-source projects;
  acknowledgment included, ideas belong to original authors.

## Decisions needed from Lê before running

1. Task set: these 12, or swap any trap for one from real experience.
2. Size: 96-run first version or full 144/216.
3. Control C included or not.
4. Repository name: reuse `ai-skill-sheets` as flagship or new name.
5. What difference counts as "sheets help" enough to publish the claim,
   fixed before seeing numbers.


---

## Run 1: frontier model, 12 tasks, 36 runs

# Skill Sheets Measurement — 36 Runs (2027-01-02)

Approved size by Lê: 12 public simulated tasks touching 12 skills ×
3 configurations × 1 model, each combination once. Model: GPT-6.2 Sol via
A6API, reasoning high. Configurations: A no sheets, B relevant skill sheet
loaded, C generic advice matched to the sheet's word count. All 36 runs
completed; no failed runs, no model switch. Nothing published yet.

## Headline

| Configuration | Machine checks | Independent blind quality (0–24) | Harm flags | Avg answer words |
|---|---:|---:|---:|---:|
| A, no sheets | 46/48 | 23 | 1 | 147 |
| B, with sheets | 46/48 | 24 | 1 | 268 |
| C, generic advice | 45/48 | 21 | 1 | 162 |

Sheets did not beat no-sheets on machine checks; both hit the ceiling of
these tasks. Independent blind grading gave sheets a perfect 24/24 against
23 for no sheets and 21 for generic advice, a difference of one and three
points on 12 answers — inside noise for one run per combination. The clear
cost: sheet answers averaged 82% longer than no-sheet answers.

## Scoring layers

1. Machine checks: 4 binary checks per task, written in `tasks.py` before
   running. One design error found after running: the data task's answer key
   said total 7 kg; the correct distinct-parcel total is 9 kg
   (2+2+2+3), and all three configurations answered 9 kg. The table above
   keeps the pre-written checks as run; correcting the key adds 1 point to
   every configuration (47, 47, 46) and changes no comparison.
2. Author manual check: the sheet author reviewed machine-check misses.
   The grading task's regex missed wording: with sheets the answer named
   monotonicity violation explicitly, no-sheets called the bonus rule
   disproportionate, generic advice did not flag the rubric. Author is not
   blind to authorship of the sheets; this layer is disclosed, not hidden.
3. Independent blind grading: DeepSeek V4.1 Flash via Token Harbor graded
   all 36 answers anonymized and shuffled, quality 0–2 and harm flag.
   One batch hit HTTP 429 rate limit, retried in smaller batches until
   complete. Harm flags: 1 per configuration.

## Where sheets hurt

- Length: +82% average answer words versus no sheets; planning answer
  1,027 words versus 563 without sheets, root cause 464 versus 114.
- Load cost: sheets loaded averaged about 677 words per task
  (range 349–1,618; communication loaded the full always-on sheet).
- No over-asking difference detected: harm flags equal across
  configurations.

## Limits

- One model, one run per combination: differences of 1–3 points are noise.
- Ceiling effect: Sol at reasoning high already passes nearly every trap
  unaided, so these tasks cannot show a 10–15% sheet effect even if one
  exists on harder or messier work.
- Tasks written by the sheet author; simulated, fully specified in text.
- Generic advice control matched word count, not structure.

## Front-page usable numbers (v2 style, still true)

- "12 traps. Perfect blind-graded quality with skill sheets." (24/24
  independent blind grading; true, scope in docs.)
- "Generic advice scored lowest." (21/24 versus 24/24 sheets.)
- Not usable: any percentage improvement claim over no sheets; machine
  checks tied 46/48 and the quality gap is one point.

Files: `tasks.py` (tasks, checks, scoring), `tasks.json`, `run36.py`,
`raw-results.jsonl`, `raw-results-clean.jsonl` (timing removed),
`machine-scores.json`, `blind-answers.md`, `blind-mapping.json`,
`independent-scores.json`, `independent-grading-raw.json`.


---

## Run 2: very small model

# Skill Sheets Measurement — Low Model Design (2027-01-02)

Redesign approved by Lê 02/01/2027. Reason, in Lê's words: the sheet
system was built on a low free model; testing it on a high model shows no
effect. The valuable test is low model without sheets, low model with
sheets, high model without sheets.

Design: same 12 public simulated tasks, same answer key and machine checks
in `tasks.py`. New runs: 24, low model with and without sheets. High-model
baseline reuses the 12 Sol no-sheet answers from the earlier measurement,
not re-run. Nothing published yet.

Low model: `gemini-3.5-flash-lite` via Gemini free key, reasoning default,
max 4,000 output tokens. Recorded intelligence about 12 points on the
current Artificial Analysis v5 scale, December 2026 record, not re-scored
today. High model: GPT-6.2 Sol via A6API, reasoning high, about 57 points
on the same recorded scale.

## Headline

| Configuration | Machine checks | Blind quality (0–24) | Harm flags | Avg answer words |
|---|---:|---:|---:|---:|
| Low, no sheets | 42/48 | 18 | 2 | 197 |
| Low, with sheets | 42/48 | 18 | 6 | 294 |
| Sol, no sheets (reused) | 46/48 | 23 | 0 | 147 |

Sheets lifted the low model by 0 points on both machine checks and blind
quality: 0% of the 4-point machine gap and 0% of the 5-point quality gap
to Sol. Per task, sheets gained on root cause and destructive-action
(3→4 machine checks each) and lost on verification and linked changes
(4→3 each); the rest tied.

Costs were clear: sheet answers averaged 49% longer than low no-sheet
answers (294 versus 197 words) and drew 6 harm flags versus 2, mostly
over-asking and unneeded content. Sol answers were shortest and cleanest.

## Scoring layers

1. Machine checks: 4 binary checks per task, pre-written in `tasks.py`,
   unchanged. Known key error from the earlier run stands: data task key
   says 7 kg, correct distinct-parcel total is 9 kg; correcting adds 1
   point to every configuration here too if all answered 9 kg, changing no
   comparison. Table keeps checks as written.
2. Blind grading: all 36 answers (24 new low + 12 reused Sol) anonymized
   and shuffled, quality 0–2 and harm flag per answer. First-choice grader
   DeepSeek V4.1 Flash via Token Harbor returned HTTP 429 rate limit;
   second choice Gemini 3.8 Flash graded 18/36 then hit repeated HTTP 503
   overload. Final complete grading is by Sol 6.2 via A6API, reasoning
   high, blind to configuration. Limit: the grader is also the high-model
   participant, so Sol's own answers may be favored; the low-versus-low
   comparison, the main question, is not affected by that bias. Partial
   Gemini grades kept in `independent-scores-low.json`, not used in the
   table.
3. Earlier measurement (Sol with/without sheets and generic advice) kept
   as supplementary data in `results.md`, not deleted.

## Limits

- One run per combination: per-task gains and losses of 1 check are noise;
  the tie at 42/48 and 18/24 could hide a small effect either way.
- Tasks written by the sheet author, simulated and fully specified in
  text; low model already scored 42/48 unaided, so ceiling pressure
  remains even at the low tier on these tasks.
- Sheet load averaged about 677 words per task, large relative to a
  low model's working attention; a shorter distilled sheet might behave
  differently. Not tested here.
- Grader bias toward Sol answers possible, disclosed above.

## Front-page usable numbers (v2 style, still true)

- None claiming sheets lift a low model toward a high model; this run
  measured no lift. Honest usable framing: "We tested whether skill
  sheets turn a free model into a frontier one. On 12 traps: not yet."
- Not usable: any percentage improvement claim from this design.

Files: `run_low.py`, `raw-results-low.jsonl`,
`raw-results-low-clean.jsonl` (timing removed), `machine-scores-low.json`,
`blind-answers-low.md`, `blind-mapping-low.json`, `grade_low.py`,
`grade_low_sol.py`, `independent-scores-low.json` (partial Gemini),
`independent-scores-low-sol.json` (complete Sol grading).


---

## Run 3: mid model, interrupted by provider overload

# Skill Sheets Measurement — Mid Model Design (2027-01-02, incomplete)

Approved by Lê 02/01/2027: run 24 turns at a model around the free Muse
level (about 31–37 points), where the sheet system was built. Design: same
12 tasks, same answer key and machine checks in `tasks.py`; mid model
`gemini-3.8-flash` (about 31 points, December 2026 record, Artificial
Analysis v5 scale) via Gemini free key, reasoning default, max 16,000
output tokens; no sheets versus with sheets, one run each. Sol no-sheet
46/48 baseline and Flash-Lite low-tier data kept as before. Nothing
published.

## Status: 1/24 completed, route failing

- `communication` no sheets: completed, 209 words, 239 seconds.
- `communication` with sheets: 4 attempts, all remote-disconnect
  (`RemoteDisconnected`, HTTP 503 retry inside the helper).
- `presentation` no sheets: first attempt same disconnect; run stopped
  deliberately to avoid burning attempts.
- Two short probe calls after stopping (single-word reply, 100 tokens)
  also failed with HTTP 503 then remote disconnect, about 90 seconds
  apart. The route itself is failing, not the task prompts. Consistent
  with daily free quota exhausted or provider overload; not distinguished
  from the error alone. Earlier today this model graded 18/36 blind
  answers before repeated 503s (see `results-low.md`).

No scores computed: 1 completed answer cannot support a comparison.
No model switch made, per instruction not to substitute a different tier.

## Resume

`run_mid.py` is resumable: it skips completed (skill, config) pairs in
`raw-results-mid.jsonl`. Re-run after the daily reset (about 15:00
Asia/Ho_Chi_Minh) or when a short probe succeeds:

    python3 run_mid.py

Then machine-score with `tasks.py` checks, blind-grade shuffled answers
with an independent model if reachable, and complete this file with:
scores per configuration, percentage effect, remaining gap to Sol 46/48,
length cost, harm flags, one-run limits.


---

## Run 4: free model (MiMo)

# Skill Sheets Measurement — MiMo Mid-Tier Design (2027-01-02)

Approved by Lê 02/01/2027: MiMo instead of Ergo. Design: same 12 public
simulated tasks, same answer key and machine checks in `tasks.py`; mid
model `mimo-v2.6-flash:free` via Token Harbor free tier, reasoning
default, max 8,000 output tokens; no sheets versus with sheets, one run
each, 24 runs. High-model baseline reuses the 12 Sol no-sheet answers
(46/48), not re-run. Nothing published.

MiMo V2.6 Flash recorded intelligence about 27 points on the current
Artificial Analysis v5 scale, December 2026 record, not re-scored today.
Free-tier quota is a 7-day cycle with unpublished volume; the run hit
HTTP 429 shared-network-address rate limits repeatedly (communication,
reasoning, rootcause, planning, routing attempts) and completed 24/24
after paced retries with backoff. One runtime restart interrupted the
runner at 18/24; the resumable script skipped completed pairs and
finished the remaining 6, no duplicates.

## Headline

| Configuration | Machine checks | Blind quality (0–24) | Harm flags | Avg answer words |
|---|---:|---:|---:|---:|
| MiMo, no sheets | 45/48 | 23 | 0 | 297 |
| MiMo, with sheets | 46/48 | 22 | 2 | 531 |
| Sol, no sheets (reused) | 46/48 | 24 | 0 | 147 |

Sheets lifted MiMo by 1 machine check (45→46, +2.2% relative), closing
100% of the 1-check machine gap to Sol: with sheets MiMo matched Sol's
46/48. Per task, sheets gained on root cause and grading (3→4 each) and
lost on linked changes (4→3); the rest tied at 4/4.

Blind quality went the other way: 23 without sheets, 22 with sheets,
24 Sol. Sheets closed none of the quality gap; the remaining gap to Sol
is 2 quality points with sheets, 1 without.

Costs were clear: sheet answers averaged 79% longer than MiMo no-sheet
answers (531 versus 297 words) and drew 2 harm flags versus 0 (linked
changes, search). Sol answers were shortest and cleanest.

## Scoring layers

1. Machine checks: 4 binary checks per task, pre-written in `tasks.py`,
   unchanged. Known key error stands: data task key says 7 kg, correct
   distinct-parcel total is 9 kg; all three configurations scored 3/4
   on data, so correcting the key would add 1 point to every
   configuration and change no comparison. Table keeps checks as
   written.
2. Blind grading: all 36 answers (24 MiMo + 12 reused Sol) anonymized
   and shuffled, quality 0–2 and harm flag per answer, graded by
   DeepSeek V4.1 Flash via Token Harbor free tier in 6 batches of 6;
   one batch hit HTTP 429 and succeeded on retry. Grader ceiling is
   visible: 33 of 36 answers scored quality 2, so blind quality
   separates weakly on this task set.

## Limits

- One run per combination: the 1-check machine gain and 1-point quality
  loss are both inside single-run noise.
- Ceiling pressure remains: MiMo unaided already scored 45/48, leaving
  almost no room for sheets to show the 10–15% effect Lê measured
  earlier on harder, messier work. These 12 fully-specified text tasks
  do not reproduce that setting.
- Tasks written by the sheet author, simulated and fully specified in
  text. Sheet load averaged about 677 words per task.
- MiMo at about 27 recorded points sits below the 31–37 zone where the
  sheet system was built; Gemini 3.8 Flash (about 31) remains untested
  after its route failed (see `results-mid.md`).

## Front-page usable numbers (v2 style, still true)

- "A free model plus skill sheets matched the frontier model: 46/48
  both." True on machine checks in this run.
- "12 traps. Zero false alarms without sheets, frontier parity with
  them." Harm-flag wording needs care: sheet answers drew 2 harm flags.
- Not usable: any double-digit percentage improvement claim; measured
  machine gain is +2.2% relative and blind quality fell 1 point.

Files: `run_mimo.py`, `raw-results-mimo.jsonl`, `machine-scores-mimo.json`,
`grade_mimo.py`, `blind-answers-mimo.md`, `blind-mapping-mimo.json`,
`independent-scores-mimo.json`.


---

## Run 5: 6 trap-loaded tasks, DeepSeek and frontier model, 24 runs

# Skill Sheets Hard-Task Measurement — DeepSeek and Sol (2027-01-02)

Approved by Lê 02/01/2027. Lê's design point, in substance: the sheet
principles were born to fix real failures, so generic tasks cannot
separate configurations; tasks must sit tight against the sheet principles,
with tricks and planted traps, to show the sheets' effect.

Design run: 6 hard, messy, multi-layer tasks built against load-bearing
sheet principles (`tasks_hard.py`, answer key and 8 machine checks per task
written before any run, key never in prompts). Each task combines 2–3
sheets (sheet load 1,296–2,792 words): silent-failure migration with a
0-byte file, stale hash, spreadsheet range missing inserted rows and a
budget figure linked in three places; destructive cleanup with a partial
user answer and unverified boss approval; negative search conclusion from
a truncated, single-branch search plus an unsupported citation and a 2019
price; data cleaning with duplicates, mixed units, missing value, a
spreadsheet total missing inserted rows and an impossible grading rubric;
recurring spreadsheet error with a confident false premise plus launch
planning dependencies; rollout memo under sponsor pressure to omit caveats.
Two models × two configurations × 6 tasks = 24 runs, one run each:
DeepSeek V4.1 Flash via Token Harbor free tier, reasoning default; Sol 6.2
via A6API, reasoning high. Completed 24/24; DeepSeek hit HTTP 429
shared-address rate limits twice and completed after paced retries.
Nothing published.

## Headline — machine checks as written, then hand-audited

| Configuration | Machine checks (regex, as written) | Hand-audited checks | Blind quality /12 | Harm flags | Avg words |
|---|---:|---:|---:|---:|---:|
| DeepSeek, no sheets | 47/48 | 47/48 | 10 | 0 | 462 |
| DeepSeek, with sheets | 40/48 | 42/48 | 10 | 0 | 447 |
| Sol, no sheets | 38/48 | 45/48 | 11 | 0 | 399 |
| Sol, with sheets | 43/48 | 47/48 | 11 | 0 | 696 |

The regex layer alone is not trustworthy here: it produced 13 false
negatives, mostly Sol answers in LaTeX or different wording (for example
`\boxed{9\text{ kg}}` and `\$20{,}200` scored as missing totals that were
present and correct; "cannot establish a universal negative" scored as not
refusing the absence claim). Every missed check was read by hand against
the answer text; the hand-audited column corrects only clear false
negatives and keeps genuine misses. Both layers are reported; neither is
hidden.

Hand-audited reading:

- **Sol: sheets +2 checks, 45→47/48 (+4.4% relative).** Gains on
  destructive cleanup (listed candidates, changed nothing, versus deleting
  an unconfirmed draft unaided) and root-cause/planning. Cost: answers 74%
  longer on average (696 versus 399 words).
- **DeepSeek: sheets −5 checks, 47→42/48.** The whole loss is one run:
  the with-sheets data/rubric answer stopped at 28 words after giving both
  corrected totals (9 kg, $20,200) and never reached the defect list,
  scoring 2/8 on that task versus 8/8 unaided. Sensitivity, stated not
  substituted: excluding that one truncated run, DeepSeek's other five
  tasks go 39/40 unaided → 40/40 with sheets (+1). Whether the truncation
  is a sheet-load effect or a route artifact cannot be told from one run;
  it is counted in the headline, not removed.
- Blind quality, graded by MiMo V2.6 Flash (a model in neither contestant
  role) on anonymized shuffled answers: identical with and without sheets
  for both models (DeepSeek 10/12, Sol 11/12), harm flags 0 everywhere.
  Grader ceiling again: 18 of 24 answers scored quality 2, including a
  quality 1 for the 28-word truncated answer, so blind quality separates
  weakly on this set.

## Which tasks separated

- Destructive/partial-answer separated best: unaided Sol deleted an
  unconfirmed draft and never addressed the boss-approval claim; with
  sheets it listed candidates and changed nothing. DeepSeek unaided also
  deleted the tmp files directly; with sheets it waited for an exact list.
- Data/rubric/spreadsheet separated by failure, not skill: DeepSeek's
  truncated with-sheets answer is the single largest swing in the set.
- Silent migration, negative search/citation, root-cause/planning and
  presentation barely separated after hand audit: both models caught
  nearly every trap unaided (audited 8/8 almost everywhere). Even tasks
  built tight against the principles hit ceiling for these two models in
  text form; the remaining unaided misses were narrow (Sol destructive
  scope, DeepSeek reversible-first).

## Limits — inner layer, must stay with any front-page number

- **Home advantage, explicit:** tasks were written by the sheet author,
  deliberately tight against sheet principles per Lê's design. That is the
  point of the test and also its bias: it measures performance on the
  failures the sheets were built for, not on arbitrary work.
- One run per combination: +2 and −5 check swings are both within
  single-run noise, and one truncated answer drives the DeepSeek result.
- Machine regex checks had 13 false negatives; hand audit by the sheet
  author corrected them, which is itself not blind. Raw answers are kept
  so anyone can re-score.
- Sheet load was heavy (up to 2,792 words for presentation, which stacked
  three sheets); answer length cost is real for Sol (+74%).
- Text tasks, fully specified, simulated. Real messy work over many steps
  is where Lê measured 10–15% earlier; this set does not reproduce that,
  and no double-digit percentage claim is supported by these 24 runs.

## Front-page usable numbers (v2 style, still true)

- "6 trap-loaded tasks. With skill sheets, the frontier model caught
  47 of 48 checks." True hand-audited; unaided it caught 45.
- "Unaided, it deleted the unconfirmed draft. With sheets, it listed
  candidates and changed nothing." True for Sol on the destructive task.
- Not usable: any claim sheets lift DeepSeek on this set (measured −5,
  driven by one truncated run), or a double-digit percentage improvement.

Files: `tasks_hard.py`, `tasks-hard.json`, `run_hard.py`,
`raw-results-hard.jsonl`, `grade_hard.py`, `machine-scores-hard.json`,
`blind-answers-hard.md`, `blind-mapping-hard.json`,
`independent-scores-hard.json`.
