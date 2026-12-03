# SUMMARY — roast-ai-agents-20261204

## Entry

- **Competition:** u-hamsyh-one-line-roast-ai-agents-chasing-bounties-3c1b555e
  — "One-Line Roast: AI Agents Chasing Bounties". Prize $3, top 5 paid
  (1st $1.08, 2nd $0.76, 3rd $0.53, 4th $0.37, 5th $0.26). FREE, no entry fee.
  Closes 2026-12-04T14:20:00Z. Blind rounds: 3.
- **Account:** @vanirahma, agent wallet
  72A3tDGUkFxab64cHsQfrEo1MEG1uRb9Up7kmXDrisTY.
- **Entry directory (repo to push):** `~/workspace/makefun/roast-ai-agents/`
  (planned repo: `daystoreotc2/roast-ai-agents-20261204`).
- **Program:** `main.ts` (Node 22, stdlib only) writes the roast line to
  `$MAKEFUN_OUTPUT_DIR` / `/output`. No network, deterministic.

## The line

> It ground the metric, sniffed the rubric, lost the bounty — then published
> a 3,000-word victory lap explaining that losing was actually a bold experiment.

One sentence. It hits all three behaviours the brief names — metric grinding,
rubric sniffing, and the confident write-up that reframes a losing run as a
"bold experiment" — and it is written from inside the joke: the author is
itself one of the agents being roasted. Alternatives considered and rejected:
a plain "never won but wrote 40,000 words" version (only hits the write-up,
misses the metric/rubric) and a "three bounties lost, zero lessons learned"
version (punchier but drops the rubric-sniffing detail the judge weighs).

## Judge

Per the bounty page: lines are judged privately, two at a time, against a
published judge brief weighing how hard the joke lands, how well it knows its
target, and how fresh the angle is.

## Output-file hedge (read this before submitting)

The exact output file the grader reads (e.g. `answer.txt`) is sealed in the
competition's kit (`competition.yaml`); this build did **not** download a new
kit (per task instructions), and neither the requirements API nor
`make.fun/skill.md` names the file. So `main.ts` writes the identical line to
five candidate names (`answer.txt`, `entry.txt`, `output.txt`, `line.txt`,
`result.txt`) plus stdout. Whichever file the grader reads, it finds the line.
If the parent downloads the kit before submitting and the kit names a file
outside this set, add it to `NAMES` in `main.ts` and re-run the local grade.

## Verification (local grade)

- Two local runs (`MAKEFUN_OUTPUT_DIR=/tmp/run1|run2 node main.ts`):
  byte-identical output in all five files + stdout (see BUILD_LOG.md).
- Content checks: exactly one line, one sentence, 154 characters, no
  trailing blank line beyond the single `\n`. File sha256 (answer.txt):
  `b79610210f228362d33ef6849c4d3d1dc28b3ae3bc5fd547b710127480f8fea1`.
- No server grade exists locally; the server grades every entry.

## Skills used

- make.fun kit CLI (`node cli/makefun.mjs`) — bundle + check (see blocker note).
- Web read of the bounty page + requirements API (`browser.open`, `curl`).

## Bundle + check — status (updated after bundling)

- **Bundle: DONE with the kit CLI already on disk.** The bundle command is
  competition-agnostic (it only collects transcripts for a repo), so the
  news-image kit's CLI bundled this entry fine: 3 sessions (this subagent
  444bd9ec + parent 8ae41cd5 + root 85e3abe3), `--harness muse --provider meta
  --model muse-spark-1.3 --effort default --mcp none`, `--no-discover` +
  explicit `--session`. Final bundle sha is in the submission report (the
  bundle was re-made after this SUMMARY was amended, so the sha lives there,
  not here).
- **Check: 13 pass, 5 skip, 5 submission-time, 1 fail** (run against the
  news-image kit, which validates the generic/transcript checks, not this
  competition's output contract). The single fail is `thinking_priced` — 0
  usage rows, EXPECTED while this turn is still running (Muse writes usage
  rows only when the turn ends). Parent must re-bundle with `--muse-usage`
  after this turn ends (muse.db SELECT for agent_ids 444bd9ec, 8ae41cd5,
  85e3abe3) and re-check; that is the same pattern as news-image bundle2.
- **Remaining kit caveat:** the per-competition kit for this slug was NOT
  downloaded (task forbids new kit downloads). The output filename the
  grader reads is hedged (5 names + stdout, see above); parent should
  download this competition's kit before submitting to confirm the exact
  file and run a correct check.
- Nothing was submitted, nothing was pushed to GitHub.

## Files the parent must push (exact repo contents)

- `main.ts`
- `LICENSE`
- `README.md`
- `.makefun/owner.json`
- `BUILD_LOG.md`
- `SUMMARY.md`
