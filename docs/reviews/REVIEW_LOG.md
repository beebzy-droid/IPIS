# Review and correspondence log (IPIS program)

Public, factual record of every editorial event. Verbatim correspondence is kept out of
this public repository in the git-ignored `private/correspondence/`, because peer-review
reports are conventionally treated as confidential (general publication-ethics practice;
not verified as a specific journal rule). Each comment is captured as paraphrased,
structured data in `REVIEW_REGISTER.csv`.

Resolved 2026-10-09: the M2 response letter, which quotes both RESS reviewers verbatim, was
tracked from 2026-09-18 to 2026-10-09 and was removed from public git history by the rewrite
recorded in `HISTORY_REWRITE.md`. All peer-review material now lives in the private `ipis-papers`
repo (`docs/PAPER_LIFECYCLE.md`).

## Register summary (ISATRANS-D-26-06260, N1)

One record, `N1.E.2`: the Editor-in-Chief's capacity decision. Its answer is the transfer to Measurement (`docs/module1/VENUE_STRATEGY_N1.md`, Section 7).

## Timeline

Evidence levels: EMAIL (the email that carried the event; its header timestamp in UTC, written
MM-DD HH:MMZ), RECORDED (a dated repo or chat record), EM (an Editorial Manager status line pasted by
the author). The Date column is the Manila calendar date (UTC+8): the author's calendar and the
timezone of the repo's commits, so it can differ by one day from the UTC date in the Evidence column.
On 2026-10-09 the M1 session replaced every BOUND row with its email-header date from the author's
Gmail and added the M3 and M4 events this log was missing (THESIS_STANDARDS L10, L11).

| Date (Manila) | Evidence | Paper | Venue / ID | Event | Outcome |
|---|---|---|---|---|---|
| 2026-06-12 | EMAIL 06-12 09:26Z | M1 | CACE-D-26-00944 | Submitted | |
| 2026-06-16 | EMAIL 06-16 07:35Z | M3 | JPROCONT-D-26-00565 | Submitted | |
| 2026-06-17 | EMAIL 06-17 04:20Z | M3 | JPROCONT-D-26-00565 | Technical send-back | 12-15 pp cap in the Elsevier template |
| 2026-06-20 | EMAIL 06-20 13:22Z | M2 | JRESS-D-26-04509 | Submitted | |
| 2026-06-22 | EMAIL 06-22 14:13Z | M2 | JRESS-D-26-04509 | Technical return before review | Single-column format required; reformatted and resent |
| 2026-06-24 | EMAIL 06-23 21:01Z | M3 | JPROCONT-D-26-00565 | Desk decision | Rejected on significance, no reviewers; transferred to CACE |
| 2026-06-25 | EMAIL 06-25 04:46Z | M3 | CACE-D-26-01040 | Submitted (Elsevier transfer) | |
| 2026-06-26 | EMAIL 06-26 07:05Z | M2 | JRESS-D-26-04509 | Desk decision | Rejected without review. Reason given (paraphrase): a theorem-proof structure that does not suit the journal's engineering readership; a restructured resubmission was invited |
| 2026-06-26 | EMAIL 06-26 09:35Z | M4 | IECR ie-2026-03342s | Submitted | |
| 2026-06-28 | EMAIL 06-27 17:19Z | M1 | CACE-D-26-00944 | Desk decision | Rejected without review (scope, novelty); Elsevier transfer offered |
| 2026-06-30 | EMAIL 06-30 01:33Z | M1 | JPROCONT-D-26-00618 | Transfer submitted (reframed, 13 pp) | Under review (EM lists 2026-06-29 on its own clock) |
| 2026-06-30 | EMAIL 06-30 07:42Z | M4 | IECR ie-2026-03342s | Desk decision | Declined by the editor (paraphrase): sound, but not a fit for the journal's broad readership; ACS Omega transfer offered, not taken |
| 2026-06-30 | RECORDED | M2 | JRESS-D-26-04700 | Resubmitted after deliverable-first restructure | Under review |
| 2026-07-01 | EMAIL 06-30 19:13Z | M4 | CACE-D-26-01079 | Submitted (reframed after IECR) | |
| 2026-07-01 | EMAIL 07-01 10:04Z | M3 | CACE-D-26-01040 | Desk decision | Rejected without external review (paraphrase): within aims and scope, insufficient novelty |
| 2026-07-04 | EMAIL 07-04 15:29Z | M3 | IEEE TCST 26-0876 | Submitted | |
| 2026-07-14 | EMAIL 07-14 07:02Z | M4 | CACE-D-26-01079 | Desk decision | Rejected without external review (paraphrase): within aims and scope, insufficient novelty. Transfer reminders followed to 08-04; no appeal or resubmission |
| 2026-07-14 | EMAIL 07-14 10:09Z | M3 | IEEE TCST 26-0876 | Returned to author (v1) | Author list and figure labels to fix; one resubmission allowed |
| 2026-07-23 | EMAIL 07-23 14:03Z | M3 | IEEE TCST 26-0876 | Revised version (v2) received | |
| 2026-07-25 | EM | M1 | JPROCONT-D-26-00618 | Status date | Under review |
| 2026-07-26 | EMAIL 07-25 20:49Z | M1 | SSRN 7181724 | Preprint registered through the journal's preprint service | doi:10.2139/ssrn.7181724; added to the author's ORCID record 2026-07-26 |
| 2026-07-27 | EMAIL 07-27 09:19Z | M1 | n/a | Unsolicited invitation (sender domain researchnexis.com; journal ISSN 2998-8713), two days after the SSRN listing | Not engaged (THESIS_STANDARDS S6) |
| 2026-08-09 | EMAIL 08-08 22:13Z | M2 | JRESS-D-26-04700 | Decision after review, 2 reviewers | Major revision (9 major + 3 minor comments) |
| 2026-08-11 | EMAIL 08-10 18:27Z | M1 | JPROCONT-D-26-00618 | Decision after review, 4 reviewers | Rejected; R1 major revision, 3 reject |
| 2026-08-11 | EMAIL 08-10 18:28Z | M1 | JPROCONT-D-26-00618 | Elsevier transfer offer for the rejected manuscript; reminders to 2026-09-01 | Not exercised: N1 is a new manuscript, not a transfer |
| 2026-08-29 | EMAIL 08-28 22:34Z | M3 | IEEE TCST 26-0876 | Decision (v2) after preliminary evaluation by the Editor-in-Chief | Prescreened-rejected, out of scope; final |
| 2026-09-07 | RECORDED | external | arXiv 2609.07251 | El Halabi and Brandt, delayed-feedback ACI | Removes one candidate contribution |
| 2026-09-28 | RECORDED | M1 | n/a | Audit A1-A12 closed; register; N1 ratified; Phase 0 code-ready | Phase 0 in progress |
| 2026-09-28 | EMAIL 09-28 06:24Z | M3 | CJCE 1404930 | Submitted | |
| 2026-09-29 | EMAIL 09-28 16:34Z | M3 | CJCE 1404930 | Desk decision, about 10 h after submission | Not considered for publication; no reasons stated; Wiley Transfer Desk offered |
| 2026-10-07 | RECORDED | M2 | JRESS-D-26-04700 | R1 submitted (Word manuscript, marked-up PDF, response letter) | |
| 2026-10-09 | RECORDED | M2 | JRESS-D-26-04700R1 | Decision | **Accepted**, no further revisions; to production |
| 2026-10-09 | RECORDED | M1 | n/a | Phase 0 closed: lag provenance frozen as evidence (R4.5 closed), delayed-ACI library reproduced on Windows (11 tests) | Phase 1 pre-registration drafted and independently checked. A pre-data pilot shows the white-noise loop model misses the infinite-interval share at every persistence level and sd(alpha) at autocorrelation 0.9 or more, so a claim amendment (D-P1.1) awaits ratification |
| 2026-10-13 | RECORDED | M1 | n/a | D-P1.1 to D-P1.6 ratified (claim N1'); training-split pre-check committed (98ac681): debutanizer label not held, theta_doc = 3; residual lag-1 autocorrelation 0.970, IACT 62.4 | Elevation proposed (D-P1.7: delay-compensated calibration, N1'', with SPCI and conformal PID as baselines and the rules F5b, F6 and F7). TEP feasibility: the Phase-1C excitation trips many runs within 100 h, so D-P1.8 replaces D-P1.4. The power analysis recalibrates F5 (D-P1.9). Three independent checks corrected the trip detector, the seed rule, an in-sample pilot ratio, the prior-art positioning and the rules F4, F5 and F7. All three decisions await ratification |
| 2026-10-17 | RECORDED | M1 | n/a | TEP random numbers: in IEEE double precision the simulator's generator repeats within 0.55 to 141 h (within 100 h for 41 of the 58 seeds in the source), and different seeds share its cycles (`docs/paper/evidence/tep_rng_check.json`) | D-P1.8 amended before ratification: each TEP run draws from its own MRG32k3a stream; 15 trip-free streams qualified (`docs/paper/evidence/tep_seed_qualification.json`). A fourth independent check reproduced the diagnosis, the replacement and the record |
| 2026-10-20 | RECORDED | M1 | n/a | D-P1.7 to D-P1.9 ratified as drafted on 2026-10-17 (claim N1''; TEP stream design; F5 recalibration), after the bundle's checks passed on the author's machine | Scopus and Web of Science F4 sweep issued (12 + 10 queries, `LITERATURE_SWEEP_N1.md`). Before the freeze: the author's byte-for-byte check of the 15 TEP runs and the baseline configurations (pre-registration Appendix A) |
| 2026-10-20 | RECORDED | M1 | n/a | F7 baselines implemented and reproduced: SPCI and conformal PID at the label horizon match their authors' code bit for bit, and the authors' code reproduces the published tables (`docs/paper/evidence/baseline_reproduction.json`) | A fifth independent check (two passes) found that the first Appendix A's rules, not the method, would have decided F7: its tuning rule alone made conformal PID 8 to 21 % wider than the compensated loop, its Theta scorecaster another 5 to 8 %; the revised replay started conformal PID cold; and F7's coverage band is worth up to 11 % of width. Appendix A revised: four baselines count in F7, conformal PID starts from the loop's seed and is tuned by a replay analogue of F7's criterion (D-P1.10, proposed); coverage-matched F7 (D-P1.11, proposed). Synthetic dry run of the F7 design: no baseline meets F7; three within -2.8 to +2.0 % of the loop's width at its coverage. Section 4 corrected: conformal PID's COVID experiment ran with delayed feedback; F4 (iii) screened against Table 1, Sec. 3.3 and Figs. 2, 9, 10, does not fire |
| 2026-10-22 | RECORDED | M1 | n/a | The author's build reproduced the 15 chosen TEP runs byte for byte. Scopus and Web of Science F4 sweep screened: 533 records, 377 unique (`docs/module1/sweep/`) | F4 (i) and (ii) do not fire. F4 (iii) fires on its local-coverage clause: Wang and Hyndman (arXiv 2410.13115) compare a delayed P + I loop with and without a residual forecast on rolling-window coverage. D-P1.12 proposed (claim 2'). P2's bound re-attributed to the same paper; Section 3D narrowed to the unreported short cycles, as the precision loss is Kitchin's (2026) |
| 2026-10-27 | RECORDED | M1 | n/a | D-P1.10 to D-P1.12 ratified. Second sweep batch (S4, W9, W10) and a first Google Scholar pass (48 results) screened: no verdict changes (`LITERATURE_SWEEP_N1.md`, rows 33 to 38) | A third pass of the fifth check (pre-registration A.9) found nothing critical. It found that claim 2' had no rule that could reject it, and that the stated direction of the Gaussian coverage scaling's bias was half right. D-P1.13 (rule F8) and D-P1.14 (a sensitivity report beside F7) proposed on 2026-10-28; the freeze waits for them |
| 2026-10-28 | RECORDED | M1 | n/a | D-P1.13 and D-P1.14 ratified. Third sweep batch (the citing sets of W9 and W10: 116 records, 5 new) and the seven texts still due read, for R073 the thesis in place of the chapter: no verdict changes (`LITERATURE_SWEEP_N1.md`, rows 39 to 44) | A conformal PID-type soft sensor without laboratory delay is published (Meng et al. 2026, sulfur recovery unit), so the process claim is the analysis and the remedy under laboratory delay, not the conformal soft sensor (`LITERATURE_SWEEP_N1.md`, P13). A focused check of the day's changes (pre-registration A.10) found nothing critical and one gap in the rules: what prior art found after the freeze removes from claim 2' |
| 2026-10-29 | RECORDED | M1 | n/a | D-P1.15 ratified: prior art that the screens still due find after the freeze removes from claim 2' only the part it covers. Phase 1 protocol frozen (pre-registration Section 10, tag `n1-phase1-freeze`) | Next: the author generates the 15 TEP runs; the Phase 1 runner is implemented |
| 2026-11-04 | EMAIL 11-04 15:42Z | N1 | JPC, presubmission | Inquiry to the handling Senior Editor of JPROCONT-D-26-00618 (the text before its independent check) | No reply |
| 2026-11-08 | EMAIL 11-07 20:00Z | N1 | JPC, presubmission | Corrected inquiry resent: freeze, width-ratio and coverage statements corrected; the predecessor's decision dated by month only | No reply by 2026-11-18 |
| 2026-11-18 | RECORDED | N1 | JPC | Venue decided by the author: JPC, after a follow-up naming 25 November as the submission date (`docs/module1/VENUE_STRATEGY_N1.md`, Section 5); author block of 2026-11-18 (`docs/AUTHOR.md`) | Follow-up drafted; the author sends it |
| 2026-11-19 | EMAIL 11-19 02:04Z | N1 | JPC, presubmission | Follow-up sent in the thread of the corrected inquiry: submission through Editorial Manager on 25 November as a new manuscript unless the editor advises otherwise | No reply when checked at 10:25 in Manila |
| 2026-11-25 | RECORDED | N1 | JPC, presubmission | No reply to the inquiries of 4 and 7 November or to the follow-up of 19 November; Zenodo DOI 10.5281/zenodo.24357752 reserved for the evidence deposit built from tag `n1-jpc-submission` (13f602f) | Submission as a new manuscript on 25 November, Word files as the journal's system asks |
| 2026-11-25 | EMAIL 11-25 05:17Z | N1 | JPC, JPROCONT-D-26-01273 | Submitted through Editorial Manager as a new manuscript, 13:17 Manila. The acknowledgement names Professor Martin Guay as the handling editor, which is the ingest queue's entry and may be reassigned | Under review. The predecessor's Senior Editor never answered the three presubmission emails |
| 2026-11-25 | RECORDED | N1 | Zenodo | Evidence deposit published (10.5281/zenodo.24357752) and its files replaced the same day with the N1-only archive, the first build having held the whole repository (`docs/module1/ZENODO_N1.md`, Section 5) | Record verified: 4 files, 19.4 MB, archive 3.5 MB. DOI unchanged |
| 2026-11-30 | EMAIL 11-26 14:33Z | N1 | JPC, JPROCONT-D-26-01273 | Desk decision by the Editor-in-Chief, 1 d 9 h after submission (paraphrase): the results may interest readers, but the technical development applies known techniques to well-characterized processes and makes no significant contribution to process systems and process control; every submission is pre-screened against the aims and scope | Rejected without review. Elsevier offered transfer to CACE, Results in Control and Optimization, Results in Engineering, CERD and Digital Chemical Engineering (reminder 11-29); not exercised. Next venue: `docs/module1/VENUE_STRATEGY_N1.md`, Section 6 |
| 2026-11-30 | RECORDED | N1 | ISA Transactions | Bien chose option A of the venue strategy, ISA Transactions, at 23:22 Manila, ratified rule 5 (no reply within 14 days to a presubmission inquiry counts as a decline) and sent the journal's Guide for Authors | Submission prepared in the private repo (`paper/N1_SUBMISSION_SHEET_ISA.md`); waits for the institutional e-mail the Guide requires of the corresponding author |
| 2026-12-01 | EMAIL 12-01 01:37Z | N1 | ISA Transactions, ISATRANS-D-26-06260 | Desk decision by the Editor-in-Chief (paraphrase): declined without reviewers because the editors expert in the topic are overloaded; the work falls broadly within the journal's general scope; ISA Transactions will not consider it again within eight months (before 2027-08-01). Transfer offered to Measurement, Array, Results in Engineering, the International Journal of Electrical Power and Energy Systems and Ain Shams Engineering Journal | Submitted the same day; the receipt time is added from the Editorial Manager e-mail. Letter in the private repo |
| 2026-12-01 | RECORDED | N1 | Measurement | Bien chose the transfer to Measurement at 22:18 Manila and sent its Guide for Authors; scope ratified: a full rewrite for the journal's metrology requirements, no new runs, Word single column | Rewrite in the private repo (`paper/N1_MEASUREMENT_PLAN.md`); venue record `docs/module1/VENUE_STRATEGY_N1.md`, Section 7 |

## Program decision record (verified 2026-10-09 from email headers; N1 added 2026-11-30 and 2026-12-02)

| Outcome | Submissions |
|---|---|
| Decided at the desk, no external reviewers | 10: M1 CACE-D-26-00944; N1 JPROCONT-D-26-01273, ISATRANS-D-26-06260; M2 JRESS-D-26-04509; M3 JPROCONT-D-26-00565, CACE-D-26-01040, IEEE TCST 26-0876, CJCE 1404930; M4 IECR ie-2026-03342s, CACE-D-26-01079 |
| Reached reviewers | 2: M1 JPROCONT-D-26-00618 (rejected after 4 reviews, 41.7 days to decision); M2 JRESS-D-26-04700 (major revision after about 40 days, then accepted) |

The first eight desk decisions took a median of 6.9 days (range 0.4 to 55.3; the TCST figure
includes a return for author-list and figure fixes); N1's took 1.4 days at JPC and less than a day
at ISA Transactions. Reasons given at the desk,
paraphrased: novelty or significance 5 (M1 CACE, N1 JPC, M3 JPC, M3 CACE, M4 CACE); scope, fit or
readership 3 (M1 CACE, M3 TCST, M4 IECR); the manuscript's structure 1 (M2 04509); none stated 1
(M3 CJCE); editorial capacity 1 (N1 ISA). M1's CACE letter gave two reasons, so the counts sum to 11. By venue: CACE 3 submissions
and 3 desk rejections, twice in the same terms (within aims and scope, insufficient novelty); JPC 3
(2 desk, 1 reviewed); RESS 2 (1 desk, 1 accepted); ISA Transactions 1 (1 desk). In all: 12 decided, 10 at the desk
(83 %), 2 reviewed, 1 accepted. M5 has never been submitted: no journal sent a submission email for its title.

## Register summary (JPROCONT-D-26-00618 plus CACE)

42 records: 11 critical, 23 major, 7 minor, plus the editor decision.
Proposed dispositions under N1: 13 FIX, 10 RESCOPE, 6 REWRITE, 5 REPORT, 5 EXPERIMENT,
1 CLARIFY. Status of every record is `open` until its evidence artifact is committed.

## Register summary (JPROCONT-D-26-01273, N1)

One record, `N1.E.1`: the Editor-in-Chief's desk decision. Its answer is a venue, not a revision (`docs/module1/VENUE_STRATEGY_N1.md`, Section 6).

## Register summary (JRESS-D-26-04700, M2)

Two editorial decisions (major revision; accept) and 12 reviewer comments (R1: 5; R2: 4 major and
3 minor), rows `M2.*` in the register. All 12 were answered in R1 and the paper was accepted, so
every M2 row is `closed-accepted`. For M2 rows the `proposed_disposition_N1` column records the
disposition actually taken in R1 (it was named for M1's N1 plan) and `evidence_artifact` names the
script or section that carries the answer. Disposition mix: 7 EXPERIMENT (one with RESCOPE, one with
FIX), 4 REWRITE, 1 REPORT. Two comments rated critical by us: R1.5 (within-unit dependence),
which invalidated every number in Section 5 and was answered by recomputing all of it, and R2.M1
(no externally authored dataset), answered with the C-MAPSS case study.

What the M2 record adds to the program evidence: a paper that reached reviewers was accepted after
one round, and the response letter volunteered two errors found during the revision. The full
evidence trail is `docs/module2/revision/REVISION_LOG.md` in the private `ipis-papers` repo.

## How to use the register

- A comment closes only when `evidence_artifact` points to a committed file (figure,
  evidence JSON, or manuscript section) that answers it.
- RESCOPE is a disposition, not an escape: the reason is recorded, and the component may
  return in a later paper with the comment addressed.
- The next submission's cover letter and any response document are generated from this
  register, so no comment is answered from memory.
