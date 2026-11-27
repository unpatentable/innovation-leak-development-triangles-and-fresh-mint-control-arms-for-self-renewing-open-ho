# Leak Development Triangles and Fresh-Mint Control Arms for Self-Renewing Open Homework Banks

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Open Educational Resources](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=open-educational-resources)

---

### Why We Invented This Technology
College students who must buy single-use access codes to submit graded homework are the ones harmed: in US surveys about 75-80% face a required code at roughly $93-$100 per course, and PIRG found 17-21% skipped buying one (30% among those with unreliable internet), which means forfeiting graded work. That is plausibly several million US students a year, with first-generation students reporting more grade damage (35.8% vs 25.6%), and if nothing changes they keep paying about three times what they consider fair for the right to hand in homework. Honest sizing: the lock is mainly bundling, copyright and proprietary item banks; my search did not confirm the specific patents on adaptive-mastery and algorithmic question-generation engines (e.g. ALEKS, MyLab), so the patent share is an assumption to verify, and the harm is academic and financial rather than life-threatening.

### The Innovation
## Abstract
This concept treats an open, algorithmically generated homework bank as an insurer's balance sheet. Every assignment randomly issues a small share of items from never-exposed "fresh-mint" variant strata, giving a control-arm estimate of how much circulating solutions inflate success on older strata. These excess-correct counts fill actuarial loss-development triangles indexed by mint cohort and cumulative exposure. Bornhuetter-Ferguson projection forecasts compromise that has occurred but is not yet observable. A solvency rule then discounts suspect evidence in the mastery engine, retires failing strata, and triggers automated minting so a sealed reserve never runs out. The result is a free item bank whose integrity is measured, forecast and reported to instructors.

## Background & Prior Work
Open generators already exist: WeBWorK, MyOpenMath/IMathAS, PrairieLearn, STACK and Numbas randomize parameters per student. None measures or forecasts how far its variants have been compromised, so instructors must take integrity on faith.

Psychometrics has compromise detection for fixed high-stakes pools:
- Veerkamp and Glas (2000) apply CUSUM monitoring to item statistics.
- Later work uses sequential moving averages of proportion correct plus response time ([Psychometrika 2017](https://link.springer.com/article/10.1007/s11336-017-9596-3)).
- A CAT detector uses an explicit leakage parameter ([PMC6499181](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6499181/)).
- Automatic item generation practice traces a compromised item to its siblings and regenerates them procedurally ([Frontiers 2022](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2022.853578/full)).

These methods detect drift per item after the fact, against the item's own history. None uses a randomized unexposed control, none forecasts compromise for young items from older cohorts' development patterns, and none couples the forecast to replenishment. This concept adds those three elements.

## Competitive Landscape & Strategic Edge
Pearson MyLab/Mastering, Cengage WebAssign, McGraw Hill ALEKS/Connect and Wiley's platforms sell access codes at roughly $93-$100 per course (figure from the problem statement). Their moat is a large curated bank plus an implied promise of integrity that they do not quantify. Open platforms match the generation technology but not that assurance.

The blind spot is that generation makes guaranteed-unexposed items nearly free. Fixed-pool testing can never afford a permanent randomized control arm, but a generated bank can. Once compromise is a measured quantity with a development pattern, standard property-casualty reserving mathematics applies directly. An open bank can then publish a per-assignment integrity statement.

## Core Concept
**Units and sealing.** A *template* is a learning objective with a generator. A *stratum* is a structural isomorph of that template with its own parameter-to-answer map (different unknown, context or solution path). A *variant* is one seeded instance. Strata are minted in cohorts and kept in a sealed reserve, encrypted at rest and readable only by the grading runtime. A SHA-256 commitment to each stratum is published at mint, and the source is released under an open licence when the stratum retires. Variant seeds are HMAC-SHA256(course_key, student_id ‖ slot_id), so issuance is deterministic and auditable.

**Underwriting at mint.** Each stratum gets a rating class from automated attacks. Thresholds below are design defaults.
1. *Capacity.* H is log2 of the distinct answer classes over 10^5 sampled seeds. Require H ≥ 12 bits.
2. *Formula-recovery cost.* Run open-source symbolic regression (for example PySR) on m = 2, 4, …, 256 parameter-answer pairs. n_SR is the smallest m whose recovered expression grades correct on at least 95% of 1,000 held-out seeds. This approximates how many pooled student variants are needed to build a shared "spreadsheet solver". Class A is n_SR > 256, class B is 16-256, class C is below 16.
3. *Machine solvability.* s is the first-attempt success rate of an open-weight LLM panel on 50 variants. It is reported to instructors and not used as a leak signal.
4. *Key verification.* The answer key is checked by an independent solution path (CAS versus numeric) on 1,000 seeds. Zero disagreements bound the defect rate below about 0.3% at 95% confidence (rule of three).

**Fresh-mint control arm.** For each student-slot, a keyed hash sends a fraction p_c (0.10-0.20) to a stratum still in its *select period*, meaning cumulative exposure below e_0 (200-2,000 issuances). The rest go to seasoned strata. Only first attempts enter measurement. The model is Rasch: logit P = θ_s − b_k.
- Student ability θ_s is estimated only from control-arm responses.
- Stratum difficulty b_k is frozen from that stratum's own select period.
- For a seasoned response x with honest prediction p, the excess-correct contribution is u = (x − p)/(1 − p).

Under the mixture P_obs = κ + (1 − κ)p, the expectation of u is κ, the share of responses assisted by circulating stratum-specific solutions. Because assignment is randomized, ability and generic tool use cancel between arms. Only stratum-specific leakage remains.

**Leak development triangle.** Rows are mint cohorts i, pooled by rating class. Columns are cumulative-exposure bands E_j (250, 1k, 4k, 16k, 64k issuances), so exposure is the base, as in ratemaking. The cell C_{i,j} is the sum of u through band j.
- Volume-weighted development factors are f_j = Σ_i C_{i,j+1} / Σ_i C_{i,j}.
- The cumulative factor is F_j = Π_{k≥j} f_k.
- Young cohorts have C near zero, which makes chain-ladder unstable, so ultimates use Bornhuetter-Ferguson: Ĉ_{i,J} = C_{i,j} + (1 − 1/F_j)·E_J·κ₀(class). The a priori share κ₀ comes from the underwriting class.
- The forecast next-band share is κ̂_next = (Ĉ_{i,j+1} − C_{i,j}) / (E_{j+1} − E_j).
- Per-stratum estimates are Bühlmann-Straub blends: κ̃_k = Z_k·κ̂_k + (1 − Z_k)·κ̂_cohort, with Z_k = n_k/(n_k + k) and k the ratio of within-stratum to between-stratum variance.

"Reported claims" add case-level evidence to the triangle. One source is crawler hits on posted solutions. Another is *wrong-seed signatures*, where a submission matches the key of a different issued seed in the same stratum, tested against the chance-collision rate.

**Solvency controls.** Three actions follow from the forecast.
1. *Evidence discount.* The mastery engine (Elo/Rasch-style) weights a correct response by its posterior probability of being honest, w = (1 − κ̃)p / (κ̃ + (1 − κ̃)p). The update is θ ← θ + K·w·(1 − p) for correct and θ ← θ − K·p for incorrect, with K between 0.1 and 0.4 logits.
2. *Retirement.* A stratum is retired and its source published when κ̃_next exceeds κ_max (default 0.05).
3. *Reserve capital.* Bootstrap the triangle at least 1,000 times to get the distribution of retirements within the mint lead time τ (default 30 days). The sealed reserve per template must cover the 99.5th percentile, by analogy with Solvency II. A shortfall triggers the mint pipeline: generation, underwriting attacks, key verification and reviewer sign-off.

**Instructor interface.** Each assignment's LTI 1.3 grade return carries an integrity statement. It gives the estimated leak-assisted share with a bootstrap interval, the machine-solvability class, and the reserve status.

## Physics & Logical Feasibility
The mechanism is statistical and its power can be computed. With honest success of 0.6 and κ of 0.05, the observed rate rises by 0.02. At 5,000 first-attempt responses the sampling standard error is about 0.007, roughly a 2.9σ signal. Baseline error from a 200-response select period is about 0.035, which is too coarse for a single stratum. Averaged over 50 strata in a cohort it falls to about 0.005. That is why estimation is done at cohort level with credibility shrinkage, the same remedy actuaries apply to sparse individual risks.

Ability from about 45 control items has a standard error of at least 0.30 logits, which is adequate for group-level residuals.

Critical assumptions:
- Leakage is stratum-specific.
- Development patterns are similar across cohorts within a rating class.
- Select-period strata are effectively unexposed. Leaks during the select period bias κ downward, so estimates are conservative.

## Implementation Readiness & Key Constraints
All components exist: PrairieLearn-style or WeBWorK-style generators, SymPy, PySR, open-weight LLMs, PostgreSQL event stores, LTI 1.3, and R/Python chain-ladder libraries.

Roadmap (estimates):
- Months 0-9: stratum schema, sealed reserve, keyed issuance, underwriting harness.
- Months 6-18: control-arm estimator and triangle engine, validated on simulated leak processes and on historical open-platform logs where obtainable.
- Months 12-30: pilots in two or three high-enrolment OpenStax-aligned courses, with mint pipeline tuning.

A team of eight to ten over 30 months, plus hosting and content review, fits an estimated $3.5-4.5 million, under the $5 million ceiling.

Key dependencies are enough multi-institution volume to populate triangles, a governance body to hold sealing keys, and enough structural isomorphs per template (target at least 20 circulating plus reserve).

## Utility & Purpose
The problem statement reports that roughly one in five US students skip required access codes at direct cost to their grades. Open textbooks cannot displace the bundle without trusted graded homework. This engine supplies the missing assurance: a free bank that measures its own compromise, forecasts it, discounts doubtful evidence and replenishes itself without a publisher's security staff. Beneficiaries are students, instructors adopting open textbooks, community colleges, and existing open platforms, which could adopt the engine as a module. The first use cases are gateway courses in algebra, calculus, statistics, physics and chemistry.

## Potential Applications & Impact
- Certification and licensure practice banks could use the same control arm.
- Corporate training assessments and K-12 formative platforms face the same sparse-data compromise problem.
- Any generated-content system could use the symbolic-regression attack-cost rating as a general pre-release security metric for parameterized items.
- The published triangles would be a new open dataset describing how assessment content leaks as exposure accumulates.

The longer-term effect is on what "trusted" means. Integrity becomes a published, auditable number in place of a vendor's assertion. That removes a quality argument for paid bundles and may push commercial vendors to publish comparable figures. It also gives assessment researchers a standing randomized experiment in every course.

## Market/Adoption Feasibility (If Applicable)
Marginal cost is dominated by commodity hosting and periodic minting compute. The per-student cost should be a small fraction of an access code, though this is an unvalidated estimate that pilots must confirm. Adoption runs through LTI 1.3 into Canvas, Moodle, Blackboard and D2L, and through alignment with OpenStax and LibreTexts tables of contents. Consortium or institutional membership can fund operations. Barriers are instructor switching costs, accessibility conformance, breadth of initial coverage, and the cold-start period before triangles mature. During cold start, underwriting priors and Bornhuetter-Ferguson carry the estimates.

## Risk & Counterarguments
- **Generic solvers are invisible to the control arm.** A student who uses an LLM succeeds equally on fresh and seasoned strata. The system reports machine solvability but cannot prevent this. Commercial platforms share the limit ([arXiv 2503.05760](https://arxiv.org/pdf/2503.05760)).
- **Sealing delays openness.** Sealed-until-retirement strata are only open after a delay. The commitment-and-release scheme mitigates this but does not remove the tension.
- **Development patterns may shift.** A new sharing channel would violate the chain-ladder assumptions.
- **Control and seasoned students face different strata.** This requires difficulty parity checks.
- **Privacy.** Response logging must meet FERPA and GDPR.
- **Misuse.** κ estimates are group-level and must never be used as individual misconduct evidence.

## Open Questions & Future Research Directions
- Is exposure or calendar time the better development axis, or a two-factor model?
- Do Mack-type or over-dispersed Poisson bootstraps describe the uncertainty adequately?
- What control fraction p_c best trades measurement power against reserve consumption?
- Does the n_SR class actually predict observed leak development?
- How reliably can automated minting produce true structural isomorphs?
- An optional embodiment adds instructor-proctored anchor items as a second control arm. This would estimate generic-solver reliance but adds classroom logistics.
- Extending the method to free-response and proof items is open.
- Federated triangles that pool across independent deployments without sharing student records are a further direction.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The closest prior art is sequential compromise detection for fixed pools: Veerkamp and Glas (2000), the [Psychometrika 2017](https://link.springer.com/article/10.1007/s11336-017-9596-3) sequential procedure, and the leakage-parameter detector in [PMC6499181](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6499181/). Sibling-regeneration practice in automatic item generation is also close ([Frontiers 2022](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2022.853578/full)).

Four elements are new relative to these:
1. A permanent randomized zero-exposure control arm.
2. Exposure-indexed loss-development triangles with Bornhuetter-Ferguson forecasting of not-yet-observable compromise.
3. Symbolic-regression attack cost as an underwriting prior.
4. A 99.5th-percentile reserve rule that drives minting.

Three searches found no actuarial-psychometric crossover. That is limited evidence, not proof of absence.

## References & Prior Art Checks
From recall:
- Veerkamp & Glas (2000), J. Educational and Behavioral Statistics.
- Glas & van der Linden (2003), item cloning in CAT.
- Sympson & Hetter (1985), exposure control.
- Bornhuetter & Ferguson (1972).
- Mack (1993), ASTIN Bulletin.
- Bühlmann & Straub (1970).
- Cranmer (2023), PySR.
- Palazzo et al. (2010), homework copying.

Found by search:
- [Psychometrika 2017](https://link.springer.com/article/10.1007/s11336-017-9596-3)
- [PMC6499181](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6499181/)
- [Frontiers 2022](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2022.853578/full)
- [Cogent Education 2026](https://www.tandfonline.com/doi/full/10.1080/2331186X.2026.2743418)
- [ERIC ED467376](https://files.eric.ed.gov/fulltext/ED467376.pdf)
- [US 5,841,655](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5841655)
- [arXiv 2503.05760](https://arxiv.org/pdf/2503.05760)
- [Shi & Hartman, CAS](https://www.casact.org/sites/default/files/2021-02/pubs_forum_14sumforumv2_shi_hartman.pdf)

**Prior art searched:**
1. `item compromise detection item bank "chain ladder" OR "loss development" OR "actuarial" OR "credibility theory" item exposure preknowledge`. Results were insurance reserving literature only (for example Shi & Hartman). No item-bank crossover was found.
2. `detecting compromised items sequential CUSUM "automatic item generation" OR "item clones" preknowledge newly generated items versus exposed items comparison`. Used Psychometrika 2017, Cogent Education 2026, Frontiers 2022 and ERIC ED467376.
3. `randomized parameterized homework variants leaked solutions detection Chegg PrairieLearn OR WeBWorK OR MyOpenMath item pool exposure "symbolic regression" OR "reverse engineer" formula`. Used PMC6499181, US 5,841,655 and arXiv 2503.05760. No symbolic-regression underwriting of templates was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/leak-development-triangles-and-fresh-mint-control-arms-for-self-renewing-open-homework-banks)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-leak-development-triangles-and-fresh-mint-control-arms-for-self-renewing-open-homework-banks)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-leak-development-triangles-and-fresh-mint-control-arms-for-self-renewing-open-homework-banks)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Leak-Development-Triangles-and-Fresh-Mint-Control-Arms-for-Self-Renewing-Open-Homework-Banks.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Leak-Development-Triangles-and-Fresh-Mint-Control-Arms-for-Self-Renewi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Leak-Development-Triangles-and-Fresh-Mint-Control-Arms-for-Self-Rene.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/JpeQNwEftnX---KTreGLC8BJmd9DOnNaVipL1sNjpgg)
- [View Implementation Guide on Arweave](https://arweave.net/q8P8pwqkRaaut22P1hBX_oTSsjkLWo-m2cmsXhG9JVc)

**Suggested Citation:**
> Unpatentable.org (2026). *Leak Development Triangles and Fresh-Mint Control Arms for Self-Renewing Open Homework Banks.* Defensive Publication Series.
> https://unpatentable.org/innovation/leak-development-triangles-and-fresh-mint-control-arms-for-self-renewing-open-homework-banks

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Open Educational Resources",
  "published": "2026-11-27",
  "arweave_main_tx": "JpeQNwEftnX---KTreGLC8BJmd9DOnNaVipL1sNjpgg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "q8P8pwqkRaaut22P1hBX_oTSsjkLWo-m2cmsXhG9JVc",
  "value_unlocked": "$15B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
