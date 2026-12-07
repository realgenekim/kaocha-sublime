# Sublime experiment log

Append-only, newest last. Each entry: the question, the setup, the numbers with their n, the confounders, and where the raw data lives. A correction is a new entry. Scores use the sublime-score rubric: 7 dimensions, 1-10, `u` = unmeasured, overall = the median of the measured dimensions.

## E1 · 2026-12-07 · Does a more sublime way of working deliver faster? CD1, cold Codex loop vs always-on agy seat

**Question.** Gene, 2026-12-07: "i also want ot prove that sublime scores correlate with end to end wall clock times (of relevant parts of begin/end that matter)". On seeing the first result: "This is epic.  Add to experiment log in sublime repo."

**Setup (a natural experiment, not a designed one).** One seat (CD1, owner of the CD Hopper UI in code-directory-cluster), one day, two working styles:
- **Cold Codex loop** (until 15:14Z): a shell loop started one `codex exec` per hand-back file, each in a fresh worktree, strictly oldest-file-first.
- **Always-on agy seat** (from 15:14Z): one long-lived agy session (Gemini 4 Neon, high) with context kept and a warm nREPL into the live Hopper JVM. Proven changes are hot-reloaded, then verified in headless Chromium.

**Spans** (per work item):
- **Request to live:** Gene's message timestamp to the change verified on the live page. This is the span Gene feels.
- **Queue wait:** request to the builder starting.
- **Hands-on time:** builder start to end.

**Result.**

| CD1 working style | Sublime score | Request to live (median) | Queue wait | Hands-on time |
|---|---|---|---|---|
| Cold Codex loop (until 15:14Z) | 5 (7/7) | 34.5 min (n=7) | 16 min | 7 min |
| Always-on agy seat (after) | 6 (6/7) | 5.5 min (n=4) | 4.5 min | 3.2 min |

- About **6x faster** request-to-live, in the style that scored one point higher.
- In the cold-loop era, 24 of 34 items have no record of ever going live. They were only queued for landing.
- **Request to merged** (median 599 min, n=9) measures the merge queue, not the builder: for normal items, 88-99% of it was waiting at the lander after CD1 finished. Use request-to-live to judge a builder.

**What this does NOT show.**
- n = 2 (score, time) pairs. Spearman is meaningless below n = 5. A strong claim needs about 15-20 batches; a modest one about 30.
- **Confounders:** the model changed (Codex to Gemini Neon); item sizes differ; the agy items were all express priority; Gene was actively steering.
- One dimension moved the **wrong** way: isolation (dim 3) scored lower in the faster era, because agy verified on the live page.
- So this is a **direction, not proof**.

**What happens next.** A standing instrument gathers more points without anyone remembering to:
- `~/bin/sublime-watch` meters every builder seat hourly (cron) and on each watch pass;
- every batch adds a row (scores per dimension plus the four spans) to `~/handoffs/sublime-wallclock.jsonl` on Anvil.
Re-run the correlation at n >= 15. The next clean test holds the model fixed and varies one sublime dimension, for example the same seat with and without a warm REPL.

**Raw data (Anvil, forge@anvil).**
- `~/handoffs/sublime-vs-wallclock-2026-12-07.md`: full report and per-item table.
- `/var/tmp/forge/sublime-wc/`: working files.
- `~/handoffs/sublime-cd1-hopper-2026-12-07.md`: the agy-era scorecard.
- `~/cd1-hopper/LANDING.md` (job START/END) and `~/cd1-hopper/live/replies.jsonl` (Gene's request times).
