# Certifying Fixed Reserve Offers for Battery Fleets in Virtual Power Plants

This repository contains reproduction code, input files, and certificate checks for the paper. The manuscript is supplied separately.

## Download the reproducibility package

| Environment | Release attachment |
| :-- | :-- |
| Ubuntu or WSL | [Original submission artifact (v1.0.2)](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/download/v1.0.2/vpp-reserve-offer-artifact.zip) |
| Native Windows 11 | [Windows-compatible artifact (v1.0.3)](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/download/v1.0.3/vpp-reserve-offer-artifact-v1.0.3.zip) (no WSL required) |

Download the named Release attachment for your environment, not GitHub’s automatic **Source code (zip)** or **Source code (tar.gz)**. Extract it into a new directory.

- [v1.0.2 release notes and checksums](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/tag/v1.0.2) · [v1.0.3 release notes and checksums](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/tag/v1.0.3)
- [Validation guide](VALIDATION.md) · [v1.0.2 machine-readable results](validation.json) · [v1.0.3 Windows run (43 PASS; JSON)](validation-windows-v1.0.3.json)
- 📘 **[Read detailed proofs (Theorems 2, 3, 7, and 8)](Proof_Notes.md)**.

## Start with one offer

In §VII-C, six paths suffice to reject a 1,800 kW reserve offer from a 20-battery fleet, while nine paths are needed to retain its exact continuous capacity. Extract the ZIP and run this from the extracted directory with Python 3.12. No solver is required.

~~~sh
python -I -S -B -X utf8 extra/sixnine/check_sixnine.py
~~~

The check rejects 1,800 kW, verifies a 1,775 kW offer on the 25 kW grid, and recovers the continuous ceiling of 17367599/9650 kW. The input matches a library in the separate two-period, discharge-only 36-library replay; the certificate and deletion policies were reconstructed independently. This example checks one synthetic case, not the full cohort or the field data.

## Find a result in the paper

| In the paper | Where to start |
| --- | --- |
| Theorems 2, 3, 7, and 8 | Use the [proof reading guide](#reading-the-proofs) below. |
| §V, 32-leaf case for Proposition 1 | Run `python -I -S -B -X utf8 delta/section_v/verify_section_v.py`. This is the pre-dispatch message test, not the timing sweep in Fig. 1(b). |
| §V, two batteries over three actions (1,000 trees) | [What changes when lossy charging is allowed?](Proof_Notes.md#how-this-relates-to-the-experiments) See [validation](VALIDATION.md#executable-coverage) for the exact replay (`r47_exact`) and solver checks (`r47_lp`, `r47_nocharge`). |
| Fig. 1, command resolution (§VI-E) and notice (§VII-B) | [Run the figure checks](#reproduce-the-figures). |
| §VII-C, Table I: 108 libraries | 📊 **[Redispatch or reassess the offer?](Proof_Notes.md#redispatch-or-reassess-the-offer-section-vii-c)** See [validation](VALIDATION.md#executable-coverage) for the archived summary (`r54_frozen`) and the solver rerun (`r54_fresh`). |
| §VII-C, 36-library three-action replay | [Can scenario reduction miss an infeasible offer?](Proof_Notes.md#how-this-relates-to-the-experiments) See [validation](VALIDATION.md#executable-coverage) for the full replay (`original_36_three_action`). |
| §VII-C, separate 36-library two-period, discharge-only replay | [Check the preselected offers](VALIDATION.md#executable-coverage) (`original_36_discharge`), or [run the six- versus nine-path example](#start-with-one-offer) from this group. |
| §VII-C, Fig. 2: 50 batteries, three versus five paths | [Run the Fig. 2 check](#reproduce-the-figures). This is a separate case from the 20-battery example above. |
| §VII-D/E, WILLBES1 and the Australian holdout | See the [source checks](VALIDATION.md#source-and-rendering-checks) and [data sources](DATA_SOURCES.md). |

## Reading the proofs

Start with the repair lemma in §II-A. It connects the linear charge–discharge representation to physical dispatch at the lower edge of the tracking band. The key invariant is that repaired stocks and remaining charge allowance passed to each child are no smaller than in the relaxed policy. Lemma 3 then projects onto the common first action, rather than fitting a different first action to each path.

- **Theorem 2 (§IV-C):** Follow the elimination of the common scalar split and the leaf paths supporting the resulting inequalities. The upper count and the construction attaining it are separate arguments. In the latter, look for the feasible policy after deleting any one leaf. [Detailed proof](Proof_Notes.md#theorem-2-two-batteries-and-arbitrary-depth). In the ZIP, see `audit_map.md` (`t2_historical`, `t2_independent`).
- **Theorem 3 (§IV-D):** The second action reveals which battery can receive charge; the last action reveals which battery must deliver. The receiver–target pairs give the construction that attains the bound. Follow both single-deletion cases. [Detailed proof](Proof_Notes.md#theorem-3-the-sharp-three-stage-bound). Finite checks: `base/proof/check_T3_exact.py`.
- **Theorem 7 (§VI-C):** Start from the subset rows for integer first commands with a fixed total, then follow the deletion witnesses, parity restriction, and counting argument. [Detailed proof](Proof_Notes.md#theorem-7-parity-witnesses-for-two-period-integer-commands). The ZIP includes `base/proof/check_T7_exact.py` for attainability witnesses and `supplement/check_parity_count.py` for finite counting checks.
- **Theorem 8 (§VI-D):** At a fixed first-period total, see when omitting one availability path raises the terminal guarantee by one command tick in the symmetric discharge-only model. [Detailed proof and worked example](Proof_Notes.md#theorem-8-a-one-tick-deletion-effect-at-a-fixed-first-total). The ZIP’s `audit_map.md` points to `extra/check_bounded.py` for finite checks.

These finite checks supplement the proofs in the paper; they do not replace them.

## Check the field holdout

To reproduce the two screened counts in §VII-E from the included AEMO extracts, use the standard library:

~~~sh
cd base/holdout
python -I -S -B -X utf8 check.py
python -I -S -B -X utf8 audit.py
cd ../..
~~~

In `base/holdout/audit.json`, the checked group rows for periods 12 (6 hours) and 2 (1 hour) both have `filtered=0` and `stock_eligible=492`, so the screened count is 0/492 for both lead times. Rebuilding the extracts from the original public reports is a separate source check (see below).

## Reproduce the figures

From the extracted ZIP, use the same Python 3.12 environment as for the full checks. Install `requirements-full.txt` first if needed. Run either command, using a fresh output directory outside the extraction:

~~~sh
python -B extended/figures/verify_figures.py --figure 1 --out ../figure-1-results
python -B extended/figures/verify_figures.py --figure 2 --out ../figure-2-results
~~~

## Run more checks

Run from the extracted ZIP directory using Python 3.12. On native Windows, use `py -3.12` in place of `python` if needed. Choose a new output directory outside the extracted files for each run.

**Quick checks (standard library only)**

~~~sh
python -I -B -X utf8 verify_r85.py --out ../quick-results
~~~

**Install dependencies for either full run**

~~~sh
python -m pip install -r requirements-full.txt
~~~

**Full run with both original AEMO archive reconstructions (43 checks; internet required)**

~~~sh
python -I -B -X utf8 verify_r85.py --mode full --raw-aemo --out ../full-results
~~~

**Full run from bundled inputs, without the two AEMO downloads**

~~~sh
python -I -B -X utf8 verify_r85.py --mode full --out ../full-bundled-results
~~~

Without `--raw-aemo`, a successful full run reports **41 PASS, 2 NOT_RUN**. The two skipped checks are `raw_willbes1` and `raw_holdout`; the bundled AEMO checks still run. The [validation guide](VALIDATION.md) distinguishes new calculations from checks of stored results. Each run writes `report.md`, `report.json`, and `logs/`.

The v1.0.2 release ZIP and the [mirror in this repository](vpp-reserve-offer-artifact.zip) have SHA-256 `7485d3f0f58774d37b7e6efefa181cfabc599fa3e8618f0043a8bdb35039f721`. To verify a separately supplied copy of the original manuscript, add `--paper "path/to/Manuscript.pdf"`. The matching SHA-256 appears in `ARTIFACT_VERSION.md` inside the ZIP. A recompiled or submission-system PDF can differ byte for byte. Omit `--paper` if the original is unavailable.
