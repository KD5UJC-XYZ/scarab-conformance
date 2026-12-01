# What Scarab's reports still miss

The scores in [README.md](README.md) are computed by the site's rules from the reports in `latest/`. This page
lists every case those reports do not meet, by scenario, with what is known about each and where it is
tracked. Unlike `README.md`, it is written by hand, and it is brought up to date when reports are published;
a case leaves the page when a report meets it.

As of the reports of Scarab [`fb043f9c5`](https://github.com/KD5UJC-XYZ/scarab/commit/fb043f9c5141e6bcffc4dea43cc057750d566814),
published 2026-12-01.

## uplc-turbo: 1 of 3,997 programs

Measured on a GitHub-hosted runner with an Intel Xeon 6975P-C, with 3 CPUs and 8 GB given to the container.

One defect:

| Program | Missed on | CPU time | Memory | Tracked |
|---|---|---:|---:|---|
| `8100C5F1EEA24F95…-0-D0E1E5DC…-v2` | memory and CPU time | about 45 times budget | 1,646 times budget | [scarab#1475](https://github.com/KD5UJC-XYZ/scarab/issues/1475) |

It is missed in every run, on every machine, by the same margin. Its cost is in arbitrary-precision integer
arithmetic.

No other program is missed. Reports before Scarab `fb043f9c5` also missed one to four programs on CPU time
alone, at 2.0 to 2.9 times budget and not the same ones from report to report. Two changes to the evaluator
([scarab#1582](https://github.com/KD5UJC-XYZ/scarab/issues/1582)) took the corpus to about 0.43 of the time it
took before, the program above aside: in this report the median program takes 0.44 of its budget and the 99th
percentile 0.94, so that a run's variation no longer reaches the limit of two times.

The score depends on the CPU that measured it, less than it did. Runs of this evaluator on 2026-12-01 on an
AMD EPYC 9V74 and on an Intel Xeon Platinum 8370C each met 3,995 programs, where a report of the evaluator
before these changes met 3,857 on that Xeon. Reports are published only from the CPU named above, and each
report's provenance names the CPU it was written on.

Memory: 3,996 of 3,997 programs are within the memory limit, in every run.

## uplc-conformance: 1 of 1,064 vectors

| Vector | The site expects | Scarab reports | Tracked |
|---|---|---|---|
| `term_constr_constr_07_v3` (Plutus V3, protocol 11.0) | parse/decode error | evaluation failure | [scarab#1474](https://github.com/KD5UJC-XYZ/scarab/issues/1474) |

This is not a difference from the reference, as far as Scarab's own check goes
([scarab#1474](https://github.com/KD5UJC-XYZ/scarab/issues/1474#issuecomment-7300207419)). In the site's corpus the
vector's text is `(program 1.1.0 (constr -5 (con integer 1) (error)))`, which a parser refuses, and the `.flat`
beside it (`0101008fbffffffffffffffff01a400561`) is a different program: a negative tag has no Flat encoding, and
those bytes decode to the same fields under tag 2^64−5. Run through plutus-ledger-api 1.70.0.0 and 1.71.0.0 as a
script of Plutus V3 at protocol 11, they are admitted and then fail in evaluation, on `(error)`. Scarab reads the
`.flat`, as the scenario prescribes, and reports that. Upstream removed this test when it added `.flat` files
(plutus #7853). Whether the vector leaves the site's corpus or its expectation changes is with the site.

## cbor-decoding, Conway: 121 of 43,434 samples

| Rule | Matched | Mismatched |
|---|---:|---:|
| `auxiliary_data_array` | 427 | 50 |
| `header` | 476 | 34 |
| `header_body` | 497 | 23 |
| `auxiliary_data` | 437 | 14 |

Every other rule of the dataset matches on all its samples.

The two auxiliary-data rules (64 samples) are not a difference from the reference
([scarab#1476](https://github.com/KD5UJC-XYZ/scarab/issues/1476#issuecomment-7300518614)). Each of these samples writes
the outer list of the record `[metadata, scripts]` with an indefinite length, which the ledger's production
decoder refuses below protocol version 12 ("Excess terms in array"): all 64 were run through the decoder of
cardano-node 11.1.3's ledger packages and refused, and accepted once that list is definite. The dataset marks them
valid by a decoder of the ledger's test library, which no node runs. Scarab refuses them as the node does.

The `header` and `header_body` rules (57 samples) have not been classified here.

## cbor-decoding, Dijkstra: 1,128 of 40,437 samples

The site shows this report and does not score it.

| Rule | Matched | Mismatched |
|---|---:|---:|
| `block` | 1,818 | 606 |
| `block_body` | 307 | 103 |
| `transaction_body` | 342 | 103 |
| `account_balance_intervals` | 303 | 102 |
| `transaction` | 307 | 101 |
| `sub_transaction_body` | 329 | 95 |
| `header_body` | 411 | 12 |
| `header` | 407 | 5 |
| `transaction_witness_set` | 434 | 1 |

The containing rules (`block`, `block_body`, `transaction`) count a sample as mismatched when any part of
it is, so these rows overlap. The causes have not been looked into; also
[scarab#1476](https://github.com/KD5UJC-XYZ/scarab/issues/1476).

## ledger-rules: none

All 368 fixtures are met.
