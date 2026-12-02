# N1 venue strategy (2026-09-28; decision record verified 2026-10-09)

## 1. The program's binding constraint is the editor's desk

Recorded outcomes across IPIS (sources: project memory; `docs/reviews/REVIEW_REGISTER.csv`):

| Paper | Venue / ID | Outcome | Reached reviewers? |
|---|---|---|---|
| M1 | CACE-D-26-00944 | Desk reject (scope, novelty) | No |
| M1 | JPROCONT-D-26-00618 | Reject after review (R1: major revision, "core idea is novel") | Yes |
| M2 | RESS, first two submissions | Desk rejects | No |
| M2 | JRESS-D-26-04700 | Major revision | Yes |
| M3 | JPROCONT-D-26-00565 | Desk reject (significance) | No |
| M3 | CACE-D-26-01040 | Reject | No |
| M3 | IEEE TCST 26-0876 | Prescreen reject, out of scope | No |
| M3 | fourth recorded rejection (ID not in memory) | Reject | No |
| M4 | ie-2026-03342s (IECR) | Desk reject (scope) | No |

9 rejections, 8 of them without a single reviewer. Both times a paper reached reviewers it
drew substantive, partly favourable engagement. The science is not what fails first; fit and
significance framing at the desk are. N1's venue choice is therefore designed against desk
rejection before anything else.

**Update 2026-10-09 (M2 session).** M2 (JRESS-D-26-04700) was accepted after one major revision
(R1 submitted 2026-10-07, accepted 2026-10-09 with no further changes). Of the two papers that have
reached reviewers, one is now accepted. The table above is left as recorded on 2026-09-28.

**Verified record, 2026-10-09 (M1 session, from the author's email).** The table above came from
project memory and has three errors: M4's CACE-D-26-01079 was desk-rejected on 2026-07-14 and is not
under review; M2 had one desk rejection (JRESS-D-26-04509, for the manuscript's structure), not two;
the unnamed fourth M3 rejection is CJCE 1404930 (2026-09-29, about 10 h after submission, no reasons
given). Corrected counts: 10 submissions decided, 8 at the desk (80 %), 2 reached reviewers (M1
rejected, M2 accepted). Dates, reasons and timings: `docs/reviews/REVIEW_LOG.md`, section "Program
decision record".

What the verified record changes for N1:
- **Form is a desk criterion, and fixing it worked.** The one desk rejection whose stated reason
  was presentational (M2: a theorem-proof structure judged wrong for an engineering readership) was
  fixed by restructuring, and that paper is the program's only acceptance. N1's core is an analysis
  (a dead-time loop, its stability limit, a noise-gain model), so it must be written
  engineering-first: the plant problem and what it costs, the tuning chart, validation on process
  data, with the analysis as the instrument rather than a theorem-led exposition.
- **Novelty or significance is the commonest desk reason** (4 of 8 desk decisions). The
  presubmission inquiry (Section 4) must state the one new result in a sentence and the plant
  decision it changes.
- **CACE: 0 of 3**, twice in identical terms (within aims and scope, insufficient novelty). Already
  excluded; now a firm rule for N1.
- **CJChE: a desk decision in about 10 h with no reasons** (M3). Removed as the N1 fallback
  (Sections 3 and 4) until a reason is known.
- **JPC stays first.** Apart from RESS it is the only venue whose editor sent an IPIS paper to
  review, and its four reviewers produced the register that N1 answers.

## 2. Rules

1. Evidence of fit, not topic similarity: the target must have published, in its last 24
   months, work on soft sensors with delayed or infrequent laboratory measurements, online
   calibration or uncertainty of soft sensors, or dead-time loops. Counted in Phase 5.
2. Presubmission inquiry before formatting: a short email to the handling or chief editor
   with title, a 150-word abstract and the fit rationale, asking whether the journal would
   consider it. General editorial practice, not a verified procedure of any specific journal.
3. Scopus or Web of Science Q1, subscription route with no publication charge, and the
   highest acceptance probability that satisfies both (M3's choice of CJChE shows the
   zero-cost criterion is the author's standing preference).
4. The decision waits for Phase 1: if F1 to F3 fire on process data, the paper's shape and
   venue change.
5. Silence is a decline: no reply within 14 days to a presubmission inquiry counts as a decline,
   and the next venue goes ahead. Proposed in Section 6 after JPC; ratified by Bien on 2026-11-30
   at 23:22 Manila.

## 3. Shortlist (fit judged from general knowledge; metrics verified in Phase 5 from each
journal's own pages, never aggregators)

| Journal | Fit to N1 | Risk | Program history |
|---|---|---|---|
| Journal of Process Control | Highest: soft sensors, laboratory delay, dead time; the cited lineage | Rejected the predecessor; requires disclosure and the editor's agreement to treat N1 as new work | M1 reviewed-reject; M3 desk reject |
| Control Engineering Practice | High: applied control, dead-time compensation, industrial tuning chart | None recorded | None |
| ISA Transactions | Good: dead-time compensation, process automation | None recorded | None |
| Canadian Journal of Chemical Engineering | Good: process systems and soft sensing; no charge | Desk decision in about 10 h, no reasons given | M3 desk reject (1404930, 2026-09-29); not recommended for N1 |
| IEEE TCST | Control-theoretic | M3 prescreened out of scope | Avoid |
| Computers & Chemical Engineering | Methods | Same desk wording twice: within scope, insufficient novelty | M1, M3 and M4 all desk-rejected (0 of 3); avoid for N1 |

## 4. Recommended sequence (after Phase 1 passes)

1. Presubmission inquiry to JPC, disclosing JPROCONT-D-26-00618 and stating that the new
   manuscript is a different claim that implements its reviewers' requested experiments
   (event-queue pairing comparison, matched controls, binomial intervals). Wait 14 days.
2. If declined or unanswered: presubmission inquiry to Control Engineering Practice.
3. Fallback: ISA Transactions (dead-time compensation, process automation), subject to the Phase 5
   checks. CJChE was removed on 2026-10-09 (Section 1, verified record).

## 5. Decision record, 2026-11-18

- **Step 1 done.** The JPC inquiry went to the Senior Editor who handled JPROCONT-D-26-00618 on
  2026-11-04, with a corrected resend on 2026-11-07 (`docs/reviews/REVIEW_LOG.md`). No reply by
  2026-11-18, 14 days after the first.
- **Step 2 replaced (decided by Bien).** Instead of an inquiry to Control Engineering Practice and
  another 14 days, a follow-up to the same editor names 25 November as the submission date, and
  N1 goes to JPC as a new manuscript unless she advises otherwise. The cover letter declares the
  predecessor and the inquiry. The follow-up was sent on 2026-11-19 at 02:04Z (10:04 in Manila).
- **Why JPC still leads.** M1 reached four JPC reviewers. Control Engineering Practice's aims
  expect practical results ("It is normally expected that practical results should be
  included") and a simulation shown to be representative (journal page,
  https://shop.elsevier.com/journals/control-engineering-practice/0967-0661, read 2026-11-18);
  N1's diagnosis appears only on the simulated plant, and on the debutanizer the delay did not
  raise the uninformative share.
- **The risk that remains.** JPC's Editor-in-Chief is Martin Guay (identified 2026-11-18 from a
  JPC decision letter), and the journal pre-screens every submission against its aims and scope.
  The cover letter therefore states the process-control contribution in its first paragraph: an
  integral loop with dead time, its stability limit, minimum-variance compensation and a
  performance benchmark in Harris's sense.
- **If JPC declines at the desk:** ISA Transactions (Section 4, step 3), after rule 1's 24-month
  fit count; Control Engineering Practice only with a plant case of the diagnosis.

## 6. Outcome at JPC and the next venue, 2026-11-30

**Outcome.** Submitted 2026-11-25 at 05:17Z; declined by the Editor-in-Chief on 2026-11-26 at
14:33Z, 1.4 days later, without reviewers. Reason, paraphrased: the results may be of interest, but
the technical development applies known techniques to well-characterized processes and makes no
significant contribution to process systems and process control. The letter is in the private
repo, `paper/submission_v1/DECISION_2026-11-26.md`.

**Diagnosis.** The verdict describes the paper as the paper describes itself. N1 claims "their
analysis and remedy under laboratory delay", not new control theory: it attributes the stability
limit to Levin and May (1976) and the compensation to Åström (1970), and its evidence is the
simulated Tennessee Eastman plant and the 2007 debutanizer data. The cover letter led with that
control content, as Section 5 planned, and a control journal's desk read it as known. In Section 1's
terms this is a fit failure, not a judgement of the science: nobody reviewed it. Claiming more
control novelty would be novelty inflation, which the program refuses. The remedy is a venue whose
readers value an analysis of a measurement method in practice.

**Record.** 11 decided submissions, 9 at the desk (82 %), 2 reviewed, 1 accepted. JPC let 1 of 3
past the desk; CACE 0 of 3. Novelty or significance is the stated reason in 5 of the 9 desk
decisions (`docs/reviews/REVIEW_LOG.md`, program decision record).

**Lesson.** Three emails to the predecessor's Senior Editor went unanswered (4, 7 and 19 November).
From a journal that had already declined this line of work twice, silence was the answer. Proposed
rule: no reply within 14 days to a presubmission inquiry counts as a decline. Ratified on
2026-11-30 as rule 5 (Section 2).

**Elsevier's transfer offer against rules 1 to 3.** Offer of 2026-11-26, reminder 2026-11-29, no
deadline stated; "Decline all" on the offer page stops the reminders. Charges as shown in the
offer, excluding taxes.

| Journal | Rule 3: no charge | Rule 1: fit in the last 24 months | Program history | Verdict |
|---|---|---|---|---|
| Computers & Chemical Engineering | Yes, subscription route | Soft sensors in scope | 0 of 3 past the desk (M1, M3, M4) | Excluded (Section 1) |
| Chemical Engineering Research and Design | Yes, subscription route | Not found in a first search | None | Possible, after a full count |
| Digital Chemical Engineering | No: gold open access, US$2,060 | Soft sensors yes (an industrial soft sensor, 2026) | None | Excluded by rule 3 |
| Results in Control and Optimization | No: gold open access, US$2,350 | Not counted | None | Excluded by rule 3 |
| Results in Engineering | No: gold open access, US$2,320 | Not counted | None | Excluded by rule 3 |

Elsevier waives a charge in full only when every author is in a Research4Life Group A country
(least-developed countries, or a total GNI of at most US$500 million). The Philippines is neither,
so the gold open-access routes would cost at least part of the charge.

**ISA Transactions, the fallback that Section 5 fixed, checked on 2026-11-30.**
- Rule 1 met. Chen, Wu, Dong and Hao, "A novel adaptive soft sensing framework for label delay in
  industrial data streams", ISA Transactions 174 (2026) 164-174, online 10 September 2025,
  doi:10.1016/j.isatra.2025.09.007: updating a soft sensor when the quality labels arrive late.
  Volume and pages from the ScienceDirect page's citation metadata, read 2026-11-30.
- Scope, from the journal's page (https://shop.elsevier.com/journals/isa-transactions/0019-0578):
  its measurement topics include inferential measurement and soft sensors. ISA's description of the
  journal says research articles are normally illustrated with simulations, and defines an
  "Analysis" article as a fundamental, mathematical analysis of a practice-relevant application or
  methodology, with its implications, recommendations and credible examples. That is N1's shape.
- Rule 3 met: a hybrid journal, so the subscription route costs nothing (open access is optional,
  US$3,950).
- Time: Elsevier's page for the journal gives 241 days from submission to acceptance.
- Q1, verified 2026-11-30: SJR 2025 1.458, best quartile Q1, 7th of 205 in Instrumentation
  (SCImago, computed from Scopus data).
- To read before formatting: ISA forbids entering its own intellectual property (its standards and
  publications) into AI tools. That concerns ISA's content, not an author's AI-assisted manuscript,
  but whether the journal adds anything to Elsevier's disclosure policy must be read in its Guide
  for Authors. Read 2026-11-30 (the Guide's PDF, from Bien): its section on generative AI is
  Elsevier's policy, a declaration in its own section before the references, and adds nothing on
  ISA's content. The program keeps ISA's publications out of AI tools all the same: Chen et al.
  was read from its abstract and highlights only.

**Related work that N1 does not yet cite**, found on 2026-11-30, to be read and positioned before
any resubmission:
1. Chen et al., ISA Transactions 2025 (above): label delay for point predictions and model updating.
2. Lee and Lee, "Adaptive Conformal Prediction for Full-Scale Plant pH Forecasting under Process
   Drift", Proceedings of the 15th Symposium on Conformal and Probabilistic Prediction with
   Applications, PMLR 329, 1043-1045 (2026): adaptive conformal intervals for a soft sensor on
   historical plant data. The closest real-plant application; to be read in full.
3. Diniz et al., "Enhancing Operational Safety with Conformal Prediction in Soft Sensors",
   IFAC-PapersOnLine 59(32), 84-89 (2025): conformal intervals for a soft sensor running in a PLC,
   with a sliding window.
4. Drift-aware multi-scale dynamic learning for soft sensing under label latency (sintering),
   arXiv 2604.09358 (2026).
The October sweep missed the first of these, although it falls within the sweep's window.
All four are cited in the ISA version's introduction (2026-11-30); none fires F4
(`LITERATURE_SWEEP_N1.md`, rows 58 to 61).

**Options put to Bien on 2026-11-30.** Nothing is built until he chooses (the ratify-before-building
rule).
- **A. ISA Transactions** (recommended). Before submitting: the four papers above; a first page that
  leads with the measurement problem and its deliverable, the tuning chart; a cover letter in the
  terms of ISA's "Analysis" category; ISA formatting. No new experiments.
- **B. CERD**, by the one-click transfer, after its 24-month fit count. The same text changes; the
  files carry over.
- **C. Plant data with documented laboratory delays first**, then Control Engineering Practice, which
  Section 5 allows only with a plant case. Weeks to months, and a data release.

Excluded: JPC (declined this work twice), CACE (0 of 3 at the desk), and the gold open-access
offers (rule 3).

**Decision, 2026-11-30 at 23:22 Manila.** Bien chose A ("Green A"), ratified rule 5 and sent ISA
Transactions' Guide for Authors. The submission is built in the private repo
(`paper/N1_SUBMISSION_SHEET_ISA.md`): a Research Article in the Analysis category under
double-anonymized review; an abstract of at most 125 words; an anonymized manuscript of at most 30
pages at 12-point Times (27 as built, 28 with every font at 12 points) and a separate title page;
numbered references with abbreviated journal titles; figures also as separate vector files; the
four works above; no new experiments, no change to any claim or number. The corresponding author
must register and submit with an institutional e-mail address (the Guide), which the program had
not yet used: the one input still missing.

## 7. Outcome at ISA Transactions and the transfer to Measurement, 2026-12-01

**Outcome.** Submitted on 2026-12-01 as ISATRANS-D-26-06260 (the receipt time is added from the
Editorial Manager e-mail when Bien sends it); declined by the Editor-in-Chief on 2026-12-01 at
01:37Z (09:37 Manila), without reviewers, for the journal's editorial capacity. The letter finds the work broadly within the journal's general scope, says that the editors expert in its topic are overloaded, and says that ISA Transactions will not consider it again within eight months, that is before 2027-08-01. The letter belongs in the private repo with the
ISA set (`paper/submission_isa_v1/`).

**Diagnosis.** A capacity decision says little about the manuscript, and a capacity letter cannot be told apart from a polite triage; the scope finding supports the measurement framing that the ISA version introduced. Nothing in the letter asks for a
change.

**Record.** 12 decided submissions, 10 at the desk (83 %), 2 reviewed, 1 accepted
(`docs/reviews/REVIEW_LOG.md`, program decision record).

**Elsevier's transfer offer, as shown in the decision e-mail.** Measurement (impact factor 6.1,
CiteScore 10.2, 7 days to first decision, open access US$3,480 or the subscription route at no
charge), Array, Results in Engineering (US$2,320), the International Journal of Electrical Power and
Energy Systems (US$4,190) and Ain Shams Engineering Journal (US$1,800). Measurement against the
rules: rule 3 met by the subscription route; rule 1 met by Meng et al., Measurement 289 (2026)
122647, a soft sensor with PID-guided conformal inference; Q1, SJR 2025 1.145 (SCImago). The other
four were not assessed further.

**Decision, 2026-12-01 at 22:18 Manila.** Bien chose the transfer to Measurement ("Green A"), with
quality before speed, and sent its Guide for Authors (printed 1 December 2026). Scope ratified the
same night: a full rewrite for the journal, no new runs; Word, single column; Scopus queries run by
the session. The Guide desk-rejects machine-learning papers that do not advance measurement science
in a measurement context, replicably and with specific metrics; it asks for the disciplined use of
the VIM and GUM terms and for a critical review of the state of the art in instrumentation and
measurement, and the cover letter must say how the paper meets these requirements. Other limits:
at most 30 pages, an abstract of at most 250 words, 1 to 7 keywords, double-anonymized review with a
separate title page, research data under the journal's Option C.

**What the rewrite changes.** No claim or number of the pre-registered study. The terms follow the
VIM and the GUM (the article's Section 2.1): the soft sensor is a measurement model, its interval
plays the part of a coverage interval for the reference result, the online update is an adjustment
and not a calibration, and the uninformative share is written UIS. Two discussion subsections are
new: what the interval covers, with a post hoc calculation labelled as such (the analyzer noise of
standard deviation 0.5 mol % is 38 to 61 % of the residual variance, so the intervals over-cover the
measurand under a Gaussian approximation), and the interval loop as part of the measuring system.
The introduction reviews the instrumentation and measurement literature on the uncertainty of
machine-learning measurement models. The tables and Figure 3 carry the UIS label, regenerated from
the unchanged evidence (`scripts/paper_n1/`). The private repo holds the plan and the submission
sheet (`paper/N1_MEASUREMENT_PLAN.md`, `paper/N1_SUBMISSION_SHEET_MEASUREMENT.md`).
