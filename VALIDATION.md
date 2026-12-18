# Validation report

The table records 43 completed checks on the scientific inputs for the paper. It separates new solver runs, exact finite examples, and comparisons against saved outputs. The published archive and separately supplied manuscript can be matched using the PDF fingerprint in `ARTIFACT_VERSION.md`. Finite checks do not replace the general proofs in the manuscript.

## Source and rendering checks

| Check | Verification |
|---|---|
| Historical SCIP | Repeated 250 MILPs and 419 LPs. Decisions and rational-reference capacities met the original assertions; 90 archived examples and all tallies matched. |
| Figures 1 and 2 | Executed the original plotting scripts. The rendered plots matched at 360 dpi; PDF container identity is not asserted. |
| December WILLBES1 | Verified five original daily ZIP hashes, reconstructed 32 market rows, and matched 75 quality-1 FPP samples per window. |
| October holdout | Re-extracted 21 daily market members and eight SCADA archives; five data slices and provenance files matched. Replaying the screening reproduced 0/492 at each of the 6-hour and 1-hour leads (22 and 1 before screening). |

These field checks reproduce public records and their joins. They do not establish controller receipt or reserve delivery. The source check can also use local copies of the original WILLBES1 ZIPs after verifying their hashes.

## Executable coverage

| Status | Check | Manuscript location | Evidence type | Scope |
|---|---|---|---|---|
| PASS | integrity | Artifact | sha256 | All bundled files; the separate matching PDF is verified only when supplied with --paper. |
| PASS | t2_historical | IV-C · Theorem 2 | exact_finite | Archived 12 trees, 164 deletions (not the general proof) |
| PASS | t2_independent | IV-C · Theorem 2 | exact_finite | 96 independent parameter settings and 1,608 deletions |
| PASS | t3_historical | IV-D · Theorem 3 | exact_finite | 27 rejected trees and 1,152 feasible deletions |
| PASS | t3_independent | IV-D · Theorem 3 | exact_finite | 33 independent core fixtures and 2,352 deletion witnesses |
| PASS | section_v_exact | V | exact_finite | Energy/signal/bid checks for frozen 32-leaf, six-action synthetic instance |
| PASS | r49_enumeration | VI-B | exact_finite | 71,088 subsets; not archived SCIP MILP/LP comparisons |
| PASS | t7_exact | VI-C · Theorem 7 | exact_finite | 98 first vectors, 41 deletions, 508 terminal witnesses; not the general upper bound |
| PASS | r47_exact | V · R47 study | exact_replay | Regenerate 63,000 exact award entries in frozen 1,000-tree study |
| PASS | r54_frozen | VII-C · Table I | frozen_summary | Table I counts 19/8 and 18/7, 58/31/19; not a new optimizer run |
| PASS | r56_frozen | VII-C · fixed discounts | frozen_summary | 108 cases, 432 method records and 540 bid rows; not a new optimizer run |
| PASS | field_holdout_primary | VII-E · Australia | frozen_extract_replay | Original replay from bundled extracts, not live AEMO download |
| PASS | field_holdout_sql | VII-E · Australia | frozen_extract_replay | Independent SQL replay of 22/1 raw and 0/492 vs 0/492 screened |
| PASS | five_minute_exact | VII-A/B | independent_exact_reconstruction | Nominal four-device tracking and all 95 delay/support optima; not original dual-solver/corner reruns |
| PASS | sixnine_exact | VII-C · 6-vs-9 | independent_exact_reconstruction | Matched seed 650504/20-unit instance, weighted cuts, 96-path attainment and exact deletion policies |
| PASS | three_action_receipt | VII-C · three actions | receipt_only | Crosscheck 36/72 saved scope counts and 3,050 kW node exports; no physical model revalidation |
| PASS | willbes1_frozen | VII-D · WILLBES1 | frozen_extract_replay | Frozen market selections and two 75-point windows; not source extraction or delivered reserve |
| PASS | table_i_timing_receipt | VII-C · Table I | receipt_only | Recompute historic median and linear p95 and historic SCIP deficit summaries; not new timings or SCIP solves |
| PASS | integer_plant_bounded | VI-D · Theorem 8 and Fig. 1(a) | exact_finite | Small capped-vector enumeration and fixed-plant command decisions; not old SCIP/HiGHS jobs |
| PASS | t3_named_witnesses | IV-D · Theorem 3 | exact_finite | Fully named node/policy JSON for two and three devices; not the symbolic proof |
| PASS | scipy_dependency | Full mode | environment | NumPy/SciPy import and versions |
| PASS | highspy_dependency | Full mode | environment | NumPy/highspy import and versions |
| PASS | section_v_milp | V | fresh_numerical_replay | Independent 523 + 57 SciPy/HiGHS MILP comparisons at 1e-6 MW |
| PASS | t3_full_band | IV-D · Theorem 3 | fresh_numerical_replay | 1,179 decisions: 27 rejects and 1,152 deletions |
| PASS | t3_capacity_gap | IV-D · Theorem 3 | fresh_numerical_replay | 27 numerical optima versus exact capacity |
| PASS | r47_lp | V · R47 study | fresh_numerical_replay | 8,780 independent HiGHS solves |
| PASS | r47_nocharge | V · R47 study | fresh_numerical_replay | 1,000 independent no-charge solves; counts 70/34/5 |
| PASS | r54_nextlot | VII-C · next-lot diagnostic | numerical_extract_replay | 61 singleton, 30 pair, 17 not rejected by any pair at the first infeasible lot; not a field rate |
| PASS | fig2_values | VII-C · Fig. 2 | fresh_numerical_replay | Recalculate ceilings/paths from frozen inputs; not byte-for-byte plot regeneration |
| PASS | r54_fresh | VII-C · Table I | fresh_solver | Re-solve all 108 R54 scenarios, including four methods; no comparison of hardware timings |
| PASS | r56_fresh | VII-C · fixed discounts | fresh_solver | Independently regenerate R56 cohort and rule table from archived seeds |
| PASS | r56_fresh_counts | VII-C · fixed discounts | fresh_output_assertions | Assert counts in the fresh solver output, not in archived logs |
| PASS | r56_scaled_commands | VII-C · fixed first allocations | fresh_output_replay | Recheck nonanticipative command shortages for regenerated solutions |
| PASS | fresh_compare_108 | VII-C · two 108-cohorts | fresh_vs_frozen_comparison | Match categorical fields and 432+432+540 numerical rows at 1e-6 (exclude elapsed time) |
| PASS | r63_recovered_certificates | VII-C · recovered original 36-library studies | exact_witness_replay | Archived R63: two exact weighted rejections from original seeded inputs |
| PASS | r65_recovered_certificates | VII-C · recovered original 36-library studies | exact_witness_replay | Archived R65: exact replay of all 36 inputs and recorded certificates |
| PASS | original_36_three_action | VII-C · recovered original 36-library studies | fresh_solver | Re-solve original 36 three-action libraries in both charge arms; compare by case |
| PASS | original_36_discharge | VII-C · recovered original 36-library studies | fresh_solver | Re-solve original 36 discharge-only libraries and recheck exact outcomes |
| PASS | r49_archived_scip | VI-B · SCIP comparisons | fresh_solver | Original 250 MILPs and 419 LPs; all 90 frozen examples and tallies matched. |
| PASS | fig1_plot | Figure 1 | figure_regeneration | Original command-grid and notice calculations (HiGHS/SCIP), original plotting code and exact reference rendering. |
| PASS | fig2_plot | Figure 2 | figure_regeneration | Original rational checks, 10 deletion witnesses and original plotting code; exact reference rendering. |
| PASS | raw_willbes1 | VII-D · WILLBES1 | official_source_reconstruction | Five official original daily ZIPs; 32 market rows and 75 quality-1 FPP observations per window. |
| PASS | raw_holdout | VII-E · Australia | official_source_reconstruction | Re-extracted all five data slices with original source checks, then reproduced 0/492 at each lead. |
