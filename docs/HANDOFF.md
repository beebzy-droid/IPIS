# IPIS — Project Handoff & Continuity Doc

**Single source of truth for resuming work across chat sessions.** This repo is
the memory; chat sessions are disposable and compress. A fresh session becomes
fully productive by reading this file plus the artifacts it points to.

---

## 0. How to use this doc (read first)

**Why it exists.** The assistant (Claude) has **no persistent memory between
sessions** and **cannot reliably record things mid-session** — each turn it sees
only the live conversation (which compresses as it grows) plus this repo.
Therefore continuity cannot depend on the assistant "remembering." It depends on
this committed file.

**Update protocol (self-enforcing):**
- Update and commit `docs/HANDOFF.md` **at the end of every phase**, and **whenever
  a decision becomes load-bearing** (a number, a method choice, a parked/deferred
  item). Bump the changelog at the bottom.
- The assistant proposes the diff; the owner (Bien) commits it (see working
  agreement). If a session is ending, the assistant should offer to update this
  file before close.

**Resume order for a new session:**
0. `docs/PAPER_LIFECYCLE.md` FIRST if the task touches a manuscript: the papers live in the
   private `beebzy-droid/ipis-papers` repo, and this public repo keeps only each paper's frozen
   as-submitted copy. Then `docs/OPEN_ITEMS.md`, your module's section (open items left for you by
   other sessions), and `docs/AUTHOR.md` before writing any front matter (canonical name,
   affiliation, e-mail, ORCID).
1. This file (`docs/HANDOFF.md`) — working agreement + live thread.
2. The latest ADR in `docs/architecture/decisions/`.
3. `docs/module1/results.md` + `docs/module1/lessons-learned.md`.
4. `docs/sources/source-map.md` before building anything that needs a number.

Then jump to **§0.5 Current state & resume here** (immediately below).

---

## 0.5 CURRENT STATE & RESUME HERE (updated 2026-06-23)

> **Status update 2026-11-18 (M1 session).** N1's manuscript is being drafted in the private repo
> (`ipis-papers/paper/`; skeleton and Sections 2 and 3 at ipis-papers aeb1afc). The JPC
> presubmission inquiry went out on 2026-11-04 and, corrected, on 2026-11-07; no reply by
> 2026-11-18. Bien decided: JPC after a follow-up naming 25 November as the submission date
> (`docs/module1/VENUE_STRATEGY_N1.md`, Section 5); a Zenodo DOI for the Phase 1 evidence before
> submission; and a new author block for N1 and every paper submitted from now on, "Bien Don
> Busico, University of the Philippines Diliman, Quezon City, Philippines" (`docs/AUTHOR.md`; the
> checker accepts both dated blocks and enforces the new one on N1's sources). Later the same day:
> the whole manuscript and its supplement drafted (private repo); the supplementary tables are
> generated here (`scripts/paper_n1/supplement.py`, part of `make_all`, tested in
> `tests/unit/test_paper_n1.py`), and the Zenodo deposit is built by
> `scripts/paper_n1/zenodo_package.py` from the tag `n1-jpc-submission` (steps:
> `docs/module1/ZENODO_N1.md`). Re-screens at submission done (sweep rows 56 and 57, constraint
> P22). `data/README.md` corrected (debutanizer rows and origin; TEP variables; licence).
> 2026-11-19: the follow-up went out (02:04Z), with no reply yet; the manuscript check was applied
> in the private repo, and four generated labels changed here (changelog, 2026-11-18 entry).
> 2026-11-25: tag `n1-jpc-submission` (13f602f) pushed and the Zenodo DOI reserved
> (10.5281/zenodo.24357752); no reply to any of the three emails. The submission set is built in
> the private repo (`paper/submission_v1/`, Word files from the LaTeX). After submission, the
> as-submitted copy comes here as the frozen preprint (`docs/PAPER_LIFECYCLE.md`).
> Same day: the published record held the whole repository (624 files, other papers included);
> `zenodo_package.py` now archives the N1 study's 161 files from the same tag, and Bien replaced
> the record's files within Zenodo's 30-day window, DOI unchanged (`docs/module1/ZENODO_N1.md`,
> Section 5). Verified on the record: 4 files, 19.4 MB, the archive 3.5 MB.
> **Submitted 2026-11-25, 13:17 Manila: JPROCONT-D-26-01273**, a new manuscript at the Journal of
> Process Control, handled by Professor Martin Guay per the acknowledgement. As submitted: frozen
> in `paper/n1_jpc/`; the upload and form answers in the private repo
> (`paper/submission_v1/EM_SUBMISSION_RECORD.md`); ledger and review log updated the same day.
> Also fixed that day: `scripts/check_author_block.py` read the full stop after an e-mail address
> as part of it, so the private repo's Word generator was reported as carrying another author's
> address. The rule now reads the domain label by label and still catches real variants.
> Next: nothing to do until the journal writes. The program's eight desk decisions so far took a
> median of 6.9 days (range 0.4 to 55.3), and the predecessor took 41.7 days to a reviewed
> decision. (Reworded 2026-11-30: this line first credited that range to JPC alone.)
> **2026-11-30: desk-rejected.** JPC's Editor-in-Chief declined JPROCONT-D-26-01273 on 2026-11-26,
> 1.4 days after submission and without reviewers: the technical development applies known
> techniques to well-characterized processes (paraphrase; the letter is in the private repo).
> Program record: 11 decided submissions, 9 at the desk. Diagnosis, the transfer offer against
> the venue rules, the ISA Transactions check and the options for Bien are in
> `docs/module1/VENUE_STRATEGY_N1.md`, Section 6; nothing is built until he chooses. The frozen
> copy in `paper/n1_jpc/` stays as it is.
> **2026-11-30, 23:22 Manila: ISA Transactions.** Bien chose option A and ratified rule 5 (no
> reply within 14 days to a presubmission inquiry counts as a decline). The ISA version is built
> in the private repo (`paper/N1_SUBMISSION_SHEET_ISA.md`): Research Article, Analysis category,
> double-anonymized; a 125-word abstract; the four related works, positioned in the introduction
> (`docs/module1/LITERATURE_SWEEP_N1.md`, rows 58 to 61; none fires F4); numbered references; no
> claim or number changed. ISA Transactions verified Q1 (SJR 2025). Waiting on Bien: the
> institutional e-mail address that the journal requires of the corresponding author, which goes
> on the title page and the cover letter before the final build. After submission, the
> as-submitted copy is frozen here beside `paper/n1_jpc/` (`docs/PAPER_LIFECYCLE.md`).
> **2026-12-01.** Bien gave the university e-mail and the department's address: a new author block
> of 2026-12-01 (Department of Chemical Engineering, University of the Philippines Diliman, Quezon
> City 1101, Philippines; bgbusico@up.edu.ph) in `docs/AUTHOR.md`, which the checker now accepts
> beside the two older blocks. He registered on ISA Transactions' EM and read Chen et al. in full.
> The final upload set is built in the private repo (`paper/submission_isa_v1/`); next, his upload.
> **2026-12-01, later: declined at ISA for capacity; transfer to Measurement.** Submitted as
> ISATRANS-D-26-06260 and declined by the Editor-in-Chief at 09:37 Manila for editorial capacity
> (work broadly within scope; no resubmission to ISA within eight months). At 22:18 Bien chose
> Elsevier's transfer to Measurement (Elsevier, IMEKO; Q1) with a full rewrite for its metrology
> requirements, no new runs (`docs/module1/VENUE_STRATEGY_N1.md`, Section 7). In this repo the
> tables and Figure 3 now say UIS for the uninformative share, regenerated from the unchanged
> evidence. Waiting on Bien: the ISA receipt time and decision letter (records, and the frozen
> `paper/n1_isa/`), the transfer's expiry date, and the Scopus exports for queries S13 to S18.
>
> **Status update 2026-11-03 (M1 session).** N1 Phase 1 has run (pre-registration Section 9,
> steps 5 to 7; runner 5ed6f0c, stage A 133b0f3, stage B and verdicts bd6454d; no deviation
> during the run). F2 does not fire and restricts the process claim to TEP; F3, F5a, F5b, F6, F7
> and F8 do not fire, and the step-size statement is made; F1 fires (secondary). Every number:
> `docs/module1/PHASE1_RESULTS.md`. Step 8, the paper's shape, decided by Bien the same day
> (`PHASE1_RESULTS.md`, Section 10). Next for M1: the manuscript, planned in
> `ipis-papers/paper/N1_OUTLINE.md` (private), and before submission the screens of Section 9,
> step 2 (`docs/module1/LITERATURE_SWEEP_N1.md`, "Still due before submission"). The outline's
> figures and tables are generated from the committed evidence by `scripts/paper_n1/` into
> `docs/paper/figures/n1/` (`python -m scripts.paper_n1.make_all`; `tests/unit/test_paper_n1.py`).
> Screens, 2026-11-03 and 2026-11-04: Li and Zhu's App. G.1, the full Google Scholar pass, its
> two new results, the row 43 chapter, the citing sets of rows 2 and 21 and the current state of
> Wang and Hyndman's revision change no verdict (sweep rows 45 to 55). Left: screen that revision
> again in its latest public form at submission (rows 21 and 55). Drafting does not wait for it.
>
> **Status update 2026-10-29 (M1 session).** The N1 Phase 1 protocol is frozen (tag
> `n1-phase1-freeze`; `docs/module1/PHASE1_PREREGISTRATION.md`, Section 10): the claims, the rules
> F1 to F8, the decisions D-P1.1 to D-P1.15 and the baseline configurations. Step 6, the runner:
> `src/ipis/module1_soft_sensor/phase1/`, `scripts/phase1_run.py`, `docs/module1/PHASE1_RUNNER.md`.
>
> **Status update 2026-10-09 (M2 session; the 2026-06-23 prose below is kept as written).**
> M2 / Paper 3 (SCC) **ACCEPTED** in *Reliability Engineering & System Safety* as
> JRESS-D-26-04700R1 on 2026-10-09; in production, proof pending (plan:
> `docs/module2/proof/PROOF_CHECKLIST.md`). M1 was rejected after peer review at JPC and is in
> revision (N1). M3 is paused after four desk rejections. M4 is under review at CACE
> (CACE-D-26-01079). M5 is in progress. The papers table below is current; the prose after it
> predates these events.
> **Correction 2026-11-30 (N1 session).** M4 was not under review on 2026-10-09: CACE desk-rejected
> CACE-D-26-01079 on 2026-07-14 (`docs/reviews/REVIEW_LOG.md`, program decision record, verified
> from the email). The table below now says so.
>
> **2026-10-09, manuscripts split out:** the five manuscripts now live in the private repo
> `beebzy-droid/ipis-papers`; this repo keeps each paper's frozen as-submitted copy and no
> revision, accepted or published text. The protocol is `docs/PAPER_LIFECYCLE.md`, which every
> session must read before touching a manuscript. M2's proof checklist moved to
> `ipis-papers/docs/module2/proof/PROOF_CHECKLIST.md`.
>
> **2026-10-09, earlier the same day:** the affiliation is decided as the plural "Mapúa Malayan
> Colleges Mindanao", and every live source now carries the canonical author block in
> `docs/AUTHOR.md` (checked in CI by `scripts/check_author_block.py`). Open items for each session
> are in `docs/OPEN_ITEMS.md`. The repo is public; a tested history rewrite that removes the verbatim
> response letter is waiting on the M2 rights form (`docs/reviews/HISTORY_REWRITE.md`).

**All three IPIS module papers are under review, and Module 4 (full integration) is now
COMPLETE: the IECR manuscript is drafted, polished, and submission-ready (Phase 1 done; see
below). Module 4 delivered the headline result of the project so far, a derived and
enforceable closed-loop coverage certificate validated on a calibrated debutanizer twin. The
next module is MODULE 5, the dynamic/physical realization that lifts the per-cycle certificate
to a horizon guarantee and moves IPIS off the quasi-static twin. Start a fresh session for it
(one session per module). Option-scale the dynamic-plant choice before building.**

**Papers (status as of 2026-11-30; never edit a submitted manuscript without joint review):**

| Paper | Module | Journal | ID | Date | Status | Source |
|---|---|---|---|---|---|---|
| 1 | M1 soft sensor | Journal of Process Control | JPROCONT-D-26-00618; N1: JPROCONT-D-26-01273 | 2026-06-12; N1 2026-11-25 | rejected after review; N1 desk-rejected 2026-11-26, next venue being chosen | `paper/`; N1: `paper/n1_jpc/` |
| 2 | M3 RTO (distribution-free back-offs, comparative) | CJCE | 1404930, DESK-REJECTED; paused | 2026-09-28 | paused | `paper2/cjce/` |
| 3 | M2 SCC | Reliability Engineering & System Safety | **JRESS-D-26-04700R1** | **2026-10-07** | **ACCEPTED 2026-10-09; online 2026-10-14, doi:10.1016/j.ress.2026.113634** | `paper3/` (preprint); `ipis-papers` |
| 4 | M4 integration (composed certificate) | Computers & Chemical Engineering | CACE-D-26-01079 | 2026-06-30 | desk-rejected 2026-07-14 (verified from the email, `docs/reviews/REVIEW_LOG.md`); not under review | `paper4/` |

- **Paper 3 (SCC) final state: ACCEPTED 2026-10-09 (JRESS-D-26-04700R1).** One major revision
  (2 reviewers, 12 comments, all answered; record in `docs/module2/revision/`). The R1 manuscript
  was submitted as a Word file converted from `paper3/main_EM.tex`; the exact upload set and the
  EM form answers are frozen in `paper3/submission_R1/`. Code archived at
  doi:10.5281/zenodo.23211276. Verbatim reviewer correspondence is in the git-ignored
  `private/correspondence/JRESS-D-26-04700/`.
- **Proof stage (next).** Plan and checks in `docs/module2/proof/PROOF_CHECKLIST.md`. Former
  revision levers: (1) simulation-only validation was answered by the C-MAPSS case study; real
  plant data stays future work; (2) affiliation now reads "Mapua Malayan College Mindanao", but the
  institution brands itself "Colleges": decide before approving the proof; (3) three conference
  references lack page numbers (Tibshirani 2019, Nectoux 2012, Saxena 2008); verified values are
  in the proof checklist.

### Module 4 — Full integration (composed coverage certificate) — COMPLETE

**What it is.** The genuinely new contribution chosen at the integration fork: TIGHT coupling
in which the RTO consumes the M2 health/RUL bound as a constraint and the M1 soft-sensor interval
as a soft measurement, i.e. health-aware real-time optimization that trades production against
remaining useful life. Deliverable: Paper 4 (IECR) plus the running demonstration.

**The result.** A per-cycle COMPOSED coverage certificate for the joint safety event
`S_k = {x_k <= x_spec} AND {rho_k >= rho_min}` (in-spec product AND surviving equipment), derived
not asserted (Theorem 1), with terms that map one-to-one onto the three modules: M1 miscoverage
`alpha_1`, M2 miscoverage `alpha_2`, a per-module similitude-departure penalty `2 L_j ||dpsi_j||`
(the SCC certificate, M2's contribution, now per-cycle), and a selection penalty `dsel` (M3's
conformal selection effect). The feedback objection is dissolved by a causal-timing argument:
`dsel = 0` whenever the decision is formed before the measurement it is conditioned against, which
the synchronous orchestrator guarantees by construction (open item O1, RESOLVED by construction). A
corollary collapses the certificate into ONE convex `psi`-budget the modifier-adaptation NLP enforces
directly, so the flagship guarantee and the operating floor are the same constraint.

**Headline numbers** (calibrated debutanizer FUG twin, real M1/M2/M3 components on synthetic twin
data; `scripts/run_twin_coverage.py`). Certified floor `1 - (alpha_1+alpha_2) - eps = 0.75`.
Health-constrained arm (eps=0.05): joint S_k coverage 0.988 [0.976, 0.994], RUL coverage 1.000,
quality 0.988, final severity 0.097, psi-budget binds 100% of cycles. Health-blind arm (eps->inf):
S_k coverage 0.000, RUL 0.013, final severity 0.700 (pump destroyed). The contrast is carried
entirely by reflux-pump life. Soft sensor: empirical conformal coverage 0.898 vs 0.90 target,
half-width 0.0071. Swept Lipschitz L1 ~ 0.025 (Fig 2) vs the conservative L1=L2=0.15 used in the
budget (over-bound; floor holds a fortiori). Degradation calibration: damage ~ Q^6 (bearing L10
fatigue x affinity radial load), base_rate = degradation_rate_for_rul(1000h).

**Where it lives.**
- Code: `src/ipis/integration/` — `psi.py` (similitude coordinate, departures, budget penalty),
  `plant.py` (FUG twin ShortcutColumnModel + degradation + synthesizer), `orchestrator.py`
  (synchronous causal loop), `health_rto.py` (psi-budget NLP), `coverage.py` (harness + Wilson
  intervals), `wiring.py` (M1 feature transform to the real physics contract), `lipschitz.py`
  (L1/L2 sweeps), `calibrate.py` (degradation-rate + synth-growth fittings). 77 integration tests.
- Demo: `scripts/run_twin_coverage.py` (importable; regenerates every number and figure).
- Manuscript: `paper4/` — achemso `[journal=iecred,manuscript=article]`, Theorem 1 + Corollary 1
  with proofs, 3 figures (Fig 1 loop schematic, Fig 2 L1 sweep, Fig 3 coverage), 3 tables, 19 refs,
  TOC graphic, CRediT, line numbers (lineno + amsmath patch), `cover_letter.md`,
  `suggested_reviewers.md`. Compiles to 24 pp, 0 errors/warnings. Build:
  `pdflatex main && bibtex main && pdflatex main && pdflatex main`.
- Theory spike: `docs/module4/formalization-spike.md` (frozen; numbering synced to Paper 1=M1,
  Paper 2=M2, Paper 3=M3).

**Phase 1 (submission prep) — DONE.** Line numbers added for IECR review; keywords present; cover
letter (house style, no dates) and reviewer-profile file written. Remaining is Bien's alone: final
co-author read, then the IECR upload (suggested-reviewer contact details + COI check; TOC graphic
already embedded).

**Open items carried forward** (`docs/module4/formalization-spike.md` section 8). O1 (causal timing)
resolved by construction. O2 (M1 Lipschitz L1 sweep) DONE (~0.025). O3 (re-pin twin tray efficiency
vs O'Connell at actual alpha(T), mu_L(T)) STILL OPEN — affects dynamic-twin fidelity, carries into
Module 5. O4 (joint M1/M2 failure-correlation model to tighten Bonferroni) FUTURE WORK — the
mid-term lever.

---

### >> RESUME HERE: Module 5 / Paper 5 — paper drafting (CACE; backbone complete, paper5/ skeleton landed)

**One-line goal.** Move IPIS off the quasi-static FUG twin onto a DYNAMIC, physically realistic loop
(real actuator and measurement dynamics + transport lags), and upgrade the per-cycle coverage
certificate (Module 4, Theorem 1) to a HORIZON coverage guarantee over a campaign of cycles.

**Why this is the right next module.** (1) It pre-empts the single most likely reviewer critique of
Module 4: a per-cycle, marginal guarantee demonstrated on a steady-state twin. (2) It is the
necessary bridge to plantwide — you cannot allocate a coverage budget across units until the
single-unit loop runs in real time. (3) It exercises the online-conformal / ACI machinery that is
ALREADY in the M1 serving stack, so the theory and the code meet.

**The theoretical headline shift.** From Module 4's per-cycle MARGINAL coverage of `S_k` (valid one
cycle at a time; a naive K-cycle union degrades linearly in K) to a LONG-RUN / HORIZON guarantee via
adaptive conformal inference (ACI; Gibbs & Candes 2021), which holds coverage online under arbitrary,
unspecified dependence — exactly the dependence feedback induces across cycles. The composed
certificate becomes a runtime monitor whose quantile self-corrects rather than a one-shot per-cycle
bound. This is the core new claim of Module 5 / Paper 5.

**The plant (option-scale BEFORE building; Bien ratifies).**
1. **(a) DWSIM-dynamic** — a dynamic distillation column in DWSIM with real tray holdups, valve/pump
   dynamics, and analyzer deadtime. Higher fidelity and the stronger story; DWSIM runs on Bien's
   Windows box and is OUT of Claude's sandbox scope (Claude builds the IPIS layer + harness; Bien
   runs the simulator and exports trajectories).
2. **(b) DCS/MPC cascade** — a control-layer simulation entirely in the sandbox: a base regulatory
   layer (PID or MPC) on a dynamic column ODE model, with first-order actuator lags on (R, D),
   measurement/analyzer deadtime on the quality channel, and the IPIS modules on top. Lower fidelity
   but fully reproducible end-to-end in-sandbox and faster to ship. Likely the pragmatic first cut;
   DWSIM-dynamic can follow as the high-fidelity confirmation.
   Decide (a) vs (b), or (b)-then-(a), at session start.

**What changes mechanically vs Module 4.**
- **Transport lags become first-class.** M1 already handles a documented label delay (ACI + Shardt
  bias-update); in the dynamic loop the analyzer deadtime and the label delay are explicit loop
  elements, and the RTO acts on delayed/filtered estimates rather than instantaneous truth.
- **Actuator dynamics.** `u_k = (R, D)` is no longer realized instantly; reflux and distillate have
  first-order (or higher) lags, so the similitude coordinate `psi(u)` evolves CONTINUOUSLY between
  decisions instead of stepping. The departure `dpsi` a cycle charges must be defined over the
  realized trajectory, not the commanded setpoint.
- **The certificate.** Per-cycle `S_k` becomes a horizon event over a sliding window; ACI maintains
  long-run coverage of `S_k` under feedback-induced dependence. The `psi`-budget remains the
  enforcement knob, now applied to the realized (lagged) `psi` path.

**Re-verify under dynamics (do NOT assume Module 4's resolutions transfer).**
- **O1 / causal timing under deadtime.** Module 4's `dsel = 0` holds because the synchronous
  orchestrator forms `u_k` strictly before the cycle-k residual. With continuous-time dynamics and
  analyzer deadtime, RE-EXAMINE that the decision is still formed before the measurement it is
  conditioned against; deadtime can re-open the co-selection window. Sharpest new analysis item.
- **ACI step-size / learning-rate** tuning for the horizon target (coverage vs adaptivity trade-off).
- **O3 tray-efficiency re-pin** (O'Connell at actual alpha(T), mu_L(T)) carries forward and matters
  more in a dynamic twin.

**What carries over (reuse, do NOT rebuild).** The 8 `src/ipis/integration/` modules, the real
M1/M2/M3 components, the two-arm coverage harness (`scripts/run_twin_coverage.py`), the similitude
coordinate and budget machinery, the Lipschitz sweep. Module 5 swaps the steady-state
ShortcutColumnModel for a dynamic plant and the per-cycle certificate for an ACI horizon certificate,
reusing everything else.

**Deliverable.** Module 5 = Paper 5 (dynamic / horizon realization). Target venue: Computers & Chemical Engineering (CACE); paper5/ skeleton landed, drafting in progress. The original option-scale
at draft time (candidates: Journal of Process Control again, Control Engineering Practice, IEEE TCST
for the control angle; or CACE/IECR for the process-systems angle).

**The roadmap beyond Module 5 (full version in README "Project lifecycle").**
- **MID — tighten Bonferroni (O4):** a joint M1/M2 failure-correlation model (copula on the two
  nonconformity scores / multivariate conformal / conformal risk control under dependence) to replace
  the union bound with a dependence-aware composition and recover the ~0.24 of slack between the
  empirical 0.988 and the 0.75 floor.
- **MID — plantwide / multi-unit similitude (highest-leverage bet):** the composition logic is
  already unit-agnostic; allocate ONE global coverage budget across units (modular risk allocation),
  which scales IPIS from one column to an integrated plant — a certificate for a PLANT.
- **LONG — generalization beyond binary-key distillation:** new dimensionless groups per unit type,
  turning the claimed universality from a scope note into a theorem.
- **LONG — active fault management:** on M1 drift or M2 alarm, reconfigure to a conservative fallback
  / maintenance trigger / re-calibration; the certificate becomes a runtime monitor (fault-tolerant
  control).
- **LONG — real-plant validation:** an operating LPG / petrochemical column with DCS data, the
  credibility capstone and the standing future-work lever for all four submitted papers.

**Approach reminders (unchanged).** Option-scale before build. Claude builds/validates in sandbox;
Bien runs all git/terminal on Windows cmd (one command per line, no continuation backslashes).
present_files -> Downloads -> `copy /Y` to repo -> git. `mkdir` before any new dir. VERIFY-BEFORE-
LOAD-BEARING (confirm file state via `raw.githubusercontent.com`, never trust commit messages).
Update this section 0.5 + prepend the changelog at every load-bearing decision.

---

### Module 2 feature-complete baseline (2A–2D, pre-SCC; unchanged)

**Both papers submitted (Modules 1 and 3, under review). Module 2 (Predictive Maintenance):
Phases 2A + 2B + 2C + 2D COMPLETE — physics + health index (2A), calibrated-UQ similarity RUL
(2B, sim-phase 0.179 PHM / 0.911 coverage), TEP cross-domain fault detection (2C, FAR 2.0% /
30-min mean delay / 96% detection on the 17 detectable faults), and serving/state-bus
integration (2D, PdMService -> OperationalState + FastAPI). Module 2 is feature-complete; next
action is the Module 2 paper draft.**

- **Paper 1 (Module 1, soft sensor)** — submitted to *Computers & Chemical Engineering*,
  **CACE-D-26-00944** (2026-06-12). Source: `paper/` (elsarticle, split sections). Under review.
- **Paper 2 (Module 3, RTO)** — desk-rejected at *Journal of Process Control* (JPROCONT-D-26-00565,
  significance) and then at *Computers & Chemical Engineering* (CACE-D-26-01040, novelty; EiC Mitsos,
  no reviewers). Both refusals were on the novelty/significance axis, exhausting the reframe lever.
  The paper was then ELEVATED with a finite-sample, distribution-free post-selection coverage
  guarantee (Theorems 1-2) and RETARGETED to **IEEE Transactions on Control Systems Technology**
  (free at <=12pp, guarantee-friendly community). New title: "Safe real-time optimization under
  unmeasured disturbances: a finite-sample, distribution-free constraint-satisfaction guarantee."
  **DESK-REJECTED at The Canadian Journal of Chemical Engineering as 1404930 (2026-09-28, no reasons given)**: the fourth venue after JPC, CACE and IEEE TCST, with zero reviewers across all attempts. Paused. Reframed as a comparative evaluation with risk-adjusted economics; no new method claimed. Source `paper2/cjce/`; submission record `paper2/cjce/CJCE_ReX_Submission_Sheet.md`; earlier versions frozen in `paper2/tcst/`.
- **2026-06-23 (cross-ref propagation)** — propagated **CACE-D-26-01040** + new title from `paper2/` into ADR-016, `paper4/references.bib`, `docs/module4/formalization-spike.md`, `src/ipis/integration/health_rto.py`, and the `docs/module3/paper/` working drafts; corrected the §2 vision pointer (Module 2 -> complete, Module 5 -> next). No code or results changed.
- **Module 2 — Predictive Maintenance (anomaly detection + RUL): COMPLETE.** SCC paper ACCEPTED
  in RESS (JRESS-D-26-04700R1, 2026-10-09); built as Modules 2A-2D.
  - **Scope locked.** `docs/module2/spec.md` (D1–D6) and **ADR-015** written. **D2 ratified
    by action** (datasets downloaded) → ADR-015 status **Accepted**. M2 = two sub-tasks the
    `state_bus` already contracts: health score ∈[0,1], flag OK/WARN/ALARM, RUL (hours).
  - **Dataset hierarchy (ADR-003 pattern):** FEMTO-PRONOSTIA **primary** (health + RUL);
    CWRU **secondary** (clean seeded-fault diagnosis — validates the physics layer);
    TEP IDV **cross-domain anomaly stress** (Phase 2C, no RUL). Chose bearing-vibration
    primary over TEP/C-MAPSS to (a) cover both sub-tasks in one set, (b) pre-align with the
    v2 bearing-vibration hardware, (c) keep the physics-anchored signature (BPFO/BPFI/BSF/FTF
    kinematics = M2's VLE analogue).
  - **Data on disk (Bien, 2026-06-16):** FEMTO at `data/raw/femto/` (validated in-sandbox:
    Learning_set 6 / Test_set 11 / Full_Test_Set 11 bearings; acc_*.csv = 2560x6 @25.6 kHz;
    20 g EOL) and CWRU at `data/raw/cwru/` (12k Drive End + Normal baseline, 40 .mat). Both
    gitignored; acquisition READMEs tracked. CWRU usable-file manifest to be pinned vs
    Smith & Randall at 2A (some CWRU files are corrupt — do not trust file numbers blind).
  - **Sources acquired (all in project library; register Tier-1 in source-map at first use):**
    Randall & Antoni 2011 (tutorial — pins fault-freq kinematics + envelope pipeline),
    Nectoux 2012 (FEMTO), Smith & Randall 2015 (CWRU benchmark + usability), Lei 2018 +
    Si 2011 (RUL methodology), Wang (hybrid RUL), ISO 15243/13374/13381-1/20816-3.
  - **SKF 6205 geometry provenance (decided):** SKF public datasheet gives boundary dims
    (25x52x15 mm, confirmed) + load ratings only — it does **not** publish ball count /
    ball dia / pitch dia. Fault-frequency internals (N=9, d, D, phi~0deg) come from CWRU's
    published bearing data + Smith & Randall, and are **verified by reproducing CWRU's
    published defect-frequency multipliers** from the geometry (self-consistency check at 2A).
    SKF datasheet still pulled as a supporting/identity source.
  - **Phase tracker:** 2A COMPLETE. 2B RUL CLOSED — method = similarity-PHASE + robust FPT +
    calibrated one-sided conformal lower bound; 72 M2 tests. CANONICAL (16 run-to-failure bearings,
    LOBO): sim-phase mean PHM 0.179, pooled coverage 0.911 (>= 0.90 target); sim-abs 0.096,
    regression 0.101. PHM at the data/method ceiling (expansion 6->16 bearings: 0.172->0.179);
    coverage is the deliverable. >> NEXT: 2C TEP cross-domain anomaly . 2D serving.
  - **2A progress log:** (1) physics layer (gate 0.012% vs S&R T2). (2) CWRU loader (real
    schema `X{n}_DE/_FE/_BA_time` + `X{n}RPM`, suffix-matched, fs explicit). (3) Vibration
    features: time-domain + squared-envelope + fault-band ratios + combined `feature_vector`
    (13 features). (4) **Real-data validation on 3 fault types** — IR(105)/OR(130)/Ball(222):
    physics predicts the envelope peak to 0.1-0.3% (slip-level). Energy-ratio diagnosis correct
    on all 3; naive peak-picking fails only on Ball (lands on BPFI) — documented CWRU difficulty
    (S&R), which justifies the ratio features in the HI. (5) Health index
    (`health/health_index.py`): Hotelling T2 over the combined vector, chi2 control limits
    (95/99 -> WARN/ALARM), health_score in [0,1] anchored so healthy->1.0, mapped to `state_bus`
    equipment_health/health_flags; raw T2 is the 2B RUL feature. Healthy->OK / fault->ALARM
    integration passes. (6) CWRU manifest pinned to S&R Tables 3 & 6 -> 32 usable DE files
    (dropped 118/119/120/200/224/225/236/237; 0.028 in. NTN 3001-3004 excluded by geometry).
    (7) **FEMTO loader** (`data/femto_loader.py`): acc_*.csv snapshots (2560x6 @25.6kHz, 10s
    cadence), per-bearing run, condition map (1/2/3 -> rpm/load), RUL ground truth (time-to-
    failure from snapshot index). (8) **FEMTO HI trend** (`scripts/build_femto_hi_trend.py`):
    fits the T2 HI on early life, rolls forward -> rising T2 / falling health + flags + RUL CSV
    (the (HI, RUL) table for 2B). Persistence-debounced onset + small-baseline guard. FEMTO HI is
    TIME-DOMAIN only (no verified FEMTO defect frequencies -> fault-band ratios omitted, honest).
  - **Deferred 2A enhancement:** kurtogram / spectral-kurtosis band selection (the fixed
    2-5 kHz band gives correct diagnosis but soft energy-ratio separation; sharpening only).
    FEMTO covariance shrinkage (Ledoit-Wolf) if a short-run bearing (n_snapshots not >> features)
    is ever used; real FEMTO bearings have ample snapshots so the sample covariance suffices.
  - **Tooling:** test-suite warnings silenced via `pyproject` `filterwarnings` —
    sklearn `ConvergenceWarning` (M3 GP bounds are intentional MAP regularization, not a
    fit failure; not widened, to protect crossover reproducibility) and the MLflow
    file-store `FutureWarning` (the loader test deliberately exercises the file store).
  - **2B progress log (RUL engine):** `rul/degradation.py` — `degradation_index` =
    cummax(EMA(T2)) (Option E: smoothed + monotone + causal, no EOL normalization -> no leakage);
    `first_prediction_time` = onset where smoothed T2 stays > WARN limit (persist=3); RUL predicted
    only for t>=FPT. `rul/rul_model.py` — `rul_feature_matrix` = [log1p(DI), causal slope];
    `RULModel` (sklearn regressor, default LinearRegression) + one-sided LOWER conformal bound
    (reuses M1 `conformal_quantile`: L = pred - q, P(RUL>=L)>=1-alpha); `phm2012_score` (verified
    asymmetric: 0 err->1.0, 5% late->0.5, 20% early->0.5, late ~4x harsher). `scripts/run_femto_rul.py`
    — LOBO over femto_hi_*.csv, PHM(full) + PHM(horizon, RUL>=10% max) + pooled coverage.
    13 unit tests incl. PHM anchors and a marginal-coverage test (pooled exchangeable split ->
    coverage>=1-alpha, model-agnostic). Synthetic LOBO: mean horizon PHM ~0.36, pooled cover ~0.74.
  - **2B honest findings (carry):** (a) PHM-2012 is brutal as RUL->0 (1-snapshot abs error =
    huge % error); always report the horizon score, matching the challenge truncation-point
    protocol. (b) The one-sided lower bound may sit ABOVE the point prediction when the regressor
    is biased low — its guarantee is COVERAGE, not position vs the point estimate. (c) Split
    conformal gives only MARGINAL coverage under exchangeability; LOBO breaks it, so per-bearing
    coverage varies and pooled coverage (<0.90 on the weak baseline) is the fair estimate ->
    future: Mondrian/adaptive conformal per degradation level. (d) The global linear DI->RUL model
    is a transparent baseline; the map is bearing-specific (rate/length), so accuracy is limited
    -> RUL-model iteration is the next lever (per-bearing degradation-model extrapolation to the
    failure threshold, or similarity-based RUL).
  - **2B real-FEMTO finding + A->B pivot (carry):** Global regression FAILED on real FEMTO
    (mean horizon PHM 0.054, pooled cover 0.61). Root cause is QUANTIFIED: the degradation
    index at failure (End T2) spans 66 -> 1,069,298 = ~16,000x across bearings, so a global
    f(log1p(DI))->RUL is structurally impossible (Bearing3_1 at RUL=0 has the same DI as others
    early in life). Option A (extrapolate amplitude to the physical 20 g threshold) was then
    REFUTED by probe_femto_eol.py: EOL peak |accel| = 7-48 g (RMS 1-8 g), no fixed threshold
    exists in this data. Pivoted to Option B (trajectory similarity, Wang 2008) -- needs no
    threshold. Bearing3_1 EXCLUDED (life peak 41 g, EOL peak 7 g: degrades mid-life then quiets;
    non-monotone -> poisons RUL; flagged atypical-failure).
  - **2B similarity engine (`rul/similarity.py`):** shape-normalized (mean-centered, in
    log1p(DI) space -> the 16,000x multiplicative scale becomes an additive offset, removed)
    sliding-window matching against a library of run-to-failure arcs; vectorized via
    sliding_window_view. Two read-off modes: `phase` (rate-invariant time-scaling, RUL =
    elapsed*(1-phi)/phi from the test's own clock -- fixes the long-bearing crater) and
    `absolute` (library RUL at the matched phase). `scripts/run_femto_rul.py` rewritten to
    a 3-method LOBO comparison (sim-phase, sim-abs, regression) with CROSS-conformal lower
    bounds at truncation-point fractions. 8 similarity tests incl. scale-invariance across a
    100,000x spread. Also FIXED: `phm2012_score` np.where overflow (now mask-based branches).
  - **2B real-FEMTO 3-method result (6 bearings, 3_1 excluded):** sim-PHASE WON --
    mean horizon PHM 0.174 @ pooled cover 0.917 (>= target); sim-abs 0.086 @ 0.931;
    regression 0.090 @ 0.986 (over-covers because point preds are garbage -> huge
    conformal back-off -> vacuous bound; NOT calibration). DECISION: phase is the
    default read-off; absolute kept as the ablation showing rate-invariance is needed.
  - **2B FPT diagnostic (probe_femto_fpt.py) -> robust FPT BUILT:** the early-FPT bug
    is run-in START TRANSIENTS, not in-window degradation: Bearing1_2 = run-in amplitude
    spike (RMS 0.54->0.34 over ~20 snaps); Bearing2_2 = run-in SHAPE transient (RMS flat
    but higher-moment features off at snap0). Also a small (30-sample) baseline is
    catastrophic (under-determined cov, T2 explodes). FIX (`degradation.robust_baseline_window`
    + `robust_first_prediction_time`): baseline = the quietest adequately-sized (>=100)
    early window (min standardized variance -> auto-skips run-in AND onset); FPT detected
    only AFTER that window so the run-in head can't trip it. `build_femto_hi_trend.py` now
    uses it by default and writes an `fpt` column; `run_femto_rul.py` reads it. Validated
    on synthetic-with-run-in: FPTs land near true onset, not 0. (--healthy-frac forces the
    legacy first-fraction baseline for comparison.)
  - **Novelty unchanged (PM-confirmed):** neither base RUL method was ever the contribution
    (both are textbook); the differentiator is the CALIBRATED conformal lower bound with
    validated coverage + IPIS integration + the 2A physics-informed HI. The A->B pivot and the
    negative result are honest engineering-judgment evidence, not a novelty loss. Position the
    paper on UQ + integration + rigor, never point accuracy (FEMTO PHM ceiling ~0.3-0.5).
  - **2B library-expansion result + LOCK (decision made):** expanded the library from 6 to the
    full run-to-failure set; sim-phase mean PHM 0.172 (6) -> 0.164 (15 valid) -- FLAT. More data
    did not help -> the ~0.16 floor is the matching/data CEILING, not library coverage. Decision
    (pre-agreed tree): LOCK 2B on similarity-PHASE (decisively beats sim-abs 0.09 and regression
    0.08-0.11; both collapse to 0.000 on many bearings). Pooled coverage ~0.90 holds across the
    16-bearing set -- the calibrated lower bound is the deliverable, point accuracy is not (FEMTO
    PHM ceiling ~0.3-0.5 needs per-condition ensembles + test-set tuning, out of scope).
  - **2B bug fixes (this drop):** (1) FEMTO loader now reads SEMICOLON-delimited files
    (Bearing1_4 is `;`-delimited -> was crashing and being dropped; recovered). (2) `build_all_
    femto_trends.py` restricted to RUN-TO-FAILURE sets {Learning_set, Full_Test_Set}; Test_set is
    EXCLUDED -- its bearings are truncated (challenge withholds failure time, so last-snapshot !=
    failure => invalid RUL) AND share names with Full_Test_Set (CSV-by-name collision overwrote
    correct trends, polluting an eval to 0.147). Canonical usable set = Learning(6) + Full_Test(11)
    - Bearing3_1 (non-monotone) = 16 run-to-failure bearings.
  - **2B CLOSED (canonical run recorded):** corrected build_all (17 run-to-failure folders, 11
    truncated Test_set skipped, Bearing1_4 recovered via the semicolon fix) -> 16 usable bearings
    (3_1 excluded). LOBO: sim-phase 0.179 PHM / 0.911 coverage; sim-abs 0.096; regression 0.101.
    sim-phase wins ~1.8x and is the only method that doesn't collapse to 0.000 on multiple
    bearings. This is the locked 2B result; M2 paper will report it as calibrated-UQ RUL, not a
    point-accuracy SOTA claim.
  - **Phase 2C DONE (TEP cross-domain fault detection):** the 2A health index (Hotelling T2 +
    chi2 limits, fit on a fault-free baseline) applied UNCHANGED to Tennessee Eastman IDV faults.
    Result (33 continuous+manipulated vars XMEAS 1-22 + XMV 1-11, fault-free d00 baseline, 99%
    chi2 alarm, 3-sample persistence): FAR 2.0%; detectable 17 faults (excl. IDV-3/9/15) mean
    detection delay 30 min @ 96% mean detection rate; IDV-3/9/15 ~0% (correct -- the canonical
    near-undetectable faults). IDV-4 (control-compensated cooling step) caught at delay 0, which
    validates including the manipulated variables (XMV). Positioned as cross-domain TRANSFER of
    the IPIS detector, NOT a TEP-FDD SOTA claim (plain T2 is the classical FDD baseline that
    DPCA/ICA/deep methods beat). New code: detection scoring factored into
    `src/ipis/module2_pdm/health/fdd.py` (`first_sustained` / `score_run` / `false_alarm_rate`;
    10 tests); `scripts/run_tep_fdd.py` (scorecard harness); `scripts/generate_tep_faults.py`
    (fault-data generator). M2 suite now 82 tests.
    >> CORRECTION (verify-before-load-bearing): the TEP simulator is NOT in the repo. The
    Russell/Braatz FORTRAN (`temain_mod.f`, `teprob.f`) is cloned EXTERNALLY from
    github.com/camaramm/tennessee-eastman-profBraatz and needs gfortran; this version exposes
    IDV(1..20) only (no IDV-21). `generate_tep_modes.py` produces operating MODES (IDVs used as
    excitation), not clean per-IDV faults -- hence the new `generate_tep_faults.py`, which injects
    one IDV at 8 h (sample 160) per 960-sample run and writes one 54-col CSV (time, XMEAS_1..41,
    XMV_1..12). The d00-d20 CSVs are gitignored data in `data/raw/tep/fdd/`, generated in-sandbox
    (Path A) and shipped to Bien to drop in.
  - **Phase 2D DONE (serving + state-bus integration):** `src/ipis/module2_pdm/serving/` —
    `PdMService` (framework-agnostic, mirrors M1's service split) composes the 2A health index
    and the 2B similarity RUL into the three OperationalState M2 fields per equipment_id:
    `equipment_health` <- health_score, `health_flags` <- OK/WARN/ALARM, `remaining_useful_life`
    <- 2B calibrated lower bound in HOURS, emitted ONLY after the degradation onset (FPT) per the
    contract's "when available". Stateful: accumulates per-equipment T2 history, derives the causal
    DI = cummax(EMA(T2)), detects FPT, then reads RUL off the similarity library + applies the
    conformal back-off. Files: `serving/service.py`, `serving/api.py` (`create_app` FastAPI factory:
    GET /health, POST /assess, GET /state; ValueError->422), `serving/loader.py` (`PdMArtifact`
    JSON save/load + pickle state snapshot, mirroring M1). Tests: `test_pdm_service.py` (9, incl.
    a synthetic healthy->degrading INTEGRATION test asserting health falls, flag OK->WARN->ALARM,
    RUL FPT-gated + bounded by longest reference life + trending down) and `test_pdm_api.py` (4,
    TestClient). M2 suite now 95 tests. RUL carries the 2B caveat: a calibrated lower bound under
    the library-similarity assumption, not an unconditional point estimate. No new deps
    (fastapi/pydantic already in the M1 serving stack).
  - **Active next — Module 2 paper draft (Paper 1 house standard).** Module 2 is feature-complete
    across 2A (physics-informed HI) + 2B (calibrated-UQ RUL) + 2C (cross-domain breadth) + 2D
    (IPIS integration). All four novelty-relevant results are locked; the integration pillar is now
    demonstrated, not aspirational.

**When reviews arrive (either paper):** build the point-by-point response letter + a
tracked-changes revision.

**House paper standard (any future paper mirrors `paper/` and `paper2/`):** one top-level
folder; `main.tex` `\input`s `01–07` + `abstract.tex`; `\usepackage{lineno}` + `\linenumbers`;
`\graphicspath` to the module's `docs/.../figures/`; `\bibliographystyle{elsarticle-num-names}`;
end-matter sections (Data and code availability, CRediT, competing interest, generative-AI
disclosure); plus `highlights.md`, `cover_letter.md`, `.gitignore`, `references.bib`. Elsevier
portals reject `.md` — convert `highlights.md` and `cover_letter.md` to `.docx` for upload.

The detailed Module 1 (§5–§9) and Module 3 (§10) records below are HISTORY, preserved for
reference. Start here, not there.

---

## 1. Working agreement (how we operate)

**Coworker mode.** Division of labor is fixed:
- **Bien** runs *all* terminal commands and *all* git operations, on **Windows
  `cmd`** (not PowerShell/bash — give `cmd`-syntax, one command per line, no `\`
  line-continuations). Conda env is **`ipis`**, Python **3.11+**.
- **Claude** builds and tests code in its own Linux sandbox, then hands off
  finished files for Bien to place (usually via `%USERPROFILE%\Downloads\`) and
  commit. Claude never assumes it can run the repo's tests directly against
  Bien's machine; it validates in-sandbox against a faithful local copy.
- Repo root in Bien's terminal: `C:\Users\yubyu\Projects\IPIS`.

**Commit + push every task (standing rule, 2026-06-16).** Every task ends with a
commit **and a `git push`** to `github.com/beebzy-droid/IPIS`. Claude then verifies
the pushed state from the remote (raw URL / tarball) to confirm Bien is on track and
nothing was missed. Nothing sits uncommitted except the deliberately-excluded
canonical-TEP WIP.

**No AI trailers in commit messages (standing rule, 2026-10-09).** Commit messages carry no
`Co-Authored-By:` or `Claude-Session:` lines and no "Generated with" footer; Bien asked for them
to be removed. The commit message files Claude ships follow this rule.

**Document every task + update HANDOFF (standing rule, 2026-06-16).** Every task
updates its doc trail (spec / results / lessons-learned / ADR as appropriate) **and**
`docs/HANDOFF.md` §0.5 in the same commit, so the resume-point is always current.

**File hand-off convention (standing rule, 2026-06-16).** Claude never makes Bien
hand-place files. Two mechanisms:
- *Claude-generated deliverables (code/docs):* shipped as individual artifacts with
  **distinct download-safe names** — no two `README.md` in one batch (prefix them,
  e.g. `femto_README.md`); `.gitignore` ships as `gitignore.txt` — plus a **single
  paste-able `cmd` block** that `mkdir`s targets, `copy /Y`s each Downloads file to
  its repo path, then `git add` / `commit` / `push`. One paste, no dragging.
- *Large external datasets Bien downloads:* `scripts/place_dataset.cmd` copies a
  folder from `%USERPROFILE%\Downloads\` into `data\raw\<target>\` (too big to ship
  as a deliverable).

**Verify-before-load-bearing.** No equation, coefficient, threshold, or algorithm
enters the repo until it's checked against a primary source *at the moment of
use*. Synthesized summaries are hypotheses, not truth. This has already caught
real errors. Project library is indexed in `docs/sources/source-map.md`; new
sources get registered there (Tier-1) when first used.

**Numbers-first.** Lead with quantified results (R², SE, latency, compute, %).
Every recommendation ties to a measurable outcome. Bounded estimates beat vague
claims. Honest about uncertainty and failure modes — the lessons-learned doc is a
feature, not an afterthought.

**Option-scale deliberation.** Before an engineering choice (detector, model
form, etc.), walk the full option space against primaries, recommend, get
ratification, *then* build. This pattern produced every 1B decision.

**Quality gates (run before every commit):**
```cmd
black src tests scripts
ruff check src tests scripts
pytest tests/unit --no-cov -q
```
Ruff config: line-length 100, select E/W/F/I/B/C4/UP/N/SIM, ignore E501/N803/N806;
tests ignore S101/SIM300. Black default. Scripts that need the (gitignored)
benchmark data are **not** CI-tested; library code + unit tests **are**.

---

## 2. Project vision

**IPIS — Integrated Process Intelligence System.** A hybrid, digital-twin-backed
framework with five modules on a first-principles physics layer:

1. **Module 1 — Soft Sensor** — real-time prediction of hard-to-measure quality
   variables. **(✅ complete; N1 desk-rejected at JPC on 2026-11-26, JPROCONT-D-26-01273; its
   predecessor was rejected after review there; next venue: `docs/module1/VENUE_STRATEGY_N1.md`,
   Section 6)**
2. **Module 2 — Predictive Maintenance** — anomaly detection + RUL. **(✅ complete; paper ACCEPTED, RESS, 2026-10-09)**
3. **Module 3 — RTO** — constrained setpoint recommendations. **(✅ complete; paper paused after four desk rejections)**
4. **Module 4 — Composed certificate** — the integrated SCC coverage guarantee. **(✅ complete; paper under review at CACE, CACE-D-26-01079)**
5. **Module 5 — Dynamic / horizon realization** — closed-loop ACI horizon coverage. **(▶ NEXT — experimental backbone complete, paper next)**

Digital twin layer = **DWSIM + GEKKO + CoolProp**. Operational bus = MQTT +
InfluxDB. Front = Streamlit + FastAPI.

**Three gaps it claims to close** (one per failure mode in industrial AI):
- Cross-process generalization (models don't transfer across plant topologies).
- Grade-transition robustness (models degrade during operating-regime shifts).
- POC-to-production gap (87% of industrial AI projects fail at deployment).

**Tech stack:** PyTorch, scikit-learn, XGBoost, **River** (online), **MAPIE**
(conformal); DWSIM/CoolProp/GEKKO; OPC-UA (asyncua)/MQTT/InfluxDB/FastAPI/
Streamlit; MLflow/Hydra/Docker/GitHub Actions/pytest. Owner: **Bien Busico**.

---

## 3. Dataset hierarchy (ADR-003)

| Role | Dataset | Question |
|---|---|---|
| Primary (development) | **Debutanizer Column** (Fortuna et al.) | Does the hybrid beat baselines? |
| Secondary (transfer) | **Tennessee Eastman (TEP)** | Does it transfer across topologies? (21 disturbance modes) |
| Supplementary (stress) | **SECOM** (semiconductor, 590 feat) | Does it survive a different industry? |

Debutanizer specifics: 7 inputs (u1 top temp, u2 top pressure, u3 reflux, u4
downstream flow, u5 6th-tray temp, u6/u7 bottom temps), y = C4 in bottoms; 2,394
samples; analyzer = gas chromatograph.

---

## 4. Decision log (ADRs)

| ADR | Title | Status |
|---|---|---|
| 001 | Path B PINN (residual hybrid, not pure PINN) | **Superseded by ADR-007** |
| 002 | OPC-UA/MQTT infrastructure at Level 1 scope | Accepted |
| 003 | Three-dataset hierarchy (distinct validation roles) | Accepted |
| 004 | Analytical-first physics baseline | Accepted (supersedes DWSIM-first sequencing) |
| 005 | MATLAB/Simulink scope | Accepted |
| 006 | GPR belongs to Module 3 (surrogate), not Module 1 | Accepted |
| 007 | Dynamic physics-anchored soft sensor (Phase 1A) | Accepted; supersedes 001 |
| 008 | Phase 1B drift detection + Shardt bias-update | Accepted |

Note: ADRs 001–006 use bare numbering, 007/008 use `ADR-NNN-` prefix. All live in
`docs/architecture/decisions/`. Cosmetic renaming to one scheme is a deferred
cleanup task.

---

## 5. Module 1 roadmap (phases)

| Phase | Scope | Status | Target |
|---|---|---|---|
| **1A** | Hybrid model on Debutanizer | **✅ Complete** (ADR-007) | Wks 1–4 |
| **1B** | Drift detection + adaptive correction | **✅ Complete** (ADR-008) | Wks 5–7 |
| **1C** | Cross-process transfer (Debutanizer → TEP) | **✅ Complete** (ADR-009) | Wks 8–12 |
| 1D | Production deployment stack | **✅ Complete** (ADR-010/011) | Wks 13–16 |
| 1E | SECOM stress test | **✅ Complete** (ADR-012) | Wks 17–18 |
| 1F | Writing & submission | **✅ Complete** (CACE-D-26-00944) | Wks 19–20 |

1C target (publishable contribution): fine-tune the Debutanizer model on TEP with
**<30% of the data a full retrain needs**. 1D includes the conformal/MAPIE work
and FastAPI (<200ms) + Streamlit dashboard + Docker/CI. 1E applies the framework
as-is to SECOM and documents where it breaks.

---

## 6. Completed work — detailed state

### Phase 1A — physics-anchored soft sensor (ADR-007)
- **Journey:** static single-tray bubble-point physics at lag 0 → R²=**0.018**
  (physics math verified vs Perry's + Smith, 0% clipping; failure was applying it
  *statically*). Signal diagnosis: C4 driven by **u5 at a stable ~15-sample
  transport lag** (lag-15 r²≈0.51 in every split). Naive 126-feature lagged PLS
  overfit to regime: train 0.77 / val 0.75 / **test 0.04** (covariate shift, not
  classic overfit, not leakage). **Blocked forward-chaining CV + 1-SE parsimony**
  recovered held-out test **R²=0.52** (k=1, 13× the naive selection) and exposed
  negative CV folds (SE > |mean|) = cross-regime calibration drift.
- **As-built model** carried into 1B: physics-anchored linear, held-out test
  **R²=0.476**, blocked-CV **+0.145 ± 0.419**, worst fold **−1.49**.
- **Key lesson:** a temporally-adjacent validation split cannot certify
  cross-regime generalization. Blocked CV is the honest instrument.

### Phase 1B — drift detection + Shardt bias-update (ADR-008)
- **Detection** (`evaluation/drift.py`): **ADWIN** primary (δ=0.002, scale-free,
  0 false alarms over 2e5 in-control), **Page-Hinkley** + in-house **CUSUM**
  comparators (CUSUM ARL₀-validated: k=0.5σ,h=4σ → 169.5 vs textbook 168). ADWIN
  is **supervisory** (regime flag), *not* the trigger — latency ~260 too slow.
  PH/CUSUM over-fire on the heteroscedastic residual when scaled to a single σ.
- **Correction** (`evaluation/bias_update.py`): **Shardt (2016) open-loop
  bias-update** — feedforward EWMA on the delayed residual,
  `b_t = (1−λ)b_{t−1} + λ(y_{t−θ} − ŷ_{t−θ})`, `corrected = ŷ_t + b_t`. λ=1 =
  most-recent-residual (Shardt open-loop Case I). Feedforward → unconditionally
  stable. Closed-loop integrator (Shardt Eq.6/10) **deferred to M3**.
- **θ = 4** (label/analyzer delay) — Fortuna GC delay (their NARMA uses 4 output
  lags). **Distinct from the ~15 transport lag in the features.** λ CV-selected.

**Headline result (θ=4, λ=0.1):**

| metric | static | bias-update | JITL always (h=2) | JITL gated |
|---|---|---|---|---|
| CV mean R² | +0.145 | **+0.648** | +0.405 | +0.146 |
| CV SE | 0.419 | **0.046** | 0.215 | 0.419 |
| worst fold | −1.49 | **+0.487** | −0.392 | −1.49 |
| held-out test | +0.476 | **+0.857** | +0.519 | +0.506 |
| local fits (compute) | 0 | **0** | 1,620 | 37 |

- Bias-update **dominates** the literature-standard JITL (Cheng & Chiu 2004,
  `evaluation/jitl.py`, locally-weighted linear) on every axis at zero local
  fits. The drift is a per-regime *offset* on a *stable* relationship; the
  bias-update targets exactly that.
- Oracle (best constant per-fold offset) = +0.540 CV; the causal update **exceeds**
  it (tracks within-fold drift).
- θ-bracket: θ=2 → 0.707±0.044; θ=4 → 0.648±0.046; θ=8 → 0.599±0.060 (monotonic,
  all positive, SE 7–9× tighter).

### Negative / honest results (on record)
- **θ not identifiable from data** (`scripts/infer_label_delay.py`, cross-corr
  method 3): u5 anchor=15 (gate passed) but bottom-temp lag=17 > 15 → implied
  transport −2 (impossible) → premise falsified. θ=4 kept as sourced convention.
- **JITL is dimension-fragile**: R²≈−8 on the raw 112-feature lagged set (curse of
  dimensionality); works only on low-dim physics-anchored features.
- **Detector-gated adaptation too slow**: ADWIN-gated JITL ≈ static — proves
  adaptation here must be *continuous*, not drift-triggered.

---

## 7. The ledger — parked / deferred / owed

- **PARKED 2026-06-13 (paper enhancement):** real PR per-stage composition
  profile via `pp.CurrentMaterialStream = <scratch stream>` then PT/bubble
  flash per stage — DWSIM's Stage API won't expose it directly. Only needed if
  a stage-composition figure is wanted for the paper; the RTO needs product xB
  only. Not required for any 3A gate.
- **PULLED FORWARD 2026-06-13:** the DWSIM.Automation (pythonnet) script is no
  longer optional — it is the twin-execution engine for G1c/G2/G3 (the MCP
  can't load cases). G1c/G2 LOAD the GUI-built `.dwxmz`; the fuller
  BUILD-FROM-SCRATCH automation (full publication reproducibility, no binary
  dependency) remains parked for the G4 freeze. Authored by Claude Code in-situ
  (live-assembly introspection) — a deliberate exception to "sandbox builds".

- **PARKED — Wang DTDE (dynamic time-delay re-estimation, SD-DU + WRVM).** Best
  lag is stable (14–15) across all splits, so delay re-estimation solves a problem
  we don't have. Revisit only if a future process shows unstable delay.
- **PARKED (2026-06-12) — canonical-TEP WIP** on branch `wip/canonical-tep`
  (`convert_canonical_tep.py`, `tep_canonical_loader.py`, modified
  `tep_baseline.py`/`tep_loader.py`/`test_tep.py`). Its scientific product — canonical
  modes are textbook-clean but under-excited (within-mode R² ≈ 0.04) — is already
  harvested into paper §4.2. Dataset dir gitignored (large; re-download documented in
  the branch README stub). Revisit if a reviewer asks for canonical-mode results.
- **DEFERRED to M3 — closed-loop integrator bias term** (Shardt Eq.6/10, Σaⱼ=0,
  exact tracking). Needed only if the soft sensor drives control.
- **CONFORMAL — DISCHARGED (1D.1 + 1D.1b).** From-primary ACI/EnbPI/split (ADR-010),
  validated on the real TEP regimes (`scripts/conformal_eval.py`): corrected+ACI
  0.90 ± 0.003 across modes & θ, vs raw static split 0.847–0.957. From primaries,
  not MAPIE (optional cross-check). No remaining conformal debt.
- **LOAD-BEARING ASSUMPTION — θ=4.** Benchmark convention; the true plant delay
  was "great and unknown." Re-pin on any real column. Sensitivity bracket is the
  defense.
- **DEFERRED cleanup — ADR numbering** (bare 00N vs ADR-NNN prefix). Cosmetic.

---

## 8. Repo structure (where things live)

```
src/ipis/module1_soft_sensor/
  evaluation/
    blocked_cv.py      # blocked_cv_r2, mean_se, Estimator/FeatureBuilder types
    drift.py           # ADWIN/PH/CUSUM detectors, scan, blocked_cv_residuals,
                       #   FoldResiduals  (NOTE: blocked_cv_residuals lives HERE,
                       #   pinned to blocked_cv_r2 by an equivalence test)
    bias_update.py     # Shardt open-loop EWMA bias-update, corrected_fold_r2, oracle
    jitl.py            # locally-weighted linear (Cheng-Chiu), gating, JITLFoldResult
  features/
    lagged.py          # make_lagged_features, DEFAULT_INPUT_COLS/TARGET_COL
    physics_features.py# make_physics_anchored_features (u5 lag, bubble-pt, stripping)
  physics_bridge/      # dippr101, bubble_point_inversion, bridge
  data/                # loaders (DebutanizerLoader), preprocessing (time_ordered_split, DataSplit)
scripts/               # detect_drift, bias_update_eval, infer_label_delay, jitl_vs_bias_eval
tests/unit/            # test_drift, test_bias_update, test_jitl  (~140 tests total)
docs/
  HANDOFF.md           # THIS FILE
  module1/             # spec, results, lessons-learned
  architecture/        # system-overview, decisions/ (ADRs)
  sources/source-map.md
```

Splits: `time_ordered_split` → train 1675 / val 359 / test 360 (0.70/0.15/0.15).
Pool (train+val) = 2034 used for blocked CV; test = held-out final regime.

---

## 9. Sources registered (Tier-1) and the discipline

`docs/sources/source-map.md` is the index. Tier-0 = Perry's (9th authoritative
for citations, 8th/7th cross-check; **edition-internal fixtures** rule — a
fixture's input and expected value must come from the same edition). Tier-1
sources used so far:
- **Shardt & Yang 2016** — bias-update form, open-loop Case I, integrator (M3).
- **Bifet & Gavaldà 2007** — ADWIN.
- **Page 1954** — CUSUM / Page-Hinkley.
- **Montgomery (SPC)** — CUSUM ARL₀ validation.
- **Fortuna et al. 2005/2007** — Debutanizer benchmark, θ=4 source.
- **Cheng & Chiu 2004** — JITL baseline.

**1C reference backbone (model migration), in the project library:** Lu & Gao
2008 (process similarity), Lu 2008 (inclusive similarity), Lu et al. 2009
(similarity + migration), Yan et al. 2011 (Bayesian migration of GPR), Luo et al.
2015 (Bayesian improved migration), Kajero et al. (meta-modelling review:
scale-bias correction, functional SBC, Bayesian migration). Guo/Zhao/Huang 2014
and Wang et al. 2021 (DTDE-WRVM) were the 1B soft-sensor-delay backbone.

---

## 10. Module 3 history (RTO → Paper 2, JPROCONT-D-26-00565) — COMPLETE  (live resume is §0.5)

**Status (2026-06-13):** The two 3A blocking asks are ANSWERED (DWSIM installed
and launches; economics = literature defaults now, plant figures slot in later).
**3A skeleton COMMITTED**: `src/ipis/module3_rto/{economics,column_model,rto_nlp}.py`
+ `scripts/validate_twin.py` + 24 tests (suite green at 263) +
`docs/module3/twin-spec-3a.md` (decisions T1-T6). Build is now GATED per
`docs/module3/dwsim-walkthrough-3a.md` (G0 done -> G1 master case -> G2 16-run
grid -> G3 validation -> G4 closeout/ADR-013); **HANDOFF is updated at every
gate — a gate is not passed until its line is committed here.**

**Economics anchor (owner-ratified, cited):** C4 overhead 0.750 USD/gal
(EIA/FRED MB propane 2025, conservative n-C4 floor) = 0.3395 USD/kg; bottoms
gasoline 2.10 USD/gal (EIA USGC spot complex 2025; FLAGGED estimate, objective
rides the 1.35 USD/gal spread) = 0.8364 USD/kg; steam 6.28 USD/GJ (EIA NGM
5.50 USD/Mcf industrial / 0.80 boiler eff). Densities/latent heats
CoolProp-verified (nC4 2.209 kg/gal, nC6 2.511 kg/gal, dHvap nC6@110C
25.93 kJ/mol — boilup is hexane-rich; nC4 near-critical at 152 C).

**STRUCTURAL FINDING (ratify-by-commit):** the scoping's literal objective
("C4 recovery value - energy") makes the RTO DEGENERATE — spec constraint
inactive, back-off costless. The committed objective is the TWO-STREAM form:
overhead at C4 price, bottoms at gasoline price, by mass. The gasoline>C4
spread creates the upgrade incentive (+28.9 USD/kmol C4 retained in bottoms,
-42.8 USD/kmol C6 lost overhead) that pins the optimum ON the 0.02 spec —
verified: constraint active at every back-off, gradient ~ -1.9 USD/h per
0.001 back-off (~16.5k USD/yr per 0.001). This is the structure 3B requires.

**Twin decisions locked (twin-spec-3a.md):** binary nC4/nC6 (T1, = M1 physics
proxy); Peng-Robinson (T2); **N=8 theoretical** (T3 — at realistic N the
binary split at alpha~6 is razor-sharp and the RTO degenerate; N=8 spans
xB 0.0002-0.046 over the box, ~16-20 real trays at 45-50% efficiency);
R in [0.8,3], D in [33,37], spec xB_C4 <= 0.02 (T4); quadratic ln(xB)
surface + GEKKO/IPOPT, duty analytic (T6). **Known limitation kept
deliberately:** quadratic max ln-resid 0.55 (x1.74 band; cubic only x1.41)
at the saturation corner -> at zero back-off the surface-feasible optimum
violates the TRUE spec by ~17% — the in-repo demonstration of why back-off
exists and the ADR-006 GPR motivation for 3B.

**DWSIM numbering trap (walkthrough):** DWSIM counts the condenser as
stage 1 -> set 9 stages, feed at DWSIM stage 5. **Sensor-stage mapping is a
G1 DISCOVERY:** envelope [100,112] C <-> tray-liquid x_C4 0.10-0.19 @4.9 bar;
profile spans 48->128 C, so the stage playing M1's "tray 6" is identified
from the converged profile (likely DWSIM 6-8) and recorded here at G1.

**Master-case checkpoints (G1, R=1.5/D=34.5):** feed bubble 83 C @4.8 bar;
condenser ~48 C; reboiler ~128 C; xB_C4 0.006-0.025 (shortcut 0.0124);
xD_C4 >0.97; duty 500-800 kW (analytic 621). Out-of-band = stop, diagnose.

**Execution = Claude Code via DWSIM MCP** (server `dwsim`, 34 tools,
`C:\Users\<user>\.claude.json`). Capability probed 2026-06-13. HARD BLOCKER:
`add_unit` supports `separator` ONLY — no distillation-column type, so the
rigorous column CANNOT be built from a blank MCP session. Resolution: built
ONCE in the GUI, saved as `.dwxmz` (G1b), everything else MCP-automated. Two
wins vs the old manual plan: `flash_tp` does a full PR-vs-Raoult VLE check
before any column (G1a); `parameter_sweep` collapses the G2 grid to one study.
SI TRAP: all MCP I/O is SI (mol/s, K, Pa, W) — Claude Code converts to the
harness schema (kmol/h, °C, bar, kW) on export. `optimize` tool DELIBERATELY
UNUSED (RTO stays in GEKKO per ADR-006/D4). Full detail + driving steps in
`docs/module3/dwsim-walkthrough-3a.md`.

**Gate log (append at each gate):**
- G0 2026-06-13: skeleton + spec + walkthrough committed; selftest PASS.
- G1a 2026-06-13 PASS (session 461a5c56): PR uniformly above Raoult,
  Delta = +0.2/+1.7/+3.2/+3.2/+0.4 °C across x_C4 0.99→0.02; max +3.2 < 5 gate.
  Pure-Psat bases agree (ends ~0); mid-composition bump = mild liquid
  non-ideality (gamma<1) PR captures and ideal-Raoult omits. CONSEQUENCE:
  checkpoint bands shift +offset on PR (feed ~86 not 83 °C). V4 margin
  re-verified ~0.023 vs 0.15; C3b 12°C window absorbs the offset. Build cleared.
- G1b 2026-06-13 PASS: master case converged (40 iters). Feed 87.09, condenser
  49.16, reboiler 127.95 °C; reboiler duty 609.3 kW = shortcut 621 within 1.9%.
  Pressure profile 4.7→5.1 bar confirmed (no stuck-at-1-atm). Specs read back
  R=1.5, bottoms=65.5 kmol/h. SENSOR STAGE (C3b) = idx 5 (Stage5) @ 103.82 °C —
  only stage in [100,112]. NOTE: reboiler T implies xB_C4~0.02 (at spec edge)
  vs shortcut 0.0124 — expected rigorous-vs-shortcut gap, G1c reads exact.
  Saved data/raw/dwsim/debutanizer_3a.dwxmz (gitignored).
- G1c 2026-06-13 PASS (via scripts/run_g1c.py, DWSIM.Automation3, pythonnet
  3.1.0 / .NET Fx 4.8 in ipis env). Real PR: feed 87.09, condenser 49.16,
  reboiler 127.43 C; duty 609.3 kW; xD=0.9684, xB=0.0243 (PRODUCT streams,
  genuine PR). Sensor stage = idx 5 @ 103.86 C (locked).
  ** HEADLINE: xB=0.0243 > 0.02 spec — the master case (R=1.5,D=34.5) is
  SPEC-INFEASIBLE on the rigorous twin (shortcut said 0.0124, feasible). The
  rigorous PR split is less sharp; RTO feasible set shifts to higher R / lower
  D than the shortcut implied. G2 sweep maps the true feasible set; optimum +
  back-off economics move. Surrogate architecture unchanged (refit on twin xB).
  ** xD 0.968 vs old "expect >0.97": NON-ISSUE — xD is not a spec (only xB<=0.02
  is); 0.97 was a too-tight shortcut-derived sanity band. Less-sharp split is
  expected rigorous-vs-ideal behaviour.
  ** DWSIM 9.0.5 API LIMITATION: per-stage liquid compositions NOT exposed
  post-solve (Stage.l/v/Kvalues empty; ColumnPropertiesProfile bulk-only; pp
  flash needs CurrentMaterialStream). Stage x_nC4 = Raoult/Antoine estimate
  (sanity only). => V4 (stage physics-bridge check) DROPPED, superseded by
  G1a (which did the PR-vs-Raoult VLE check rigorously). tray6_x_c4_liq NOT
  populated; G3 = V1-V3 only. Product xB/xD are real, so the RTO path is intact.
- G2 2026-06-13 SWEEP DONE + ANALYSIS VERIFIED. 16/16 converged; master row
  reproduces G1c exactly (spec-setter confirmed: condenser 'C' Stream_Ratio,
  reboiler 'R' Product_Molar_Flow_Rate, SpecValue, kmol/h, direct assignment).
  ** run_015 (R=3.0,D=34.5) is BAD — bit-identical to run_014; physics says
  D=36->34.5 must move xB (~0.007), so spec didn't re-apply/solve cached.
  OWNER TODO: re-run that one case fresh; do not accept the duplicate.
  ** V1 REFRAMED: sweep grid explores beyond nominal, so V1-across-grid is the
  wrong test. All 6 cold exits (<100 C) are ALSO xB-infeasible (RTO never goes
  there); the only FEASIBLE exits are HOT (>112 C: runs 9,10,13,14) = the 3B
  motivation (econ-tempting high-R pushes the sensor out of its trained
  envelope). check_envelope softened to coverage semantics: PASS iff a
  feasible in-envelope region exists; reports the map + hot-exit count.
  ** ANALYSIS (preview on 15 good rows): real-PR ln(xB) surface R^2=0.996,
  x1.13 band (vs shortcut x1.74 — twin is SMOOTHER, eases the 3B GPR case).
  RTO optimum R*=2.70 D*=33.7 -> sensor T=101.4 C IN envelope = deterministic
  optimum is M1-valid. Profit gradient ~3.3-5.5 USD/h per 0.001 back-off (vs
  ~1.9 shortcut; tighter feasible region raises the back-off stake for 3B).
  ** SCHEMA reconciled to lowercase xd_c4/xb_c4 across validate_twin + tests.
  V4 now skips on absent OR all-blank column (twin leaves it blank). Validation
  on the 15-row preview: V1-V3 PASS, overall PASS. Full suite 269 green.
  New code: rto_nlp.fit_ln_xb_surface_from_points/_from_csv/fit_quadratic_surface;
  run_g2_analysis.py (surface + feasibility + back-off sweep + V1-at-optimum).
  ** run_015 RESOLUTION (2026-06-13): re-run via fine-stepping returned
  xB=0.0079/xD=0.9854 but this FAILS V2 mass balance (1.4% closure error — xD
  would need 0.9995 to close at that xB). Root cause is NOT a cache bug: at
  R=3.0/B=65.5 (high-purity, over-refluxed) the Wang-Henke solver at 1e-5 tol
  cannot reach a single balance-closing steady state; the result is
  initialization-path-dependent (warm-start dup 0.0051; fresh master 0.024;
  fine-step non-closing 0.0079). DECISION: **DROP run_015, run with 15 rows**
  (>=12 needed; the over-purified corner is covered by runs 13,14 and the RTO
  never visits it). With 15 rows: V1-V3 PASS, overall PASS, surface R^2=0.996
  (x1.13 band), optimum R*=2.70/D*=33.7 @ sensor 101.4 C IN envelope. The
  fine-step guard in run_g2_sweep.py is KEPT but must screen mass-balance
  closure before accepting (don't accept a non-closing 'best effort').
  ** 3B IMPLICATION (ledger): DWSIM's solver is initialization-sensitive in the
  high-purity regime; the ADR-006 GPR-over-DWSIM EI loop must use continuation
  + per-point mass-balance screening when sampling that corner.
  G3 = PASS on the 15-row CSV.
- G4 2026-06-13 DRAFTED: ADR-013 (T1-T6 + G-gate findings) and
  docs/module3/results.md sec3A (Summary/Data/Metrics/Observations/Unexpected).
  validate_twin selftest redirected to twin-validation-selftest.md so the real
  G3 report (twin-validation.md) is trackable — un-ignore it in .gitignore.
  ** PHASE 3A COMPLETE.
- 3B 2026-06-13 SCOPING DRAFTED (docs/module3/scoping-3b.md), awaiting
  ratification. Thesis: replace 3A's fixed back-off with the calibrated
  conformal half-width of the soft-sensor xB estimate; claim higher profit at
  equal violation rate because sensor uncertainty is heteroscedastic (3A: it
  widens at the high-R envelope exits). Decisions to ratify: D1 one-sided
  conformal UCB (spec is one-sided xB<=0.02, so upper bound < two-sided
  half-width = less conservative for free); D2 M1 conformal METHODOLOGY
  calibrated on twin data (NOT literal Debutanizer weights — dodges the C6
  disjoint-input trap); D3 one-sided ACI, 1-alpha=0.90, coverage is a GATE;
  D4 profit delta at EQUAL violation rate (Pareto frontiers, fixed-margin vs
  interval-driven); D5 GPR over twin (ADR-006; high-purity sampling caveat) +
  disturbance ensemble (vary feed z and/or noise); D6 build 3B.1 GPR ->
  3B.2 conformal sensor+chance solve -> 3B.3 head-to-head, OPEN-LOOP (Shardt
  -> 3C). M1 wiring VERIFIED present: conformal.py (SplitConformal, ACIConformal,
  enbpi_offsets, coverage instruments); state_bus.OperationalState already has
  interval-halfwidth + setpoint_recommendations slots. Prize ~$70-140k/yr at
  lit anchors, TO BE MEASURED (contingent on heteroscedasticity). WIN CONDITION
  stated honestly: interval-driven beats fixed-margin IFF uncertainty is
  heteroscedastic; measure, don't assume. Resume = owner ratifies D1-D6 -> 3B.1.
- G3: <pending — V1-V4 results, deviations>
- G4: <pending — closeout, ADR-013, resume = 3B>
- **3B.3 2026-06-14 PASS (production build on real 77-row twin data):** chance-
  constrained RTO regime map (Design B, CPP-style over feed-z). Built
  `ipis.module3_rto.chance_rto` (DisturbanceModel, decision grid + economics
  profit, sample_calibration, one_sided_quantile [exact ceil((n+1)(1-a))-th order
  statistic], back-offs {oracle, cqr, normalized=baseline, fixed} all floored>=0,
  solve_chance_rto, realized_violation, aposteriori_tighten [feasibility-window
  kappa search on fixed validation z-draw]); `scripts/run_3b3_regime_map.py`
  (sweep sigma_z, audit-F leave-z-out R2=0.927/MAE 0.0048, gate);
  `tests/unit/test_m3_chance_rto.py` (7 tests, synthetic surface, code-validation
  only). REGIME MAP (target viol<=0.10): naive-adaptive (the old 3B.2 method)
  realized viol 0.43-0.50 across ALL sigma_z (~5x, the selection effect);
  CQR+a-posteriori 0.063-0.105 tracking the oracle for sigma_z<=0.020 at
  near-oracle profit (infeasible only at 3x-realistic 0.025); naive-fixed
  over-violates then infeasible >=0.015. Profit muted (<0.5% spread, deterministic
  ~$5393). Suite: 51 m3 tests PASS; ruff+black clean (130 files). Docs: ADR-014,
  results.md Phase 3B rewrite (audit-A lead-with-safety, audit-E flow limitation),
  economics.py audit-D pre-submission note. Contribution reframed (ADR-014):
  conditional-conformal calibrated safety, NOT adaptive-profit.
- G4: <pending — closeout, ADR-013, resume = 3B>

---

## 10b. Previous resume block (Module 1 era — historical)

### (was) 10. RESUME HERE → Phase 1D (1C fully complete, incl. writeup)

**Status:** **Module 1 (1A–1E) ✅ and Phase 1F (writing & submission) ✅ CLOSED.**
The full CACE submission package exists under `paper/`: elsarticle LaTeX (compiles to
38 pp review mode, zero undefined refs), all 8 sections, 7 figures rendered from
frozen argv-stamped evidence via `scripts/paper_figures/make_all.py`, verified
22-entry `references.bib` (every entry checked against publisher metadata or source
title pages), figure captions, highlights, cover letter, CRediT + data-availability
statements, author block complete (sole author, Chemical Engineer, Quezon City, PH).
1F.4 literature sweep REPOSITIONED §2.3 (delayed-feedback conformal prior work exists
— IM-OCP et al.; our claim narrowed to the engineering instantiation) and the bib
verification caught a wrong first author (Qiushuo Hou, not Jing), a wrong edition year
(Smith 9th ed = 2022), and resolved an IM-OCP page conflict via publisher metadata.
**Author-side to submit:** local pdflatex+bibtex compile, final typeset read,
Editorial Manager upload. **Next phase: Module 3 scoping** (MATLAB confirmed in;
gPROMS candidacy to evaluate). GATED carry-overs: 1D.4 OT-sim bus, 1D.5 nonlinear
source (the designated post-review extension; SECOM locates the linear sensor's
breaking point), canonical-TEP WIP in `scripts/`.

**POST-CLOSE ADDENDA (2026-06-12):** (1) **A reviewer pass rebuilt the submission**:
all four tables hand-rewritten (pandoc auto-width tables overflowed up to 1224 pt),
127 unicode Greek/math glyphs converted to LaTeX math (pdflatex was silently DROPPING
them in prose — λ, θ, ≈ vanished without errors), pandoc \hypertarget slugs purged
(they printed as body text), and the register reframed from software engineering to
chemical engineering (title "production serving" → "real-time implementation"; §3.6 →
estimation/reconciliation paths over calibration state; §5.6 → analyzer-cycle
feasibility; F1 relabeled in process language). **`paper/*.tex` is now the
AUTHORITATIVE manuscript; `docs/paper/sections/*.md` is the draft record and lags it.**
(2) **SUBMITTED to Computers & Chemical Engineering via Editorial Manager,
2026-06-12 17:17 (PH)** as a Full Length Article, sole author. **Manuscript number: CACE-D-26-00944** (checked in). Final submitted text = commit `c0bb541` (polish pass: 98
prose em-dashes removed, tell-vocabulary reduced, three missed intro reframes fixed;
35 pp, 0 undefined, 0 missing glyphs). EM-format wrapper files generated:
cover_letter.docx + highlights.docx (md remain source of record). Affiliation note: EM shows "Mapúa Malayan College
Mindanao" vs manuscript "Chemical Engineer, Quezon City, Philippines"; OWNER DECISION:
align via the EM profile at revision stage if/when revisions occur. (3) Canonical-TEP WIP: PARKED on branch `wip/canonical-tep`
(see §canonical-TEP below); `tennessee-eastman-dataset/` gitignored, not committed.

### 1C framing (DECIDED, user-ratified): A + C, not literal Debutanizer→TEP
SBC migration requires a *shared input space* + *similar processes* (verified from
Lu 2008/2009, Yan 2011, Luo 2015), so literal Debutanizer→TEP parameter migration
is mathematically inapplicable (disjoint variables). 1C = **(A) methodology
transfer** (the recipe rebuilt on TEP works) + **(C) within-TEP regime migration**
(SBC across TEP operating regimes, <30%/data-efficiency framing). Rejected (B) deep
transfer learning.

### Data (DONE)
COSTEP (Simulink) abandoned (non-reproducible reactor-pressure startup trip; known
TEP sensitivity = missing init `Mode1xInitial.mat` + override loops). Pivoted to the
**Russell/Chiang/Braatz closed-loop FORTRAN** (the d00–d21 simulator), compiled
headless with gfortran, generated in-sandbox. Three operating-point regimes
(`data/raw/tep/tep_mode{1,2,3}.csv`, 2000 rows = 100 h @ 3-min, IDV 8+10+13
excitation, SETPT(14)/(15)=reactor-feed D/E mol% = the G/H lever):
mode1 G 53.8±1.0, mode2 G 58.2±1.1, mode3 G 63.4±1.7; all 0% pressure-pinned,
multivar R² 0.57–0.71. **Feed-ratio operating points, NOT canonical Downs&Vogel
modes** — honest framing, sufficient for Option C. Target = XMEAS(40)=G; analyzer
delay → **θ≈5 documented** (θ=2 empirical best on this data). Reproduce via
`scripts/generate_tep_modes.py` (needs Braatz repo + gfortran). Canonical mv-per
modes 1/3/4 fetched (LFS) as **supplementary** (loader + converter built) but
**under-excited** for soft sensing (within-mode R²~0.04) → generated regimes are headline.

### Part A — single-mode baseline (DONE, `scripts/tep_baseline.py`)
The Debutanizer recipe transfers to TEP: static physics-anchored blocked-CV R²
−0.089±0.493 (same calibration-drift signature), test +0.31; **1B bias-update
applied unchanged** recovers it to CV +0.19 (θ=5) / +0.45 (θ=2) → **methodology
transfers across topology**. Transfer gap: mode1 model → mode2/mode3 R² −1.08/−1.30
(migration motivation).

### Part C — 3-method migration (DONE) — HEADLINE: ~10× data efficiency
Code: `src/ipis/module1_soft_sensor/migration/{sbc,functional_sbc,matrix_sbc,sweep}.py`,
`scripts/tep_migration.py --method {osbc,yan,luo} --bias-update lam,theta --n-repeats k`.
Two-layer architecture: **migration (offline, across regime) + 1B bias-update
(online, within regime)** — the bias-update removes within-mode drift that
otherwise caps every curve. **ROBUST metric = data efficiency to reach 90% of the
from-scratch ceiling** (the strict "exceed the ceiling" crossover is BRITTLE here
because ceilings coincide — it flipped 20%↔100% across seeds; NOT headlined).
Reproduce with `--n-repeats 8` (n_repeats=3 too noisy at low f); GP O(n³) → subsample.

| method | form | params | mode2 data-eff | verdict |
|---|---|---|---|---|
| **Lu OSBC** (2008a) | output-only `S_O·z+B_O` | 2 | ~3.3× | preserves source shape; can't fix relationship change |
| **Luo matrix** (2015) | per-input `ρ₀·x+λ₀` inside z + output affine | 2d+2 | **~1.0× (no gain)** | for a LINEAR source ≡ from-scratch (ρ₀ absorbs source weights); needs nonlinear source |
| **Yan functional** (2011) | `s(x)·z+δ(x)`, δ=GP | GP | **~10×** | adds local nonparametric bias; keeps source AND fixes relationship → **winner** |

Yan (n_repeats=8): mode2 & mode3 both reach 90% of from-scratch full accuracy at
~5% target data vs ~50% from-scratch = **~10×**; **calibrated 95% GP intervals**
(coverage 92–98%, WIDER for the larger mode3 gap 2.8–4.0 vs 2.6–3.2) → **MAPIE/
conformal debt DISCHARGED** on the transferred model. **Bigger gap ⇒ migration helps
MORE** (mode3 dominance even stronger). Luo ≡ from-scratch VERIFIED analytically +
synthetic (R²=1.0=from-scratch on a different linear target) + TEP (migrated tracks
from-scratch ±0.005 every fraction). **METHODOLOGICAL TAKEAWAY: migrate a
parametric/linear source by ADDING a nonparametric bias (Yan), NOT by reshaping its
inputs (Luo).** `Migrator` interface gained optional `source_fn` (built-features →
source pred; only Luo uses it). ~36 migration+tep tests; full suite ~190.

### Ledger
- **MAPIE/conformal: DISCHARGED** for 1C via Yan's calibrated GP posterior (still
  owed as a *productionization* item for 1D).
- All three staged migration primaries (Lu, Yan, Luo) now built + benchmarked.
- Honest caveats baked in: regimes are feed-ratio operating points (not canonical
  modes); report data-efficiency not the brittle crossover; θ is data-specific.

### Writeup (DONE this session)
Phase-1C documented in three places (all in repo): `docs/module1/results.md`
(Phase-1C section: Summary/Data/Metrics table/Observations/Unexpected),
`docs/module1/lessons-learned.md` (Phase-1C section), and
`docs/architecture/decisions/ADR-009-phase1c-cross-process-transfer.md` (full
template: Context/Decision/Rationale/Consequences/Revisit/References). Also fixed
in the migration code this session: LuoMatrixSBC uses `trf` (not `lm`; `lm` fails
when n_samples < 2d+2 params at small fractions), and `tep_migration.py` fits the
source scaler on numpy (kills the StandardScaler feature-name warning flood that
was also slowing Luo). Luo confirmed 1.0× on the user's machine (tracks
from-scratch to ±0.001–0.003 every fraction).

### Phase 1D.1 — conformal uncertainty (DONE this session, ADR-010)
From-primary conformal in `src/ipis/module1_soft_sensor/evaluation/conformal.py`
(380 ln, 15 tests): `SplitConformal` (baseline), `EnbPI` (Xu & Xie 2021 Alg. 1 —
bootstrap LOO ensemble, width-min β̂, FIFO refresh every `s`), `ACIConformal`
(Gibbs & Candès 2021 Eq. 4, `α_{t+1}=α_t+γ(α−err_t)`, sliding window) +
`select_gamma` over the published grid {0.001…0.128}. Model-agnostic (consumes
point preds + residual streams → composes with ADR-007 model + ADR-008
bias-update, no retrain). Verified equations against the project-library PDFs
(source-map Tier-1 conformal section). MAPIE deliberately **not** a dependency
(ADR-010 rationale). Why ACI primary: the module's own drift (negative blocked-CV
folds, transfer gap) violates split conformal's exchangeability, so an adaptive
method is mandatory, not a refinement.

### Phase 1D.1b — conformal coverage on the real TEP regimes (DONE, ADR-010 addendum)
`scripts/conformal_eval.py` (pipeline + `--from-csv` paths) on `tep_mode{1,2,3}`:
train-fit the physics-anchored linear sensor, calibrate conformal on val, evaluate
on the held-out test stream; bias-update λ=0.3, θ∈{2,5}; ACI γ=0.05, window=200.
Result: **corrected+ACI = 0.90 ± 0.003 across all modes & θ** (the only construction
that is regime-uniform), at competitive-to-tightest width (mode3 2.01 vs raw 3.18);
**raw static split swings 0.847–0.957** (under mode1/2, over mode3 — miscalibrated
both ways); EnbPI 0.857–0.897 (works on real data — the synthetic 0.25 was an
extreme-mean-shift artifact; slightly under-covers, widest; `s` flat → s=1). **ACI is
θ-robust** (corrected+split is not). HONEST CAVEAT: real within-mode drift is *mild*
(raw not collapsed); the synthetic ×3 collapse (split→0.40) is a controlled stress
test. The production case is cross-regime coverage *inconsistency*, which ACI resolves.

### Phase 1D.2 — production serving stack (DONE, ADR-011)
Built and shipped (CI green; local Docker build+run verified):
- `serving/service.py` — `SoftSensorService`: framework-agnostic core composing the
  linear model + ADR-008 bias-update + ADR-010 ACI + drift detector + a `sample_id`->
  prediction ring buffer + pickle snapshot. Two flows: `predict` (reads state, us-scale),
  `label` (delayed assay -> mutates b_t/alpha_t/drift). DELAYED-LABEL INVARIANT: coverage
  is scored against the interval STORED at predict time, not the current one (13 tests).
- `serving/api.py` — FastAPI `create_app(service)`: `/predict` (batch-first), `/label`,
  `/health` (lock-free), `/metrics`, `/state`; `asyncio.Lock` around mutations; lifespan
  restores/saves the snapshot (11 tests, incl. async no-lost-update concurrency).
- `serving/loader.py` + `serving/main.py` — `ModelBundle` joblib interchange; resolution
  explicit -> IPIS_MODEL_BUNDLE -> IPIS_MLFLOW_MODEL (artifact) -> committed fixture;
  MLflow optional (registry+tracking, joblib fallback); `app = get_app()` uvicorn
  entrypoint (10 tests incl. a real MLflow round-trip, skipped without mlflow).
- `scripts/register_model.py` — `--fixture` (synthetic; committed
  `models/soft_sensor_fixture.joblib`) + real TEP path with MLflow logging.
- `Dockerfile` (lean `requirements-serving.txt`, no torch/mlflow/streamlit; regenerates
  the fixture in-image; non-root; HEALTHCHECK) + `.github/workflows/ci.yml` (test:
  pinned black==24.10.0 / ruff==0.15.16 on `src tests` + 49 tests with PYTHONPATH=src;
  docker: build + `/health`+`/predict` smoke).

### Phase 1D.3 — Streamlit dashboard (DONE)
`serving/dashboard.py` (thin HTTP client to the live service, D1) + 9 unit tests.
Synthetic-with-drift default + optional TEP replay (D2). Panels: conformal band with
labels overlaid (altair), rolling coverage vs target, metrics strip + drift light,
sidebar controls (URL / source / samples-per-advance / label-delay slider / inject-drift
toggle / Advance / Reset) (D3). Stream state in `st.session_state`; labels queued at
predict time and posted once their delay elapses (mirrors the real delayed-label flow).
Hard-won fixes worth remembering:
- `rolling_coverage` is `math.nan` server-side pre-label but crosses JSON as **null/None**
  -> all metric formatting is None/NaN-safe (regression test pins the wire contract).
- Streamlit "magic" echoes bare expression values: a `st.success(...) if ok else
  st.error(...)` ternary dumped a DeltaGenerator repr into the sidebar -> statements only.
- Streamlit/altair/pandas are lazy-imported inside `render()` so the module imports (and
  its helpers test) without streamlit -> the 9 tests run in lean CI.
Run: shell 1 `uvicorn ipis.module1_soft_sensor.serving.main:app --port 8000`; shell 2
`streamlit run src\ipis\module1_soft_sensor\serving\dashboard.py` (PYTHONPATH=src).

### Phase 1E.1 — SECOM stress test (DONE, ADR-012)
`data/secom_loader.py` (SECOMLoader; quoted-datetime labels `label "dd/mm/yyyy
HH:MM:SS"`; duplicate timestamps tolerated, order never re-sorted; schema-validated
1567x590) + label-free `unsupervised_screen` (>40% missing: 32; near-constant: 116;
kept 442) + `select_vm_target` (transparent criteria, audited: missingness <= 5%, rank
by |point-biserial r| with fail; fail used ONLY to define the problem, never as a
feature) + `scripts/secom_baseline.py` (blocked CV + one-SE over the elastic-net path,
imputer INSIDE the estimator pipeline -> fold-train-fit, leakage-safe; 1D.1b conformal
protocol: gamma=0.05, aci.run, theta via bias-update) + 9 data-free tests (synthetic
UCI-format fixtures). Headline: validity-without-accuracy — ACI holds 0.91 coverage on
a failed point model with 37% narrower intervals than static split; one-SE rescued
selection from the p~n lottery; physics anchors are the accuracy difference.

### Phase 1F.1 + 1F.2 — audit, outline, evidence freeze (DONE)
1F.1: `docs/paper/claims_evidence.md` (12 claims -> ledger numbers + artifact + figure +
ADR + gap; C12 fail-enrichment locked to "inconclusive n=9") and `docs/paper/outline.md`
(K1–K5 contributions, 7-section map, figure/table inventory, writing order). 1F.2:
evidence-freeze architecture — eval scripts dump argv-stamped JSONs to
docs/paper/evidence/, emitters render docs/paper/figures/ (one freeze point: JSON =
figure = results.md). Frozen: secom_cv_path + secom_stress (real SECOM), coverage_tep
(theta-merged 2&5), bias_trace_debutanizer (raw 0.476 -> corrected 0.857 held-out),
efficiency_tep (yan 10.0x/10.0x two-layer; luo exact degeneracy; osbc 1.0x/4.0x),
serving_latency (p50 1.23 ms). LESSONS: (1) the freeze caught a wrong regen command —
bare migration gave 3.3x/n-a until --bias-update 0.3,2 restored the documented two-layer
conditions; conditions BELONG IN THE COMMAND, argv-stamping made it auditable; (2) F3's
"Debutanizer alpha-path panel" was cut — the 1A lottery is fold-spread evidence, no such
path ever existed.

### Phase 1F.2b — freeze CLOSED (F2 + F1)
F2: `scripts/run_ablation_debutanizer.py` (four arms, identical blocked-CV protocol) ->
frozen ablation evidence: physics+u5 (k=4) CV +0.145±0.419 / test +0.476 dominates;
kitchen sink (k=126) CV -1.604±1.421, worst fold -6.248, test +0.221 — the lottery is
visible OUT-OF-SAMPLE too. Cross-check: physics+u5 row is bit-identical to
bias_update_eval's static row (independent scripts, same protocol). F1: scripted
two-panel architecture diagram (`fig_architecture.py`, no evidence dependency). ALL SIX
figures now render from frozen, argv-stamped, committed evidence via make_all.

### Phase 1F.3–1F.5 — drafts, hardening, submission package (DONE)
1F.3: all 8 sections drafted in `docs/paper/sections/` (~6.9k body words), every
number transcribed from frozen evidence with anchor audits (zero new numbers at
writing time). 1F.4: literature sweep refuted §2.3's "not aware of prior work" claim
(Wang/Zecchin/Simeone IM-OCP line); repositioned to the integration claim — delay
through BOTH bias-update and conformal layers + stored-interval pairing enforced
structurally. References extracted from source-PDF title pages (the /mnt/project
"PDFs" are JPEG-zip wrappers; title pages read visually). Figure captions written;
§3.2 formal blocked-CV definition added. 1F.5: elsarticle conversion (pandoc +
citation-key map, compile-verified in sandbox with texlive), F6 emitter ported
(deterministic seed — regenerates §5.3 numbers bit-identically), bib verification
sweep (all 8 open items resolved), author block + email complete.

### NEXT ACTION (session end 2026-06-12): Module 3 / 3A build, pending two asks

**Ratified this session:** Module 3 scoping D1–D5 (`docs/module3/scoping.md`) —
D1-C uncertainty-aware steady-state RTO (M1 conformal intervals = constraint
back-off; the paper-2 hook); D2 debutanizer twin first, TEP/Simulink at 3C;
D3 stack = DWSIM + GEKKO + CoolProp + MATLAB(3C), **gPROMS OUT** (re-entry trigger
documented); D4 M1→M3 over `state_bus` (estimate + interval + drift flag); D5 order
3A skeleton → 3B contribution → 3C closed-loop (1D.4 merges into 3C). **Sequencing
decision:** 1→3 is deliberate; module numbers are labels, not dependencies — M2
(PdM) is independent (≈10–20% asset reuse vs ≈70–80% for M3) and is the designated
parallel-track filler for solver lulls / review-wait periods.

**3A IS BLOCKED ON TWO OWNER ASKS (answer these to start the build):**
1. Confirm DWSIM installs/runs on the Windows box (free, dwsim.org; twin executes
   owner-side, sandbox builds/validates code — same split as M1 data runs).
2. 3A economics anchor: C4-product-value vs reboiler-energy-cost pair, or say
   "literature defaults" and Claude sources cited representative figures.
First 3A build turn then delivers: DWSIM debutanizer twin spec + validation harness
+ GEKKO NLP skeleton. Warm-up: cd Projects\IPIS + conda activate ipis.

**Loose ends (RESOLVED 2026-06-13, remote-verified):** CACE submitted
(CACE-D-26-00944, see addenda); `wip/canonical-tep` IS on the remote (HTTP 200);
`tennessee-eastman-dataset/` gitignored on main. Remaining optional: ORCID.

---

- 3B AUDIT + SOURCES 2026-06-13: docs/module3/audit-and-source-requests.md.
  VERIFIED CPP + CQR present in project files (read at formula level). PRINCIPLE
  REAFFIRMED: synthetic validates CODE only; all closed results (G1a-G4, 3B.1)
  are on real twin data; 3B.2/3B.3 synthetic is code-check, [pending] real.
  AUDIT changes (do AFTER sources uploaded): (A) lead with calibrated risk
  control [CPP a priori+a posteriori guarantees]; (B) adopt CPP two-step =>
  a posteriori coverage validation at the selected setpoint (fixes alpha !=
  realized-violation selection effect); (C) add CQR interval-engine variant +
  A/B vs normalized; (D) pin EIA series IDs in EconomicsAnchor; (E) state the
  DWSIM stage-composition limitation (V4 dropped); (F) add LOO-CV of the
  surrogate. SOURCES TO UPLOAD (Tier 1): del Rio Chanona 2021 (closest prior
  art), Marchetti/Chachuat/Bonvin 2009 (modifier adaptation), Chachuat/
  Srinivasan/Bonvin 2009 (RTO adaptation survey), Li/Arellano-Garcia/Wozny 2008
  (CC process opt), Fortuna 2007 (Debutanizer benchmark source). Tier 2: Lei
  2018 (normalized CP), Gibbs/Cherian/Candes 2025 (conditional CP), Angelopoulos
  & Bates 2023 (CP intro), Safe-BOCP 2024. DWSIM z-campaign walkthrough in the
  doc (feed saturated-liquid PVF=0; MCP flash as independent T-vs-z check;
  Automation3 sweep; xB-responds-to-z is the arbiter). Resume = user uploads
  Tier-1 sources -> implement audit changes A-F -> run z-campaign -> close 3B.

- 3B MAJOR FINDING 2026-06-14 (real z-data, Design B = CPP-style chance constraint over feed-z at known R,D, the ratified D5 scope; my 3B.2 had DRIFTED to Design A = tray6_T pooling R,D,z). Realistic disturbance: feed-z ~ TruncNorm(0.35, sigma_z), Bien anchored sigma_z~0.006 (tight/well-controlled). 3D truth GP from 77 rows; leave-z=0.375-out R2=0.89 MAE 0.006 (interpolation validated, audit-F). xB monotone in z => chance-constraint q90[xB]=xB(z90) (no MC needed). RESULT (target violation<=0.10, spec xB<=0.02):
    oracle (truth cond. quantile): realized viol ~0.08-0.11 ACROSS sigma_z => FRAMEWORK VALIDATED.
    naive-adaptive (normalized conformal = current 3B.2 method): realized viol 0.42-0.49 => CATASTROPHIC. The RTO exploits the marginal-vs-conditional coverage gap (drives to R~2.9 D~33.7 where smooth sigma_hat underestimates local risk). This IS the CPP selection effect / Gibbs conditional-coverage failure on a real process.
    naive-fixed (constant margin): viol 0.12-0.15 then INFEASIBLE at sigma_z>=0.015.
    CQR-conditional (GBR quantile alpha=0.90 + conformal): viol 0.07-0.14, TRACKS ORACLE => the FIX (targets conditional quantile directly). + CPP a-posteriori tightening at the selected point closes residual gap to a guarantee.
  CONTRIBUTION REFRAMED (3rd time, decisively better, all sources in files): NOT 'adaptive earns more profit' (at realistic sigma_z ALL methods within 0.5% of deterministic ~5393 -- profit muted). The claim: conformal back-offs are UNSAFE for RTO unless CONDITIONALLY valid; marginal/normalized back-off => ~5x nominal violation under optimization; CQR + CPP a-posteriori restores control to oracle level, swept over sigma_z. Engages CPP (selection/a-posteriori), Gibbs-conditional, CQR.
  PHYSICS: spec xB<=0.02 is UNACHIEVABLE for z>~0.38 within D in [33,37] (distillate-flow-limited: min xB at z=0.40 is 0.048); so full [0.30,0.40] ensemble is infeasible for all methods -> operational sigma_z must be tight (consistent with Bien's 0.006). Exploratory experiment: /tmp/designB2.py (oracle/CQR/naive, monotone-z shortcut, EconomicsAnchor). NEXT BUILD (pending PI nod on reframe): productionize 3B as oracle + CQR-conditional + CPP a-posteriori + naive baselines; reframe 3B.2 gate around conditional calibration + a-posteriori violation@optimum; 3B.3 = regime map over sigma_z. Then audit A-F, CI, commit.

## Lessons
- **Local formatters must match CI's pins** (ruff 0.15.16, black 24.10.0, `.github/workflows/ci.yml`).
  Black 26.x would reformat `src/ipis/module1_soft_sensor/phase1/stages.py` (redundant parentheses
  around an unpacking target, 2026-11-03). Do not reformat it: the Phase 1 provenance hashes the
  runner's sources, and stage B checks them against stage A. Pin the local black instead.
- **Run the exact CI command, not piecemeal.** A test-file edit was black-formatted
  but ruff was only run on the changed src files, missing an I001 import-order
  regression that CI caught. Before declaring clean: `ruff check src tests` AND
  `black --check src tests` (the CI commands), over the whole tree, after the LAST edit.

## Changelog of this doc
- **2026-11-18 (N1 supplement, deposit and re-screens)** -- `scripts/paper_n1/supplement.py`
  writes the supplementary tables (every cell, contrast and baseline as CSV; per-unit LaTeX
  tables) and joins `make_all`; `tests/unit/test_paper_n1.py` checks them against the committed
  copies. `scripts/paper_n1/zenodo_package.py` builds the Zenodo deposit (the repository at a tag
  by `git archive`, and the 15 TEP runs checked against their recorded SHA-256);
  `docs/module1/ZENODO_N1.md` gives the metadata and the upload steps. Sweep rows 56 (Wang and
  Hyndman still at arXiv v2, no published version; P21 not triggered) and 57 (Wang and
  Girolimetto's conformalForecast; P22). `data/README.md`: the debutanizer file has 2394 rows
  (not "2,205 hourly"), its origin as the book states it; the TEP variables and licence corrected.
  Labels changed after the manuscript check (numbers unchanged): Table 2's F6 row "Width ratio"
  (was "P3") and F1 row "47 uncompensated cells, 0 < gamma <= 0.8 gamma_crit" (was "design
  region"); Table 4's "F7 width" (was "Run-median width") and "Theta scorecaster"; Fig. 4's
  legend "predicted, Eq. (9)"; Fig. 5b's title "by operating point". Only those figures and
  tables were rewritten; the others keep their committed bytes.
- **2026-11-18 (N1 venue and author block)** -- The N1 inquiry to JPC (sent 2026-11-04, corrected
  resend 2026-11-07) had no reply after 14 days. Bien chose JPC after a follow-up naming
  25 November, over the strategy's inquiry to Control Engineering Practice, whose aims expect
  practical results while N1's diagnosis is simulation-only (`VENUE_STRATEGY_N1.md`, Section 5;
  review log rows of 2026-11-04 to 2026-11-18). JPC's Editor-in-Chief is Martin Guay. New author
  block of 2026-11-18 in `docs/AUTHOR.md` (Bien Don Busico, University of the Philippines Diliman,
  Quezon City); the block of 2026-10-09 stays on what was published or submitted with it.
  `scripts/check_author_block.py` now accepts both dated blocks, flags a file that mixes them, and
  in the private repo flags an N1 source (`paper/`) that carries the old one.
- **2026-11-04 (N1 screens, later)** -- Sweep rows 53 to 55: the two citing works of row 52 (an
  IEEE TKDE paper running multi-step ACI without a delay analysis; a NeurIPS 2026 paper on resets
  at announced breaks, with no feedback delay) and Wang and Hyndman's revision at the authors'
  commit 3d486c7. None fires. The revision's post-hoc comparison, MACP tuned to AcMCP's
  local-coverage variance with infinite bounds in 12 to 89 % of intervals, is the nearest record
  to claim 2''s step-size clause, but compares two loops rather than one loop with and without
  its forecaster. The one screen left is that revision again at submission.
- **2026-11-04 (N1 screens)** -- Sweep rows 49 to 52: the full texts of the two new Scholar
  results, the row 43 chapter (sent by M. Panov at Bien's request) and the Scholar citing sets of
  rows 2 and 21 (26 results, 14 new; log `docs/module1/sweep/N1_scholar_citing_2026-11-03.csv`).
  None fires; claim 2' is untouched. Maligireddy (row 49) observes an ACI loop fed delayed labels
  overcorrect at a fixed step and attributes it to the delay without analysis: the manuscript
  cites it as the closest empirical record of claim 1's mechanism (P18). Two citing works remain
  unread (row 52).
- **2026-11-03 (N1 screens)** -- The screens of pre-registration Section 9, step 2, as far as they
  can go today (`docs/module1/LITERATURE_SWEEP_N1.md`, rows 45 to 48; Section 10 of the
  pre-registration). Li and Zhu's App. G.1 handles delayed multi-horizon feedback with
  residue-class confidence sequences, with no level recursion, step size or forecaster: F4 (i) to
  (iii) do not fire, and no clause of claim 2' is touched. The full Google Scholar pass (G1 23
  results, G2 29, G4b none; log `docs/module1/sweep/N1_scholar_screening_2026-11-03.csv`) found
  every first-pass result again and two new ones, not yet read. The row 43 chapter is not
  obtainable; its abstract (MBZUAI repository) has no delay. Added: the Scholar citing sets of
  rows 2 and 21, which no search had covered.
- **2026-11-03 (N1 figures)** -- The generators of the N1 outline's Figs. 2 to 6 and Tables 2 to 4
  (`scripts/paper_n1/`): they read only the committed Phase 1 evidence and write each figure as
  PDF and PNG with a CSV of the plotted numbers, and each table as a LaTeX body and a CSV, to
  `docs/paper/figures/n1/`. Two checks run inside them (the debutanizer's rolling coverage against
  its stage B record, the open-loop IACT against F8). `tests/unit/test_paper_n1.py` regenerates
  every CSV and table and compares it with the committed copy (matplotlib needed for the figures;
  without it that test skips). Fig. 3 shows the compensated loop beside the uncompensated one:
  compensation alone does not hold the budget under delay-blind tuning or the white-noise rule
  (T1, theta = 4: U 5.19 and 15.72 %), only the replay does.
- **2026-11-03 (N1 step 8)** -- Bien ratified the paper's shape: one N1'' paper, TEP as the
  process evidence and the debutanizer as a descriptive case, the claims the rules left standing,
  three limits stated up front (`docs/module1/PHASE1_RESULTS.md`, Section 10). The manuscript plan
  is in the private repo: `ipis-papers/paper/N1_OUTLINE.md`.
- **2026-11-03 (N1 Phase 1 run)** -- Bien ran the runner: stage A (calibration rows only)
  committed and pushed at 133b0f3 before stage B; stage B and the verdicts at bd6454d, all 1359
  checks against stage A exact. The process claim is restricted to TEP (F2 shown at T1, theta = 4,
  not on the debutanizer); F3, F5a, F5b, F6, F7 and F8 hold; F1 fires (secondary). Results and
  what bears on the paper's shape: `docs/module1/PHASE1_RESULTS.md`; run record in Section 10 of
  the pre-registration.
- **2026-10-29 (N1 Phase 1 runner)** -- The runner of Section 9, step 6, after the freeze: two
  stages, so that every prediction and tuned setting is committed before an evaluation row is
  read (stage A on calibration rows only; stage B checks that it reproduces stage A, then runs
  every cell). Spec: `docs/module1/PHASE1_RUNNER.md`. Bien decided the TEP ridge penalty (one-SE
  rule) and the T3 window (40 events, deviation 1). Runs of the generator outside the study show
  each new analyzer value is written one 60-s row late; Section 10 records the correction to
  Section 2, which changes no setting. An independent check recomputed every decided rule from
  the frozen library and matched the runner bit for bit; its findings are fixed (one TEP point
  model for every arm, stage A no longer parses the debutanizer's evaluation rows, F1's cells,
  the Section 7 contrasts). A full-size dress rehearsal on synthetic inputs (2026-11-03): stage A
  24 min and stage B 84 min on 2 cores, all 1359 stage B checks exact.
- **2026-10-14 (M2 online)** -- RESS 113634 published online (Articles in Press, before proof),
  doi:10.1016/j.ress.2026.113634. Ledger `busico_m2` gains the DOI; README publications list updated; domino run in the
  private repo (paper4/paper5 bibs, M4 EM bibitem). Zenodo record linked to the article ("Is
  supplement to") by metadata edit; v1.0.1 still waits for volume and article number. Earlier
  (2026-10-11): production query on unnumbered captions answered with a corrected Word file.
- **2026-10-09 (byline decided: Bien Busico)** -- Bien decided that every IPIS paper keeps the byline
  "Bien Busico", as already in all sources and in the accepted M2, so there is no proof-stage name
  change. `docs/AUTHOR.md` records the decision, OPEN_ITEMS OI-15 is closed, and `proof_check.py`
  now also checks the byline. The AI co-author trailers on the two newest commits were removed the
  same day (now 7b74f5c and a5ab488).
- **2026-10-09 (author block, open items, history-rewrite runbook)** -- Bien decided the affiliation:
  "Mapúa Malayan Colleges Mindanao, Davao City, Philippines" (plural, as the institution brands
  itself). New `docs/AUTHOR.md` is the single source for the byline, affiliation, e-mail and ORCID.
  All 19 live sources were brought to it (47 findings to 0), including the M3 sources, whose byline
  changed from "Bien Don Busico" to "Bien Busico" to match the accepted M2. `\ead` was added to
  `paper3/`. Frozen records were left as sent. New `scripts/check_author_block.py` runs in CI. All 11
  paper builds were compared before and after: identical error counts and page counts. New
  `docs/OPEN_ITEMS.md` holds per-session open items (OI-01 to OI-15); the paper5 "missing figures"
  flag was wrong, since the flat EM variant is figure-less by design. The repo is public (Bien), so
  `docs/reviews/HISTORY_REWRITE.md` prepares a tested `git filter-repo --refs` rewrite: 14 commits
  rewritten, 222 of 236 kept. It runs once, after the M2 rights form, because the subscription
  route would widen its scope. PROOF_CHECKLIST: C6 decided, C7 (e-mail, ORCID) added, and the
  nectoux2012 source confirmed (no DOI exists). The FEMTO probe scripts moved from the repo root
  into `scripts/`.
- **2026-10-09 (M2 ACCEPTED at RESS: JRESS-D-26-04700R1)** -- Accepted two days after the R1
  submission, with no further revisions: the first IPIS paper through peer review. Repo hygiene
  pass: ledger (`busico_m2` -> `@article`, in press) synced into paper4/paper5 (both rebuilt, render
  "In press"); status surfaces updated (README, PROJECT_STRUCTURE, module-2 spec, this file's
  Section 0.5 and papers table, N1 venue strategy addendum, review log and register); the R1
  upload set and EM form answers frozen in `paper3/submission_R1/`; verbatim reviewer
  correspondence moved out of the public tree into the git-ignored
  `private/correspondence/JRESS-D-26-04700/`, per the rule in `docs/reviews/REVIEW_LOG.md` (git
  history still contains the response letter committed on 2026-09-18; purging it belongs to the
  pending papers-repo privacy decision). Corrected M1's stale "under review" status everywhere
  from the 2026-09-28 register. Proof plan, proof-diff script and Zenodo v1.0.1 builder added:
  `docs/module2/proof/`, `scripts/proof_check.py`, `scripts/zenodo_scc_v101.py`.
- **2026-09-28 (M3 desk-rejected at CJCE, 1404930; paused)** -- Rejected without review and without reasons one day
  after submission. Record across the M3 lineage: four venues (JPC, CACE, IEEE TCST, CJCE), five editorial decisions,
  zero reviewers. With a rough 50% desk-reject base rate per venue (general knowledge, not measured), four in a row
  by chance is about 6%, so the contribution type, not venue choice, is the likely cause. Reading (inference):
  process journals treat a comparison of existing methods on a small simulation as routine analysis (CJCE's scope
  rule), and control journals treat the guarantees as statistical. Decision options put to Bien: (A) accept a Wiley
  Transfer Desk offer only if $0 and in scope, with no rework; (B) post to ChemRxiv for a citable DOI so M4/M5 cite
  a stable record; (C) fold M3's certification evidence into the plantwide epsilon-budget work after a novelty gate.
  Recommended: A and B now, C later; no new M3 build effort. Ledger citation for busico_m3 is now "Unpublished
  manuscript" until a DOI exists. Active effort goes to M1 (revision after JPC review) and M2 (RESS major revision).
- **2026-09-27 (M3 SUBMITTED to CJCE: manuscript ID 1404930)** -- Submitted via Wiley Research Exchange as a
  Research Article. Main Manuscript: flat LaTeX bundle `paper2/cjce/CJCE_Busico_LaTeX.zip`; highlights, cover letter,
  12 CRediT roles, 4 suggested reviewers (Mhaskar, Z. Li, Margellos, Paulson; board check passed), data statement
  pointing to `docs/module3/cjce/data`, preprint question answered Yes (public GitHub repo), AI use Yes (Methods 4.4),
  Transparent Peer Review Yes. Editor-reported CJCE 2024 average first decision 29 days, so expect a decision around
  late October 2026. Status propagated to ledger, README, Module 3 spec, PROJECT_STRUCTURE, and this file.
  **Do not modify `paper2/cjce/` while under review.**
- **2026-09-27 (M3 CJCE: fixes forced by the live ReX form)** -- (1) The Article Type page requires AI use to be
  declared in the Methods section: the disclosure moved verbatim from Acknowledgements to Section 4.4 "Use of
  generative artificial intelligence tools" (Acknowledgements section removed; cover letter updated). (2) Main
  Manuscript accepts only Word or LaTeX: upload the flat bundle `paper2/cjce/CJCE_Busico_LaTeX.zip`, verified to
  compile from a clean folder (14 pp, 0 errors, 0 undefined). (3) Highlights recommended at <=85 characters:
  bullets now 76-80. Editorial-board check passed for all reviewers and swap-ins; note M. Guay (JPC EiC who
  desk-rejected the earlier version) is a CJCE Associate Editor.
- **2026-09-27 (M3 CJCE suggested reviewers confirmed; submission-ready)** -- Verified and confirmed by Bien:
  Prashant Mhaskar (McMaster), Zukui Li (Alberta), Kostas Margellos (Oxford), Joel Paulson (UW-Madison).
  Swap-ins: C. L. E. Swartz or Jinfeng Liu (RTO), Simone Garatti (scenario). Excluded as CJCE editors:
  Ricardez-Sandoval, B. Huang, V. Prasad, S. Dubljevic; excluded for institution: UP Diliman, Mapua. All ReX field
  values in `paper2/cjce/CJCE_ReX_Submission_Sheet.md`. **Pending (Bien):** browser check of the CJCE editorial
  board for the four names, repo push so `docs/module3/cjce/data/` is public, ReX submission, manuscript ID.
- **2026-09-27 (M3 CJCE package finalized against the official author guidelines)** -- Checked against the
  CJCE Author Guidelines PDF (Wiley page, retrieved 2026-09-27). Manuscript `paper2/cjce/main.tex`: 12 pt Times,
  2.5 cm margins, 1.5 spacing, left-aligned, single-spaced abstract (215 words, limit 250), numbered ALL-CAPS
  level-1 headings, superscript square-bracket citations after punctuation, Chemistry-Material Sciences
  references via `angew.bst` (full author lists, no titles), "FIGURE n"/"TABLE n" captions, one-sentence table
  titles with units in bold headers, "Equation (n)" references, SI-first pressures (470 kPa (4.7 bar)),
  italic n-prefixes, alphabetical singular keywords, Correspondence block, Nomenclature with Greek Letters,
  Acknowledgements (AI disclosure kept verbatim per Bien), CRediT (all applicable roles; sole author),
  no-funding statement, conflict of interest, Data Availability Statement. Build: 15 pp, about 3,470 body
  words (limit 6,000), 0 errors, 0 undefined citations, 0 overfull boxes. Mandatory files built:
  `Highlights_Most_Relevant_Contributions.docx`, `Cover_Letter_CJCE.docx` (to EiC Joao B. P. Soares).
  Affiliation: Mapua Malayan Colleges Mindanao. Campaign CSVs committed to `docs/module3/cjce/data/` so the
  Data Availability Statement is true. **Pending:** 3-4 suggested reviewers with complete addresses (research
  run next; not at Mapua); then submission via Wiley Research Exchange (submission.wiley.com).
- **2026-09-27 (M3 CJCE package finalized to Wiley rules)** -- Caught a venue mix-up: the guideline PDF
  from cdnsciencepub.com/journal/cjce is the Canadian Journal of CIVIL Engineering (Canadian Science
  Publishing, Harvard style, 150-word abstract, ScholarOne) and does NOT apply. Target is The Canadian
  Journal of CHEMICAL Engineering (Wiley, ISSN 1939-019X, submission via Wiley Research Exchange).
  Applied the verified Wiley CJCE rules: superscripted square-bracket citations after commas/periods and
  before semicolons (natbib super + angew.bst, reference list "A. Author, J. Abbr. Year, Vol, Pages");
  alphabetical keywords; abstract 216 words, no citations; double spacing, page and line numbers;
  Nomenclature; Author contribution statement (CRediT, sole author); Funding (none); Conflict of interest
  (none); Data availability statement; AI-use disclosure in Acknowledgements and Methods (Wiley policy:
  substantive AI drafting/code must be disclosed); novelty narrowed to "first controlled head-to-head
  comparison ... for chance-constrained steady-state RTO of a distillation column"; 10 references added
  (Paulson and Mesbah 2018; Bradford 2020; Petsagkourakis 2022; Mesbah 2016; Koller 2018; Rafiei and
  Ricardez-Sandoval 2018; Campi et al. 2009; O'Sullivan et al. CDC 2025; Ovalle et al. 2025; Learn-then-Test
  journal version) and Rodriguez et al. 2025 completed. Build: 16 pp, about 4.4k words upper bound
  (limit 6,000 excl. references, captions, tables), 0 LaTeX/BibTeX errors, 0 undefined, 0 overfull.
  Files: `paper2/cjce/{main.tex,references.bib,angew.bst,main.pdf,highlights.txt,cover_letter.txt}`.
  **Bien to confirm before submitting:** affiliation (manuscript and cover letter say Mapua Malayan Colleges
  Mindanao), keep or edit the AI disclosure, suggested reviewers' current affiliations and emails, ORCID,
  optional ChemRxiv preprint (then add its DOI to the cover letter).
- **2026-09-26 (M3 -> The Canadian Journal of Chemical Engineering; manuscript built)** -- Venue chosen by
  the ratified rule "highest acceptance rate with chemical-engineering fit, $0": CJCE (Wiley/CSChE), 43%
  acceptance and 29-day first decision in 2024 (editor-reported), free subscription route, preprints
  allowed, direct precedent Rodriguez et al. 2025 (data-driven RTO of distillation, DOI 10.1002/cjce.25543).
  Prestige alternative kept on file: ChERD (20% official, IF 4.0). **Rejection history used as design data:**
  JPC "significance" -> added risk-adjusted economics (breakeven off-spec cost) and a selection guide;
  CACE "novelty" -> explicit contribution statement naming all prior art, claim limited to the first
  head-to-head evaluation; TCST "statistical not control" -> chemical-engineering framing first, statistics
  in service of the operating decision; Gate-0 prior-art checks -> no novelty claimed for any method. New
  evidence `docs/module3/cjce/evidence/gate3_economics.json` (script `scripts/paper2_tmlr/gate3_economics_figures.py`):
  at sigma_z = 0.006 naive back-offs lose to certify-then-deploy above 0.030-0.032 USD/kg of off-spec bottoms
  and to sampling-and-discarding above 0.017-0.021 USD/kg (2-4% of the 0.836 USD/kg product value); guaranteed
  methods overtake the alpha = 0.10 oracle above 0.064-0.077 USD/kg (alpha is an economic choice).
  Manuscript `paper2/cjce/main.tex` (article class, unsrtnat, 11 pp, ~3.9k words incl. captions and line
  numbers, under the 6,000-word limit; 0 errors, 0 undefined, 0 overfull >5pt; 4 figures collision-checked).
  **Pre-submission checks (Bien):** confirm CJCE formatting and reference style on the Wiley author page;
  search CJCE/ChERD for "conformal" to confirm the "first head-to-head" claim; complete the
  rodriguez2025cjce bib entry (authors, volume, pages); choose the affiliation (Mapua vs UP Diliman) to match
  the ScholarOne profile; decide the AI-use disclosure required by Wiley policy; optional ChemRxiv preprint.
- **2026-09-26 (M3 Gate 2b done; Option 2 failed its novelty gate; decision pending)** -- Twin re-run:
  1,000 trials, exact scoring, `docs/module3/tmlr/evidence/gate2_twin.json` via
  `scripts/paper2_tmlr/gate2_twin_certified.py` (needs the two DWSIM CSVs). At sigma_z = 0.006:
  plug-in CQR 67.5% unsafe deployments, TCST v2 procedure 32.0%, certify-then-deploy 1.0-2.0%
  (8.9-13.5 USD/h below oracle), sampling-and-discarding 0.0-0.5% (3.2-9.3 USD/h below oracle,
  never abstains). Discarding (plant model inside the optimizer) matches certification on safety
  and beats it on profit, as the scalar-monotone argument predicted. Option 2 (twin-powered
  certification) FAILED Gate 0: covered by semi-supervised risk control via PPI (Einbinder, Ringel,
  Romano, arXiv:2412.11174, IEEE TPAMI 2025) and R-AutoEval+ (NeurIPS 2025). M3's statistical
  content is prior art (CPP, Learn-then-Test, PPI risk control, scenario theory); its original value
  is the process-RTO evidence. Decision pending with Bien: (A) bank as technical report, (B) applied
  journal, (C) TMLR empirical study. Details: `docs/module3/tmlr/theory_v2.md` section 7.
- **2026-09-25 (M3: TCST rejection absorbed; theory corrected; TMLR reforge Gate 1 PASSED)** -- IEEE
  TCST 26-0876 v2 prescreen-rejected 2026-08-28 by EiC Kolmanovsky: out of scope (both theorems
  judged conformal/statistical results; static RTO, no dynamics/feedback/stability). Four
  rejections, zero reviewers. Bien ratified the reforge for TMLR (free). **Pre-build audit found an
  error in the TCST paper:** Theorem 2(b) is invalid (proof converts a supremum of the empirical
  marginal miss over the back-off class into a supremum of a pointwise miss over decisions; the
  claimed distribution-free, uniform-in-u, sqrt(d/n) conditional validity does not follow and
  conflicts with Foygel Barber et al. 2021); Theorem 2(a) is correct only in expectation and omits
  the post-recalibration feasibility check. arXiv posting of the TCST version is therefore HELD.
  Replacement: Theorem 3 (certify-then-deploy: fixed-sequence Clopper-Pearson certification over the
  nested kappa family; P(deploy unsafe) <= delta, distribution-free, valid under selection over u and
  kappa, dimension-free), Props. 1-2 (vacuity; optimizer's curse), Corollary 4 (budget m*: 29 at
  zero violations). Gate 1 (400-trial exact-ground-truth synthetic, m = 200): certified 1.5%
  unsafe deployments [95% CI 0.6-3.2%] vs 34.5% for the TCST v2 plug-in procedure and 93-100% for
  marginal back-offs; price 11.9% below oracle vs 26.2% scenario (N = 46) and 13.4%
  sampling-and-discarding at equal budget. Files: `docs/module3/tmlr/theory_v2.md`,
  `docs/module3/tmlr/evidence/gate1_validation.json`, `scripts/paper2_tmlr/gate1_validate_theory.py`.
  **Dependency check:** paper4 does not use TCST Thm 2(b) (selection handled by its own causal-timing
  assumption), no propagation. **For the paper4 owner:** `paper4/03_framework.tex` L102 cites
  `busico_m3` for the similarity-calibrated conformal certificate, which is Module 2; likely should
  be `busico_m2`. **Ledger conflict to resolve (M5 owner):** ledger says M5 targets IEEE TCST (in
  prep); project memory says M5 was submitted to CACE. Note Kolmanovsky's report: TCST prescreens
  out papers whose theorems are statistical with thin control content. NEXT: G2 (dimension sweep;
  DWSIM-twin re-run needs the M3 campaign CSV), G3 manuscript (unmodified TMLR style, anonymized,
  <=12pp, twin text written fresh: TMLR forbids reuse with papers under review at archival venues),
  G4 audit, G5 arXiv + OpenReview (preconditions: OpenReview profile; arXiv endorsement, since
  institutional email alone no longer qualifies as of 2026-01-21).
- **2026-07-23 (26-0876 RESUBMITTED as Version 2 -- CLEARED SCREEN, NOW UNDER REVIEW)** -- Version 2
  uploaded to PaperPlaza with the mandatory author's response file; status Received, and Senior
  Editor Luigi Glielmo acknowledged receipt directly, confirming it is under review as a Full Paper
  with expected processing of 3-4 months (decision window ~Nov 2026). **This is the first IPIS RTO
  paper to reach actual peer review**: JPROCONT-D-26-00565 (significance) and CACE-D-26-01040
  (novelty) both died at desk without reviewers, and 26-0876 v1 was returned by the editorial office
  on administrative defects. Both v1 defects were fixed and nothing else was touched (one-shot rule):
  author name now matches the IEEE database for PIN 252713 exactly (Bien Don Busico) and affiliation
  corrected to "Mapua Malayan Colleges Mindanao"; Figs. 1-3 regenerated at native IEEE dimensions
  (F1 7.16in two-column figure*, F3/F7 3.5in single column), 600 dpi, labels >=8pt at final size,
  with F1 blocks auto-sized around their measured text so overflow is structurally impossible and
  zero label collisions verified programmatically against rendered geometry; block detail moved to
  the F1 caption; author biography + photograph added per the IEEEtran template; one Theorem 2
  display equation split to clear an overfull line. Final build: 7pp, 0 errors, 0 undefined
  citations. **REUSABLE IEEE SUBMISSION CHECKLIST (apply to M5 at TCST):** (1) template via
  template-selector.ieee.org -> Transactions/Journals/Letters -> IEEE TCST -> Original Research ->
  LaTeX (bundle ships IEEEtran.cls but NOT IEEEtran.bst; extract the .bst from texlive-publishers);
  (2) `\documentclass[journal]{IEEEtran}`, `\usepackage{cite}` + IEEEtran.bst, `\markboth` running
  heads, `\pdfminorversion=4`, `\usepackage[T1]{fontenc}`; (3) author name and affiliation must
  match the PaperPlaza database record CHARACTER FOR CHARACTER; (4) draw figures at NATIVE printed
  width (7.16in span / 3.5in column) at 600 dpi, never scale down; (5) include biography + photo
  (`\IEEEbiography[{\includegraphics[width=1in,height=1.25in,clip,keepaspectratio]{photo.jpg}}]`);
  (6) <=12pp keeps the paper free ($125/page over); (7) on any resubmission the author's response
  file is MANDATORY (single PDF, <=4MB).
- **2026-07-15 (26-0876 returned for clarification -- fixed, resubmission pack ready)** -- TCST
  editorial office unsubmitted 26-0876 (NOT a rejection; deadline 2026-07-29, ONE resubmission
  allowed). Two defects: (1) author name mismatch: PDF said "Bien Busico", IEEE database (PIN
  252713) says "Bien Don Busico" -- FIXED in the PDF (\author, \thanks, biography); database
  untouched. (2) figure labels unreadable at IEEE 3.5in column -- root cause: F1 drawn at 10.2in
  (2.9x shrink), F3/F7 at 6.4in with in-figure titles. FIXED: new `scripts/paper2_figures/
  make_ieee_figures.py` regenerates from frozen regime_map.json at native sizes (F1 7.16in
  two-column figure*, F3/F7 3.5in single-column), >=8pt fonts at final size, 600 dpi, no in-figure
  titles; figures now local at `paper2/tcst/figures/`, graphicspath localized. Rebuilt with genuine
  IEEEtran.cls + IEEEtran.bst: 7pp, 0 errors, 0 undefined citations, name verified on title page.
  ONE-SHOT RULE: nothing else in the paper was touched. PROCEDURE SAVED -- IEEE template selector:
  template-selector.ieee.org -> Transactions/Journals/Letters -> IEEE TCST -> Original Research ->
  LaTeX -> Download (bundle: IEEEtran.cls, how-to, bare_jrnl sample; .bst NOT included, extract
  from texlive-publishers). Resubmit via PaperPlaza author workspace before 2026-07-29.
- **2026-07-04 (venue de-risk: break the CACE concentration)** -- M3 desk-rejected at CACE on
  novelty; M4 sits at CACE (CACE-D-26-01079), M5 targeted CACE. Three conformal-lineage papers on
  one EiC pool = correlated desk-reject risk. Decisions: (1) **M4 rides at CACE** (already cleared
  desk / "under review"; do not withdraw). Contingency if rejected: **RESS #1** (equipment-survival /
  system-safety fit, M2 already there, elsarticle = ~0 reformat, free), IEEE TCST #2. (2) **M5
  retargeted CACE -> IEEE TCST** (ledger `busico_m5` updated). Rationale: M5 is a genuine horizon-wide
  safety-certificate theorem with closed-loop dynamics, dead time, and delayed labels -- core TCST
  scope, better fit than PSE-general CACE; estimated desk-reject drops from ~35-55% (CACE) to ~15-25%
  (TCST); coheres with M3 at TCST (M5 cites busico_m3). **M5 retarget execution (up-to-date session,
  paper5/ owner):** reformat elsarticle -> IEEEtran single file <=12pp (free); add compliance triad
  (`\pdfminorversion=4`, `\usepackage[T1]{fontenc}`, `\IEEEbiographynophoto`); keywords Chemical
  process control + Machine learning + Randomized algorithms + Predictive control for nonlinear
  systems (+ Delay systems for the dead-time content); reframe cover letter for TCST; submit to SE
  Glielmo lane. Post de-risk venue map: M1 JPC, M2 RESS, M3 TCST (26-0876), M4 CACE(->RESS), M5 TCST
  -- 4 venues, no EiC holding >2 papers, all $0.
- **2026-07-04 (M3 SUBMITTED to IEEE TCST as 26-0876)** -- The elevated RTO paper was submitted to
  IEEE Transactions on Control Systems Technology, Senior Editor Luigi Glielmo, as a Full Paper.
  **Manuscript number 26-0876**, status Received (prescreen), 2026-07-04. Traditional (non-OA, $0);
  converted PDF is 6 pages (compliance log: 0 errors/warnings, no Type-3 fonts, PDF >=1.4).
  Keywords: Chemical process control; Machine learning; Randomized algorithms; Predictive control
  for nonlinear systems. `paper2/tcst/main.tex` reconciled to the submitted-compliant source
  (`\pdfminorversion=4`, `\usepackage[T1]{fontenc}`, `\IEEEbiographynophoto`). Ledger, README,
  docs/module3/spec.md, PROJECT_STRUCTURE.md, and this file updated to 26-0876 / IEEE TCST / new
  title. This is the first time this paper cleared upload; both prior attempts (JPC, CACE) died at
  desk. **PENDING DOWNSTREAM SYNC (up-to-date session):** M3 is now `26-0876` (IEEE TCST), title
  "Safe real-time optimization under unmeasured disturbances: a finite-sample, distribution-free
  constraint-satisfaction guarantee". These files still carry the old CACE-D-26-01040 ID and/or the
  old title for M3 and should be synced from the canonical `busico_m3` bib entry (Section 3 of the
  ledger): `paper4/references.bib`, `paper4/cover_letter.md`, `paper4/em/main_EM.tex`,
  `paper5/references.bib`, `paper5/cover_letter.md`, `docs/architecture/decisions/ADR-016-*.md`,
  `docs/module4/formalization-spike.md`, `docs/module3/paper/draft_v2.md`,
  `src/ipis/integration/health_rto.py`. Historical desk-reject records (JPROCONT-D-26-00565,
  CACE-D-26-01040 as "desk-rejected") stay as history. **M4 COORDINATION unchanged:** M4 cites
  `busico_m3` (Theorem 2, the single-constraint post-selection guarantee); do not re-derive.
  **PROGRAM RISK unchanged:** M4 at CACE-D-26-01079, M5 targeting CACE -- recommend M5 -> IEEE TCST
  and M4 -> TCST if it desk-rejects; dedicated venue-de-risk pass pending.
- **2026-07-01 (M3 RTO elevated + retargeted to IEEE TCST)** -- CACE desk-rejected the RTO paper
  (CACE-D-26-01040) on novelty (EiC Mitsos, no reviewers); with the prior JPC significance
  desk-reject, both refusals were on the same axis, so the reframe lever is spent. Per
  THESIS_STANDARDS S2 the response was genuine elevation, not another reframe: added a finite-sample,
  distribution-free post-selection coverage guarantee. Theorem 1 proves marginal conformal back-offs
  carry no guarantee at the optimized decision (kappa up to 1/alpha; empirically ~5x); Theorem 2
  proves the repair (a-posteriori recalibration -> exact validity; data-reuse uniform calibration ->
  alpha + O(sqrt(d/n))); Corollary 1 makes the inflation factor a data-adequacy diagnostic. Rebuilt
  in IEEEtran double-column (<=12pp, free) as `paper2/tcst/main.tex`; Table 1 verified against
  `docs/module3/paper/evidence/regime_map.json` (the earlier reconstructed table had errors, now
  fixed; kappa is non-monotonic because n_cal scales with sigma). Retargeted to IEEE TCST.
  **PENDING PROPAGATION (up-to-date session):** M3 is no longer CACE-D-26-01040 "under review";
  propagate the retarget (new title + "IEEE TCST target, pending, rej. CACE-D-26-01040") across
  README, docs/module3/spec.md, PROJECT_STRUCTURE.md, ADR-016, docs/module4/formalization-spike.md,
  src/ipis/integration/health_rto.py, and the busico_m3 bib entries in paper4/references.bib and
  paper5/references.bib. **M4 COORDINATION:** M3 now OWNS the single-constraint post-selection
  guarantee (Theorem 2); M4 must CITE busico_m3 (Thm 2) rather than re-derive it, or both risk a
  self-overlap desk-reject. **PROGRAM RISK:** M3 rejected at CACE, M4 at CACE-D-26-01079, M5 targeting
  CACE -- recommend M5 retarget to IEEE TCST and M4 -> TCST if it desk-rejects.
- **2026-06-30 (affiliation + M1 title-surface standardisation)** -- Standardised author affiliation
  to "Mapua Malayan College Mindanao, Davao City, Philippines" across all paper front matter (M3/M4/M5
  had the "Chemical Engineer, Quezon City" placeholder; M1/M2 already correct), all three downstream
  cover-letter sign-offs, both EM-flat variants, and the M2 outline note. Refreshed M1's own stale
  surfaces to the negative-control title + JPC venue: paper/cover_letter.md (full reframe to the
  validity-without-accuracy thesis, owns the CACE->JPC transfer), docs/module1/spec.md, docs/paper/outline.md.
  M3 (CACE-D-26-01040) and M4 (CACE-D-26-01079) are under review under the old affiliation; update their
  EM author metadata so it carries to revision.
- **2026-06-30 (M4 received CACE-D-26-01079 + FULL downstream hygiene pass)** -- M4 is under review
  at Computers & Chemical Engineering as **CACE-D-26-01079**. Ran a complete repo-wide cross-citation
  audit and reconciled every surface to the ledger: ledger Section 1/3 busico_m4 -> CACE-D-26-01079;
  `paper5/references.bib` busico_m4 (new title + CACE + ID) and busico_m2 (canonical title +
  JRESS-D-26-04700), both had been stale; `paper5/cover_letter.md` companion list refreshed
  (M1 -> JPROCONT-D-26-00618/JPC, M2 -> 04700, M4 -> CACE-D-26-01079); `paper2/references.bib`
  `@unpublished{companion2026}` (M3's cite to M1, missed by busico_* sweeps because of the key name)
  refreshed to the current M1 title + JPC + JPROCONT-D-26-00618; this papers table M1 row -> JPC, M2
  row -> 04700, M4 row -> CACE-D-26-01079; README M4 -> under review/ID; `docs/module4/formalization-spike.md`
  and `ADR-016` cross-ref IDs refreshed. Verified: M1 cites no earlier module, M2 cites none, M3 cites
  M1 only, M4 cites M1/M2/M3, M5 cites M1/M2/M3/M4 -- all current. Ledger Section 6 debt cleared.
- **2026-06-30 (M4 REFRAMED + ported to CACE after IECR desk-reject)** -- I&EC Research declined
  ie-2026-03342s on scope (technically sound, outside its general-chemistry readership) and offered
  an ACS Omega transfer, which was declined. M4 reframed for *Computers & Chemical Engineering*:
  retitled to "A composed coverage certificate for closed-loop process operation: certified joint
  product-quality and equipment-survival guarantees under feedback" (the "unifying X/Y/Z" inventory
  framing removed from title/abstract/intro, claim and negative control led); ported achemso ->
  elsarticle `[review,12pt]`; CRediT and TOC-graphic removed; abstract recast claim-first. Science,
  theorem, results, figures unchanged. Pulled the upstream M2 ID into `paper4/references.bib`
  (busico_m2 04509 -> 04700); busico_m1 (JPC) and busico_m3 (CACE) already current. Repo build 27 pp,
  0 errors; EM-flat upload variant (`paper4/em/main_EM.tex`, sections + bibliography inlined, bare
  figure paths) 27 pp, 0 errors; References render JPROCONT-D-26-00618 / JRESS-D-26-04700 /
  CACE-D-26-01040. Cover letter rewritten for CACE, owning the transfer, M1 listed at JPC. Ledger
  busico_m4 updated (Section 1 + 3); Section 6 records the M5 pull and flags the stale HANDOFF M1/M2
  rows for their owning sessions.
- **2026-06-26 (M4 SUBMITTED to IECR + cross-paper propagation)** -- Module 4 submitted to
  Industrial & Engineering Chemistry Research, manuscript **ie-2026-03342s** (ACS Paragon Plus,
  achemso). Propagated the upstream Paper 2 / Paper 3 changes into M4: `paper4/references.bib`
  `busico_m2` title updated to the restructured SCC title ("Similarity-Calibrated Conformal
  prediction: data-free coverage guarantees for remaining-useful-life intervals under
  operating-regime transfer"); `busico_m3` already carried CACE-D-26-01040 (no change);
  `busico_m1` unchanged. paper4 recompiles 24 pp, 0 errors, References (14) renders the new M2
  title. README synced (M2 title, M4 status -> submitted, M4 publication line + ID). Created
  **docs/CITATION_LEDGER.md** as the single source of truth for cross-paper citation metadata
  and the downstream-propagation protocol (the "domino"). Emitted a Paper 5 sync prompt
  (busico_m2 title + busico_m4 -> ie-2026-03342s). KNOWN STALE for the SCC (Module 2) session to
  fix in its own pass: `docs/module2/scc/scc_paper_outline.md` and `docs/module2/scc/scc_theory.tex`
  still carry the old M2 title.
- **2026-06-23 (Paper 2 / M3 RTO transferred to CACE)** -- The RTO paper (`paper2/`) was
  desk-rejected at Journal of Process Control (JPROCONT-D-26-00565, scientific-significance
  gate, no reviewers). Diagnosed as framing, not science. Reframed deliverable-first: new
  title "Conditionally calibrated conformal back-offs for chance-constrained real-time optimisation under unmeasured disturbances"; abstract and intro re-led with the deployable method and the
  quantified hazard, the selection-effect mechanism demoted to explanation. Reverted from the
  JPC two-column 5p layout back to CACE single-column review format ([review,12pt]). Removed
  the CRediT and generative-AI-declaration sections at author request. Converted residual
  en-dashes to hyphens. Trimmed abstract to 246 words (CACE 250 cap). Transferred via Elsevier
  and resubmitted to Computers & Chemical Engineering as **CACE-D-26-01040**. Status docs
  updated (README, docs/module3/spec.md, PROJECT_STRUCTURE.md, this file). STILL ON OLD ID,
  for the up-to-date session to propagate: ADR-016, paper4/references.bib,
  docs/module4/formalization-spike.md, src/ipis/integration/health_rto.py, and the
  docs/module3/paper/ working drafts (draft_v2.md, outline.md) carry the old title/ID.
- **2026-06-23** — **MODULE 4 (FULL INTEGRATION) COMPLETE; PHASE 1 DONE.** The IECR manuscript for
  the composed coverage certificate is drafted, humanized (em-dashes removed), and submission-ready:
  `paper4/` compiles to 24 pp with 0 errors/warnings, Theorem 1 + Corollary 1 with proofs, 3 figures
  (loop schematic, L1 sweep, coverage), 3 tables, line numbers (lineno + amsmath patch), keywords,
  TOC graphic, `cover_letter.md`, `suggested_reviewers.md`. Headline result on the calibrated FUG
  twin: certified floor 0.75 met at S_k coverage 0.988 under the psi-budget, 0.000 without it, the
  contrast carried by reflux-pump life. Self-citation titles set exactly; `formalization-spike.md`
  numbering synced (Paper N = Module N). Resume block (section 0.5) rewritten: Module 4 recorded as
  complete; **next module is MODULE 5 (dynamic / physical realization)** — full spec written, start a
  fresh session. README and PROJECT_STRUCTURE updated (status, publications reconciled to module
  numbering, project-lifecycle roadmap added).
- **2026-06-22** — RESS returned the SCC submission (JRESS-D-26-04509) pre-review: manuscript
  must be single-column. Switched paper3 from `[5p,times]` two-column to `[review,times]`
  single-column, removed microtype, changed the robustness `table*` to `table`. 14 pp
  single-column, line-numbered, 0 undefined cites; no content change. EM-flat variant rebuilt;
  resubmitted via 'Submissions Sent Back to Author'.
- **2026-06-20** — **PAPER 3 (SCC) SUBMITTED TO RESS — JRESS-D-26-04509.** Module 2 / SCC paper
  uploaded to *Reliability Engineering & System Safety*. This session: generated the 4 figures from
  the validated code (overlap-free; Fig 4 verdicts moved above the bars, Fig 1 legend out of the
  bars); fetched the genuine `elsarticle.cls` + `elsarticle-num-names.bst` from the maintainer's
  GitHub (CTAN unreachable in sandbox) and compiled the REAL elsarticle — 6 pp two-column,
  line-numbered, 0 undefined cites; corrected the two flagged refs against Bien's uploaded PDFs
  (Therrien et al. *Electronics* 13(11):2041; Javanmardi & Hüllermeier *IJPHM* 14(2)) and added
  Girard 2024 / Oppenheimer 2023; sharpened §2 with the Javanmardi discrete-mode contrast; de-AI'd
  all 16 em-dashes + the cover letter; made the robustness table a full-width `table*`; produced
  highlights + cover letter `.docx`; split into `paper3/` (main + `sections/`); built an EM-FLAT
  upload variant (sections inlined, no microtype, bare figure paths, no `.bbl`, `.bib` as
  *Manuscript*) after hitting EM's same-stem and no-subfolder rules; trimmed the abstract
  281 → **233 words** (RESS 250 cap). EM classifications: UA–other / Statistical Analysis /
  Probabilistic Modelling / Maintenance→Degradation / Stochastic Systems. **All three module papers
  now submitted and under review.** Publication track parked on reviewers; next work = **full IPIS
  integration** (see §0.5 resume block). SESSION CLOSED at Bien's request — reopen only on a
  submission update.
- **2026-06-19 (Module 2 paper = SCC; method built + validated, entering paper production)** —
  Committed to Path 2: **Similarity-Calibrated Conformal (SCC)** at RESS. Derived the coverage
  certificate (dimensionless Buckingham-Pi reduction composed with Barber et al. 2023; gap
  `<= 2L||Δψ||` in the similitude-departure parameter ψ — corrected from the primary group Π after
  a self-check, since the scale σ absorbs Π) and wrote `docs/module2/scc/scc_theory.(tex|pdf)`.
  Built + validated in-sandbox on a controlled catalyst-deactivation testbed (Levenspiel/Perry's
  Sec. 7): η=0 naive miscovers (gap 0.13–0.34) / SCC recovers (gap 0.006); controlled-departure
  graceful degradation with a-priori bound holding 100% held-out and δ→d_TV R²=0.79; robustness
  across E2/magnitude/α; certificate intercept ~n^-1/2. Similitude diagnostic (3-way verdict)
  returns FEMTO→INDETERMINATE (underpowered) → SCC declines to certify; FEMTO becomes the honest
  applicability limit, real plant data the stated future work. Consolidated into the repo:
  `src/ipis/module2_pdm/scc/{deactivation,conformal,diagnostic}.py` + `__init__.py`,
  `tests/unit/test_scc.py` (9), `scripts/scc_gate.py` + `scripts/scc_robustness.py`. Gates pass
  (black/ruff clean, M2 suite 95 -> 104). Hedge lifted (gate was green). Next: RESS paper draft.
- **2026-06-18b (Phase 2D done — serving + state-bus integration)** — Built
  `src/ipis/module2_pdm/serving/`: `PdMService` (stateful, framework-agnostic) composing the 2A
  health index + 2B similarity RUL into the OperationalState M2 fields per equipment_id
  (`equipment_health`, `health_flags`, `remaining_useful_life` in hours, RUL emitted only post-FPT);
  `api.py` `create_app` FastAPI factory (GET /health, POST /assess, GET /state; ValueError->422);
  `loader.py` `PdMArtifact` JSON save/load + pickle state snapshot (mirrors M1's model/state split).
  Added `test_pdm_service.py` (9, incl. a healthy->degrading integration test: health falls, flag
  OK->WARN->ALARM, RUL FPT-gated + bounded + trending down) and `test_pdm_api.py` (4, TestClient).
  M2 suite 82 -> 95. No new deps (fastapi/pydantic already in M1 serving). Module 2 now
  feature-complete (2A+2B+2C+2D); the IPIS-integration novelty pillar is demonstrated, not
  aspirational. Next: Module 2 paper draft.
- **2026-06-18 (Phase 2C done — TEP cross-domain fault detection)** — Applied the 2A
  Hotelling-T2 health index UNCHANGED to Tennessee Eastman IDV faults. Built
  `scripts/generate_tep_faults.py` (compiles the Russell/Braatz FORTRAN cloned from
  camaramm/tennessee-eastman-profBraatz — IDV(1..20), no IDV-21 — injecting one IDV at
  8 h/sample 160 per 960-sample run, single 54-col CSV) and `scripts/run_tep_fdd.py`
  (scorecard); factored detection scoring into `src/ipis/module2_pdm/health/fdd.py`
  (`first_sustained`/`score_run`/`false_alarm_rate`, 10 tests; M2 suite 82). RESULT (33 vars
  XMEAS 1-22 + XMV 1-11, d00 baseline, 99% chi2, persist=3): FAR 2.0%; 17 detectable faults
  mean delay 30 min @ 96% detection; IDV-3/9/15 ~0% (correct); IDV-4 control-compensated fault
  caught at delay 0 (validates XMV inclusion). Framed as cross-domain TRANSFER, not TEP-FDD
  SOTA. CORRECTED a stale §0.5 claim: the TEP simulator is NOT in the repo (external FORTRAN +
  gfortran); `generate_tep_modes.py` makes modes, not faults. d00-d20 are gitignored data
  (`data/raw/tep/fdd/`), generated in-sandbox (Path A), shipped for Bien to drop in.
- **2026-06-16 (Paper 2 submitted — Module 3 closed)** — Built the full Paper 2
  submission package and SUBMITTED to *Journal of Process Control*
  (**JPROCONT-D-26-00565**). elsarticle LaTeX from the polished dash-free draft; 7
  figures (incl. new F1 RTO-loop + F2 column schematics), Table 1 regime map; verified
  `references.bib` (Zhang/Park/Simeone IEEE J-STSP, Zhao CPP arXiv:2402.07407, Gibbs
  arXiv:2305.12616, DWSIM software cite, companion CACE-D-26-00944). RESTRUCTURED to
  mirror the Paper 1 house style: top-level `paper2/` with split `01–07` +
  `abstract.tex`, `\usepackage{lineno}`+`\linenumbers`, `elsarticle-num-names`,
  end-matter (Data/code availability, CRediT, competing interest, generative-AI),
  `highlights.md`; retired `docs/module3/paper/latex/`. Highlights + cover letter
  delivered as `.docx` for the Elsevier portal (no `.md` upload). Affiliation aligned to
  Paper 1 ("Chemical Engineer, Quezon City, Philippines"). Repo hygiene: README status
  refreshed (both papers under review), root `.gitignore` gains LaTeX-aux patterns,
  `PROJECT_STRUCTURE.md` added. Per-module specs brought current: `docs/module1/spec.md`
  refreshed to complete (Paper 1 recorded), new `docs/module3/spec.md` written in the same
  format (D1–D5, T1–T6, 3A/3B results, Paper 2 recorded), both linked from the README
  Documentation section alongside `PROJECT_STRUCTURE.md` and this handoff. Both papers now
  under review. **SESSION CLOSED 2026-06-16 — next session opens at Module 2 (Predictive
  Maintenance) scoping; see §0.5.**
- **2026-06-13 (3B literature map)** — Added docs/module3/literature-3b.md:
  curated/annotated, positions 3B against modifier adaptation (ChemE) AND
  conformal-optimization (CPP/Safe-BOCP). Key finds: del Rio Chanona 2021
  (closest prior art, GP-posterior -> conformal is the calibration wedge), CPP
  (formal backbone), CQR (interval-engine upgrade), Gibbs/Cherian/Candes 2025
  (explains the alpha-vs-violation finding). Web-searched (post-cutoff aware).
- **2026-06-13 (3B.3 turnkey driver)** — run_3b3_headtohead.py built: full
  pipeline from the two CSVs to coverage gate + frontiers + matched-violation
  delta + paper figure + auto tier verdict. Tested on consistent synthetic.
  The whole 3B consumption side is turnkey; only the DWSIM z-campaign remains.
  Resume = run campaign -> run driver -> fill results.md.
- **2026-06-13 (3B results scaffold)** — Phase 3B section added to
  docs/module3/results.md with the dual framing (calibrated risk control primary,
  profit delta secondary/conditional) and [pending] slots for the z-campaign
  numbers. Narrative locked; seeds paper-2 results. Resume = z-campaign -> fill.
- **2026-06-13 (3B.3 harness + design finding)** — Built the head-to-head harness
  (3D truth surface, alpha-swept interval frontier, fixed-margin frontier, matched-
  violation delta). Synthetic test exposed that the frontiers can coincide when the
  setpoint problem is effectively 1-D or when low-uncertainty regions are not
  profitable -> interval-driven profit win is conditional and may be small. Robust
  fallback: conformal's guaranteed coverage without a priori uncertainty knowledge.
  Surfaced pre-DWSIM so the framing can adapt. 44 m3 tests green. Resume = run the
  z-campaign, close 3B.2, run 3B.3 on real data, then choose the headline.
- **2026-06-13 (3B.2 machinery)** — Conformal soft sensor built + demonstrated
  on a synthetic z-stand-in. Decisions: feed-z (unmeasured) + noise disturbance;
  normalized locally-adaptive one-sided conformal (the heteroscedastic mechanism
  — plain split = fixed margin = no win). NormalizedOneSidedConformal added to
  conformal.py; TwinSoftSensor + backoff_callable wire into solve_rto_surface.
  Coverage 0.896 over seeds (=0.90), heteroscedastic width, +6.6 USD/h preview
  with consistent surfaces. 42 m3 tests green. Pending the DWSIM z-campaign for
  real magnitude. Resume = z-campaign -> 3B.3.
- **2026-06-13 (3B.1 PASS)** — GPR surrogate over the twin built + gated.
  surrogate.py (bounded/seeded GP, reproducible) + rto_surface.py (generic
  grid solver accepting constant or adaptive back-off). GPR interpolates the
  15 twin points (R^2=1.0), is monotone, and reproduces the 3A optimum (profit
  within 1.4 USD/h, D* to 0.014, spec active, sensor-T in envelope). Honest:
  on this clean binary surface GPR ~= the quadratic; its payoff is variance +
  flexibility, banked for the 5-comp case and surrogate refinement. 275 green.
  CI fix: ruff I001 import-order in test_m3_rto.py (the toy-surface edit was
  black'd but not ruff'd) — fixed; lesson logged below. Resume = 3B.2.
- **2026-06-13 (3B scoping drafted)** — Phase 3A committed/closed; opened 3B with
  docs/module3/scoping-3b.md (D1-D6 option tables + asks). Verified M1
  components exist for the wiring (conformal engines + state_bus interval &
  setpoint slots). Key calls pending ratification: one-sided conformal UCB,
  M1-methodology-on-twin (not literal weights), profit-delta-at-equal-violation
  Pareto comparison, GPR surrogate with the 3A high-purity sampling caveat.
  No code this turn (decisions before code). Resume = ratify D1-D6 -> 3B.1.
- **2026-06-13 (G4 drafted — Phase 3A complete)** — ADR-013 (twin fidelity T1-T6
  + G1a/V1/V4/feasibility/optimum findings) and docs/module3/results.md sec3A
  written. Fixed the twin-validation.md path collision: selftest now writes
  twin-validation-selftest.md (gitignore that; un-ignore the real report).
  Phase 3A closed pending commit. Resume = 3B (the paper-2 contribution).
- **2026-06-13 (G2/G3 closed, 15 rows)** — run_015 re-run via fine-stepping
  failed V2 (1.4% mass-balance gap) — the high-purity/over-refluxed R=3.0,B=65.5
  point has no balance-closing steady state at the solver's tolerance and is
  initialization-path-dependent. Dropped it; ran G2/G3 on 15 rows: V1-V3 PASS,
  surface R^2=0.996 (x1.13 band), RTO optimum R*=2.70/D*=33.7 at sensor 101.4 C
  IN the M1 envelope (deterministic optimum is M1-valid). Profit gradient
  ~2.7-5.2 USD/h per 0.001 back-off. V2 earned its keep by catching the
  non-closing row. Flagged for 3B: GPR-over-DWSIM sampling needs continuation +
  mass-balance screening in the high-purity corner. Resume = G4.
- **2026-06-13 (G2 sweep + analysis)** — 16-run DWSIM sweep done (master
  reproduces G1c; spec-setter works). run_015 flagged BAD (cached duplicate) ->
  owner re-runs. V1 reframed to coverage semantics (all cold exits are also
  spec-infeasible; the only feasible exits are HOT high-R = the 3B motivation);
  check_envelope softened accordingly. Real-PR surface R^2=0.996 (x1.13 band,
  smoother than shortcut x1.74). RTO optimum R*=2.70/D*=33.7 lands at sensor
  T=101.4 C IN envelope -> deterministic optimum is M1-valid. Profit gradient
  ~3.3-5.5 USD/h per 0.001 back-off. Schema unified to lowercase; V4 skips on
  blank column. run_g2_analysis.py + 3 fit helpers added; 269 suite green.
  Resume = owner re-runs run_015 -> rerun validate_twin + run_g2_analysis on
  the full 16-row CSV -> G3 closeout.
- **2026-06-13 (G2 consumption built)** — Prepared the twin-CSV consumption
  pipeline in the sandbox ahead of the sweep: rto_nlp gains
  fit_ln_xb_surface_from_points (shared core) + fit_ln_xb_surface_from_csv;
  scripts/run_g2_analysis.py fits the ln(xB) surface on real PR xB, maps
  feasibility vs the 0.02 spec, and runs the RTO back-off sweep with profit
  gradient. Verified end-to-end on a shortcut-generated synthetic CSV (R^2 0.98,
  spec active at every back-off, gradient ~1.7-2.5 USD/h per 0.001); 5 new tests
  (29 m3 total, green). Awaiting the real DWSIM sweep CSV from Claude Code.
  Resume = run G2 sweep, then run_g2_analysis on the real CSV.
- **2026-06-13 (G1c PASS + twin earns its keep)** — run_g1c.py works via
  DWSIM.Automation3 (pythonnet 3.1.0, .NET Fx 4.8, ipis env). All temps + duty
  in band; product xB/xD are genuine PR. HEADLINE: master case xB=0.0243 > 0.02
  spec -> spec-INFEASIBLE on the rigorous twin (shortcut 0.0124 was optimistic);
  RTO feasible set shifts higher-R/lower-D, G2 will map it. xD near-miss is a
  non-issue (xD not a spec). DWSIM 9 won't expose per-stage compositions
  post-solve (thorough introspection confirmed) -> stage x is a Raoult sanity
  estimate, and V4 is DROPPED as superseded by G1a (avoids a circular
  Raoult-vs-Raoult check); G3 = V1-V3. Sensor stage locked at idx 5 (103.86 C).
  Housekeeping owed: delete scripts/_probe_*.py scratch; keep run_g1c.py.
  Resume = G2 sweep (refit ln(xB) surface on real twin xB).
- **2026-06-13 (G1c MCP dead -> Automation pivot)** — DWSIM MCP `load_case` is
  stubbed in the prebuilt DwsimWorker v0.1.0.0 (same root as the separator-only
  limit): the MCP cannot load a `.dwxmz`. MCP is therefore flash-only and done
  after G1a. Pivoted G1c/G2/G3 to a DWSIM.Automation pythonnet script that
  loads the GUI-built twin — the route scoping.md always anticipated, and it
  pulls the parked reproducibility item forward as the execution engine. G1c
  staged: runtime probe (pythonnet + DWSIM assembly) before any script;
  fallback = manual GUI readout. Script authored by Claude Code in-situ (live
  introspection beats sandbox-blind). Resume = G1c probe + run_g1c.py.
- **2026-06-13 (G1b PASS)** — DWSIM master case solved & validated. All four
  checkpoints in band (feed 87.09 / condenser 49.16 / reboiler 127.95 °C, duty
  609.3 kW); duty within 1.9% of the shortcut's 621 kW = independent twin
  confirmation. Pressure ramp 4.7→5.1 bar verified. Sensor stage = idx 5
  (Stage5, 103.82 °C), sole stage in the [100,112] envelope. Flagged: rigorous
  xB~0.02 at master vs shortcut 0.0124 (the gap the twin exists to capture).
  File saved. Resume = G1c (MCP load/run/read via Claude Code).
- **2026-06-13 (G1b UI mapping)** — Mapped DWSIM 9.0.5 column editor from GUI
  screenshots. Three corrections to the walkthrough, all load-bearing for
  G1c/G2 automation: (1) stages are 0-INDEXED (Condenser=0…Reboiler=8), feed
  idx 4 — earlier 1-indexed convention corrected; (2) condenser/reboiler
  pressure lives on the General tab as Condenser/Top Pressure + Column Pressure
  Drop (4.7 + 0.4 → 5.1 bar), not a per-stage grid; (3) the column is specified
  by Reflux Ratio (condenser) + Product Molar Flow = BOTTOMS (reboiler), so the
  RTO distillate handle D maps to bottoms = F − D (master 65.5 kmol/h), and the
  reboiler flow field defaults to mol/s (unit trap). Master-case values to set:
  R=1.5, bottoms=65.5 kmol/h, top P=4.7, ΔP=0.4. One connection error to clear
  before solve. Resume = solve master case, report 4 checkpoints.
- **2026-06-13 (G1a)** — PR-vs-Raoult flash validation run via DWSIM MCP
  (Claude Code, session 461a5c56). PASS: max bubble-T deviation +3.2 °C < 5 °C
  gate, mid-composition, vanishing at pure ends = mild liquid non-ideality PR
  captures (slight negative deviation from Raoult, gamma<1) — corrected the
  loose "positive bubble-pressure correction" wording from the run report.
  Worked the +3.2 °C offset through all checkpoint bands: C1 feed now ~86 °C
  on PR (VF=0 spec finds it; flag only >89), C2 unchanged, C3b window has
  slack, V4 predicted ~0.023 vs 0.15. Walkthrough bands annotated for PR
  basis. Resume = G1b (GUI column build).
- **2026-06-13 (later)** — **MCP execution path established; G1 re-planned.**
  Owner wired a DWSIM MCP server (34 tools) to Claude Code. Probe found the
  hard blocker: only `separator` unit type, no rigorous column — column must be
  GUI-built once (G1b) and saved as `.dwxmz`; all else MCP-automated. Plan
  improved: G1a now a PR-vs-Raoult flash cross-check (5-point envelope, gate
  |dev| ≤ 5 °C) done before any column; G2 collapses to a single
  `parameter_sweep` + `export_study_results`. SI-unit trap documented (MCP SI ->
  harness schema units, Claude Code converts). `optimize` tool ruled out (RTO
  stays in GEKKO). G1 split into G1a/b/c in the gate map + gate log. Parked: a
  DWSIM.Automation build script for twin reproducibility (decide at G4).
  Walkthrough doc updated throughout; resume = G1a in Claude Code.
- **2026-06-13** — **3A UNBLOCKED + SKELETON BUILT (G0).** Owner answered both
  asks (DWSIM installed; literature-default economics, plant figures later).
  Cited anchors locked (EIA/FRED: MB propane 0.750 USD/gal 2025; USGC gasoline
  ~2.10 flagged; industrial NG 5.50 USD/Mcf -> 6.28 USD/GJ steam; CoolProp
  property verification). STRUCTURAL FINDING: two-stream objective required
  (naive "C4 value - energy" leaves the spec inactive and back-off costless);
  committed form pins the optimum on the spec, gradient -1.9 USD/h per 0.001
  back-off. Twin decisions T1-T6 locked incl. N=8 (degenerate at realistic N).
  Delivered: module3_rto package (economics/column_model/rto_nlp), GEKKO NLP,
  validate_twin.py harness, 24 tests (suite 263 green), twin-spec-3a.md,
  dwsim-walkthrough-3a.md (gates G0-G4, checkpoints C1-C4, sensor-stage
  discovery protocol). Stale loose-ends block reconciled against the remote.
  Resume = G1 master case in DWSIM.
- **2026-06-03** — Created. Working agreement + project vision + full 1A/1B state
  (through the JITL head-to-head) + parked/deferred/owed ledger.
- **2026-06-03** — 1C framing decided (A+C). COSTEP abandoned; pivoted to
  Russell/Braatz FORTRAN. 3 TEP operating-mode datasets validated; TEP loader +
  physics features + tests. Target=XMEAS(40); θ≈5.
- **2026-06-04** — Part-A baseline done (recipe transfers; transfer gap −1.08/−1.30).
  Canonical mv-per modes fetched (supplementary, under-excited). 3-method migration
  COMPLETE: two-layer composition (migration + 1B bias-update); robust data-efficiency
  metric; **Yan ~10× + calibrated intervals (MAPIE discharged)**, OSBC ~3.3×, Luo ≡
  from-scratch (linear-source degeneracy, verified). Doc de-duplicated/rebuilt.
  Resume = Phase 1C writeup.
- **2026-06-05** — **Phase 1D.1**: from-primary conformal module
  (`evaluation/conformal.py`, 380 ln, 15 tests) — `SplitConformal`/`EnbPI`/
  `ACIConformal`+`select_gamma`, verified vs primaries (Gibbs Eq. 4, Xu Alg. 1,
  Barber 1−2α floor, Papadopoulos ICP rank). Synthetic drift check: split→0.403,
  ACI→0.899, EnbPI→0.832 post-shift (target 0.90). ADR-010 (from-primary over
  MAPIE; ACI primary). 4 conformal sources registered Tier-1. spec.md status
  synced (1C complete; 1D.1 added). Resume = **Phase 1D.1b** (coverage on real
  `tep_mode{1,2,3}` — needs bias-corrected residual arrays).
- **2026-06-05** — **Phase 1D.1b**: conformal coverage validated on the real TEP
  regimes (`scripts/conformal_eval.py`, pipeline + CSV paths, run against the real
  package). corrected+ACI regime-uniform **0.90 ± 0.003** (modes 1/2/3 × θ∈{2,5});
  raw split **0.847–0.957** (under mode1/2, over mode3); EnbPI 0.857–0.897, `s` flat
  (use s=1); ACI θ-robust. Real drift mild — synthetic ×3 collapse was a stress test;
  real case is cross-regime *inconsistency*. ADR-010 real-data addendum; results.md
  1D section populated. **Conformal debt fully discharged.** Resume = **Phase 1D.2**
  (serving stack: FastAPI + MLflow + Docker + CI).
- **2026-06-05** — **Phase 1D.2 DONE** (serving stack, ADR-011): `SoftSensorService`
  (two async flows over mutable state; delayed-label/stored-interval invariant) +
  FastAPI (`/predict` batch, `/label`, `/health`, `/metrics`, `/state`; mutation lock;
  lifespan snapshot) + `ModelBundle` loader (joblib interchange; MLflow registry/tracking
  optional + joblib fallback) + uvicorn entrypoint + `register_model.py` (fixture + real
  TEP) + lean Dockerfile + GitHub Actions CI. 49 unit tests (15 conformal + 13 service +
  11 api + 10 loader); CI green (pinned black/ruff on `src tests`, PYTHONPATH=src, +
  docker build/smoke); local `docker build`+run verified. Resume = **Phase 1D.3**
  (Streamlit dashboard over the serving API).
- **2026-06-05** — **Phase 1D.3 DONE**: Streamlit monitor over the live serving API
  (`serving/dashboard.py`, 9 tests; D1 HTTP-client, D2 synthetic+drift default / TEP
  replay optional, D3 band+coverage+metrics panels). Fixed: NaN->null/None over JSON in
  the metrics strip (regression-tested); Streamlit magic echo from a bare ternary; lazy
  streamlit imports keep the module CI-testable. 58 data-free tests; CI green. Resume =
  **Phase 1E (SECOM stress test)**; 1D.4/1D.5 stay gated (1D.5 after SECOM locates the
  linear sensor's breaking point).
- **2026-06-05** — **Phase 1E.1 DONE** (SECOM stress test, ADR-012): loader + label-free
  screen + audited VM-target selection + blocked-CV/one-SE elastic net + 1D.1b conformal
  protocol; 9 tests; reproduced exactly on owner machine vs canonical UCI bytes
  (1567x590, 104 fails, 4.54% missing). Result: test R2 raw -1.84 / corrected -0.16, yet
  corrected+ACI coverage 0.910/0.915 @ width 12.8 vs raw split 0.953 @ 20.2 —
  validity-without-accuracy; one-SE beat the p~n lottery (alpha*=10, 6/441 coefs).
  **1E.2 (temporal transfer) gate CLOSED** — no signal to migrate. Resume = **Phase 1F
  (writing & submission)**.
- **2026-06-10** — **Phase 1F.1 + 1F.2 DONE**: claims-to-evidence audit + outline
  (CACE framework framing; C6 corrected to within-TEP regime migration before drafting);
  evidence-freeze pipeline (argv-stamped JSONs + F3/F4/F5/F7 emitters + make_all +
  bench_latency). Frozen on owner machine: yan two-layer 10.0x both targets, luo exact
  degeneracy, osbc 1.0x/4.0x (supersedes 1C-era ~3.3x), SECOM/TEP coverage evidence,
  latency p50 1.23 ms. Resume = F2 ablation runner + F1 diagram, then 1F.3 Results.
- **2026-06-11** — **PHASE 1F CLOSED — submission package complete.** Results-first
  drafting from frozen evidence; §2.3 repositioned after the sweep refuted the
  novelty claim; references verified to title-page/publisher level (caught: Hou first
  name, Smith edition year, IM-OCP page conflict); elsarticle package compiles clean
  (38 pp, 0 undefined). Author-side: compile, read, submit. Resume = Module 3 scoping.
- **2026-06-12** — **Reviewer pass + Module 3 scoping opened.** Submission rebuilt
  (tables, unicode math, hypertarget purge, ChemE register; paper/*.tex authoritative);
  canonical-TEP WIP parked on `wip/canonical-tep`; Module 3 (RTO) scoping doc filed at
  `docs/module3/scoping.md` — five decisions D1–D5 option-scaled, awaiting
  ratification.
- **2026-06-12 (session end)** — **D1–D5 RATIFIED; 1→3 sequencing decided** (M2 =
  independent parallel filler). 3A blocked on two owner asks (DWSIM confirm +
  economics anchor). Submission upload + wip-branch push still pending owner-side.
  Resume = answer the two asks → 3A build (twin spec + validation harness + GEKKO
  skeleton).
- **2026-06-12 17:17** — **PAPER SUBMITTED TO CACE — CACE-D-26-00944.** Final polish pass (commit
  c0bb541) preceded upload; wip/canonical-tep parked on remote; dataset dir
  gitignored on main. SESSION CLOSED. Module 1 + Phase 1F fully complete. Next
  session opens at Module 3 / 3A, blocked only on the two owner asks (DWSIM
  confirm + economics anchor) — or at reviewer response, whichever arrives first.
- **2026-06-10** — **Freeze CLOSED + 1F.3 started**: F2 ablation (physics+u5 dominates;
  k=126 kitchen sink CV -1.60, worst -6.25 — out-of-sample-visible lottery) + F1
  scripted architecture diagram; all six figures from frozen evidence. Results draft v1
  (`docs/paper/sections/05_results.md`) transcribed from frozen JSONs, anchors audited.
