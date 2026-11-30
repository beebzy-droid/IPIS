# N1 literature sweep: falsification check F4 (2026-09-28)

Purpose: test whether the N1 claim is already published before six to ten weeks are spent
on it. Web searches only; a Scopus, Web of Science and Google Scholar repeat is mandatory
immediately before submission (THESIS_STANDARDS L7).

| # | Query or source | Key hits | Bearing on N1 |
|---|---|---|---|
| 1 | online conformal prediction, delayed feedback labels, ACI delay | El Halabi and Brandt, arXiv 2609.07251 (7 Sep 2026); Wang, Zecchin and Simeone, IM-OCP (IEEE SPL 2025); corrupted-feedback OCP (arXiv 2605.20515) | Delayed-feedback coverage theory exists; intermittent feedback exists |
| 2 | arXiv 2609.07251, full text read | Recursion alpha_{t+tau} = alpha_t + gamma(alpha - err_t): tau interleaved chains; long-run and marginal bounds; delay-to-memory ratio; queued (set, level) pairs; Fig. 18 selects gamma* per delay empirically | Their recursion avoids dead-time feedback; the single-state recursion is not analysed |
| 3 | conformal prediction with Smith predictor or dead-time compensation | Classical process-control Smith-predictor work only | No conformal dead-time compensation found |
| 4 | ACI step size, oscillation, feedback delay, stability | Gibbs and Candes 2021 S2.1 (large gamma makes the level volatile; gamma = 0.005 chosen empirically); Angelopoulos, Barber and Bates 2024 (decaying step sizes); arXiv 2511.04275 (oscillation noted qualitatively); arXiv 2607.05882 (projected ACI on [0.01, 0.50] with delayed feedback events) | Qualitative instability known; no delay-dependent quantitative analysis found |
| 5 | conformal prediction, soft sensor, industrial, prediction interval, laboratory delay | Prediction-interval soft sensors (CILS 2019, fuzzy granulation and ELM); Bayesian soft sensor for delayed and integrated measurements (IEEE TIM 2022); moving-window calibration on the debutanizer with delayed updates (arXiv 1710.11595) | No conformal soft sensor under laboratory delay found; industrial relevance of lab delay confirmed |

## Verdict

F4 does not fire. The N1 contribution that survives the sweep is quantitative and specific:
the single-state delayed recursion analysed as a stochastically driven integral loop with dead
time; a noise-gain model that predicts level volatility and the share of infinite intervals;
an analytical, delay-dependent step-size rule; the demonstration that marginal coverage
cannot see the failure; validation on process soft sensors at industrial delays.

## Constraints the manuscript must respect

- P1. Cite Gibbs and Candes (2021) for the qualitative volatility; do not claim it.
- P2. Cite El Halabi and Brandt (2026) for delayed-feedback coverage and for empirical
  per-delay step-size selection; claim only the analytical single-state rule.
- P3. Include the baselines a reviewer will ask for: projected ACI, decaying step sizes,
  phase-interleaved tau-DACI; DtACI if feasible.
- P4. Cite the delayed-feedback online-learning literature for the regret view. Candidate
  references from general knowledge, NOT yet verified: Joulani, Gyorgy and Szepesvari (ICML
  2013); Quanrud and Khashabi (NeurIPS 2015). Verify before citing.

## Update sweep, 2026-10-09 (web only; M1 session)

| # | Query or source | Key hits | Bearing on N1 |
|---|---|---|---|
| 6 | adaptive conformal inference, delayed feedback, step size, stability (extended search) | arXiv 2609.07251 still at v1 (7 Sep 2026); no citing or follow-up work listed (pith.science record) | No single-state dead-time analysis found |
| 7 | conformal prediction, soft sensor, delayed laboratory labels, online calibration | Only items already known (arXiv 1710.11595; online soft-sensor calibration tools) | No conformal soft sensor under laboratory delay found |
| 8 | online conformal, delayed labels, dead time, integral controller | Classical control results only | No conformal dead-time analysis found |
| 9 | label delay or delayed labels, conformal prediction, time series, 2026 | arXiv 2609.07251; Gauthier, Bach and Jordan, "Adaptive Coverage Policies in Conformal Prediction" (PMLR vol. 300, 2026; arXiv 2510.04318): abstract read, per-example coverage levels via e-values, batch calibration | Unrelated: no delay, no step size, no streaming |
| 10 | conformal calibration, industrial analyzer delay, soft-sensor prediction intervals, 2026 | arXiv 2512.23602 (distribution-free process monitoring; in the project library); arXiv 2602.21478 read and found unrelated (inference after adaptive experiments); Zenodo record 19114006 (preprint, 2026-03-29) NOT read: the fetch was rate-limited. Read 2026-10-20: Simm, Hoose and Beucler (KIT and Lausanne), "Calibrated Conformal Prediction Intervals for Microphysical Process Rates", v1.0, a software record (data and code, 2.9 GB) for a manuscript tied to Climate Informatics 2026. The record has no abstract; its title and description mention no delayed labels, soft sensors, online updates, step sizes or time series | Unrelated on its title and description; the manuscript itself is not on the record. The database sweep would catch it if it were relevant |

Verdict: on the web evidence, F4 still does not fire. The Scopus, Web of Science and Google
Scholar sweep (institutional access, owner-side) remains mandatory before submission, and must
include the unread Zenodo record above (read on 2026-10-20 and found unrelated; row 10).

Program-internal overlap, checked the same day. Module 5 (never submitted; draft in the private
repo) also runs delayed-label ACI, with stored pairing. Its dead-time figure reports only the
S_k validity rate and marginal interval coverage, at gamma = 0.02 for label delays of 0 to 8
cycles (`docs/module5/spec.md`). It does not analyse the single-state dead-time loop, so it does
not pre-empt N1. However, it reports exactly the statistics N1 shows to be blind. Flagged for the
M5 session as OI-17 in `docs/OPEN_ITEMS.md`.

## Update sweep, 2026-10-13 (web only; for the proposed claim N1'')

| # | Query or source | Key hits | Bearing on N1'' |
|---|---|---|---|
| 11 | Conformal PID, full text (Angelopoulos, Candes and Tibshirani, NeurIPS 2023; arXiv 2307.16895), re-read after the independent check | Quantile tracking, an integrator and a "scorecaster". The scorecaster forecasts the quantile of the next score; in the COVID experiment, the quantile of the score at t + 4 from data available at t, matching the 4-week horizon (Sec. 1.2, App. E). The paper does not say whether the quantile-tracking update waits for the delayed outcome, and does not discuss delayed feedback, dead time or stability. Learning rate eta = 0.1 B_t, a fraction of the trailing maximum score; "extremely high learning rates result in volatile sets" (Sec. 2.1). Code: github.com/aangelopoulos/conformal-time-series | Forecasting at the label horizon is prior art. N1'' does not claim it. Required baseline (PHASE1_PREREGISTRATION Sec. 5.3) |
| 12 | Sequential predictive conformal inference, full text (Xu and Xie, ICML 2023, PMLR 202; arXiv 2212.03463), re-read after the independent check | Predicts conditional quantiles of the future residual from the past w residuals with a quantile random forest (sklearn-quantile); builds on EnbPI. Multi-step version (Sec. 5.2, App. B.3, Algorithm 3): one forest per horizon, labels revealed only every S steps. Coverage: finite-sample under exchangeability (split variant), asymptotic conditional coverage under stated assumptions otherwise. The experiments do not report w or the forest settings | A residual-dynamics method at the label horizon, without a feedback loop, step size or width bound. It is the conditional EnbPI R4.9 asked for: required baseline at horizon theta + 1 |
| 13 | Conformal time-series benchmark (Sabashvili, arXiv 2601.18509, Jan 2026) | Groups methods into relaxed-exchangeability, multi-series, residual-dynamics and online-learning families; benchmarks with AutoARIMA | No delayed-feedback treatment |
| 14 | Minimum-variance (Harris) benchmark applied to soft sensors or prediction intervals under laboratory delay | Industrial blog posts and patents on analyzers in control loops; Mojto et al. (arXiv 2106.13503) on refinery inferential sensors, without delays or intervals | No delay-limited bound on interval width found |
| 15 | (2026-10-17) Tennessee Eastman simulator random-number generator: period, repetition, seeds and independent runs (two web searches) | Bathelt, Ricker and Jelali (2015; in the project library) revised the random-number generation to separate the disturbance and noise states, for solver independence, and do not mention precision or period. Also found, not read: Reinartz et al. (2021, an extended TEP data set) and Capaci et al. (2019, the revised TEP as a testbed for SPC and DoE) | No report found of TESUB7 losing precision in double arithmetic or of its short, shared cycles (PHASE1_PREREGISTRATION Sec. 3D). To be checked in the systematic sweep before any claim of novelty |

Correction, 2026-10-13: as first written, row 11 left out that conformal PID's scorecaster
forecasts at the 4-week label horizon, and asserted an update timing that the paper does not
state; row 12 described SPCI as one-step only. An independent check found these errors, and both
rows were rewritten after the full texts were read again. The claim was narrowed accordingly
(PHASE1_PREREGISTRATION Section 4): N1'' does not claim forecasting at the label horizon.

Verdict: on the web evidence, F4 does not fire for N1'' as narrowed. The Scopus, Web of Science
and Google Scholar sweep must add these queries:
- "conformal" with "Smith predictor", "minimum variance", "Harris" or "dead time";
- "conformal" or "prediction interval" with "width bound" and "autocorrelation";
- "prediction interval width" with "forecast horizon" and "forecast error variance";
- "conformal" with "scorecaster" or "residual forecast" and "delayed feedback", "step size" or
  "local coverage" (F4 item iii: claim 2);
- "soft sensor" with "prediction interval" and "analyzer delay";
- forward citations of conformal PID and of SPCI;
- "Tennessee Eastman" with "random number generator", "seed", "period" or "independent runs".

## Code reading, 2026-10-20 (for the baseline configurations, PHASE1_PREREGISTRATION Appendix A)

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 16 | aangelopoulos/conformal-time-series, commit b729c3f, `core/methods.py` | With `ahead` = h, the update that sets the quantile for sample t + 1 uses the coverage error of sample t + 1 - h (lines 216-222). The quantile tracker is then the single-state loop with dead time theta = h - 1, in quantile space. The paper's 4-week COVID experiment runs it with ahead = 4. Neither the code nor the paper analyses its stability, its step size or its share of uninformative sets under the delay | F4 (i) does not fire. The loop N1' analyses is the one the reference implementation of a leading method runs at a 4-step horizon, which supports the relevance of claim 1. Usable in the introduction, cited to the commit |
| 17 | Same file, lines 229-235 | The Theta scorecaster adds to q_{t+1} a forecast of the score of sample t, made without it, at ahead = 1. At ahead >= 2 it stops with "setting an array element with a sequence". Aligned as the paper describes, and with the integrator and learning-rate window of Appendix A.2, it halves the median set size on the paper's Table 2 data (0.178 to 0.085, coverage 0.900 in both; `docs/paper/evidence/baseline_reproduction.json`; 0.084 under the first version of Appendix A) | The baseline is run aligned (Appendix A), its stronger form. A reproducibility note, not a claim |
| 18 | hamrel-cxu/SPCI-code, commit d598dd3, `SPCI_class.py` | The residual window w is 300 for the electric and wind data, 200 for solar and 500 for the simulations, none of which the paper reports. The forest has 10 trees of depth 2. For stride S > 1, beta-hat is chosen at the window that ends S - 1 steps before the query | Settings for Appendix A |
| 19 | Conformal PID paper, Sec. 1.2, Table 1 and App. F (NeurIPS version), read with row 16 | The COVID experiment ran quantile tracking whose feedback the code delays by 3 steps (ahead = 4), with a quantile-regression scorecaster ahead of it. Table 1 reports a longest error run of 2 against 6 for the uncalibrated base forecaster. The paper does not mention the delay and does not run the loop without the scorecaster | F4 (iii) screened, does not fire: Table 1 compares conformal PID with the base forecaster, not a delayed loop with and without a forecaster, and gives no analysis of miss persistence, step size or local coverage against the delay. Section 4's "without delays" is corrected in PHASE1_PREREGISTRATION Appendix A.6. Added 2026-10-20 (second check): Sec. 3.3, "The effect of scorecasting", credits scorecasting with "significant improvement in coverage and set sizes" (Figs. 2 and 3) and "similar benefits" on COVID (App. F); Figs. 2, 9 and 10 plot 10-week trailing coverage of conformal PID against the base forecaster at the 4-week horizon. Still no ablation of the scorecaster, no recognition or variation of the delay, and no step-size or persistence analysis, so the verdict stands with a narrower margin; the manuscript cites Sec. 3.3 and these figures (Appendix A.6) |
| 20 | Same paper, App. F, and the authors' notebook `tests/datasets/covid-ts-proc/statewide/death-forecasting-perstate-lasso-qr.ipynb` | The scorecaster is `QuantileRegressor(quantile=0.9, alpha=10, solver="highs")` on lags 4, 5 and 6 of the score, trained on the 10 most recent points. A penalty of 10 sets every slope to zero at score scales from 1e-5 to 1 (checked on AR residuals), so in effect it is a quantile of recent scores | Appendix A's scorecaster (a) keeps the model class, the level and the lags, without the penalty |

Correction, 2026-10-20: rows 11 and 12 cite appendix letters of the arXiv versions. In the NeurIPS
version of the conformal PID paper the COVID details are in App. F (arXiv v1: App. E). SPCI's
Algorithm 3 is printed in App. C of arXiv v3, and App. B.3 refers to it.

## Database sweep protocol, 2026-10-20 (Scopus and Web of Science; owner-side)

Issued to Bien on 2026-10-20 after the ratification of D-P1.7 to D-P1.9. The strings below are
the ones issued, verbatim; a string the database rejects is corrected here, with the date, before
it is run. Each query is run once and its hit count recorded with the run date. Its records are
exported (Scopus: CSV with citation information, abstract and keywords; WoS: Excel, Full
Record). Every title and abstract is screened against F4 (i) to (iii)
(`PHASE1_PREREGISTRATION.md`, Section 6) and against the TEP random-number finding (Section 3D).
A record that may bear on either is read in full, and its verdict is entered as a numbered row
below. The syntax follows the databases' advanced-search rules as known on 2026-10-20; the strings
were not test-run before issue.

It implements the 2026-10-13 list above:
- Smith predictor, minimum variance, Harris, dead time: S1, S3, S7; W1, W3, W7.
- Width with autocorrelation or forecast horizon: S3, S4; W3, W4.
- Scorecaster or residual forecast with delay, step size or local coverage: S5; W5.
- Soft sensor with intervals and analyzer delay: S6; W6.
- Forward citations of conformal PID and SPCI: S9, S10; W9, W10.
- TEP random numbers: S8; W8.

It adds:
- step size and stability of the adaptive loop: S2; W2;
- forward citations of delayed-feedback conformal work and of ACI with delay terms: S11, S12.

Google Scholar is not covered here and remains due before submission (THESIS_STANDARDS L7).
[2026-10-27: a first pass is recorded below, after the full-text reads.]

### Scopus (Advanced search)

S1, F4 (i): delayed feedback in conformal methods
```
TITLE-ABS-KEY ( ( conformal W/2 ( predict* OR inference OR calibrat* OR interval* ) ) AND ( ( delay* W/1 ( feedback OR label* OR observation* OR outcome* OR measurement* OR response* ) ) OR "dead time" OR deadtime OR latency ) ) AND PUBYEAR > 2004
```
S2, F4 (i): step size and stability of the adaptive loop
```
TITLE-ABS-KEY ( ( "adaptive conformal" OR "online conformal" OR "conformal PID" OR "quantile tracking" OR ( conformal W/3 ( online OR adaptive OR sequential ) ) ) AND ( "step size*" OR "learning rate*" OR stabilit* OR oscillat* OR "limit cycle*" OR ( integral W/2 control* ) OR "control theoretic" ) ) AND PUBYEAR > 2004
```
S3, F4 (ii): minimum-variance or forecast-error bound
```
TITLE-ABS-KEY ( ( conformal OR "prediction interval*" OR "predictive interval*" ) AND ( "minimum variance" OR "Harris index" OR "control performance assessment" OR "forecast error variance" OR "prediction error variance" ) AND ( delay* OR "dead time" OR horizon* ) )
```
S4, F4 (ii): interval width against autocorrelation, horizon or analyzer delay
```
TITLE-ABS-KEY ( ( ( "prediction interval*" OR conformal ) W/10 width ) AND ( autocorrelat* OR "forecast horizon*" OR ( analy?er W/2 ( delay* OR speed OR cycle ) ) ) AND ( bound* OR limit* OR achievable OR minimum ) )
```
S5, F4 (iii): a forecaster ahead of an online conformal loop
```
TITLE-ABS-KEY ( conformal AND ( scorecaster* OR ( ( score OR residual* OR quantile* ) W/2 ( forecast* OR predict* OR model* ) ) ) AND ( online OR adaptive OR sequential OR "time series" ) AND ( delay* OR "multi-step" OR multistep OR horizon* OR "local coverage" OR "conditional coverage" OR "step size" OR "learning rate" ) ) AND PUBYEAR > 2004
```
S6, process domain: soft sensors with intervals under delayed or irregular labels
```
TITLE-ABS-KEY ( ( "soft sensor*" OR "soft-sensor*" OR "inferential sensor*" OR "virtual sensor*" OR "virtual metrology" ) AND ( conformal OR "prediction interval*" OR "uncertainty quantification" OR "predictive uncertainty" ) AND ( ( delay* W/2 ( analy?er OR laborator* OR measurement* OR label* OR sampling ) ) OR "dead time" OR infrequent OR irregular* ) )
```
S7, process domain: dead-time compensation of intervals
```
TITLE-ABS-KEY ( ( conformal OR "prediction interval*" OR "uncertainty quantification" ) AND ( "Smith predictor*" OR ( ( "dead time" OR "dead-time" OR deadtime OR "time delay" OR "time-delay" ) W/2 compensat* ) ) )
```
S8, TEP random numbers
```
TITLE-ABS-KEY ( "Tennessee Eastman" AND ( "random number*" OR pseudorandom OR "pseudo-random" OR "random seed*" OR ( seed* W/3 ( independen* OR replicat* OR repeat* OR period* ) ) OR ( noise W/2 generat* ) ) )
```
S9 to S12, forward citations (REF searches reference lists)
```
REF ( angelopoulos AND "conformal PID" )
```
```
REF ( "sequential predictive conformal inference" )
```
```
REF ( conformal AND "delayed feedback" )
```
```
REF ( gibbs AND candes AND "adaptive conformal inference" ) AND TITLE-ABS-KEY ( delay* OR "dead time" OR latency OR "step size" OR "learning rate" )
```

### Web of Science Core Collection (Advanced search)

W1 to W8 mirror S1 to S8.
```
TS=((conformal NEAR/2 (predict* OR inference OR calibrat* OR interval*)) AND ((delay* NEAR/1 (feedback OR label* OR observation* OR outcome* OR measurement* OR response*)) OR "dead time" OR deadtime OR latency)) AND PY=(2005-2026)
```
```
TS=(("adaptive conformal" OR "online conformal" OR "conformal PID" OR "quantile tracking" OR (conformal NEAR/3 (online OR adaptive OR sequential))) AND ("step size" OR "step sizes" OR "learning rate" OR stabilit* OR oscillat* OR "limit cycle" OR "limit cycles" OR (integral NEAR/2 control*) OR "control theoretic")) AND PY=(2005-2026)
```
```
TS=((conformal OR "prediction interval" OR "prediction intervals" OR "predictive interval" OR "predictive intervals") AND ("minimum variance" OR "Harris index" OR "control performance assessment" OR "forecast error variance" OR "prediction error variance") AND (delay* OR "dead time" OR horizon*))
```
```
TS=((predict* NEAR/2 interval*) AND width AND (autocorrelat* OR "forecast horizon" OR analyzer OR analyser) AND (bound* OR limit* OR achievable OR minimum))
```
```
TS=(conformal AND (scorecaster* OR ((score OR residual* OR quantile*) NEAR/2 (forecast* OR predict* OR model*))) AND (online OR adaptive OR sequential OR "time series") AND (delay* OR "multi-step" OR multistep OR horizon* OR "local coverage" OR "conditional coverage" OR "step size" OR "learning rate")) AND PY=(2005-2026)
```
```
TS=(("soft sensor" OR "soft sensors" OR "soft-sensor" OR "inferential sensor" OR "inferential sensors" OR "virtual sensor" OR "virtual sensors" OR "virtual metrology") AND (conformal OR "prediction interval" OR "prediction intervals" OR "uncertainty quantification" OR "predictive uncertainty") AND ((delay* NEAR/2 (analy?er OR laborator* OR measurement* OR label* OR sampling)) OR "dead time" OR infrequent OR irregular*))
```
```
TS=((conformal OR "prediction interval" OR "prediction intervals" OR "uncertainty quantification") AND ("Smith predictor" OR "Smith predictors" OR "dead time compensation" OR "dead-time compensation" OR "time delay compensation" OR "time-delay compensation"))
```
```
TS=("Tennessee Eastman" AND ("random number" OR "random numbers" OR pseudorandom OR "pseudo-random" OR "random seed" OR "random seeds" OR (seed* NEAR/3 (independen* OR replicat* OR repeat* OR period*)) OR (noise NEAR/2 generat*)))
```
W9 and W10, forward citations through Cited Reference Search (WoS Advanced search has no
reference-list field):
- W9: Cited Author `Angelopoulos A*`, Cited Year `2023`; select the entries for "Conformal PID
  control for time series prediction".
- W10: Cited Author `Xu C*`, Cited Year `2022-2023`; select the entries for "Sequential predictive
  conformal inference for time series". [2026-10-27: under `Xu C*` the list has about 25,000
  entries, too many to page through. Narrowed: add Cited Title `sequential predictive
  conformal*`. Run on 2026-10-28.]
- On each citing set: Refine, Search within results,
  `delay* OR "dead time" OR latency OR "step size" OR "learning rate"`. [2026-10-28: applied by
  the script to the exported citing sets (`REFINE`), with the approximate matching of the
  mapping check.]

### Results (exports received 2026-10-22, 2026-10-27 and 2026-10-28)

Bien sent 12 Scopus CSV files and 8 Web of Science Excel files on 2026-10-22: 533 records. On
2026-10-27 he sent the S4 export (2 records), files for W9 and W10, and the result pages of four
Google Scholar queries (next section). On 2026-10-28 he sent the citing sets of W9 and W10 (116
records).
- **Which file is which query.** Each file was matched to its query by applying the issued
  strings to its records (`scripts/sweep/n1_screening.py`). Every record of every file meets its
  string, so the strings ran as issued. The one exception is an S2 record whose match turns on how
  Scopus tokenises "Al2O3". The REF() strings of S9 to S11 cannot be checked from an export,
  and neither can the citing sets of W9 and W10, whose exports carry no cited references.
- **Hits** are the records exported. No export reached a database limit.
- **Run date.** Every WoS record carries its export date: 2026-10-22 for the first batch,
  2026-10-27 for W9's citing set and 2026-10-28 for W10's. The Scopus files carry none and are
  dated by their arrival.
- **Second batch, 2026-10-27.** In the first batch, the two "Claim ii" files were byte-identical
  copies of the S3 export, so S4 came later. The W9 and W10 files are not citing sets:
  - W9's file is the cited-reference list of the search: 112 entries for 2023, of which 28 are
    variants of the conformal PID paper, carrying 67 citing links. Its citing set came with the
    third batch.
  - W10's file is SPCI's own WoS record (WOS:001372555100031, exported 2026-10-22), found by its
    title. It shows 0 citations in the Core Collection and in all databases, so no citing record
    is linked to it. The cited-reference search under `Xu C*` lists about 25,000 entries, too
    many to page through (Bien). The narrowed search came with the third batch.
  - The script reads both batches and records these counts in its summary.
- **Third batch, 2026-10-28.** The two citing sets, as full records:
  - W9: 67 records, exported on 2026-10-27, as the 67 citing links of the cited-reference list
    predicted. W10: 49 records, exported on 2026-10-28 by the narrowed search.
  - Together they hold 106 unique records, 10 of them in both sets. 101 were already in the log,
    100 of them from the Scopus forward-citation searches S9 and S10 and one (R366) from W1.
    Five are new: R378 to R382.
  - The refinement string matches 5 records of W9 and 3 of W10, seven in all (R083 is in both):
    R083, R098, R128, R160, R173, R195 and R366. All were coded before, and it changes none of
    their codes. In R128 and R195 "latency" is a property of data or of a forecasting service,
    and neither has an interval method (X2).
  - The script reads all three batches and records these counts in its summary.

| ID | Run date | Hits | Exported file | Screened | Read in full (not reached) | Bearing on F4 or Section 3D |
|---|---|---|---|---|---|---|
| S1 | 2026-10-22 | 56 | Claim_i_delayed_feedback_in_conformal_methods.csv | 56 | 7 | Rows 22, 30, 40, 42; none fires. Most hits use "latency" as a system metric |
| S2 | 2026-10-22 | 39 | Claim_i_step_size_and_stability_of_the_adaptive_loop.csv | 39 | 3 | Rows 23, 24, 43 |
| S3 | 2026-10-22 | 2 | Claim_ii_delay-limited_width_bound_1.csv (_2 identical) | 2 | 0 | Both use "conformal" in another sense (a LiDAR transformation, an acoustic array) |
| S4 | 2026-10-27 | 2 | Claim_ii_delay-limited_width_bound_2.csv (second batch) | 2 | 0 | Both already found by W4 (R372, R374): empirical widths in solar forecasting; no bound |
| S5 | 2026-10-22 | 18 | Claim_iii_a_forecaster_ahead_of_an_online_conformal_loop.csv | 18 | 2 | Rows 27, 36 |
| S6 | 2026-10-22 | 3 | Process_domain_1.csv | 3 | 0 | Two interval soft sensors under scarce or delayed laboratory labels, neither conformal (Blazic et al. 2024, Appl. Soft Comput.; Ma et al. 2026, Sensors) |
| S7 | 2026-10-22 | 7 | Process_domain_2.csv | 7 | 0 | Classical Smith predictors; no interval method |
| S8 | 2026-10-22 | 10 | TEP_random-number_defect.csv | 10 | 0 | Row 32 |
| S9 | 2026-10-22 | 129 (128 unique) | Forward_citations_REF_searches_reference_lists_1.csv | 128 | 9 | Rows 23, 26, 30, 39, 40 |
| S10 | 2026-10-22 | 72 | Forward_citations_REF_searches_reference_lists_2.csv | 72 | 2 | Rows 26, 30 |
| S11 | 2026-10-22 | 54 | Forward_citations_REF_searches_reference_lists_3.csv | 54 | 0 | 52 match only on reference lists in physics and queueing theory |
| S12 | 2026-10-22 | 33 | Forward_citations_REF_searches_reference_lists_4.csv | 33 | 9 | Rows 22 to 24, 30, 40, 42, 43 |
| W1 | 2026-10-22 | 40 | savedrecs.xls | 40 | 7 | Rows 22, 29, 30, 42 |
| W2 | 2026-10-22 | 30 | savedrecs_1.xls | 30 | 1 | Row 24 |
| W3 | 2026-10-22 | 3 | savedrecs_2.xls | 3 | 1 | Row 28 |
| W4 | 2026-10-22 | 4 | savedrecs_3.xls | 4 | 0 | Empirical interval widths (solar forecasting, biomass); no bound |
| W5 | 2026-10-22 | 15 | savedrecs_4.xls | 15 | 2 | Rows 27, 36 |
| W6 | 2026-10-22 | 3 | savedrecs_5.xls | 3 | 0 | As S6 |
| W7 | 2026-10-22 | 2 | savedrecs_6.xls | 2 | 0 | As S7 |
| W8 | 2026-10-22 | 11 | savedrecs_7.xls | 11 | 0 | Row 32 |
| W9 | 2026-10-27 | 112 cited-reference entries; 67 citing records | Conformal_PID.xlsx (second batch), the cited-reference list; W9.xls (third batch), the citing set | 67 | 5 | Rows 30, 44. Four new records (R379 to R382), of which Areces et al. (row 44) bears; refined: 5 records, none new |
| W10 | 2026-10-22; 2026-10-28 | 1 record; 49 citing records | SPCI.xls (second batch), SPCI's own record; W10.xls (third batch), the citing set by the narrowed search | 49 | 3 | Rows 26, 29, 30. One new record (R378), a virtual sensor without a loop (X3); refined: 3 records, none new |

**Screening.** The 533 records of 2026-10-22 (531 with S3 counted once), the 2 of S4 and the 116
of the citing sets reduce to 382 unique ones:
- 364 are in Scopus and 207 in WoS, 189 in both. WoS adds 18 records that Scopus lacks.
- Every title and abstract was screened. The log
  (`docs/module1/sweep/N1_database_screening_2026-10-22.csv`) gives each record a code. Since
  2026-10-27 it includes S4, and R112 is read (row 36). On 2026-10-28 five interval methods
  that the default for the reference-list searches had coded X2 (R205, R207, R259, R269 and
  R339) were recoded X3, after the third pass of the check and its re-check. The third batch
  added R378 to R382 the same day, and the six A records were read (rows 39, 40, 42, 43):

| Code | Meaning | Records |
|---|---|---|
| X1 | "conformal" only in another sense (coatings, antennas, meshes, physics) | 25 |
| X2 | no conformal or interval method in the title or abstract (a reference-list or keyword match) | 103 |
| X3 | a conformal or interval method that bears on none of F4 (i) to (iii) or Section 3D | 210 |
| X4 | already in this record or the project library | 6 |
| X5 | uses TEP data or the simulator; nothing on its random-number generator | 11 |
| X6 | classical dead-time compensation, without intervals | 3 |
| F | may bear; read in full (rows 22 to 24, 26 to 30, 36, 39, 40 and 42 to 44) | 24 |
| A | may bear; full text not reached from the workspace (row 31, until 2026-10-28) | 0 |

The raw exports stay out of git: the database terms restrict redistribution, and the abstracts
belong to the publishers. The summary beside the log records each file's SHA-256.

Scopus and WoS do not index arXiv. A web search on 2026-10-22 therefore looked for the same three
ideas in preprints. It found the paper of row 21, the two preprints of row 25 and the TEP source
of row 32. None of these four is in either database.

## Database sweep: full-text reads, 2026-10-22

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 21 | Wang and Hyndman, "Online conformal inference for multi-step time series forecasting", arXiv 2410.13115 (v1 17 Oct 2024, v2 Feb 2026; Monash EBS working paper 20/2024; R package conformalForecast). Not in Scopus or WoS; found by web search; full text read | **The loop.** Multi-step conformal PID (MPID) and AcMCP, q_{t+h\|t} = q_{t+h-1\|t-1} + eta (err_{t\|t-h} - alpha) + r_t(sum of past errors) + e~_{t+h\|t} (Eq. 8). Sec. 3.4: "The "P" control shows an h-period delay in updating the quantile estimate". **The forecaster.** e~ combines an MA(h - 1) model fitted to the h-step errors observed by t with a regression on shorter-horizon errors (Sec. 4.2). **Theory.** Cor. 1 bounds the coverage gap of the plain delayed iteration by (b + eta h) / (eta (T - h)). Prop. 3: "increasing the forecast horizon h amplifies in-sample deviations from the target coverage". **The ablation.** AcMCP is compared with the same loop without e~ (MPI). On local coverage the comparison is one figure, on the electricity data: Fig. 8 plots coverage over rolling windows of 100 for MPI, MPID and AcMCP, and Sec. 5.3 says "MPI and AcMCP display similar coverage pattern, AcMCP is capable of constructing narrower intervals than MPI". Elsewhere MPI appears only in interval bounds (Fig. 4, AR(2)) and in full-sample coverage per horizon (Fig. 11, eating out: "compared to MPI, AcMCP exhibits slightly less deviation from the desired coverage across most forecast horizons"). Table 1 gives the minimum and maximum local coverage of MACP and AcMCP only. **Not analysed.** The step size is eta = 0.01 B_t at every horizon, and the paper says "our methodology does not incorporate an automated procedure for tuning the learning-rate parameter". It counts no miss runs and gives no width bound | **(i) does not fire**: there is no stability limit, noise gain, infinite share or step-size rule. Cor. 1 is, however, the analogue of P2's bound for the same single-state delayed recursion, in quantile space, and it predates N1''. P2's origin is corrected (PHASE1_PREREGISTRATION Section 4). **(ii) does not fire.** **(iii) fires on its local-coverage clause.** This is a residual forecast ahead of a delayed online conformal loop, compared with the loop without it, on local coverage. That meets two of the three conditions of PHASE1_PREREGISTRATION A.6: the forecaster is isolated, and the delay is recognised and varied. The third, an analysis of step size or miss persistence, is absent. The evidence is thin (one dataset, one figure, a finding of no difference), and a lenient reading would not fire. The strict reading is taken, because it can only make N1'' claim less. For claim 2, see the verdict below and D-P1.12. [2026-10-28: the labels and quotes of this row follow v2 (2026-02-02). In v1 (2024-10-17) the bound is Prop. 4, the eating-out result is Fig. 12, there is no Table 1, Sec. 3.4 reads "The P control in MPID shows a delayed correction of the quantile estimate for a length of h periods", and its Sec. 5.3, on Fig. 8, reads "MPI and AcMCP coverage display similar pattern". The verdict rests on v1 as much as on v2. The authors are revising the paper (github.com/xqnwang/cpts, commit d972b6e of 2026-10-27): eta becomes 0.1 B-hat_t, delayed feedback is named throughout, and a finite-window bound on local coverage is added. On a search of its source nothing more fires; the published version is to be screened again before submission] |
| 22 | Dixit, Lindemann, Wei, Cleaveland, Pappas and Burdick, "Adaptive conformal prediction for motion planning among dynamic agents", L4DC 2023, PMLR 211 (S1, S12, W1); full text read | The tau-step ACP uses "the tau step-ahead prediction error that was made tau time steps ago" (Eq. 4). Coverage is proved for one step only: "only the one step-ahead prediction errors are relevant" (Thm 3). MPC infeasibility "arises during sudden changes in the size of the uncertainty sets when the learning rate gamma is chosen too large" (Sec. 5) | (i) Does not fire: the delayed update is run, not analysed. It is the earliest delayed-feedback ACI found; to cite |
| 23 | Hallberg Szabadvary, "Adaptive conformal inference for multi-step ahead time-series forecasting online", COPA 2024, PMLR 230 (S2, S9, S12); full text read | One ACI per step, each updated with its own step's error once that error is observed (Eq. 6 to 8). The ACI bound is restated per step (Eq. 9, 10). Sec. 3: "it would therefore seem natural to set the learning rates successively larger the further ahead we predict". Sec. 4.3: "If the learning rates are chosen too high, there is a risk of loosing stability", seen in one figure. Its one per-step learning-rate example changes the target error at the same time | (i) Does not fire. The heuristic runs against P1, whose stability limit 2 sin(pi / (4 theta + 2)) falls as the delay grows; the manuscript can say so |
| 24 | Zaffran, Feron, Goude, Josse and Dieuleveut, "Adaptive conformal predictions for time series", ICML 2022, PMLR 162 (S2, S12, W2); full text read | Theta = 0 only. Thm 3.1, exchangeable scores: the average length grows linearly with gamma. Thm 3.2, AR(1) residuals: (alpha_t, eps_{t-1}) is a Markov chain with a unique stationary law; the efficient gamma is found numerically and is not monotone in phi (Fig. 2). Sec. 3.2: "very large gamma cause the algorithm to be less stable and produce numerous infinite intervals" | (i) Does not fire. It is prior art for the step-size trade-off on autocorrelated residuals without delay, which the noise-gain discussion (O2) cites. N1 claims only the dependence on the delay |
| 25 | Web search, 2026-10-22, for preprints. (a) Li, Menacho and Rodriguez, "Optimization-based online conformal prediction for multi-step forecasting", arXiv 2508.13362. (b) Skalse, Pona, Simeone and Paoletti, "Online conformal prediction beyond feedback", arXiv 2608.07139 (Aug 2026). Both read | (a) Per-horizon updates wait for their feedback ("Let tau = t - h, and observe y_t for the horizon-h prediction issued at tau", Alg. 1), with long-run coverage. Its Lemma 1 states a level bound of [-gamma, 1 + gamma]; P2 gives [-gamma(theta + 1), 1 + gamma(theta + 1)] for the delayed recursion (to check before citing). (b) Rounds have no label unless the learner queries one | (i) Neither fires: no stability, step-size or persistence analysis |
| 26 | Li and Rodriguez, "Neural conformal control for time series forecasting", AAAI 2025 (S9, S10); full text read | A network replaces quantile tracking, at horizons of 1 to 4 weeks. In training, errors not yet observed are padded with ones. Outcome delay is not analysed, and no ablation of the auxiliary data under delay is run | (iii) Does not fire |
| 27 | Retzlaff, Schlembach, Bams and Dreesen, "Testing marginal and conditional coverage in conformal prediction for non-stationary time series via Value-at-Risk backtesting", COPA 2025, PMLR 266 (S5, W5); full text read | Binomial tests (Kupiec 1995), independence and conditional-coverage tests (Christoffersen 1998; a dynamic binary test; a geometric test on the gaps between misses), applied to split CP, CQR, ACI and NexCP. On 98 stocks, ACI passes the two-sided binomial test on 97 and the geometric independence test on 10: it "secures stable coverage but misses local structures". No delay | Not an F4 item. It bears on P2 and the blindness claim (O4): that marginal coverage hides clustered misses in ACI is already shown, empirically and without delay. N1 claims the mechanism under delay and the uninformative share. Its geometric test is a ready statistic for miss persistence |
| 28 | Knuppel, "Forecast-error-based estimation of forecast uncertainty when the horizon is increased", Int. J. Forecasting 34 (2018) (W3); Bundesbank DP 40/2014 read | Estimates the h-step forecast-error variance, sigma^2 sum_{i<h} b_i^2 in Wold form, jointly across horizons by SUR. No intervals, no conformal method, no bound | (ii) Does not fire. P3 rests on the classical identity (Box and Jenkins; Harris 1989), cited as such |
| 29 | "Online multiscale conformal calibration for response-defined wind-ramp groups", Processes 14 (2026) 3119 (W1); read | Per-horizon controllers with an event queue, so that feedback "becomes eligible only when v_i <= t at a subsequent issuance"; "Target-time sorting alone does not enforce this rule". A post-review audit found premature feedback in the paper's own earlier evaluation, which was then reanalysed. Thm 1 bounds group miscoverage, with a term that pending feedback can leave positive. No stability or step-size analysis | (i) Does not fire. A published instance of the evaluation error that the delay convention prevents; usable in the introduction |
| 30 | Nine applications read in full (S1, S9, S10, S12, W1). Delay-compensated teleoperation (CCTA 2025): offline split CP; the compensator acts on control commands. ConformIDS (IJIES 2026): ACI window W* = L*(1 + rho_1) / (1 - rho_1) under AR(1), with the step size set separately and label delay tested only empirically. Certified inventory control (Oper. Res. Lett. 2026): no lead time. Conformal control of storage arbitrage (e-Energy 2026): a temporal-difference proxy for a delayed value, with a one-step lag. CUQDS (AAAI 2025): no delay handling. On-line conformalized ensembles for day-ahead prices (Appl. Energy 2025): conformal PI control; delay not discussed. Egocentric CP in MPC (CDC 2025): per-step ACP with lagged feedback. Feedback-enhanced online multiple testing (JMLR 2026): FDR control, no interval loop. Signed ACI for multi-horizon wind (Energies 2026): per-horizon updates once labels arrive, eta fixed at 0.02 | None analyses a delayed loop's stability or step size, or a forecaster's effect on miss persistence | (i) and (iii) do not fire |
| 31 | Seven records that may bear; full text not reached from the workspace (paywall or rate limit). (a) Qiu et al., sensitivity-aware proactive conformal prediction for PEMFC prognostics, IEEE Trans. Transp. Electrif. 2026: the abstract says ACP's "dependence on delayed label feedback" is met by a proactive proxy. (b) Meng et al., a soft sensor with "PID-guided conformal inference", Measurement 2026: two processes, label delay not stated. (c) Five applications with delayed feedback: IEEE Access 2026; Aerosp. Sci. Technol. 2027; J. Supercomput. 2026; Energies 2026; LNCS 2025 | No abstract states an analysis of a delayed loop | Abstract-level verdict: none fires. To read before submission, (a) and (b) first. (a) is the abstract closest to claim 2. If (b) runs conformal PID on the debutanizer, Section 5.3's conformal PID baseline has a process precedent, and the positioning in rows 5 and 7 changes. [2026-10-27: the Energies record (R112) was read, row 36. Six remain, and row 38 (a) adds a seventh. 2026-10-28: (c) wrongly counted the LNCS record (R073) as an application with delayed feedback; its abstract describes an ACI learning-rate method and no delay, as the log's note says. It stays to read, for its learning-rate method. 2026-10-28: all seven were read, (a) as row 40, (b) as row 39, the three applications of (c) as row 42, R073 as row 43 (in its thesis version) and row 38 (a) as row 41. None fires] |
| 32 | Section 3D. Databases: S8 (10 records) and W8 (11). Web, 2026-10-22: Kitchin, tep-rust, a Rust port of the TEP simulator (github.com/jkitchin/tep-rust, HEAD 0735ad3 of 2026-10-20; LOG.org and the book read) | **Databases.** No record mentions TEP's generator. All use the simulator or its data, several with "N random seeds" for their own training. **tep-rust** reproduces TESUB7 bit for bit. Its log records three things. G * 9228907 exceeds 2^53 on 0.7716 of draws, so "rounding is part of the algorithm" (B-0005, 2026-08-10). 27 of the 54 dataset seeds in teprob.f are even, so "those runs have a shorter period and low bits that never move" (B-0047a, 2026-08-28). And a cycle search found "no return to the starting state within 2e9 states" (2026-08-29) | **The precision loss is reported** (Kitchin 2026). **The defect of Section 3D is not.** Rounding adds trailing zero bits to every seed's state until G = 2^k m. After that the stream cycles with period 2^(30 - k) draws, 0.55 to 141 h, and seeds share the cycles. A search for a return to the starting state cannot see such a cycle, because the state never returns to its start. Section 3D is corrected to cite Kitchin |

## Second batch and Google Scholar, 2026-10-27

Google Scholar (THESIS_STANDARDS L7), first pass. Bien ran four queries on 2026-10-27 and copied
the result pages as text. The pages are kept with the second batch, and the summary JSON records
their SHA-256. Each result is screened in `docs/module1/sweep/N1_scholar_screening_2026-10-27.csv`
on its title and snippet, and on the abstract or full text where it may bear. The codes are the
database log's, with X4 extended to rows 1 to 32 and the log.

| ID | Query | Results copied | Unique | Read (not reached) | Bearing on F4 or Section 3D |
|---|---|---|---|---|---|
| G1 | `"online conformal" "multi-step" "forecast errors"` | 22 | 22 | 5 | Rows 35, 37; rows 2, 21, 25 and 30 found again |
| G2 | `"online conformal prediction" "multi-horizon" forecasting` | 28 (6 also in G1) | 22 | 3; 1 at abstract level only, row 38 (b) | Rows 33, 37, 38; rows 13, 25, 26 and 29 found again |
| G3 | `"adaptive conformal prediction" "delayed labels" forecasting` | 4 (all) | 4 | 1 (1); 2 (0) since 2026-10-28 | Rows 34, 38 (row 41 since 2026-10-28); row 31 (a) found again |
| G4 | `debutanizer "soft sensor" "conformal prediction" PID` | 0 | 0 | 0 | Row 38 |

The 48 unique results: X2 3, X3 28, X4 8, F 8, A 1 (since 2026-10-28, when G047 was read as
row 41: F 9, A 0). G1 found Wang and Hyndman (row 21), which
the databases missed; so the family of terms the 2026-10-22 verdict added does reach it. The full
pass, with the first 100 results of each query, remains due before submission.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 33 | Ding, Gibbs and Tibshirani, "Calibrated multi-level quantile forecasting" (MultiQT), arXiv 2512.23671 (G2); full text read | The outcome of a forecast made at t is revealed at t + D, with D = h - 1: "a four-week-ahead forecast has a lead time of four and corresponds to a feedback delay of D=3" (Sec. 2). Thm 2 bounds the calibration error of the delayed iterates by 2 \|\|theta~_1\|\| / (eta T) + sqrt(m (2D + 1) / T + 2 R m^2 / (eta d_A T)): "the bound worsens with increasing delay, which is unsurprising". Thm 4 adds eta (2D + 1) L^2 / 2 to the regret. No limit on eta falls with D; the bounded-distance result (Lemma 3) is for no delay only; the learning-rate heuristic (Sec. 5) does not use D. Aggregate metrics only | (i) Does not fire. A further delayed-feedback coverage bound that grows with the delay, beside Wang and Hyndman's Cor. 1 (row 21) and P2's bound (PHASE1_PREREGISTRATION Section 4). Cited with them (P11) |
| 34 | Cherenson and Panagou, "Staggered integral online conformal prediction for safe dynamics adaptation with multi-step coverage guarantees", arXiv 2604.06058 (G3); full text read | P = T_p / Delta t thresholds; the thread j = k mod P is active at step k and is updated with the "true label for the prediction made by thread j at time t_k - T_p" (Eq. 10). The threads are phase-interleaved, as in El Halabi and Brandt (row 2). Thm 1: long-run safety. Rem. 2: "The asymptotic safety guarantee extends to arbitrary positive step size sequences"; its bound (Eq. 18) has no delay term. Adaptation on and off is compared on overall coverage only (Figs. 2, 3) | (i) Does not fire. The staggered threads avoid the dead-time loop, as row 2's do, and the step size is not analysed against the delay. Cited with row 2 (P11) |
| 35 | Liu, Kang, Miao and Wang, "Efficient conformal prediction intervals for time series: online PID-Expert aggregation", arXiv 2610.02777 (G1); full text read | One-step-ahead only: "All experiments use one-step-ahead forecasting with symmetric prediction intervals" (Sec. 5). The stability condition is a drift assumption on the miss rate at high multipliers (Assumption 2, Eq. 13), with no delay. Minimum rolling coverage over windows of 100 is reported (Table 1). Conformal PID and PID-Expert share a Theta scorecaster, which is not ablated; the multiplier step is fixed at 0.02 | (i) and (iii) do not fire: no delay |
| 36 | Cheng, Yan, Nan and Sun, "Risk-aware rolling-horizon scheduling of a PV-battery-EV charging station via adaptive conformal prediction", Energies 19 (2026) 4093 (R112; S5, W5); read 2026-10-27 | Per-lead ACI with a projection: alpha_{t,h} = Pi_A[alpha_{t-1,h} + gamma (alpha* - e_{t,h})] (Eq. 15). The miss indicator compares the outcome with the bound issued h steps earlier (Eq. 14), so the update is fed h periods late; the paper does not say so. The step size is discussed only in words ("A larger gamma allows the upper bound to expand more rapidly after consecutive miscoverage events"), with no value, sensitivity or stability analysis | (i) Does not fire. Another delayed per-lead loop run without analysis, like rows 22 and 30 |
| 37 | Six more from G1 and G2: five read in full, (f) in part. (a) Podkopaev, Xu and Lee, "Adaptive conformal inference by betting", ICML 2024, PMLR 235 (arXiv 2412.19318). (b) Guo et al., "CoCoNav: conformal control for safe robot navigation in crowds", arXiv 2608.07751. (c) Wang and Girolimetto, "conformalForecast: an R package for sequential conformal prediction in time series", arXiv 2610.21648. (d) Oancea, "Dynamic regime-aware conformal calibration for reliable economic forecast intervals under multiple distribution shifts", arXiv 2608.17079. (e) Liu, Farkiani, Li and Crowley, "BACC: budget-aware calibration and control for horizontal autoscaling", arXiv 2606.20575. (f) Li and Zhu, "Sequential confidence sets for coverage-constrained conformal model selection", arXiv 2609.28522 | (a) Parameter-free ACI, with no step size to tune. Delayed feedback is not mentioned. At H = 5 there is one radius per step ahead, in the stock data "updated on a weekly basis" (Sec. 3), so each radius has its outcome before its next use. Localized coverage is plotted, without an ablation. (b) A horizon-specific conformal P + I controller fed "the delayed score s_k^tau, which evaluates the forecast issued at k - tau" (Sec. IV.B.2, Eqs. 9 to 11). Coverage is proved for tau = 1 only (Prop. 1). "Under the shift, ACP repeatedly diverges, saturating to the infinite-uncertainty bound" (Sec. V.F.1), at an unstated horizon. (c) Software for SCP, WCP, ACP, PID and AcMCP, with no new method or theory. Rolling coverage of all methods is plotted (Fig. 4) without isolating the forecaster; data-adaptive learning rates are future work. (d) An ACI controller with the delay-free bound (1 + 2 gamma) / (gamma T) (Thm 2a). Outcomes are queued until observable (Sec. 6.5). The controller, not a forecaster, is ablated, on coverage deviation. (e) An ACI-style pacing update on an SLO error (Eq. 9); the split-conformal score history is built from completed forecast windows (Sec. III-B and III-C). Calibration on and off is compared on SLO outcomes only. (f) Model selection by confidence sequences, with no level recursion or step size. Its delayed multi-horizon extension (App. G.1) was not reached | (i) and (iii) do not fire. None analyses a delayed loop's stability or step size, or isolates a forecaster ahead of one. (a) is the step-size-free alternative a reviewer will raise (P12) |
| 38 | Not reached, or read at abstract level. (a) Heddoub, Homri and Siadat, "Online conformal prediction for fault diagnosis under operating mode transitions", 2026 IEEE conference (G3). (b) Lee, Lee and Xie, "Conformal prediction for time series with deep sequence models", arXiv 2610.02357 (G2). (c) G4 | (a) The snippet says the framework is extended "to handle delayed labels". No open copy was found on 2026-10-27. (b) Abstract read; the full text was rate-limited twice. Deep sequence models for conditional quantile regression, quantile-function estimation and localized CP, with asymptotic conditional coverage. No delay, step size or width bound. (c) No result | (a) Joins row 31's list: seven records to read [2026-10-28: read, row 41; it does not fire]. (b) Does not bear. (c) Does not settle row 31 (b). That paper says "conformal inference", which the phrase "conformal prediction" may miss. The full pass adds G4 with "conformal inference" |

## Third batch and full texts, 2026-10-28

The citing sets of W9 and W10 came on 2026-10-28 (results above): 116 records, five of them new
to the log. Bien also obtained the seven texts still due, of rows 31 and 38 (a); for R073 he
could obtain only the master's thesis on which the chapter rests (row 43). The texts stay outside git,
like the exports. Areces et al. (R382), new in W9's citing set, was read in full.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 39 | Meng et al., "Mixture-of-Experts-empowered hybrid recurrent attention network with PID-guided conformal inference for reliable soft sensor applications", Measurement 289 (2026) 122647 (R129, S9; row 31 (b)); full text read | The threshold is updated as theta_{t+1} = theta_t + eta l_t + beta sum_{i=t-kappa}^{t} l_i + lambda (l_t - l_{t-1}) (Eq. 9), with l_t a smoothed quantile loss (Eq. 8, after ECI) and weights adapted over a sliding window of errors (Eq. 10). The score s_t = abs(y_t - y~_t) enters the update as soon as y_t is known; the word "delay" does not occur. Thm 1: if s_t > theta_t, then "with probability at least (1 - alpha)" a step t + m with m < M = ceil(1 / alpha) is covered, for scores bounded by B < 1 / alpha; the appendix proof is deterministic and does not derive the stated probability. Two processes: the sulfur recovery unit (H2S and SO2, a benchmark the paper calls "widely used") and the cooling load of a hotel refrigeration system. Table 8 (alpha = 10 %) ablates the P, I and D terms at equal coverage, and ACI's average width is infinite on all three targets | (i) and (iii) do not fire: no delay, and no forecaster ahead of the loop. **The process positioning changes.** This is the first conformal soft sensor in the sweep's record: a conformal PID-type loop on the sulfur recovery unit, without laboratory delay. Section 5.3's conformal PID baseline therefore has a process precedent, though not on the debutanizer. No conformal soft sensor in the record runs at a laboratory delay (rows 5 and 7; the nearest is row 42 (a)). Thm 1, cited as stated, bounds the length of a miss run without delay; claim 2' is about how compensation changes miss persistence under delay (P13). Table 8 is a published instance of ACI's infinite intervals on soft-sensor residuals, without delay; usable in the introduction |
| 40 | Qiu et al., "Sensitivity-aware proactive conformal prediction for remaining useful life prognostics of PEMFCs", IEEE Trans. Transp. Electrif. 2026, accepted version (R025, S1, S9, S12; G3; row 31 (a)); full text read | Labels are "observed after a fixed feedback delay d > 0" (Sec. II.B), d being the prediction horizon, 6 in the benchmark (Sec. IV.D). The interval is C_t = [q-hat_{alpha/2} - q_t, q-hat_{1-alpha/2} + q_t] (Eq. 11): adaptive conformal prediction (ACP) tracks a calibration radius q_t in score space. A slow loop updates q_t from the delayed miss indicators of a window of h = 20 (the "history window" of Sec. IV.D), q_{t+1} = q_t + gamma_t (sum_{i=t-d-h}^{t-d} w_i 1(Y_i not in C_i) - alpha) (Eq. 12). A fast loop sets the step size from a label-free signal, U^BG = norm(R g-bar)^2 + lambda Var(L) (Eq. 10): the squared norm of a projected gradient of the mean loss plus the variance of the loss under input perturbations, Z-scored online, through gamma_t = Clip(gamma_0 (1 + kappa Z_t) if Z_t > 0, else gamma_{t-1} - gamma_c; gamma_min, gamma_max) (MIAD, Eq. 13). The paper calls U^BG "a proactive signal that bridges the temporal gap between instantaneous prediction and delayed label arrival" (Sec. III.C). Three fuel-cell datasets, alpha = 5 % and 10 %. The results are marginal PICP, PINAW and an interval score (Tables III, IV, VI). Fig. 4 (b, d, f) plots cumulative coverage and the radius q_t with and without the signal, both marginal measures. The ablation (Table IV) swaps the proxy and compares with standard ACP on the same metrics. Fig. 7 varies lambda, kappa and the network depth; d is never varied, and the step sizes reached are not reported. There is no theorem. The coverage statements are assertions: that the delayed update of Eq. 1 "ensures asymptotic convergence to the target coverage level 1 - alpha at least" (Sec. II.A, citing Gibbs and Candes), and Fig. 1's "reliable coverage despite feedback latency" | (i) Does not fire: d is fixed, and nothing is derived or measured as a function of d, neither a stability limit nor an admissible step size. (iii) Does not fire, on two grounds. First, the signal is not a forecast of the score or the residual: it needs no labels, is not fitted to scores, and enters only gamma_t, while the interval is centred and scaled by the base model's quantiles (Eq. 11). Second, even on a literal reading, as a signal whose effect on the step size is at issue, nothing is analysed: no step size is reported or derived as admissible or stable, d is fixed, and every metric is marginal. Row 21's strict reading applied because every element of (iii) was present there, a residual forecast ahead of a delayed loop compared with and without it on local coverage; here the first element is missing. It is the closest record to claim 2' so far: a signal ahead of the delayed labels drives the step size of the delayed loop. Cited (P14) |
| 41 | Heddoub, Homri and Siadat, "Online conformal prediction for fault diagnosis under operating mode transitions", ICCAD 2026, IEEE, DOI 10.1109/ICCAD69956.2026.11643119 (G3, G047; row 38 (a)); full text read | Mondrian prediction sets for six TEP fault classes, with time-decayed weights on past scores (online NexCP, rho = 0.995) and, in a second variant, weighted retraining every 500 samples. The stream runs from Mode 1 through a transition of about 3000 steps to Mode 3, on the extended TEP of Reinartz et al. through pyTEP. The buffers are updated "after observing the true label y_t" (Sec. III.D), at once. Rolling coverage is plotted (Fig. 2). The delayed labels of the snippet are future work: "Future work includes extending the framework to handle delayed labels" (Sec. V) | (i) and (iii) do not fire: no delay. Nothing on the simulator's generator (Section 3D). For the process positioning, an online conformal method on TEP, for fault classes, with each label used at once |
| 42 | The three applications of row 31 (c), read in full. (a) Yu and Wang, "Graph-diffused adaptive conformal calibration for reliable low-cost environmental IoT sensor networks under spatiotemporal drift", IEEE Access 14 (2026) (R036). (b) Zhu et al., "Conformal-risk-aware decentralized task reallocation for agile Earth observation satellite scheduling under meteorological uncertainty", Aerosp. Sci. Technol. 180 (2027) 113895 (R037). (c) Liu and Hassan, "Mamba-OSELM: a scalable parallel online state-space residual framework for low latency multi-station air quality forecasting", J. Supercomput. 82 (2026) 718 (R018) | (a) NO2 sensors; ACI on a graph-, time- and environment-weighted score quantile (Eqs. 5, 6). "The delayed reference label is appended only after interval evaluation" (Sec. III.D): each label enters after its interval is issued, and no delay length is set or varied. The fixed variant, the main one, uses eta = 0.03 with a time decay of 1/168; a tuned variant chooses eta in {0.01, 0.03, 0.05} with the decay on a calibration segment, by Winkler score under a coverage constraint; "Winkler varies more strongly, which supports treating gamma and eta as deployment-tunable efficiency parameters rather than as coverage-critical constants" (Sec. IV.A). Prop. 1 bounds a graph-smoothness gap of the weighted score distribution, with no delay term. (b) Projected quantile tracking of a cloud-forecast residual, q(t+1) = max(0, q(t) + eta (1{s > q(t)} - eps)) (Eq. 20), fed by "delayed observation feedback" (Sec. 3.1), with eta = 0.01 fixed. Coverage over rolling windows of 10 is shown for one trajectory (Fig. 13); the sensitivity runs vary reconfiguration-cost parameters only. (c) Split conformal on a past-only queue of at most 500 standardized residuals per station, pollutant and horizon, each residual added when its label arrives, 24 to 96 h later (Eq. 14); no level recursion and no step size. Upstream, a Mamba branch learns the residual of the OSELM base forecast from causally available lagged residuals (Sec. 3.3, Eqs. 2 and 8); it is ablated on point NRMSE only (Table 8). Coverage, 90.4 % at 90 %, and 88.7 to 89.3 % in extreme events with recovery in 6 to 7 h, is reported for the complete model only | (i) and (iii) do not fire. None analyses a delayed loop's stability or step size, or isolates a forecaster ahead of one. (c)'s residual corrector is the element that (iii) names, but its effect is measured on point error only, and its conformal layer is a rolling queue without a loop or a step size. (a) tunes the step size on held-out data, without the delay; P2 already concedes empirical tuning (El Halabi and Brandt choose the step size per delay) |
| 43 | Makhin, "Automatic adaptive conformal inference for time series", master's thesis, Skolkovo Institute of Science and Technology, submitted 2024-06-10 (advisor M. Panov). Read in place of the chapter by Makhin and Panov, "Automatic adaptive conformal inference for time series forecasting", LNCS 15419 (2025) 262-274 (R073, S2, S12), which Bien could not obtain. The thesis's abstract closely matches the chapter's, which adds a sentence | AACI is ACI with a learning rate set at each step from past steps: gamma_t = (4 (alpha - 1/2)^2 + 2 alpha h_t) h_t, with h_t the alpha (1 - alpha) quantile of past "perfect steps" in level space (Ch. 2), against the width explosions of ACI and DtACI. Thm 3.1.1: long-run coverage under a constant error distribution, assuming h_t > eps. Local coverage over moving windows of 50 is compared with DtACI and with basic ACI, shown as "Fixed quantile" (Figs. 4.4, 4.7 and 4.11); Table 4.2 compares AACI with DtACI. The COVID forecasts are 7 days ahead, as in the DtACI paper, but the update is written with err_t at once, and delay is not discussed | (i) and (iii) do not fire: no delay, and the step-size rule does not depend on one. One more data-driven step-size rule, beside decaying steps and DtACI (P3). The chapter could differ from the thesis; its abstract does not suggest a delay analysis. To re-check if the chapter becomes available |
| 44 | Areces, Mohri, Hashimoto and Duchi, "Online conformal prediction via online optimization", ICML 2025, PMLR 267 (R382, W9; third batch); full text read | Online conformal prediction as online gradient descent on the quantile loss of a parametric threshold (Algorithm 1). Linear quantile tracking (LQT) of order p sets the threshold linear in the last p scores; SQT + AR adds an autoregressive scorecaster to scalar quantile tracking. Algorithm 1 updates once per batch of m scores, so a score waits up to m - 1 steps; the long-run coverage bound (Thm 4.1) grows with m. The experiments use m = 1, "since larger batch sizes provide comparable results" (Sec. 7). Consistency and rates for well-specified models (Thms 5.1 and 5.4), with a learning-rate trade-off between coverage and convergence (Fig. 2, right). The datasets (stocks, climate, Elec2, and ERCOT load-forecast errors, the last pre-registered on OSF) are split by the lag-1 autocorrelation of the scores: "when there is linear dependence in the conformal scores, our algorithms fit the data better than the baselines. Otherwise, all algorithms perform similarly" (Sec. 7.2.3; lag 1 of 0.19 against 0.95 on MSFT, 0.94 on ERCOT). Delayed feedback is not discussed | (i) and (iii) do not fire: no delayed feedback, and the batched update holds the parameter theta_b (for SQT, the threshold) through a batch rather than feeding back stale errors. Read as a lagged loop (m > 1), its theory bears on the conditional coverage of a well-specified model (Thms 5.1 and 5.4), the local-coverage clause already conceded (row 21), and on neither persistence nor a forecaster's effect on the step size; its experiments use m = 1. (ii) Does not fire: the link between score autocorrelation and the gain from modelling the scores is empirical, with no width bound and no delay. It is the qualitative precedent of P3's design tool, and Thm 4.1 another coverage bound that grows with the batch size m, a score waiting up to m - 1 steps (P15) |

## Google Scholar full pass and the open items, 2026-11-03

Bien ran G1 and G2 again on 2026-11-03, and G4 with "conformal inference" in place of "conformal
prediction" (G4b), and copied every result page as text. He also supplied Li and Zhu's paper
(arXiv 2609.28522v1, 22 Sep 2026; SHA-256
6515bff1162b088ce941fde5d208b79822da3463c2ef49a8657bb99bda4ee91f), and could not obtain the
chapter of row 43 through his institutional access. The pages are kept in
`private/sweep/2026-11-03`, and `docs/module1/sweep/N1_scholar_screening_2026-11-03_summary.json`
records their SHA-256 and that of the zip they came in. Each result is screened in
`docs/module1/sweep/N1_scholar_screening_2026-11-03.csv`, with the first pass's code where it was
found then.

| ID | Query | Run date | Results | New since 2026-10-27 | Bearing on F4 |
|---|---|---|---|---|---|
| G1 | `"online conformal" "multi-step" "forecast errors"` | 2026-11-03 | 23, all copied | G049 | Row 46 (a) |
| G2 | `"online conformal prediction" "multi-horizon" forecasting` | 2026-11-03 | 29, all copied (6 also in G1) | G050 | Row 46 (b) |
| G4b | `debutanizer "soft sensor" "conformal inference" PID` | 2026-11-03 | 0 | none | Settles row 38 (c) |

Scholar lists fewer than 100 results for G1 and G2, so the pass is complete at the query level: 46
unique results, the 44 of the first pass and two new ones. Every first-pass result is found again
and keeps its code; G040 is now read in full (row 45). Codes: X2 3, X3 27, X4 7, F 7, A 2.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 45 | Li and Zhu, "Sequential confidence sets for coverage-constrained conformal model selection", arXiv 2609.28522v1, App. G.1 (row 37 (f); G040); read in full from Bien's copy | The paper certifies, over time, which of several conformal pipelines are feasible and narrowest, by martingale confidence sequences on their miscoverage (CC-SMCS). App. G.1 handles delayed multi-horizon feedback by splitting forecast origins into h residue classes, I_{h,k} = {k, k + h, k + 2h, ...} (Eq. G.1): "Within each class, an increment issued at one origin is resolved by the next origin in the same class". One confidence sequence runs per method, constraint, horizon and class, with the error probability allocated across them; Cor. G.1 keeps Theorem 5.2 "simultaneously over all calendar times and monitored horizons, with each horizon-specific target defined over forecast origins whose outcomes have been resolved". There is no level recursion, step size, stability or persistence analysis, and no forecaster ahead of a loop. The experiments are one step ahead ("changing the forecasting horizon to one to match our sequential prediction setting", App. F.2). The paper cites neither El Halabi and Brandt nor Wang and Hyndman | (i), (ii) and (iii) do not fire; under D-P1.15 neither clause of claim 2' is touched. The residue classes are the phase-interleaving of rows 2 and 34, applied to confidence sequences over pipelines (P17) |
| 46 | Two new Google Scholar results, full text not reached. (a) Maligireddy, "Which vintage calibrated the interval? An event-time benchmark for conformal forecasting with revisable labels" (G049, G1; a PDF on ResearchGate, no year listed). (b) Anonymous, "Required-level risk control for time series forecasting" (G050, G2; a submission on OpenReview). Neither was found by web search on 2026-11-03 | (a) The snippet cites conformal PID control and multi-step online conformal inference, and compares the revision of growth rates to their mature values with forecast errors. Read with the title, labels are revised after their first release, and a calibration that waits for the mature vintage would run on delayed feedback. (b) The snippet asks for risk control in each forecast window, "not only on average", with the forecast for a window "fixed before that window begins". A window's outcome is then complete only at its end, so an online calibration would run on feedback delayed by up to a window | A: to read before submission. Either could analyse a delayed loop (F4 (i)) or a forecaster ahead of one (iii); the snippets do not say. Both readings above are inferences from the snippets |
| 47 | Makhin and Panov, the chapter of row 43 (AIST 2024, Springer 2025, pp. 262-274, DOI 10.1007/978-3-031-88036-0_16) | Not obtainable through Bien's institutional access on 2026-11-03. The record in MBZUAI's repository (irep.mbzuai.ac.ae, read 2026-11-03) gives the bibliographic data and the abstract, without the text: ACI with a learning rate that adapts to changes in the data-generating process, against the spikes in width of other adaptive methods. The abstract mentions no delay | Row 43's verdict stands on the thesis and the chapter's abstract: (i) and (iii) do not fire. If an author copy arrives before submission, it is screened |
| 48 | Rows 2 and 21, versions on arXiv, 2026-11-03 | El Halabi and Brandt: v1 only (7 Sep 2026), no journal reference. Wang and Hyndman: v2 (2026-02-02), no journal reference. Scholar lists 1 citing work of row 2 and 25 of row 21 | No new version to screen. Neither citing set has been screened: the database's forward-citation searches covered conformal PID, SPCI, "delayed feedback" in reference lists and ACI with delay terms (S9 to S12, W9, W10) |

## Citing sets and full texts, 2026-11-04

Bien copied the Google Scholar "Cited by" lists of rows 21 and 2 on 2026-11-03 (C1 and C2 below)
and on 2026-11-04 sent the full texts of G049 and G050 and the chapter of row 43, which M. Panov
sent at his request. The pages are kept in `private/sweep/2026-11-03_citing`, and
`docs/module1/sweep/N1_scholar_citing_2026-11-03_summary.json` records their SHA-256 and that of
the zip. Each result is screened in `docs/module1/sweep/N1_scholar_citing_2026-11-03.csv`, with its
earlier gid or database uid where it was logged before; G049 and G050 are recoded F in the full
pass's log. The texts stay outside git. SHA-256 of the texts:
- G049: 67d5516d44b0066774235112ddb63f7b4a3197bd614f605650fb193ea471939a;
- G050: 4669822a1c4f3c71da2f817162caf6992f2cc4b71a2539d3f2ed0c87dbd8aab1;
- the chapter: f7d3143698b0ca41cf1c168a81adc4bd803ac219bb3b2549ba3d6bb1190c84e4.

| ID | Citing set of | Run date | Results | Already logged | New | Bearing on F4 |
|---|---|---|---|---|---|---|
| C1 | Row 21, Wang and Hyndman (arXiv 2410.13115) | 2026-11-03 | 25, all copied | 12 | 13 | Row 52 (a) |
| C2 | Row 2, El Halabi and Brandt (arXiv 2609.07251) | 2026-11-03 | 1 | 0 | 1 | Row 52 (b) |

Of the 26 results, 12 were logged before: R180 in the database log, and 11 Scholar results that
include rows 2, 13, 25 (a), 33, 35, 37 (c) and G049. The 14 new ones, on title and snippet: X2 4,
X3 8, A 2. Codes of the 26: X2 6, X3 10, X4 4, F 4, A 2.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 49 | Maligireddy, "Which vintage calibrated the interval? An event-time benchmark for conformal forecasting with revisable labels" (University of the Cumberlands; a preprint on ResearchGate, PDF of 2026-10-25; G049, G1 and C1; row 46 (a)); full text read | Point forecasts of six ALFRED series (2005 to 2025 origins, h = 1 and 3) are fixed, and the label vintage admitted to the calibration window is varied: on first release (P1), latest available (P2), or only after a 12-month maturity (P3), against an unavailable oracle. ACI runs with gamma = 0.01, "only when the label of an earlier interval k is first admitted under the policy, so feedback is delayed exactly as labels are" (Sec. III.E), and "When alpha_t <= 0 the interval is set to 1.5x the largest residual in the window, a finite surrogate for an unbounded interval". With ACI at 90 % nominal, P3 covered 86.6 % against the first-release target and 86.3 % against the maturity target, and its maturity-target interval score rose to 10.21 against 6.52 for P1; outside 2020-21, 6.93 against 3.43 (Table V). The controller "receives miss feedback only when labels are admitted, so under P3 it receives a year's misses late and in a burst and then overcorrects ... This is a property of naively combining delayed labels with an online controller, not of ACI per se" (Sec. V.A). The paper "does not propose a new conformal method or a new coverage theorem"; the step size is fixed, the delay takes two values (labels admitted on release or a year later), the P3-ACI results are "sensitive to that surrogate" (Sec. VII), and no forecaster sits ahead of the loop | (i) Does not fire: the delayed loop's overcorrection is observed and attributed to the delay, but nothing is derived (no stability limit, noise gain, infinite share or step-size rule), and the delay is not varied beyond two admission rules. It is the closest empirical record of claim 1's mechanism: a delayed ACI loop at a fixed step overshooting into very wide intervals. Its coverage falls below nominal (86.3 to 86.6 %), so it does not show what claim 1 adds on TEP, nominal coverage over a rising uninformative share. (ii) and (iii) do not fire; D-P1.15 is not touched (P18) |
| 50 | Anonymous, "Required-level risk control for time series forecasting", under review at ICLR 2027 (OpenReview; PDF of 2026-09-26, 44 pp.; G050, G2; row 46 (b)); full text read | Window-level risk control (ReqRC). Before each window of H points a level is chosen from a fixed family of upper quantile forecasts; each completed window returns its minimum feasible level, and ReqRC uses the j-th order statistic of the last K such levels revealed after a feedback delay D (K = 8, j = 8, D = 1 window in the experiments). "It needs no step size" (Sec. 2). Prop. 1: long-run coverage permits window failures, "a method can meet the long-run target while failing 96% of windows". Thm 2 bounds a window's success probability "from delayed history", with corrections for shift and infeasibility. The ten baselines (ACI, rolling RC, conformal PID "with a persistence scorecaster", DtACI, AgACI, SF-OGD, L-ARC, ECI, NCC and COP) run at a one-window delay, with step sizes set by a rule or chosen on validation; the scorecaster is not ablated, and no baseline's stability or step size is analysed against the delay. The delay sensitivity (D = 2, 4 and 8) and the stress test of Table 16 (success 0.967 at D = 1 and 0.811 at D = 8 under persistence 0.9) concern ReqRC's own order statistic | (i) Does not fire: no level recursion is analysed; the delay enters an order-statistic bound. (iii) Does not fire: no comparison with and without a forecaster, and ReqRC has no step size. (ii) Does not fire. D-P1.15 is not touched. Prop. 1 is a further statement that average coverage hides local failures (P8), as an exact worst case over windows (P19) |
| 51 | Makhin and Panov, "Automatic adaptive conformal inference for time series forecasting", AIST 2024, LNCS, Springer 2025, pp. 262-274 (row 43; row 47); the authors' version, 13 pp., sent by M. Panov on 2026-11-04; full text read | AACI as in the thesis: alpha_t = alpha_{t-1} + gamma_t (alpha - err_{t-1}), with gamma_t = (4 (alpha - 0.5)^2 + 2 alpha h_t) h_t (Sec. 2.3). The chapter states no theorem (the thesis's Thm 3.1.1 is not in it) and compares AACI with DtACI only, on mean width and mean local coverage over moving windows of 50 (Tables 1 to 3, Fig. 2). The COVID forecasts are for "the next week (7-day horizon)" (Sec. 3.2), and the update uses err_{t-1}; delay is not discussed | Row 43's verdict is confirmed: (i) and (iii) do not fire. The manuscript cites the chapter, not the thesis |
| 52 | Two citing works that may bear, not reached. (a) Chen et al., "Uncertainty-aware online time series multi-step forecasting framework in cloud systems", an IEEE journal, 2026 (Scholar truncates it to "... on Knowledge and ..."; G055, C1). (b) Li, "Announced breaks separate conformal reliability from frequency calibration", arXiv 2610.23917, 2026 (G065, C2), the only work that cites row 2 | (a) Online multi-step workload forecasting with uncertainty, citing Wang and Hyndman. If it calibrates online, its h-step errors arrive h steps late. Behind a paywall. (b) Resets at announced breaks and two audits of conformal reliability, citing El Halabi and Brandt. arXiv refused the fetch four times on 2026-11-04 (rate limit) | A: to read before submission. The snippets do not say whether either analyses a delayed loop (F4 (i)) or a forecaster ahead of one (iii) |

## The last two texts and row 21's revision, 2026-11-04

Later on 2026-11-04 Bien sent the full texts of row 52's two citing works (G055 through the
University of the Philippines' IEEE Xplore access; G065 from arXiv), which stay outside git. The
authors' revision of row 21 is public in their repository, and its current state was read the
same day in place of a published version, which does not exist yet. SHA-256 of the texts:
- G055: 0a64b0db39ec872691b7c533e5e811e7cdd7d1434215137de22c27d4817be7c8;
- G065: 8a8fdb8e7e83003ea79d8b5dff984e6bee906f1f181a233cbe077d3c06bc3863.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 53 | Chen, Luo, Huang, Jiang, Shi, Zhang and Gao, "Uncertainty-aware online time series multi-step forecasting framework in cloud systems", IEEE Transactions on Knowledge and Data Engineering 38(5) (2026) 3277-, DOI 10.1109/TKDE.2026.3674583 (G055, C1; row 52 (a)); full text read | An ensemble (IPOC) whose intervals come from Adaptive Copula Conformal Inference (ACCI): ACI's level update, applied "When the true value x_t is revealed" (Eq. 6) "with a pre-defined parameter gamma >= 0" whose value is not reported, and an empirical copula over the H step losses for joint multi-step intervals (Algorithm 1). Lemma 4 is the delay-free bound alpha_t in [-gamma, 1 + gamma]. The update is written as if each outcome arrived at once; the h-step delay is not discussed. The sensitivity analysis varies the history length, the loss-set size and alpha, not gamma. ACCI is compared with ACI, SAOCP, CopulaCPTS and AcMCP on average coverage ratio and median width (Table VI), without ablating AcMCP's forecaster | (i), (ii) and (iii) do not fire; D-P1.15 is not touched. Another multi-step ACI loop run without a delay analysis, like rows 26, 30 and 36 |
| 54 | K. Li, "Announced breaks separate conformal reliability from frequency calibration", arXiv 2610.23917v2 (26 Oct 2026), whose footer names NeurIPS 2026 (G065, C2; row 52 (b)); full text read | Resets at structural breaks announced in advance: a reset rule (segmented split conformal) and announced-break ACI, restarted at the boundary with a boosted step. Each outcome is observed before the next interval (Algorithms 1 and 2: "Output C_t ... and observe Y_t"); there is no feedback delay. Two audits, the per-time gap of the threshold in force and the frequency gap of a closed window: the restarted recursion's frequency gap is of order 1/M, and "That gap bounds nothing about the next interval" (abstract). Prop. 2 is a recovery-time lower bound for fixed-step ACI after a break, without delay. El Halabi and Brandt are cited only as work that "sweeps shift sizes under delayed feedback" (Sec. 7) | (i) Does not fire: no delay, and the step-size result is the delay-free recovery time. (ii) and (iii) do not fire; D-P1.15 is not touched. Its two audits make, for breaks, the point claim 1 makes under delay: a frequency audit that passes says nothing about the next interval (P20) |
| 55 | Wang and Hyndman's revision (row 21), github.com/xqnwang/cpts at commit 3d486c7 (2026-11-04), `paper/cpts.qmd`; 17 commits since d972b6e, read in place of a published version | "Delayed feedback" is now a keyword, and the learning rate may vary over time (Cor. 2). The comparison with MPI, the same loop without the scorecaster, now reads "The two sets of bounds mostly overlap", with local differences. The post-hoc comparison that tunes MACP's step on the test set to match AcMCP's variance of local coverage was there at d972b6e; it now reports the steps chosen, gamma = 0.065, 0.05, 0.035 and 0.035, "much larger than the default gamma=0.005", and that "approximately 12% to 89% of the issued tuned MACP intervals have at least one bound clipped", that is, infinite before clipping. AcMCP keeps eta = 0.1 B-hat_t, set by rule | (i) Does not fire: the infinite bounds are reported for the tuned steps, as a range over data sets and horizons, and not analysed against the delay. (iii) Does not fire on either clause of claim 2': the post-hoc comparison sets two different loops side by side (MACP against AcMCP), not one loop with and without its forecaster; the comparison that does that (MPI against AcMCP) measures neither a step size nor miss persistence; and AcMCP's step is set by rule, not tuned to a budget. This is the closest record yet to the step-size clause, so the published version is screened again on this point before submission (P21) |

## Re-screens at submission, 2026-11-18

Step "still due before submission" below (rows 21 and 55), and one record found by the web search
that re-screened them. Both read on the web; nothing is stored.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 56 | Wang and Hyndman (rows 21 and 55), at submission: arXiv 2410.13115 still at v2 (2 February 2026; abstract page read 2026-11-18); the first author's page lists it as a preprint; github.com/xqnwang/cpts at b74833c (2026-11-08), four commits after 3d486c7 | Since row 55, `paper/cpts.qmd` changed only in the abstract (shortened), one qualifier ("in finite samples") and a new declaration of generative AI use. The post-hoc step-size comparison and the local-coverage appendix are unchanged | No published version exists, so P21 is not triggered; (i) and (iii) stand as in row 55. Screen again at proof if a version is published |
| 57 | Wang and Girolimetto, "conformalForecast: An R package for sequential conformal prediction in time series", arXiv 2610.21648 (package version 0.2.0; electricity data of April 2026); full text read 2026-11-18 | The package runs five conformal methods (SCP, WCP, ACP, conformal PID and AcMCP) on multi-step forecasts, where "Feedback arrives with an h-period delay". On the five regions of the Australian electricity market (horizons 15 to 60 min, pooled), ACP at gamma = 0.005 "produces unbounded intervals in Queensland, South Australia, Tasmania, and Victoria". Step sizes are fixed, and "adaptive step-size selection" is named as future work. No stability analysis, compensation or persistence measure | (i), (ii) and (iii) do not fire; D-P1.15 is not touched. An empirical instance of claim 1's mechanism at a common fixed step: cited in the introduction (P22) |

Constraint added: P22. Cite Wang and Girolimetto (row 57) for delayed-feedback ACI that issued
unbounded intervals at gamma = 0.005 in four of five regions, as an empirical instance; claim
nothing about the package itself.

## Venue change: four related works, 2026-11-30

Found when ISA Transactions was checked as the next venue (`VENUE_STRATEGY_N1.md`, Section 6),
after the first submission. F4 is applied as written all the same: the manuscript has not been
reviewed, and the resubmission is a submission. Read on the web or from open copies; nothing is
stored in the repository.

| # | Source | Finding | Bearing on N1'' |
|---|---|---|---|
| 58 | Chen, Wu, Dong and Hao, "A novel adaptive soft sensing framework for label delay in industrial data streams", ISA Transactions 174 (2026) 164-174, doi:10.1016/j.isatra.2025.09.007; abstract and highlights only, because the program keeps ISA's publications out of AI tools | ASSLD: an adaptive multilevel regression that reuses historical labelled data and trains on recent unlabelled samples while their labels are delayed. Point predictions; the abstract and highlights name no interval | (i), (ii) and (iii) do not fire on what was read. Bien reads the full text before the upload, because the cover letter places N1 beside it ("adapts the point predictor"). Cited in the introduction (P23) |
| 59 | Lee and Lee, "Adaptive conformal prediction for full-scale plant pH forecasting under process drift", PMLR 329 (COPA 2026) 1043-1045; full text read (3 pages) | Split, weighted and adaptive conformal intervals and a rolling residual interval for a soft sensor's 10-min-ahead pH forecasts, evaluated offline on 5-min historical data from four units of a semiconductor wastewater plant. ACI at gamma = 0.01 reached coverage 0.898 against 0.90, and split conformal 0.716 to 0.747 | (i), (ii) and (iii) do not fire. The forecast horizon is two samples, but the paper does not say whether an ACI update waits for its label, and sets or analyses no delay: the process positioning below stands. Cited (P23) |
| 60 | Diniz, Pinto, Matos, Luz, Pessin and Ueyama, "Enhancing operational safety with conformal prediction in soft sensors", IFAC-PapersOnLine 59(32) (2025) 84-89; full text read (open access) | Split conformal intervals over a sliding window for a soft sensor implemented in a programmable logic controller, each reference value available at once | (i), (ii) and (iii) do not fire: no delay. Cited (P23) |
| 61 | Zhao, Yang and Wang, "Drift-aware online dynamic learning for nonstationary multivariate time series: application to sintering quality prediction", arXiv 2604.09358 v1 (10 April 2026); HTML and first page read | DA-MSDL: drift detected by maximum mean discrepancy triggers fine-tuning before the late laboratory labels arrive. Point forecasts | (i), (ii) and (iii) do not fire. Cited (P23) |

Constraint added: P23. Cite rows 58 and 61 for label delay met by updating the point predictor,
and rows 59 and 60 for conformal intervals on plant soft-sensor data without a delay analysis;
claim nothing about their methods beyond that. The October database sweep missed row 58,
although it falls within the sweep's window; the reason is not established.

## Verdict of the database sweep, 2026-10-22, updated 2026-10-27, 2026-10-28, 2026-11-03 and 2026-11-04

- **F4 (i) does not fire.**
  - The closest are El Halabi and Brandt (row 2), Wang and Hyndman's Cor. 1 (row 21), Dixit et
    al. (row 22), Szabadvary (row 23) and Zaffran et al. (row 24).
  - None gives the stability limit, the noise gain, the infinite share or a delay-dependent
    step-size rule of the single-state loop.
  - P2's bound is not new: Wang and Hyndman's Cor. 1 is its analogue in quantile space.
  - 2026-10-27: MultiQT (row 33) adds a further delayed coverage bound that grows with the delay,
    and SI-OCP (row 34) another phase-interleaved recursion. Neither analyses stability or step
    size against the delay.
  - 2026-10-28: rows 39 to 44 add none. Qiu et al. (row 40) run adaptive conformal prediction
    at a fixed delay, with a step size that a label-free uncertainty signal raises, and analyse
    nothing in the delay. Areces et al. (row 44) add a coverage bound that grows with the batch
    size of a batched update, which holds its parameter through a batch: no dead time.
  - 2026-11-03: rows 45 to 48 add none. Li and Zhu's delayed construction (row 45) is a
    phase-interleaving for confidence sequences over pipelines, with no level recursion or step
    size. Two new Scholar results are not yet read (row 46).
  - 2026-11-04: rows 49 to 51 add none. Maligireddy (row 49) runs ACI on labels as they are
    admitted, sees it overcorrect under a 12-month delay at a fixed step, and attributes this to
    the delay, without analysis: the closest empirical record of claim 1's mechanism (P18). Two
    citing works are not yet read (row 52).
  - 2026-11-04, later: rows 53 to 55 add none. Wang and Hyndman's revision (row 55) reports
    infinite bounds for 12 to 89 % of the intervals of the multi-step ACI loop at steps tuned
    post hoc, without an analysis against the delay.
  - 2026-11-30: rows 58 to 61 add none.
- **F4 (ii) does not fire** (rows 21, 28; W4 and S4 hold only empirical widths). 2026-10-28:
  Areces et al. (row 44) relate the gain from modelling the scores to their lag-1
  autocorrelation, empirically and without delay.
- **F4 (iii) fires on its local-coverage clause** (row 21).
  - Wang and Hyndman compare a delayed P + I loop with and without a residual forecast on
    coverage over rolling windows (electricity, Fig. 8), and find a "similar coverage pattern".
  - They do not analyse the step size, which is fixed, or the persistence of misses.
  - The evidence is thin, and the strict reading is taken because it can only claim less.
  - Under the rule as ratified, claim 2 leaves the claims. D-P1.12, ratified 2026-10-27, keeps a
    narrowed claim 2': persistence and step size, with the delay varied at a fixed predictor
    (point model). Local coverage is reported, not claimed (PHASE1_PREREGISTRATION Section 9).
    D-P1.13, ratified 2026-10-28, adds F8, a rule that can reject claim 2'.
  - 2026-10-27: rows 33 to 38 add no comparison of a delayed loop with and without a forecaster
    on local coverage, miss persistence or step size. (SI-OCP, row 34, compares adaptation on
    and off on overall coverage only.)
  - 2026-10-28: rows 39 to 44 add none either. The closest, Qiu et al. (row 40), drive the step
    size of a delayed loop by a label-free uncertainty signal, not by a forecast of the score,
    report no step size, and measure marginal coverage and width only. Liu and Hassan (row 42
    (c)) put a residual forecaster ahead of a conformal queue, but measure its effect on point
    error only.
  - 2026-11-03: rows 45, 47 and 48 add none, and no clause of claim 2' is touched (D-P1.15). The
    two Scholar results of row 46 are not yet read.
  - 2026-11-04: rows 49 to 51 add none, and no clause of claim 2' is touched. G050 runs conformal
    PID with its scorecaster at a one-window delay without ablating it, and ReqRC has no step
    size (row 50). Row 52's two works are not yet read.
  - 2026-11-04, later: rows 53 to 55 add none either. The nearest to the step-size clause is the
    post-hoc comparison of Wang and Hyndman's revision (row 55), which compares two loops rather
    than one loop with and without its forecaster, and tunes only the forecaster-free one.
  - 2026-11-30: rows 58 to 61 add none, and no clause of claim 2' is touched.
- **Section 3D**: the precision loss is Kitchin's (2026). The eventual short cycles and their
  sharing across seeds remain unreported (row 32).
- **Process positioning.** The finding of rows 5 and 7 holds in both databases in its strict
  sense: no conformal soft sensor in the record runs at a laboratory delay of theta >= 1.
  - Row 31 (b) is settled: Meng et al. (row 39) run a conformal PID-type soft sensor on the
    sulfur recovery unit, with each label used at once.
  - The nearest record is Yu and Wang (row 42 (a)), a conformal calibration layer for low-cost
    sensor readings whose reference labels "arrive later from regulatory stations, mobile
    laboratories, or periodic co-location checks" (Sec. V.A). Each label enters after its
    interval, and no delay length is set or analysed.
  - The manuscript claims the analysis and the remedy under laboratory delay, not the
    conformal soft sensor (P13). G4 found nothing, but cannot test it (row 38 (c)).
    2026-11-03: G4b, with "conformal inference", finds nothing either.
  - 2026-11-30: Lee and Lee (row 59) run ACI on a plant soft sensor's forecasts two samples
    ahead, without saying whether an update waits for its label; no delay is set or analysed.

Constraints added to the list at the top:
- P5. Cite Wang and Hyndman (2024) for the multi-step delayed loop, its coverage bound (Cor. 1)
  and the forecaster ahead of it (AcMCP against MPI). Claim none of the three.
- P6. Cite Zaffran et al. (2022) for the step-size trade-off and the infinite intervals on AR(1)
  residuals without delay.
- P7. Cite Dixit et al. (2023) and Szabadvary (2024) for delayed-feedback ACI. State that the
  stability limit falls with the delay, against the latter's heuristic.
- P8. Cite Retzlaff et al. (2025) for marginal coverage hiding clustered misses. P2 is the
  mechanism under delay.
- P9. Cite Kitchin (2026) for TESUB7's precision loss. Claim only the eventual short cycles and
  their sharing across seeds.
- P10. Appendix A's matched conformal PID has AcMCP's structure, and the manuscript says so.
- P11 (2026-10-27). Cite Ding, Gibbs and Tibshirani (row 33) beside Wang and Hyndman's Cor. 1
  for delayed coverage bounds that grow with the delay. Cite Cherenson and Panagou (row 34) beside
  El Halabi and Brandt for phase-interleaved updates.
- P12 (2026-10-27). Cite Podkopaev et al. (row 37 a) as the step-size-free alternative to a
  step-size rule. Its behaviour under delayed feedback is not analysed there, and N1'' does not
  test it, so the manuscript makes no claim about it.
- P13 (2026-10-28). Cite Meng et al. (row 39) for the conformal PID-type soft sensor (sulfur
  recovery unit, each label used at once) and its delay-free bound on the miss run (Thm 1, as
  stated; its proof does not derive the stated probability, and the manuscript does not lean
  on it). N1'' claims neither the conformal soft sensor nor conformal PID on process data; it
  claims the analysis and the remedy under laboratory delay. The nearest record under delay is
  Yu and Wang (row 42 (a)), whose reference labels arrive later but whose delay is neither set
  nor analysed. The manuscript says "no analysis of the conformal loop under laboratory
  delay", not "no conformal soft sensor under laboratory delay".
- P14 (2026-10-28). Cite Qiu et al. (row 40) for delayed-feedback adaptive conformal prediction
  whose step size a label-free uncertainty signal raises (d = 6), judged on marginal coverage
  and width.
  N1'' does not claim a proactive response to delayed labels as such; claims 1 and 2' are the
  dead-time analysis of the loop and the effect of compensation on it.
- P15 (2026-10-28). Cite Areces et al. (row 44) for a quantile model linear in past scores inside
  the online update, whose gain grows with the scores' lag-1 autocorrelation, without delay.
  P3 is the quantitative, delay-dependent statement of that link (claim 3); the qualitative
  association is theirs. Cite their Thm 4.1 beside the bounds of P11, for a coverage bound that
  grows with the batch size.
- P16 (2026-10-28). Appendix A's conformal PID with the quantile-regression scorecaster (A.2
  (a)) has the structure of Areces et al.'s SQT + scorecaster: a threshold linear in the three
  latest labelled scores, which their LQT of order 3 would fit by online gradient descent, with
  quantile tracking and conformal PID's integrator added. Meng et al.'s update is a conformal
  PID variant (smoothed loss, a derivative term, adaptive weights) without delay handling,
  represented in F7 by conformal PID itself. The manuscript says both; neither is run
  separately (PHASE1_PREREGISTRATION Appendix A).
- P17 (2026-11-03). Li and Zhu (row 45) handle delayed multi-horizon feedback with one confidence
  sequence per residue class of forecast origins. If the manuscript lists interleaved
  constructions, cite them beside El Halabi and Brandt and Cherenson and Panagou (P11).
- P18 (2026-11-04). Cite Maligireddy (row 49) for an ACI loop fed labels as they are admitted
  that overcorrects under a 12-month delay at a fixed step size (gamma = 0.01; interval score
  10.21 against 6.52, coverage 86.3 to 86.6 % at 90 % nominal), which the paper attributes to
  "naively combining delayed labels with an online controller". N1'' supplies the analysis of
  that loop (claim 1); it claims nothing about revisable labels. It is a preprint; cite a
  published version if one exists at submission.
- P19 (2026-11-04). G050 (row 50) states that long-run coverage can hide window failures, as an
  exact worst case (Prop. 1). If it is citable at submission (accepted, or posted with authors),
  cite it beside Retzlaff et al. (P8). N1'' reports the worst rolling coverage; it makes no
  window-level guarantee.
- P20 (2026-11-04). Cite Li (row 54) beside P8 and P19: a passing frequency audit of a closed
  window bounds nothing about the next interval. Claim 1 is the delay case of that point.
- P21 (2026-11-04). If the published version of Wang and Hyndman keeps the post-hoc comparison of
  row 55, cite its infinite bounds at tuned steps (12 to 89 % of intervals) as an empirical
  instance of claim 1's mechanism, which N1'' analyses. Say that claim 2''s step-size statement
  compares one loop with and without compensation at a fixed U budget, which their comparison
  of two loops does not.

Still due before submission:
- Rows 21 and 55: screen Wang and Hyndman's revision again in the latest public form at
  submission, the published version if it exists, else arXiv or the authors' repository, on two
  points: the post-hoc step-size comparison and the local-coverage appendix. Drafting does not
  wait for it: F4 applies only until submission (D-P1.15), and the revision's current state was
  read on 2026-11-04 (row 55).

What any of these finds is decided by F4 as written. For claim 2' it is decided clause by clause
(PHASE1_PREREGISTRATION D-P1.15, ratified 2026-10-29): a find on miss persistence removes the
persistence part, and one on the step size removes the step-size statement.

Done on 2026-10-28: the citing sets of W9 and W10 (third batch) and the seven texts of rows 31
and 38 (a), for R073 the thesis in place of the chapter (rows 39 to 43).

Done on 2026-11-03: the full Google Scholar pass (G1, G2 and G4b; complete at the query level)
and Li and Zhu's App. G.1 (rows 45 to 48).

Done on 2026-11-04: the full texts of G049 and G050 (rows 49 and 50), the chapter of row 43 (row
51) and the citing sets of rows 2 and 21 (row 52). Later the same day: the two citing works of row
52 (rows 53 and 54) and the current state of Wang and Hyndman's revision (row 55).
