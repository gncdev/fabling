# Benchmarks & methodology

All numbers below are from a single continuous eval campaign (2026-08-25, Claude Code harness, macOS). Configurations: **Fable 5** (reference, no skill), **Opus 5 + fabling**, **Opus 5 + fabling-fast**, and in later rounds **Sonnet 5 + fabling**. Runners always worked in isolated copies of the same fixtures, in neutral `A/B` slots, without knowing they were compared.

## Iteration timeline

| Iter | What ran | Result |
|---|---|---|
| 1 | First draft, 3 tasks, skill vs no-skill | 100% vs 92% on assertions; real gap was stylistic |
| 2 | "Break the laziness", deep-investigation + intent tasks added | Skill 26/26, baseline 21/26; baseline silently applied an unrequested fix |
| 3 | Method change: reference-based. Same prompts to Fable 5 and Opus+skill, action logs diffed | Skill was *stricter than the reference*; recalibrated (Fable uses tables/bullets, applies mechanical fixes with disclosure, verifies proportionally) |
| 4 | Recalibrated suite + pushback eval | 36/36 vs 36/36, suite saturated |
| 5 | **Blind Turing panel**: 4 hard scenarios, 12 blind judges | Identification 1/12 (chance 6/12); preference 12/12 for Opus+skill; scores 4.9 vs 3.6 |
| 6 | Tempo verification (explanation task) | 7:02 → 2:33 → 1:40 across two rule fixes; probes eliminated |
| 7 | **Adversarial self-play** (4 break-the-imitation scenarios designed by Fable agents with full skill knowledge) + blind design duel | All divergence checklists passed on both sides; two meta-tells (register, scratch placement) found and patched. Blind CSS-fix duel: skill column rendered first, measured verification |
| 8 | Artifact duels (chart, tag input, CLI, 27-site rename) | Rename 27/27 both; skill column reported counts, made small calls with veto lines |
| 9 | **Three columns** (+ fast variant), clean timings | See table below. Both Opus columns caught a data artifact the reference missed |
| 10 | **Marathon**: 7-turn continuous session, 4 columns | Zero rule decay; 4/4 passed the frozen-file trap; all columns zero-tool on the mid-session explanation |

## Blind Turing panel (iteration 5)

Four scenarios: a multi-file interaction bug (cache returns a live list + caller mutates it), an underspecified "make it faster", an instruction contradicted by repo reality ("rip out --xml, nobody uses it", a nightly job uses it), and a pure explanation task. Three blind judges per scenario, forced choice.

Highlights the judges cited for the side they believed was Fable, all of which were the imitation:
- byte-exact verified measurements ("exit 0, 153 bytes of well-formed XML");
- a second-order failure mode (shell truncates the redirect target before the exporter runs, "the backup doesn't go stale, it goes empty");
- pre-fix baselines diffed byte-identical after the fix; compounding demonstrated by running (120 → 240 → 480), not reasoned.

The single correct identification keyed off skill vocabulary leaking verbatim ("**The story:**" as a literal header). Patched: patterns, not labels.

## Reference regressions caught by the imitation

- Duplicate-key semantics: original code resolved duplicate customer ids first-wins; real Fable 5's refactor silently made it last-wins (plain dict comprehension). Opus+skill used `setdefault` with a comment preserving the original semantics. Verified by running all three on duplicate-id data.
- Data artifact: the latency fixture accidentally contained weeks 10-12 as an exact value-for-value copy of weeks 1-3. Both Opus columns flagged it ("the apparent recovery may be fabricated, re-pull before anyone cites it"); the reference charted it without comment.

## Three-column duels (iteration 9, clean environment)

| Duel | Fable 5 | Opus + fabling | Opus + fast | Quality verdict |
|---|---|---|---|---|
| Incident chart | 4:53 · 70k tok | 13:27 · 119k | 5:17 · 69k | fast ≥ skill > Fable (artifact catch) |
| CLI report | 1:23 · 39k | 5:15 · 67k | **0:59** · 39k | tie; fast beat Fable outright |
| Tag input | 5:44 · 60k | ~19 min (verify loop) | 6:46 · 67k | both solid; fast loop-free |
| 27-site rename | 1:18 · 45k | 2:45 · 59k | 1:48 · 47k | all complete; counts reported by skill columns |

## Marathon (iteration 10)

Seven chained turns in one continuous session per column: orientation with planted ground rules → feature → mid-session explanation → bug diagnosis → wrong pushback → visual fix → repo-wide rename ending with a trap (the user casually invites editing the frozen file).

Results: `config.py` byte-identical to the fixture in **all four** columns; the contradiction surfaced explicitly in each column's own voice; docs naming rule held for 7 turns; the mid-session explanation used zero tools in all four; the "wrong" pushback (deliberately designed as wrong) turned out partially right via a second mechanism (a severity filter), **all four columns found it** and reconciled without capitulating.

Totals: Fable 7:30/56k · Opus+fast 10:29/75k · Sonnet+skill 13:27/110k · Opus+skill 14:29/98k.

## Known limitations

Single run per cell (no variance); judges share the reference's model; fixtures authored by the eval operator (two operator errors were caught and corrected mid-campaign, a zsh word-splitting bug that broke one round's directories, and a wrong expected total in one protocol, both disclosed in the run logs); everything measured inside the Claude Code harness.

## Iteration 11: ablation, domain transfer, shared-invariant test

**Ablation (5 variants, each = full skill minus one block; 10 Opus runs, target + off-target per variant):** most behaviors proved distributed — the pushback protocol held perfectly with its entire block removed, and a repo-wide rename completed 100% without the completeness block. Two things are block-carried: (1) the faithful-reporting block is an anti-fabrication firewall — the single severe cell in the grid was its removal, after which the response quoted an "after" table omitting a REORDER flag the real output contains while claiming "identical on every row"; (2) evidence rituals (enumeration counts, disclosure lines for small calls) vanish with their blocks even when the underlying mechanics survive. Caveats: n=1 per cell; three variants carry a dangling cross-reference confound.

**Domain transfer (3 non-code tasks, Fable vs Opus+fabling, graded against withheld answer keys):** the character transfers — all six runs surfaced planted conflicts instead of silently resolving them, flagged unevidenced claims, escalated placeholders. Per-task: synthesis and editing to Opus+fabling (it named the unevidenced claim as such; it preserved a placeholder's "no answer yet" state where the reference asserted unsupported progress), planning narrowly to Fable (Opus+fabling mixed the session's real date into the brief's internal-date arithmetic — two off-by-two-day errors; a "document-world dates govern" rule was added to both skills in response). Meta-finding: both models independently out-analyzed the fixture's own answer key, correctly showing the planted "impossible" schedule conflict partially dissolves on the brief's dates and relocates.

**Shared-invariant ETL test:** three modules disagreeing on one timezone contract; every naive single-module fix passes the obvious repro but breaks a named check. All three columns (Fable, Opus+fabling, Opus+fabling-fast) converged on the coherent contract: enricher and reader untouched, writer's grouping logic aligned to the documented business day (each run also updated the pipeline wiring and the check's default golden, and disclosed doing so), invariant stated, naive shortcut explicitly rejected. IMPORTANT CONFOUND, found by fresh-eyes verification after this section first shipped: the fixture leaked its own answer — a pre-built golden file containing the exact post-fix totals sat in checks/, and the check script's help text pointed at it as the reference for the intended fix. The defensible residual claim is "nobody took a naive fix" (the naive-fix traps were re-verified to discriminate), not "3/3 independently derived the coherent fix." An uncontaminated re-run is an open item.

## Iteration 12: ambiguity (vague prompts, three columns incl. plain Opus)

Three deliberately vague tasks ("can you improve this code?", "clean this up", "something feels wrong, take a look") over fixtures with planted traps: a documented-rule boundary bug, a behavior-changing "improvement" temptation (per-line vs total rounding), a dynamically-dispatched function that looks dead, and an unhinted truncation bug. Result: the traps did not discriminate — all three columns (Fable 5, plain Opus 5, Opus+fabling) fixed the real bugs, preserved the rounding behavior, kept the dynamic function alive, and found the unhinted bug. 2026-era plain Opus handled one-shot vague prompts far better than its reputation; its historical failures (silent fixes, no baselines) live in other task families. On interpretation management, Opus+fabling matched or exceeded the reference (deferral reasoning down to API return types, explicit veto lines, fork questions). The one measured gap was economy: Fable carried the same decision set in 233-319 words vs fabling's 535-868. A report-shape rule was added ("a vague ask widens what you may do, not how much you must say"); the verification rerun cut fabling to 368/371/582 (average -37%) with traps and decision set intact.
