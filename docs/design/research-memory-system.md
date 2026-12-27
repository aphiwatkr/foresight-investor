# Research memory system for finding 10x stocks: design

Status: proposed, 2026-12-27. Nothing here is built yet.

## 1. The problem

New research starts without old research because nothing forces the two to meet. The current site shows this:

| Evidence in the current site (built 2026-11-08) | Effect |
|---|---|
| 17 securities have a deep memo. Only 1 of them (SEZL) also has a factor rating and a research note. | The 10x candidates and the rating engine cover different stocks. |
| 333 of 343 research notes carry the same date, 2026-11-06, because each weekly run overwrites them. | There is no earlier view to compare with. |
| HRMY scored 8/8 and was called "batch-best", but its own bull case is 2.4x. | A good company was filed as a 100x candidate. |
| The HRMY memo has a correction banner, but the wrong drug description is still in the body. | Corrections do not replace the wrong fact. |
| Round-1 memos had material financial errors in 5 of 10 names. | Figures were typed into prose, not taken from sourced data. |
| `AGENTS.md` already says "read hotcache first". | An instruction alone was not enough. |

**Main design decision:** the system refuses to save new research on a security until it has accounted for the previous research on it.

## 2. Requirements

**What it must do**

1. Keep one permanent file per security, with financial, outlook, momentum and recommendation sections.
2. Timestamp every entry and never overwrite one.
3. Load earlier findings before new research, compare them, and combine both into the new recommendation.
4. Keep every method and algorithm as a versioned skill that later sessions can find and run.
5. Rank all securities against the 10x objective, and record how past calls turned out.

**Qualities it needs**

- One user, about 350 securities, and any number of Claude sessions, sometimes at the same time.
- Readable without special software, and low cost to run.
- Private, because it holds real decisions.

**Assumptions to confirm**

- The target is **10x within 10 years**. The earlier 100x goal stays as a tag for the few names that could go further.
- The system recommends. You decide, and no trades are placed.

## 3. Overview

```
             you, or a Claude session in any app
                          |
                   skill: research-security
                          |
  1 OPEN ------> 2 GATHER ------> 3 COMPARE -----> 4 FILE
  load past      fetch new        judge every      validate, then
  record,        facts, run       old claim        save or reject
  lessons        methods          against new
  and methods                     facts
     ^                                                  |
     |                                                  v
  +--+--------------------------------------------------+--+
  |          PRIVATE GIT REPOSITORY (source of truth)      |
  |  securities/   one folder per security                 |
  |  .claude/skills/   methods and algorithms              |
  |  ledger/       predictions and results                 |
  |  wiki/         themes and lessons                      |
  +---------------------------+----------------------------+
                              | rebuilt at any time
                              v
            SQLite index --> dashboard, rankings, due list
```

Git files are the only source of truth. The database and dashboard are generated from them, so they cannot drift into a second version of the research.

## 4. Repository layout

```
securities/
  HRMY/
    profile.yaml                    identity, themes, aliases, current stage
    facts.jsonl                     every sourced number; append only
    records/
      2026-10-05-initiation.yaml    never edited after saving
      2026-11-05-earnings.yaml
    CURRENT.md                      generated: latest view plus history
.claude/skills/
  research-security/                the four-step workflow
  tenx-score/
    SKILL.md                        when and how to use it
    method.yaml                     version, status, evidence
    run.py
    tests/
ledger/predictions.jsonl
wiki/themes/   wiki/lessons/
tools/research.py                   open, file, due, rank, rebuild
```

## 5. Data model

### 5.1 Facts

Each number is stored once with its source and two dates: the period it describes, and the date we learned it. The second date lets a backtest see only what was known at the time.

```json
{"id":"f-0142","metric":"revenue","period":"2026-Q2","value":261.28,"unit":"USD_m",
 "known_at":"2026-10-05","source":"yfinance","supersedes":null}
```

A correction is a new fact that names the old one in `supersedes`. Any record that used the old fact is then listed for review.

### 5.2 Research record (the template)

```yaml
id: HRMY-2026-10-05
security: HRMY
type: initiation          # initiation | earnings | event | review | exit
created_at: 2026-10-05T00:00:00Z
previous_record: null     # must be the latest record, if one exists
price_at_record: null     # required for new records; not stated in the old memo
methods_used: [legacy-memo-scorecard@1]

financial:                # refers to facts, never typed by hand
  facts: [f-0142, f-0143]
  reading: "Revenue growth re-accelerated to +30% in Q2 2026; net cash $612M."
outlook:
  thesis:
    - {id: T1, claim: "Wakix patient growth continues", test: "revenue growth >= 20%"}
    - {id: T2, claim: "Net cash and buybacks limit downside", test: "net cash not falling"}
  risks:
    - {id: R1, claim: "Almost all revenue comes from one product"}
  scenarios:              # 2031 values
    bull: {revenue_usd_m: 1600, net_margin: 0.25, pe: 14, multiple_of_cap: 2.4}
    base: {revenue_usd_m: 1200, net_margin: 0.20, pe: 11, multiple_of_cap: 1.1}
    bear: {revenue_usd_m: 800, net_margin: 0.12, pe: 7, multiple_of_cap: 0.3}
momentum:
  trend: null             # the old memo has no momentum section
  relative_strength: null
recommendation:
  action: ACCUMULATE      # as written in the old memo
  tenx_stage: compounder  # what the new test in section 7 would assign
  conviction: high
  invalidation: ["Patient growth stalls", "Net cash drawdown begins"]
  next_review: 2027-04-05

changes: []               # required whenever previous_record is set
```

Unknown values stay `null`. The validator reports them as gaps and does not accept a guess in their place.

### 5.3 The comparison (`changes`)

Every earlier thesis point, risk and invalidation must receive one verdict:

| Verdict | Meaning |
|---|---|
| `confirmed` | New facts support it. |
| `weakened` | New facts count against it, but the test still passes. |
| `broken` | The test failed. |
| `untested` | No new evidence. The reason is required. |
| `replaced` | A better claim takes its place, with a link to it. |

```yaml
changes:
  - {ref: T1, verdict: weakened, evidence: [f-0201], note: "Growth slowed but is above 20%"}
```

(Illustrative; this is not a finding about HRMY.)

## 6. Workflow

1. **Open.** `research.py open HRMY` prints a briefing: the current view, all past recommendations with the return since each one, open claims and predictions, lessons that apply, and the methods to use. For a new security it shows theme peers and similar past cases.
2. **Gather.** Fetch facts newer than the last record and run the listed methods.
3. **Compare.** Give each old claim a verdict, then list what is new.
4. **File.** `research.py file` saves the record, or rejects it and says why.

**A record is rejected when**

- `previous_record` is not the latest one. This also catches two sessions working on the same security.
- An earlier claim or invalidation has no verdict.
- A figure has no fact behind it.
- A method is unregistered or has no version.
- An invalidation is `broken`, but the action is still to buy and no override reason is given.

The same checks run in GitHub on every push, so a session that skips the tool is flagged there too.

### How old and new findings are combined

Old and new scores are **not averaged**. That would let stale facts dilute fresh ones. Instead:

- The score is recalculated from the full set of facts, old and new, using the latest value of each.
- Claims carry forward with their verdicts, so the thesis keeps its history.
- If a method changed version, the previous facts are scored again with the new version. The score change is then split in two: **the company changed** and **our method changed**.
- Conviction can rise only when a claim was `confirmed`. A price rise alone is not enough.

### When a security is updated

| Trigger | Update |
|---|---|
| New quarterly results | Full record |
| Price moves 20% or more since the last record | Event record |
| An invalidation test fails | Immediate review |
| A corrected fact or new method version | Rescore; full record if the action changes |
| 100 days without a record | Added to the due list |

## 7. Evaluating a 10x stock

### Step 1: can the arithmetic reach 10x?

```
return multiple = revenue growth x margin expansion x valuation change / share dilution
```

10x needs 25.9% a year for 10 years, or 58.5% a year for 5.

The **bull case must reach 10x**, with valuation contributing no more than 2x. A stock that fails is labelled `compounder` and leaves the 10x list, however good the company is. HRMY's bull case is $1.6B x 25% x 14 = $5.6B, against a market value of $2.31B. That is 2.4x, so it would fail.

### Step 2: which stage is it in?

The October 2026 study of 22 winners found that winners looked like ordinary companies at their low point. The difference appeared about 12 months later, when revenue growth turned positive in 16 of 17 cases. Timing is therefore tracked as a stage:

| Stage | Evidence needed | Default action |
|---|---|---|
| `base` | Within 40% of its 2-year low and at least 30% below its high; can fund itself | Watch |
| `inflection` | First confirmed improvement in growth or margin | Starter position |
| `confirmed` | Second improving result, thesis claims confirmed | Add |
| `riding` | Already risen strongly, thesis intact | Hold, do not chase |
| `broken` | An invalidation test failed | Exit review |

### Step 3: score the quality of the case

Five pillars, 0 to 2 points each, carried over from the existing framework with the study's corrections:

1. **Demand wave:** early in a large, growing market.
2. **Hidden strength:** niche leadership the market has not priced. Software needs a gross margin of 40% or more; hardware is judged on technology and cycle position.
3. **Operator:** ownership, capital allocation, track record.
4. **Improvement:** revenue or margin is turning, with proven unit economics.
5. **Overlooked:** few analysts, or filed under its old business.

Low trading volume limits position size. It no longer rejects a stock, because 6 of 10 measurable winners would have failed the old volume rule at their low.

**Caution:** in the site's own historical test, the price-based screen showed no edge from 2018 to 2022. The one strong year, 2023, is a single sample. This score starts as `provisional`: it ranks what to study and does not prove what to buy.

## 8. Method registry

Methods live in `.claude/skills/`, the folder Claude Code loads project skills from. Each has instructions for Claude, code where the step can be computed, and a status card:

```yaml
id: tenx-score
version: 1.0.0
status: provisional       # draft | provisional | validated | retired
purpose: "Rank securities against the 10x objective"
inputs: [facts, price_history]
evidence:
  - {test: "2018-2022 yearly starts", result: "no edge"}
  - {test: "2023 start, 3 years", result: "8 of 15 reached 3x vs 17.7% base rate"}
known_failures: ["Selects beaten-down stocks that stay down"]
supersedes: hundredx-screen
```

- **Changed logic means a new version.** Old records keep naming the version they used.
- **`validated` requires** a test that uses only information known at the time, over more than one period.
- **Retired methods stay visible** with the reason, so a rejected idea is not rediscovered. The withdrawn 71.9% result is the first entry; it used future data.
- **Lessons** from scored predictions go in `wiki/lessons/`, tagged by theme and method, and appear in the opening briefing.

**First methods to register:** 10x score, winner anatomy study, Foresight Factor Model, MDAEM v4, QAE, memo quality checks, and Thai company lookup (DBD).

## 9. Reliability

| Risk | Handling |
|---|---|
| Two sessions edit one security | The second save is rejected, then re-opened on the latest record |
| Data source unavailable | Record the gap, keep the older fact with its date, never estimate silently |
| Two sources disagree | Keep both; company filings outrank aggregators; flag differences above 2% |
| Weekly job stops | The dashboard shows the last success, and a missed run raises an alert |
| Index is damaged | Rebuild from the files |

**Size:** 350 securities x 6 records a year is about 2,100 small files, roughly 20 MB. Git and SQLite handle this easily, so no server is needed.

## 10. Trade-offs

| Decision | Chosen | Alternative | Reason |
|---|---|---|---|
| Storage | Files in Git | Cloudflare D1 or BigQuery | Every session gets the history with the code. Cost: weaker live queries, which SQLite covers. |
| Location | New private repository | This repository | This one is public and holds only generated pages. |
| Records | Never edited | One page updated in place | Comparison needs the old view. Cost: more files. |
| Enforcement | Reject on save | Instructions only | Instructions already failed. Cost: each update takes a little longer. |
| Methods | Skills with version cards | Wiki pages only | Skills can be run and are found automatically. The wiki explains; the skill executes. |
| Coverage | Full records for candidates only | Full records for all 350 | Depth where it matters. The rest get facts and scores. |

**Revisit when** there is a second user, live intraday data is needed, or the index takes more than a minute to rebuild. That is the point to move to a hosted database.

## 11. Build plan

| Phase | Delivers | Done when |
|---|---|---|
| 1. Memory | Layout, template, `open` and `file`, validation, tests | A second HRMY record that ignores the first is rejected |
| 2. Migration | 17 memos, latest ratings, predictions and decisions imported as `legacy` records | Opening any of the 17 shows its old thesis and invalidation |
| 3. Methods | 10x score and the first registered skills | A fresh session finds and runs the score without being told how |
| 4. Updates | Data fetching, due list, weekly job | New results create a due item without prompting |
| 5. Dashboard | Security timeline, 10x stages, method and prediction results | You can see why any recommendation changed |

Phase 1 comes first because later research is lost again without it.

**Limits on migration.** Earlier weekly ratings were overwritten here and this repository has a single commit, so only the latest set can be imported from it. Older snapshots and the Python engine may still be on your computer. Without them, methods must be rebuilt from their written descriptions and tested again.

**Network.** Phase 4 needs SEC and price-data hosts allowed in the cloud environment. They are not on its current list.

## 12. Decisions needed

1. **Location:** a new private repository (recommended) or this public one.
2. **Target:** 10x in 10 years (recommended) or a shorter period, which leaves far fewer candidates.
3. **Old engine:** connect the computer that holds it, or rebuild the methods from their documentation.
