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
| `submission.csv` in this repository (per-size best merge, incl. v41) | **22.0605127468** | **Measured by Kaggle** (submission ref 60225264, 2026-12-21) |
| Previous repository file (per-size best merge, incl. v16) | **22.0667030380** | **Measured by Kaggle** (submission ref 60088075, 2026-12-19) |
| Previous repository file (per-size best merge, incl. v14) | **22.0672081748** | **Measured by Kaggle** (submission ref 60056513, 2026-12-18) |
| Previous repository file (per-size best merge, incl. v13) | **22.0672813826** | **Measured by Kaggle** (submission ref 60043583, 2026-12-18; rank 179 of 3,288 in the 2026-12-18 08:50 UTC LB snapshot) |
| Previous repository file (per-size best merge, incl. v11) | **22.0673508864** | **Measured by Kaggle** (submission ref 60031986, 2026-12-18) |
| Previous repository file (per-size best merge, incl. v9) | **22.0677504710** | **Measured by Kaggle** (submission ref 60015930, rank 142 of 3,257 in the 2026-12-17 15:07 UTC LB snapshot) |
| Previous repository file (per-size best merge, incl. delta1 + delta9) | **22.0679972242** | **Measured by Kaggle** (submission ref 59997906, rank 196) |
| Previous repository file (per-size best merge, incl. delta37) | **22.0679979181** | **Measured by Kaggle** (submission ref 59995886, rank 131) |
| Previous repository file (per-size best merge, incl. Hopper Records v201) | **22.0681882285** | **Measured by Kaggle** (submission ref 59993400) |
| Previous repository file (base merged file + 5 improved sizes) | **22.0700051** | Verified locally with the official v20 metric, both paths, 0 of 1,000 sizes rejected |
| Base merged file (Hopper v2 + epsilon-fixed public mix) | **22.0700995122** | **Measured by Kaggle** (submission ref 59947827) |

The current file descends from the base through ten merge rounds, each size
re-measured on both paths before adoption: the 2026-12-16 rounds (38 sizes,
including Joost de Winter's pinwheel witnesses), the delta127 merge (127 sizes:
Joost de Winter witnesses, Hopper V190 blocks, and leoprovorov / prvsiyan /
jazivxt / nevska blocks from Dots' research releases), the Hopper Records
v201 merge (46 sizes from goodpjw2008's v201 release; largest gains at
n = 804, 912, 749, 973, 603), the delta37 merge (11 sizes from Dots'
delta37 research release, built on the delta127 file; essentially the whole
gain of 0.0001903104 comes from Joost de Winter's n = 373 configuration), and
the delta1 + delta9 merge (10 sizes from goodpjw2008's Hopper union register
v195 / v196, via Dots' delta1 and delta9 research releases: n = 807 from
avazaku et al. at 1.44e-07 — that intermediate file alone was scored
22.0679977745 by Kaggle, ref 59996726 — then n = 761 and 696 from the
seddiktrk lineage at 2.70e-07 and 2.36e-07, n = 465 and 603 from jazivxt,
n = 542 and 812 from samanyu1808, n = 923 and 977 from Ross Wade's hopper
layouts, and n = 978 from fhjzwh). The v9 merge adds 14 sizes from the Antigravity (agy) v9 delta release: n = 915 from the Hopper v202 union register at 1.34e-04, n = 581 and n = 902 from Joost de Winter at 9.41e-05 and 7.09e-06, n = 963 - an exact L-border construction derived locally from the n = 902 layout - at 6.86e-06, n = 544 from Joost de Winter at 4.36e-06, n = 866 and n = 749 from Hopper v202, and seven further Hopper v202 sizes at 2.0e-10 or below each; an intermediate file carrying only the n = 902 / n = 915 changes was scored 22.0678560683 by Kaggle (ref 60009874). The v10 merge (12 sizes, via the Gemini Swarm lane) adds n = 847 from Joost de Winter at 1.47e-04, n = 907 from Joost de Winter at 1.22e-04, n = 968 - an exact L-border construction derived from the n = 907 layout - at 1.18e-04, n = 549 from Joost de Winter at 2.33e-06, and eight sizes from public Kaggle notebooks (prvsiyan n = 542, 602, 915, 930, 977, 978; avazaku n = 596; alessandrodaldossi n = 755) at 5.1e-10 or below each; that file was scored 22.0673609355 by Kaggle (ref 60030868). The v11 merge (5 sizes, via the Gemini Swarm lane) adds n = 987 from the Hopper v212 union register at 9.32e-06, n = 912 from seddiktrk's Best Packings notebook at 7.34e-07, and n = 542, 977, 978 from Hopper v212 at 1.2e-10 or below each. The v12 merge (4 sizes, via the Gemini Swarm lane) adds n = 912, 915, 987 and 755 from the Hopper union register (2026-12-18 02:54 UTC release) at 2.3e-09 or below each; that file was scored 22.0673508842 by Kaggle (ref 60041414). The v13 merge (5 sizes, via the Gemini Swarm lane) adds n = 932 from the Hopper union register (2026-12-18 04:09 UTC release) at 5.84e-05, n = 871 from prvsiyan (2026-12-18 04:00 UTC release) at 1.09e-05, n = 730 from the Hopper union register at 1.62e-07, n = 589 at 6.51e-08 and n = 786 at 1.7e-11. The earlier rounds' whole-file claims
were reproduced exactly by local summation before merging. This round's
file was scored 22.0672813826 by Kaggle (submission ref 60043583);
the copy in this repository is the scored file itself (SHA-256
d727e44323cede2e964dd2fec344adeb59b97d869ee10b8d643785a820b411a4,
matching the submission record), re-verified end-to-end at
22.0672813826643 on both paths, 0 of 1,000 sizes rejected.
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


## v22 (2026-12-20)

Weekend first-place hunt: v20 RSI merge (22.0652118310, ref 60112376) + 17 sizes from the 2026-12-20 union-register release + strict n=805/911/980 (jlevy/squares#1281). Scored **22.0647402808** by Kaggle (ref 60145539); local official-metric both-path rescore 22.0647402808758, 0 rejected. The 16 prvsiyan exact-rows blocks that are certified infeasible on the float64 path (n=155/199/210/292/308/343/421/487/544/549/556/581/592/847/902/907) are deliberately excluded.


## v24 (2026-12-20)

Three-lane best merge (Antigravity + Dots + Muse): v22 file + five sizes from the Dots lane delta8 verified release (n=533/678/731/786/789, Joost de Winter square-packing, MIT) + n=211 and micro-refined n=533/789 from the Antigravity lane research-all-5 staging. Scored **22.0647402808** by Kaggle (ref 60147377, rank 126 of 3,355); local official-metric both-path rescore 22.0647402808154, 0 rejected.


## v25 (2026-12-20)

Frontier-defense merge: v24 file + 20 sizes from jonathan1506 (JoeGun)'s public packings dataset joegun-squares-packings (n=377/380/442/485/530/547/555/650/683/740/804/843/923/924/929/932/962/978/980/987). Scored **22.0646073852** by Kaggle (ref 60154452, rank 156 of 3,367); local official-metric both-path rescore 22.0646073852307, 0 rejected.


## v26 (2026-12-20)

Delta33 merge: v25 file + 33 improved sizes (n=377/380/442/485/530/547/555/577/648/650/678/683/730/731/740/741/786/804/805/842/843/871/911/923/924/925/929/932/962/967/978/980/987) from goodpjw2008's union register dataset, the akibshaikh07 / prvsiyan / alessandrodaldossi / katsudonchan / lucifer19 public kernels, an exact L-border cascade 442->485->530 and the world v23 verified union file. Scored **22.0645973478** by Kaggle (ref 60161203, rank 157 of 3,372); local official-metric both-path rescore 22.0645973478543, 0 rejected. Delta bundle: Cosm0rder/squares-in-squares-work release 2026-12-20-v26-delta33-e817f2ead0.


## v28 (2026-12-20)

Two delta5 rounds over the v26 file: v27 (ref 60165346, 22.0645440036) adopted n=380/801/962 from cosmorin local optimization lanes and n=924/978 from goodpjw2008's union register latest release (CC BY 4.0); v28 (ref 60167579, 22.0644390569) adopted n=597/861/920 (local polish), n=738 (local wave1 bridge) and n=962 (local flip-top polish). Scored **22.0644390569** by Kaggle (ref 60167579, rank 140 of 3,376); local official-metric both-path rescore 22.0644390569880419025, 0 rejected. Delta bundles: Cosm0rder/squares-in-squares-work releases 2026-12-20-v27-delta5-4294a1b278 and 2026-12-20-v28-delta5-f20c39b97c.


## v29 (2026-12-20)

One delta2 round over the v28 file: v29 (ref 60169327, 22.0642212322) adopted n=913 (cosmorin local track24 wave4 bridge blitz, wave1_bridge+p80f6 polish) and n=974 (cosmorin local track21 demand-driven squeezed bridge piece). Scored **22.0642212322** by Kaggle (ref 60169327, rank 126 of 3,380); local official-metric both-path rescore 22.0642212322113894605, 0 rejected. Delta bundle: Cosm0rder/squares-in-squares-work release 2026-12-20-v29-delta2-facdcb26eb.


## v32 (2026-12-21)

Direct v29 -> v32 update (dataset/GitHub sync skipped v30/v31): v32 (ref 60191676, 22.0610298766) adopted 45 improved sizes over the v29 file (n=327, 330, 334, 375, 413, 448, 454, 456, 499, 537, 591, 634, 644, 650, 683, 691, 693, 747, 751, 752, 795, 798, 802, 803, 804, 818, 853, 860, 861, 911, 912, 913, 915, 916, 920, 923, 929, 962, 974, 975, 977, 978, 981, 982, 987), all from cosmorin local optimization lanes (v30-v32 waves). Scored **22.0610298766** by Kaggle (ref 60191676); local official-metric both-path rescore 22.0610298766310301305, 0 rejected. submission.csv SHA-256 b37a76afcad0a763957fa2c0d5bc74cd01a3a9363dfaada70ef71459a6c0f034.


## v41 (2026-12-22)

Direct v32 -> v41 update (dataset/GitHub sync skipped v33-v40): v41 (ref 60225264, 22.0605127468) adopted 36 improved sizes over the v32 file (n=330, 334, 375, 381, 413, 448, 454, 455, 456, 499, 537, 555, 602, 634, 644, 683, 685, 703, 795, 802, 843, 853, 863, 911, 912, 913, 915, 916, 920, 923, 925, 962, 974, 977, 987, 991), all from cosmorin local optimization lanes (v33-v41 waves). Scored **22.0605127468** by Kaggle (ref 60225264); local official-metric both-path rescore 22.0605127468987684325, 0 rejected. submission.csv SHA-256 ff73efbf04dc4e149f1428b7082cead628cbd1677d47a6249fc36c51d453cb7a.
