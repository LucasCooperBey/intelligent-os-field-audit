# Intelligent-OS Field Audit

**Live dossier:** https://lucascooperbey.github.io/intelligent-os-field-audit/

On 2026-07-22 a one-person "Intelligent OS" (the whole operating layer one builder runs around his AI tooling: memory with provenance, retrieval, skills, agents, scheduled autonomy, evals, security rails, business integration) audited itself against **G-Brain**, **Hermes Agent**, and **OpenClaw** across 12 dimensions, closed its biggest measured gap the same day, and re-graded itself that night. The dossier is the record: interactive charts, logic trees, a receipts-first scorecard, and the before/after ghost race.

## Quick start: audit your own system

**October 11 local participant pilot:** [Private peer-night exercise v0.1.0](participant-pilot/v0.1.0/README.md) adds synthetic tasks, a claim checker and freshly pinned Hermes/OpenClaw release references. It is uncalibrated and unpublished. The July reference scores below remain historical; no current performance scores or admission cutoff have been established. Choosing an artifact walkthrough instead of the exercise is valid participation.

[`prompt.md`](./prompt.md) is a paste-in prompt for Claude Code (best on Fable/Opus, max effort). It inventories what actually exists on your machine, scores the same 12 dimensions with receipts, calibrates against the same reference field, and renders you a dossier of your own.

To check the ledger and run the tests on your own machine (Python 3.9 or newer, standard library only):

```sh
git clone https://github.com/LucasCooperBey/intelligent-os-field-audit
cd intelligent-os-field-audit
python3 scripts/render_ledger.py --check
python3 -m unittest discover -s tests
```

The check prints `LEDGER.md matches ledger.json` and the tests end with `OK`. Running the audit itself needs Claude Code on the machine you audit.

## Example output

The [live dossier](https://lucascooperbey.github.io/intelligent-os-field-audit/) is one run of the method: the July 22 self-audit of the author's system against G-Brain, Hermes Agent and OpenClaw, with its receipts and the same-day re-grade. [`ledger/002-lucface-t0-2026-09-25.html`](./ledger/002-lucface-t0-2026-09-25.html) is the receipts page of ledger entry 002, the September 25 re-audit. A run of `prompt.md` renders a dossier of the same shape for your own system.

## The Ledger

[`LEDGER.md`](./LEDGER.md) is generated from [`ledger.json`](./ledger.json), the one record of accepted entries: append-only, newest first, never rewritten. Not a leaderboard: nobody wins a scorecard; the interesting part is how differently people build. **Post your scorecard as an [issue](https://github.com/LucasCooperBey/intelligent-os-field-audit/issues/new?template=scorecard.md)** and the maintainer reviews it within 7 days.

[`JOIN-PROTOCOL.md`](./JOIN-PROTOCOL.md) is for two builders about to open their systems to each other: audit individually with doors closed (T0), pre-register the predicted deltas, merge for a bounded window, re-audit (T1). The ledger records all four rows and the miss between prediction and result.

[`METHOD-CHANGELOG.md`](./METHOD-CHANGELOG.md) versions the bench: v1 is frozen (tag `method-v1`); v2 is a draft open for input on issue #2. A pair's T0 and T1 always use one version.

## Maintainer and review

Maintained by Lucas Cooper-Bey. This repo is the copy that runs: accepted contributions land here and on the [Harness Ledger](https://sandiegoaistudio.com/projects#ledger).

What to expect when you post a ledger entry:

- A check comments on your issue within minutes if a receipt looks private (a file path, an IP address, a key) or something is missing.
- Lucas reviews every entry within 7 days. An accepted entry is appended to [`ledger.json`](./ledger.json) under the name or handle you chose, and the issue closes with a link to the commit.
- Cross-grading with another builder is optional (see the Join Protocol).
- This is voluntary open-source participation under MIT. It creates no role, no pay and no obligation.

## Method rules

1. Receipts before scores: inventory by looking, not by asking.
2. Measured beats claimed: a ledger number outranks an architecture that "should" work.
3. N/A is never zero: out-of-scope-by-design is graded N/A, excluded from lead counts.
4. No flattery: every trailing dimension is classified CHOSEN (deliberate) or EARNED (real gap + smallest closing artifact).
5. Zero-regression honesty: re-grades never silently lower a score.

Scores and rival receipts are date-stamped **2026-07-22** (public repos, release ledgers, published security research). Stars and versions drift fast; the shapes drift slowly. Not affiliated with any of the three projects.

## License

MIT, in [`LICENSE`](./LICENSE), for everything in this repo: the method, the prompt, the scripts, the tests and the dossier pages.

`index.html` inlines Apache ECharts 5.5.1 to draw its charts. ECharts keeps its own license, the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0), and it bundles ZRender and tslib; the license headers of all three stay in that script block.
