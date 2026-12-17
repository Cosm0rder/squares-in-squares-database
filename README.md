# Squares in Squares Database: Best-Known Packings for n = 1–1000 (with Coordinates)

A ready-to-use database of the best-known packings of n unit squares into a
square, for every n from 1 to 1000 — **with full coordinates**, not just values.

This is the baseline dataset behind our entry in the Kaggle competition
[**Squares in Squares**](https://www.kaggle.com/competitions/squares-in-squares):
pack n unit squares into the smallest possible outer square. The competition
scores a packing of size n as `side / sqrt(n) − 1` and sums over n = 1..1000
(lower is better).

Every published coordinate set we could find — Kaggle notebooks and datasets,
GitHub repositories, and the classical literature table maintained by David
Ellsworth (successor of Erich Friedman's Packing Center) — was re-measured
size by size with the competition's official v20 metric, and a size was adopted
only if it was accepted on **both** serialisation paths the server effectively
uses (see *Verification* below).

## Headline numbers

| File | Total score | Status |
|---|---|---|
| `submission.csv` in this repository (per-size best merge, incl. delta37) | **22.0679979181** | **Measured by Kaggle** (submission ref 59995886, rank 131) |
| Previous repository file (per-size best merge, incl. Hopper Records v201) | **22.0681882285** | **Measured by Kaggle** (submission ref 59993400) |
| Previous repository file (base merged file + 5 improved sizes) | **22.0700051** | Verified locally with the official v20 metric, both paths, 0 of 1,000 sizes rejected |
| Base merged file (Hopper v2 + epsilon-fixed public mix) | **22.0700995122** | **Measured by Kaggle** (submission ref 59947827) |

The current file descends from the base through four merge rounds, each size
re-measured on both paths before adoption: the 2026-12-16 rounds (38 sizes,
including Joost de Winter's pinwheel witnesses), the delta127 merge (127 sizes:
Joost de Winter witnesses, Hopper V190 blocks, and leoprovorov / prvsiyan /
jazivxt / nevska blocks from Dots' research releases), the Hopper Records
v201 merge (46 sizes from goodpjw2008's v201 release; largest gains at
n = 804, 912, 749, 973, 603), and the delta37 merge (11 sizes from Dots'
delta37 research release, built on the delta127 file; essentially the whole
gain of 0.0001903104 comes from Joost de Winter's n = 373 configuration, the
other 10 adopted blocks — leoprovorov and Joost de Winter — contribute at
representation level, and 11 delta37 blocks were rejected as worse than the
v201 file). Both the v201 author's whole-file claim of 22.0681882285 and
Dots' delta37 claim against its parent (22.0679980280) were reproduced
exactly by local summation before merging; the chimera merge also beats the
delta37 file as-is by 1.10e-07 by keeping the better v201 blocks.
Per-size gains are listed in `per_size.csv`.

For 343 of the 1,000 sizes, a *reported* record side (Kaggle per-puzzle
records / frontier tables, coordinates never published) is still better than
the best published coordinates. If all of those coordinates were public, the
total would be about **22.0280**. The `reported_best_side` column tells you
exactly where the remaining value sits.

## Files

- **`submission.csv`** — the complete best-known packing file (500,500 rows,
  competition format `id,n,square_id,x,y,angle`). Submit it to Kaggle as-is to
  reproduce the verified total above.
- **`per_size.csv`** — one row per size: adopted `side` and `points`
  (`side / sqrt(n) − 1`), the immediate `source`, the upstream per-size
  lineage (`upstream_source`, `upstream_credit`, `upstream_origin`,
  `reference_url`), `license`, a `proven_optimal` flag, and the best
  *reported* (values-only) record for comparison.
- **`sources.csv`** — bibliography of every source used, with URLs, licenses,
  and its role in this database.
- **`LICENSE`** — CC BY 4.0 for this compilation.

## How to use it as a starting point

1. Download `submission.csv` and use it as your submission file — you start
   from the verified best instead of from scratch.
2. Pick a target size from `per_size.csv`: the largest wins are where
   `points` is large **and** either `reported_best_side < side` (a better
   packing is known to exist — re-derive it) or the gap to the lower bound
   `sqrt(n)` is wide.
3. Replace that size's rows in the file with your packing (same `n`,
   `square_id` 0..n−1, centres `x, y`, `angle` in radians, as many decimals
   as you can).
4. **Verify the way the server reads it** (next section), then re-measure the
   whole file before submitting.

## Verification: the float64 round-trip trap

Kaggle re-reads your CSV as float64 before scoring. A packing that is exact
as decimal strings — squares touching with zero clearance — can be certified
as *overlapping* after that re-read and silently fall back to a grid penalty.
This trap cost 0.0434 points in an early submission of ours (six exact-contact
sizes were rejected after the float64 re-read).

The standard applied to every size in this database:

- evaluate with the official v20 metric on the decimal strings as written;
- evaluate again after a float64 round-trip (re-serialise every number as
  `repr(float(x))`, the faithful simulation of the server's re-read);
- adopt the size only if **both** paths accept it.

If you contribute improved sizes, keep a small positive clearance: an epsilon
expansion of order 1e-9 about the centroid costs only ~2e-8 of side and makes
exact-contact layouts survive the re-read.

## Sources and credits

The base coordinates come from the **Hopper Records** release by
**goodpjw2008** (CC BY 4.0), whose per-size lineage credits the original
contributors: jonathan1506 (JoeGun), sigmaborov, samanyu1808, Malyshev Danil,
jazivxt, alex chilton, alessandrodaldossi, Areeb Ali, prvsiyan, lucifer19,
Kaliden Aiarys, Evan Daniel, Sargis Khachatryan (avazaku), Squares Project 929,
and others — see the `upstream_credit` column of `per_size.csv`. The six
exact-contact Evan Daniel sizes carry an epsilon precision fix (server-confirmed
total 22.0721844732, ref 59928613). Improvements in this repository are by
**Joost de Winter** (n = 497, 592; MIT), **seddiktrk** (n = 761, 843, 973),
the delta127 contributors (Joost de Winter, leoprovorov, prvsiyan, jazivxt,
nevska, and Hopper V190), and **goodpjw2008**'s Hopper Records v201 release
(46 sizes, including blocks originating with katsudonchan and
alessandrodaldossi).
Reported values and proven optima draw on the Ellsworth table, Friedman's
survey (DS7), Göbel, Kearney & Shiu, Stromquist, Bentz, and Nagamochi — full
bibliography in `sources.csv`.

This database is also published on Kaggle as a
[dataset](https://www.kaggle.com/datasets/cosmorin/squares-in-squares-database)
with a companion
[notebook](https://www.kaggle.com/code/cosmorin/how-to-use-the-squares-in-squares-database).

## Citation

If you use this database in a paper, notebook, or post, please cite it
(GitHub's "Cite this repository" button works too, via `CITATION.cff`) and
credit the per-size authors listed in `per_size.csv`:

```bibtex
@misc{cosmorin2026squaresdb,
  author       = {cosmorin},
  title        = {Squares in Squares Database: Best-Known Packings
                  for n = 1--1000 (with Coordinates)},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/Cosm0rder/squares-in-squares-database}
}
```

## License

This compilation is released under **CC BY 4.0**. All bundled coordinates are
redistributable under CC BY 4.0 / CC0 / Apache-2.0 / MIT terms as recorded per
size in `per_size.csv`. Values taken from sources whose coordinates may not be
redistributed appear **only as numbers with a source reference**, never as
coordinates.
