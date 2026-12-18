# Certifying Fixed Reserve Offers for Battery Fleets in Virtual Power Plants

This repository contains reproduction code, input files, and certificate checks for the paper. [Download the frozen reproduction archive](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/tag/v1.0.1), or start with the result you want to check below. The manuscript is supplied separately. Choose the ZIP attached to Release v1.0.1, not a branch snapshot or a generated Source code archive.

## Start with one offer

In §VII-C, six paths suffice to reject a 1,800 kW reserve offer from a 20-battery fleet, while nine paths are needed to retain its exact continuous capacity. Extract the ZIP and run this from the extracted directory with Python 3.12. No solver is required.

~~~sh
python -I -S -B -X utf8 extra/sixnine/check_sixnine.py
~~~

The check rejects 1,800 kW, verifies a 1,775 kW offer on the 25 kW grid, and recovers the continuous ceiling of 17367599/9650 kW. The input matches a library in the original 36-library replay; the certificate and deletion policies were reconstructed independently. This example checks one synthetic case, not the full cohort or the field data.

## Find a result in the paper

| In the paper | Where to start |
| --- | --- |
| Theorems 2, 3, and 7 | Use the [proof reading guide](#reading-the-proofs) below. |
| §V, 32-leaf case for Proposition 1 | Run `python -I -S -B -X utf8 delta/section_v/verify_section_v.py`. This is the pre-dispatch message test, not the timing sweep in Fig. 1(b). |
| Fig. 1, command resolution (§VI-E) and notice (§VII-B) | See `extended/figures/` in the ZIP for rendering and numerical checks. |
| §VII-C, Table I and the 108- and 36-library studies | See the [validation report](VALIDATION.md#executable-coverage) for the separate cohorts and what was compared. |
| §VII-C, Fig. 2: 50 batteries, three versus five paths | See `extended/figures/`. This is a separate case from the 20-battery example above. |
| §VII-D/E, WILLBES1 and the Australian holdout | See the [source checks](VALIDATION.md#source-and-rendering-checks) and [data sources](DATA_SOURCES.md). The screened 0/492 tie does not establish a notice benefit. |

## Reading the proofs

Start with the repair lemma in §II-A. It connects the linear charge–discharge representation to physical dispatch at the lower edge of the tracking band. The key invariant is that repaired stocks and remaining charge allowance passed to each child are no smaller than in the relaxed policy. Lemma 3 then projects onto the common first action, rather than fitting a different first action to each path.

- **Theorem 2 (§IV-C):** Follow the elimination of the common scalar split and the leaf paths supporting the resulting inequalities. The upper count and the construction attaining it are separate arguments. In the latter, look for the feasible policy after deleting any one leaf. Finite checks: `base/proof/check_T2_exact.py`.
- **Theorem 3 (§IV-D):** The second action reveals which battery can receive charge; the last action reveals which battery must deliver. The receiver–target pairs give the construction that attains the bound. Follow both single-deletion cases. Finite checks: `base/proof/check_T3_exact.py`.
- **Theorem 7 (§VI-C):** Start from the subset rows for integer first commands with a fixed total, then follow the deletion witnesses, parity restriction, and counting argument. `base/proof/check_T7_exact.py` checks finite attainability witnesses, not the general upper bound.

These finite checks supplement the proofs in the paper; they do not replace them.

## Check the field holdout

To reproduce the two screened counts in §VII-E from the included AEMO extracts, use the standard library:

~~~sh
cd base/holdout
python -I -S -B -X utf8 check.py
cd ../..
~~~

The 6-hour and 1-hour screens both return 0/492. This checks the calculation on the extracted records. It does not establish a notice effect. Use the source option below to rebuild the extracts from the original public reports.

## Run more checks

~~~sh
python -I -B -X utf8 verify_r85.py --out ../quick-results
python -m pip install -r requirements-full.txt
python -I -B -X utf8 verify_r85.py --mode full --out ../full-results
~~~

The first command uses only the standard library. For the second and third commands, use an isolated Python 3.12 environment. Add `--raw-aemo` and a new output directory to reconstruct the extracts from the public AEMO archives. That option needs network access. Results are written to `report.md`, `report.json`, and `logs/`. The ZIP's `audit_map.md` maps the paper's results to check IDs and inputs.

Released ZIP SHA-256: `e7cf4f6f7a2601a42b81968c4e8ebc53d89d9e84afa6e51c722cdc1b5e6eda9d`. The archive also records the fingerprint of the matching manuscript PDF; pass `--paper <path>` to check a separately supplied copy.

