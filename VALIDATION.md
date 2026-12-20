# Validation report

**20 December 2026 · [v1.0.2](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/tag/v1.0.2)**

**Native Windows 11 (v1.0.3):** All 43 checks passed in a fresh full run with the original manuscript and both public AEMO reconstructions. Use the [compatibility release](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/tag/v1.0.3). The update affects only the line-ending comparison for freshly generated results; it does not change archived experiment inputs, results, or certificates. See the [Windows v1.0.3 validation report (JSON)](validation-windows-v1.0.3.json).

**Original submission archive (v1.0.2):** All 43 checks ran and passed under Ubuntu 24.04 on WSL with the original manuscript supplied. On native Windows, 42 passed and one comparison stopped at a line-ending check. The [Windows note](#windows-line-endings) records the unmodified result and the separate diagnostic. No pass status was copied from a previous report. The checks include fresh optimizations, exact finite examples and audits of saved records. The [machine-readable results](validation.json) give each check’s scope and the versions used.

| File | SHA-256 |
|---|---|
| [Reproduction ZIP](vpp-reserve-offer-artifact.zip) | `7485d3f0f58774d37b7e6efefa181cfabc599fa3e8618f0043a8bdb35039f721` |
| Original manuscript, supplied separately | `6011d34a81d97dc3174bc878d1cf3d2c2278ea599ec925d74606c0562e9be33e` |

The [release asset](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/download/v1.0.2/vpp-reserve-offer-artifact.zip) and the ZIP above contain identical bytes. The integrity check covered the ZIP’s 179 manifest entries and the original manuscript. A newly compiled PDF can have a different fingerprint.

## Reproduce the run

Extract either ZIP. From that directory, use an isolated Python 3.12 environment, a fresh output path and the original manuscript if available.

~~~sh
python -m pip install -r requirements-full.txt
python -I -B -X utf8 verify_r85.py --mode full --raw-aemo --paper "path/to/Manuscript.pdf" --out ../full-results
~~~

Omit `--paper` to check the archive without testing a PDF. Omit `--raw-aemo` for the offline workflow. That leaves the two public-source checks marked `NOT_RUN`. The archived market extracts remain available for replay. Internet access is needed to install dependencies and download the source archives.

## How to read the results

The table and status rows below refer to the v1.0.2 Ubuntu run. The JSON also records the v1.0.2 native Windows status, not the v1.0.3 run.

| Evidence | Checks | What was done |
|---|---:|---|
| Integrity and environment | 3 | Verified the supplied PDF, archive inventory and installed packages. |
| Finite and exact checks | 14 | Repeated enumerations, rational calculations and witness checks on specified instances. |
| Numerical recomputation | 12 | Recomputed solutions or diagnostic values from the stated inputs. |
| New output checks | 3 | Checked outputs generated during this run, including comparisons with archived rows. |
| Figure regeneration | 2 | Regenerated the figures and compared reference renderings at 360 dpi. |
| Public source reconstruction | 2 | Reconstructed market extracts from the public AEMO archives. |
| Archived records | 4 | Recomputed counts or summaries from saved results. These checks do not time or solve the original models. |
| Bundled market extracts | 3 | Replayed the packaged observations. The source downloads have separate checks. |

The two 108-library studies were solved again. Across 432 primary method rows, 432 discount-study method rows and 540 bid decisions, categorical fields matched and numerical fields agreed within the specified tolerance of 1e-6. Runtime was excluded from this comparison. **Table I retains its original timing observations.** The medians and interpolated 95th percentiles were recomputed from those observations.

The two 36-library studies were also solved again. In the three-action study, each run agreed with the archived decisions wherever both returned a definite status. On both platforms, five status fields for the same 3,000 kW offer (50 batteries, fleet index 4, regime 0, charging enabled) returned `PASS` where the archived direct checks recorded `UNKNOWN`. These are five fields for one case. All five capacity metrics agreed with the archived values across the 72 runs. The archived labels are unchanged. The checks of older certificates and saved node totals are listed separately below. A finite replay tests the specified instances. The [mathematical proofs](Proof_Notes.md) establish the general bounds.

## Source and rendering checks

- **WILLBES1.** The hashes of five original daily ZIPs matched. Reconstruction reproduced 32 market rows and two windows of 75 distinct quality-1 observations each.
- **October holdout.** The public-source run reconstructed five data slices from 21 archive members and eight daily SCADA archives, checked their provenance and repeated both screens. The raw counts at nominal leads of six hours and one hour were 22 and 1. Both screened counts were 0/492.
- **Figures 1 and 2.** Both numerical workflows and plotting scripts ran again. The renderings matched the reference images at 360 dpi. The original figure files in the supplied LaTeX source also matched both reference SHA-256 values. Newly generated PDF containers may have different hashes.

The market checks establish agreement with the public records. They do not establish controller receipt, actual reserve delivery or a causal effect of advance notice. Public archive availability can change.

## Supplementary offer check

This separate check of the [engineering discussion](Proof_Notes.md#redispatch-or-reassess-the-offer-section-vii-c) is outside the 43 checks. The new primary run again gave 58 initial passes, 31 cases recovered by reallocating at the same bid and 19 jointly infeasible offers. In those 19 synthetic cases, the minimum rejection sizes were two, three and four paths in 12, four and three cases, respectively. Of the seven that passed every pairwise test, five required a one-step cut and two a two-step cut on the 25 kW offer grid.

To repeat the subset check, copy `base/historical/R56_core/` to a working directory outside the release and follow its README with the extracted `base/historical/R54_scale_review.zip` as input. The check covers 86,640 pairs, 1,000,160 triples and one rejecting certificate for each remaining four-path case. On Windows, we also reran `terminal_gap_audit.py` in a separate working copy. For the 19 original offers we called `independent_scip.optimum(b, P, D)` without a fixed bid, then rounded each full-library capacity down to the 25 kW grid. The SCIP capacities agreed with the recomputed HiGHS capacities within 1e-6 kW. These offer changes are distinct from physical delivery deficits.

## Windows line endings

The historical v1.0.2 Windows 11 run attempted all 43 checks on the unmodified submission archive. The only failure was `original_36_discharge`, after the solver and exact replay finished. The generated `case_results.jsonl` used CRLF. The exact replay hashed records joined with LF, while the comparator hashed the file bytes.

In a separate copy, replacing only the 36 CRLF endings with LF reproduced the expected digest. All parsed records were identical. Repeating the exact replay and the original comparison on that copy gave 26 feasible and 10 infeasible offers, matching the archived and Ubuntu outcomes. The native run remains recorded as 42 passes and one failure.

<details>
<summary>Check this specific Windows mismatch on a copy</summary>

The example below uses `../full-results`. If you followed the README inside the ZIP, use `../reproduction-full` instead, or substitute the directory you passed to `--out`.


From the extracted ZIP directory, run the following in Python after the full command above. It expects the original `../full-results` directory and the error `fresh exact receipt does not match this output`. It stops if changing line endings alone cannot reproduce the expected digest.

~~~python
from pathlib import Path
from tempfile import TemporaryDirectory
import hashlib, json, shutil, subprocess, sys

case = Path("../full-results/work/original_36_discharge").resolve()
receipt = json.loads((case / "fresh_exact.log").read_text(encoding="utf-8"))
original = (case / "fresh/case_results.jsonl").read_bytes()
normalized = original.replace(b"\r\n", b"\n")
if original == normalized or hashlib.sha256(normalized).hexdigest() != receipt["case_results_sha256"]:
    raise SystemExit("The line-ending diagnosis does not apply to this run.")
with TemporaryDirectory() as tmp:
    copy = Path(tmp) / "fresh"
    shutil.copytree(case / "fresh", copy)
    (copy / "case_results.jsonl").write_bytes(normalized)
    subprocess.run([
        sys.executable, "-I", "-B", "-X", "utf8", "recovered36/compare_r65.py",
        str(case / "source"), str(copy), str(case / "exact.log"),
        "--fresh-exact", str(case / "fresh_exact.log")
    ], check=True)
~~~

</details>

## Executable coverage

| Status | Check | Manuscript location | Evidence type | Scope |
|---|---|---|---|---|
| PASS | integrity | Artifact | sha256 | Matched every file in SHA256SUMS.txt (179 entries) and the supplied original manuscript PDF. |
| PASS | t2_historical | IV-C · Theorem 2 | exact_finite | Replayed 12 constructed trees, 164 single-leaf deletions and 4,772 retained paths. |
| PASS | t2_independent | IV-C · Theorem 2 | exact_finite | Checked 96 parameter settings and 1,608 single-leaf deletion policies. |
| PASS | t3_historical | IV-D · Theorem 3 | exact_finite | Checked 27 rejections, 1,152 feasible single deletions and 74,844 terminal replays. |
| PASS | t3_independent | IV-D · Theorem 3 | exact_finite | Checked 33 core fixtures and 2,352 single-deletion witnesses. |
| PASS | section_v_exact | V | exact_finite | Recomputed exact energy, signal and bid results for the specified 32-leaf instance. |
| PASS | r49_enumeration | VI-B | exact_finite | Enumerated 71,088 subsets. The separate SCIP run has its own entry. |
| PASS | t7_exact | VI-C · Theorem 7 | exact_finite | Checked 98 first vectors, 41 deletions and 508 terminal witnesses for finite lower-bound examples. |
| PASS | r47_exact | V · R47 study | exact_replay | Regenerated 63,000 exact entries from the archived 1,000-tree study. |
| PASS | r54_frozen | VII-C · Table I | frozen_summary | Recounted the archived Table I rows. See r54_fresh for the new optimization. |
| PASS | r56_frozen | VII-C · fixed discounts | frozen_summary | Recounted 432 archived method rows and 540 bid rows. See r56_fresh for the new optimization. |
| PASS | field_holdout_primary | VII-E · Australia | frozen_extract_replay | Replayed both screens on the packaged October data. |
| PASS | field_holdout_sql | VII-E · Australia | frozen_extract_replay | Independently reproduced raw counts of 22 and 1 and both screened counts of 0/492 in SQL. |
| PASS | five_minute_exact | VII-A/B | independent_exact_reconstruction | Reconstructed the nominal four-unit example and 95 delay/support optima by exact arithmetic. |
| PASS | sixnine_exact | VII-C · 6-vs-9 | independent_exact_reconstruction | Rechecked the weighted inequalities, policies for 96 paths and deletion witnesses on the matched 20-unit instance. |
| PASS | three_action_receipt | VII-C · three actions | receipt_only | Checked saved counts and the 3,050 kW node totals. See original_36_three_action for new solves. |
| PASS | willbes1_frozen | VII-D · WILLBES1 | frozen_extract_replay | Replayed 32 market rows and two 75-observation windows from bundled extracts. |
| PASS | table_i_timing_receipt | VII-C · Table I | receipt_only | Recomputed the published medians, interpolated 95th percentiles and deficit summaries from the original records. |
| PASS | integer_plant_bounded | VI-D · Theorem 8 and Fig. 1(a) | exact_finite | Enumerated bounded first commands and checked fixed-plant decisions for Fig. 1(a). |
| PASS | t3_named_witnesses | IV-D · Theorem 3 | exact_finite | Checked six weighted contradictions, 39 exact deletion policies and 252 retained terminal actions. |
| PASS | scipy_dependency | Full mode | environment | Loaded the specified NumPy and SciPy versions. |
| PASS | highspy_dependency | Full mode | environment | Loaded the specified NumPy and HiGHS versions. |
| PASS | section_v_milp | V | fresh_numerical_replay | Solved 523 + 57 MILPs with SciPy/HiGHS and compared against archived values at 1e-6 MW. |
| PASS | t3_full_band | IV-D · Theorem 3 | fresh_numerical_replay | Recomputed 27 full-tree rejections and 1,152 feasible deletions. |
| PASS | t3_capacity_gap | IV-D · Theorem 3 | fresh_numerical_replay | Compared 27 numerical optima with exact capacities. |
| PASS | r47_lp | V · R47 study | fresh_numerical_replay | Repeated 8,780 HiGHS solves against the exact entries. |
| PASS | r47_nocharge | V · R47 study | fresh_numerical_replay | Repeated 1,000 no-charge solves and reproduced counts of 70, 34 and 5. |
| PASS | r54_nextlot | VII-C · next-lot diagnostic | numerical_extract_replay | Recomputed singleton and pair ceilings at the first infeasible lot using archived full capacities (61, 30 and 17 cases). |
| PASS | fig2_values | VII-C · Fig. 2 | fresh_numerical_replay | Recomputed the Fig. 2 capacities and paths from frozen inputs. |
| PASS | r54_fresh | VII-C · Table I | fresh_solver | Solved all four strategies for the 108 libraries in Table I. |
| PASS | r56_fresh | VII-C · fixed discounts | fresh_solver | Regenerated the separate 108-library discount study from its seeds. |
| PASS | r56_fresh_counts | VII-C · fixed discounts | fresh_output_assertions | Checked counts in the regenerated discount study. |
| PASS | r56_scaled_commands | VII-C · fixed first allocations | fresh_output_replay | Recomputed shortages for the regenerated first commands. |
| PASS | fresh_compare_108 | VII-C · two 108-cohorts | fresh_vs_frozen_comparison | Compared 432 + 432 + 540 regenerated rows to archived rows at 1e-6 tolerance, excluding elapsed time. |
| PASS | r63_recovered_certificates | VII-C · recovered original 36-library studies | exact_witness_replay | Replayed both exact weighted rejections from the original three-action inputs. |
| PASS | r65_recovered_certificates | VII-C · recovered original 36-library studies | exact_witness_replay | Replayed the archived certificates and all 36 two-period inputs. |
| PASS | original_36_three_action | VII-C · recovered original 36-library studies | fresh_solver | Re-solved 36 three-action libraries with and without charging and compared by case. |
| PASS | original_36_discharge | VII-C · recovered original 36-library studies | fresh_solver | Re-solved the separate 36 discharge-only libraries and checked exact outcomes. |
| PASS | r49_archived_scip | VI-B · SCIP comparisons | fresh_solver | Re-solved 250 MILPs and 419 LPs with SCIP and compared the 90 examples and tallies to the archived record. |
| PASS | fig1_plot | Figure 1 | figure_regeneration | Regenerated Fig. 1 from the original calculations and matched the 360 dpi reference rendering. |
| PASS | fig2_plot | Figure 2 | figure_regeneration | Regenerated Fig. 2 from the original calculations and matched the 360 dpi reference rendering. |
| PASS | raw_willbes1 | VII-D · WILLBES1 | official_source_reconstruction | Verified five daily ZIPs and reconstructed 32 market rows and 75 quality-1 observations per window. |
| PASS | raw_holdout | VII-E · Australia | official_source_reconstruction | Reconstructed the five data slices and their provenance from public archives, then replayed both screens. |
