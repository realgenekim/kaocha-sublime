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

## E2 · 2026-12-07 · Score vs wall clock over 24 reconstructed episodes, with an invented outer-loop score

**Question.** Gene, 2026-12-07: "and do similar comparisons of sublime scores (which may need to be invented) and wall clock times. look up boofarama map to inform all this work. Activate brain fleet." E1 had n = 2 pairs. Can the Boofarama map's incidents raise n?

**Setup.**
- **Episodes (n = 24).** 21 timed incidents from the Boofarama Map (2026-11-16 to 2026-12-05), CD PR #499 (2026-12-03), kiloclaw PRs 73-79 (2026-11-11), and E1's two CD1 eras.
- **Span.** The one Gene felt in each episode: request to live, review to merged or abandoned, queue stall, outage. Kinds differ across rows. Five are lower bounds.
- **Two scales.** The existing rubric (I1-I7). An **invented outer-loop scale (O1-O7)**: slice size, one serial lander, named owner to MERGED, loud waits, land dark never hold, standing policy over rulings, merge-to-visible path.
- **Scorers.** Four brain-fleet seats, each independent: Opus, Codex Sol (gpt-6.2-sol), Codex Astra (gpt-6.2-astra), Gemini 4 Neon (high). Fable was omitted by Gene's rule. Scores were made from a **time-blinded** process description. Consensus = the median per dimension across seats. Overall = the median of the measured dimensions.

**Result.**

| Score | Spearman rho vs minutes | 95% bootstrap CI | n |
|---|---|---|---|
| Consensus, all 14 dimensions | **-0.64** | -0.84 to -0.28 | 24 |
| Consensus, inner (I1-I7) | -0.68 | -0.87 to -0.35 | 23 |
| Consensus, outer (O1-O7) | -0.63 | -0.83 to -0.27 | 24 |
| Delivery spans only (drop E14, E15, E17, E18) | -0.75 | -0.86 to -0.52 | 20 |
| Per seat, all 14 (Opus / Sol / Astra / Neon) | -0.66 / -0.71 / -0.73 / -0.59 | | 24 each |

- **Strongest single dimension:** I2 "verify against the real thing", -0.82 (n = 15). Two seats scored most of its cells.
- **Most robust across scorers:** O3 "named owner to MERGED", -0.63 (n = 21); per seat -0.54 to -0.86.
- **The fleet's prediction:** all four seats predicted O4 "loud waits" would win. It ties O3 at -0.62 (n = 20).
- **Too few to rank:** I4 (warm latency) shows -0.93, but at n = 6.
- **Scorer agreement:** overall scores agree between seats at 0.89-0.97 (inner) and 0.75-0.95 (outer).
- **Largest disagreement: E23, today's agy seat.** One seat scored its outer loop 7 and another scored it 3. The question was whether hot reload onto live is a delivery path or a shadow production.

**What this does NOT show.**
- **Blinding failed partly.** Every scorer had read the map, which holds most durations, and all four said so. The descriptions also contain end-state words ("closed", "failed three rounds"). Treat rho as an upper bound on a hindsight association.
- Some O-anchors contain elapsed time ("within 15 minutes", "same day"), so those scores are partly circular.
- Linked rows (E01/E03, E06/E07, E12/E13) make the p-values and intervals optimistic.
- The map selects memorable incidents. It has no denominator of routine work.
- **The claim we may make** (Codex Sol's wording): "In 24 selected Boofarama episodes, work the fleet scored higher after the fact generally ranked shorter on the recorded clocks."
- **Claims we may not make:** that a score predicts future delivery; that raising it causes faster delivery; that hot reload caused E1's 6x.
- Only 3 episodes carry scores made before anyone knew the times. That is too few to compute.

**What happens next (prospective test, adopted from Sol's attack).**
1. Take the next 20 consecutive small user-visible requests in one repo, on one delivery path.
2. At intake, score them with no timestamps, and seal the scores.
3. A separate recorder logs request to verified visible.
4. The primary endpoint is delivered within a fixed window. Abandoned items stay in the denominator.

The revised O-scale scores process and routing only, never elapsed time. It is in the synthesis.

**Pairs (consensus overall; `u` = no dimension measured).**

| id | episode | minutes | inner | outer |
|---|---|---|---|---|
| E01 | 600/750-line changes reviewed whole | 120 (lower bound) | 6 (3/7) | 4.75 (4/7) |
| E02 | 192-line change reviewed whole | 20 | 6 (3/7) | 6.5 (3/7) |
| E03 | seven small slices | 92 | 7 (3/7) | 7.5 (3/7) |
| E04 | finished work held + hand-built preview | 960 | 3 (4/7) | 3.5 (6/7) |
| E05 | 12 queued, lander busy | 190 | 3 (4/7) | 2.5 (5/7) |
| E06 | send-and-Enter on hands-on seat | 120 (lower bound) | 4 (5/7) | 3.5 (5/7) |
| E07 | send-and-Enter with finisher | 18 | 7 (6/7) | 7.75 (6/7) |
| E08 | lost-draft fix: ownerless, then finisher | 79 | 6.25 (2/7) | 6 (5/7) |
| E09 | hot fix in ordinary queue | 38 (lower bound) | 5.5 (7/7) | 5 (7/7) |
| E10 | dark mode, delegated | 64 | 7 (6/7) | 8 (7/7) |
| E11 | 7 items on hands-on seat, restart wait | 300 (lower bound) | 4 (5/7) | 4.5 (7/7) |
| E12 | 298-line protocol slice | 202 (lower bound) | 4 (5/7) | 3.75 (4/7) |
| E13 | review verdicts never delivered | 210 | 3 (1/7) | 3.5 (4/7) |
| E14 | live on unmerged branch | 12960 | 2 (3/7) | 2 (5/7) |
| E15 | 141 branches: where is X | 30 | 2.75 (4/7) | 2 (4/7) |
| E16 | lander down unseen | 143 | 2.5 (2/7) | 2 (3/7) |
| E17 | notes to coordinator unread | 80 | u | 3.5 (3/7) |
| E18 | decision left in a pane | 240 | 4 (1/7) | 3.5 (3/7) |
| E19 | only reviewer out of quota | 149 | 3 (1/7) | 3 (4/7) |
| E20 | CD #499, warm loop, 131 lines | 8 | 7.5 (6/7) | 8 (6/7) |
| E21 | kiloclaw PRs 73-79 | 9.8 | 7 (7/7) | 5.75 (4/7) |
| E22 | CD1 cold Codex loop | 34.5 | 5 (7/7) | 6 (6/7) |
| E23 | CD1 always-on agy | 5.5 | 6 (6/7) | 6 (5/7) |
| E24 | owed work idle after lid-close | 180 | 5.25 (2/7) | 5 (5/7) |

**Raw data (Anvil, forge@anvil).**
- `~/handoffs/sublime-outer-loop-fleet-2026-12-07.md`: the synthesis, including per-seat and per-dimension tables, disagreements, sensitivity and the spans used.
- `/var/tmp/forge/fleet-outer-loop/`: the brief and blinded episodes (`material/`); seat answers `opus.md`, `sol.md`, `astra.md`, `neon.md`; `sol-attack.md`; analysis scripts and outputs (`analysis/analyze.py`, `times.csv`, `results.md`, `sensitivity.md`).
- `~/handoffs/sublime-wallclock.jsonl`: 22 rows appended with `"source":"reconstructed"`.
