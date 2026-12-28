# Scarab conformance reports

Generated reports of [Scarab](https://github.com/KD5UJC-XYZ/scarab), a Cardano node in Scala, for pragma-org's
[node-diversity-conformance](https://pragma-org.github.io/node-diversity-conformance/) site. They are written by `scripts/conformance/run.py` and published on
demand by `scripts/conformance/publish.py` of the Scarab repository (`docs/running/conformance.md` there), which
also writes this file: do not edit it by hand.

The Plutus scenarios can be run with each of Scarab's Plutus evaluators:

- `scarab`: Scarab's own Plutus evaluator (`uplc`), the production one

The production evaluator's reports carry the plain names, and those are the ones the site reads and scores. Another
evaluator's report carries `.<evaluator>` after its name, so that each evaluator is compared with the reference's
expectations, by the same rules, and the evaluators with each other.

- `latest/<scenario>[-<era>][.<evaluator>].json.gz`: the newest report of each scenario, era and evaluator, with its
  `.provenance.json` beside it. The site reads the production evaluator's from
  `https://raw.githubusercontent.com/KD5UJC-XYZ/scarab-conformance/main/latest/`.
- `reports/<scenario>/scarab-YYYYMMDD-<scenario>[-<era>][.<evaluator>].json.gz`: every published report, dated
  (UTC) by its `generated_at`, with its `.provenance.json`: the Scarab commit, the pinned inputs and their
  checksums, the tool, its arguments, where it ran (the runner, and the CPU and limits of its container) and the
  checks the report passed.

## Results

The scores of the reports in `latest/`, as pragma-org's [node-diversity-conformance](https://pragma-org.github.io/node-diversity-conformance/) site computes them by its
rules at [`03e2ce3a1`](https://github.com/pragma-org/node-diversity-conformance/tree/03e2ce3a189f702796518987c33a61c91f1c03f5), computed again each time
reports are published.
The overall score is the mean of the ratios of the site's 4 scenarios; a scenario without a
readable report counts zero.
Ratios are shown as the site shows them, cut to two decimals.

| Scenario | Met | Total | Ratio | Scored |
|---|--:|--:|--:|---|
| `cbor-decoding`, Conway | 50,580 | 50,644 | 99.87% | yes |
| `cbor-decoding`, Dijkstra | 34,850 | 40,437 | 86.18% | no |
| `ledger-rules` | 408 | 408 | 100% | yes |
| `uplc-conformance` | 1,063 | 1,064 | 99.90% | yes |
| `uplc-turbo` | 3,995 | 3,997 | 99.94% | yes |
| **Overall** | | | **99.93%** | |

- `cbor-decoding`: a sample is met when it decodes as the dataset expects.
  The site scores a node by its Conway report, or by another era's when it has no Conway report it can read.
- `ledger-rules`: a fixture of the site's corpus is met when the reported result is the one the fixture expects
  (`pass`, the failing predicate, or `DecodingFailure`); a fixture without a result fails.
- `uplc-conformance`: an expected vector is met when the vector reported for its id, Plutus version and protocol
  version gives the expected result, whitespace aside, and, where a budget is expected, the expected budget.
- `uplc-turbo`: a benchmark of the corpus is met when its CPU time is at most twice its CPU budget or within
  200 µs of it, and its memory at most twice its memory budget or within 320 KiB of it;
  a benchmark that is not reported fails.
  The times depend on the machine that took them, which the report's provenance names.
  The site also fails a benchmark whose budget disagrees with the other nodes' reports, which this count leaves out.

## Reports in `latest/`

| Report | Evaluator | Date (UTC) | Scarab commit | sha256 of the file |
|---|---|---|---|---|
| [`cbor-decoding-conway`](latest/cbor-decoding-conway.json.gz) | `scarab` | 2026-12-28 | [`927e8dcde`](https://github.com/KD5UJC-XYZ/scarab/commit/927e8dcde9968fa48cb419d4142ac651d7e2f6aa) | `1586c983cacff983` |
| [`cbor-decoding-dijkstra`](latest/cbor-decoding-dijkstra.json.gz) | `scarab` | 2026-12-28 | [`927e8dcde`](https://github.com/KD5UJC-XYZ/scarab/commit/927e8dcde9968fa48cb419d4142ac651d7e2f6aa) | `5d5f35a04a2fe84e` |
| [`ledger-rules`](latest/ledger-rules.json.gz) | `scarab` | 2026-12-28 | [`927e8dcde`](https://github.com/KD5UJC-XYZ/scarab/commit/927e8dcde9968fa48cb419d4142ac651d7e2f6aa) | `a70c943b5aec960d` |
| [`uplc-conformance`](latest/uplc-conformance.json.gz) | `scarab` | 2026-12-28 | [`927e8dcde`](https://github.com/KD5UJC-XYZ/scarab/commit/927e8dcde9968fa48cb419d4142ac651d7e2f6aa) | `8f8d4add86b096e1` |
| [`uplc-turbo`](latest/uplc-turbo.json.gz) | `scarab` | 2026-12-02 | [`1b6c39e29`](https://github.com/KD5UJC-XYZ/scarab/commit/1b6c39e2987aa30616cb27090a09f6fb5f290873) | `57fa0129798d3a52` |
