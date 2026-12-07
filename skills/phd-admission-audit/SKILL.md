---
name: phd-admission-audit
description: Use when evaluating realistic PhD admission and funding chances for a specific university, CDT, or supervisor, or when auditing a CV against admitted lab peers, university stats, and supervisor emails/talks.
---

# PhD Chance Audit (No-Mercy Realistic Evaluation)

## Overview

Evaluate an applicant's **true** admission and funding odds for a specific university, CDT, or PhD supervisor—without optimism bias, grade-inflation sympathy, or generic encouragement. Compare the applicant's actual CV and background against **real university/CDT statistics**, **pre-admission profiles of current/past PhD students in that exact lab**, and **actual supervisor emails/talks**, then output a calibrated Weighted Score (`0–100`), separate **Offer vs. Funded** probabilities, and concrete, high-leverage actions to raise the odds (or a blunt recommendation to drop the target).

## Core Principles

1. **No Mercy, Evidence Only:** Never round up borderline stats or assume "holistic review" will rescue a hard gate. State exact gaps (e.g., direct B.Sc. vs. M.Sc. cohort, GPA conversion, missing 1st-author venue, international funding cap).
2. **Separate Offer Odds from Funded Odds:** For international PhD applicants (especially in the UK), getting an unfunded offer is often much easier than winning a fully funded studentship (e.g., UKRI 30% international cap). Always score **both** separately.
3. **Lab Peers (Pre-Admission Snapshot) > University Averages:** University-wide acceptance rates hide huge variance. The strongest signal of who gets accepted is **who got admitted to that supervisor's lab**—specifically their **CV/resume *at the time of admission*** (prior degrees, pre-PhD papers, pre-PhD awards/competitions, and internships), **not** papers/awards earned *during* the PhD.
4. **Search and Store:** Never rely on memory for university stats or lab members. Search live, verify sources, and persist findings to `intel/<UNI_OR_LAB_SLUG>.md` (or `UNIVERSITIES/Admission_Intel/<SLUG>.md` in workspace repos) so future audits reuse and update cached intel.
5. **Never Fabricate:** If a stat, GPA conversion, or lab member's pre-PhD degree cannot be verified, mark it `UNVERIFIED` and explain how that uncertainty widens the probability band.

---

## Workflow

### Step 1: Load Applicant Baseline
Before evaluating any target:
1. Read the applicant's CV (or track-matched CV if multiple exist), transcript/GPA, research background, and target preferences/todo list.
2. Extract hard facts **for that specific applicant** (never assume a fixed country, degree level, or grading scale — works equally for **B.Sc.-only** and **M.Sc./MRes/MEng** applicants):
   - Highest degree & full academic track (e.g., **B.Sc. only** vs. **B.Sc. + M.Sc./MRes/MEng**, thesis/research component %, and institution tier)
   - Raw GPA(s) (both B.Sc. and M.Sc. if applicable) + conservative conversion to the target university's **country-specific equivalency table** (do not cherry-pick optimistic scales)
   - Publications (count, 1st-author vs. co-author, peer-reviewed journal/conference vs. preprint/under-review, exact venue tier)
   - Technical stack & domain overlap with the target lab
   - English test status (met / expired / pending), visa/ATAS/sanctions constraints, and funding requirements (full funding vs. self-funded)

### Step 2: Check Supervisor Email & Talk History
Inspect any email trackers, CSVs, or inbox threads for this supervisor/university:
- **Email status:** Cold / `try 1` / `try 2` / `try 3` / Replied / Ghosted.
- **Signal strength:**
  - *Strong PI Backing:* Interviewed/talked, offered to co-develop RP or nominate for funding.
  - *Warm / Neutral:* Replied "interesting profile, apply formally" (often polite boilerplate — treat cautiously unless they offered a call or RP feedback).
  - *Cold / No Reply / No Funding:* Zero PI endorsement; application goes into the general pool.
- **Talk / Interview Notes:** Record any specific concerns, topic pivots, or expectations the supervisor mentioned during calls or emails.

### Step 3: Search & Store University Stats + Lab Member Pre-Admission Profiles
Check if `intel/<SLUG>.md` (or `UNIVERSITIES/Admission_Intel/<SLUG>.md`) already exists and is recent (< 60 days). If missing or stale, run web searches and **write/update** the file.

Gather and store:
1. **University & Program / CDT Stats:**
   - Minimum degree & GPA/classification requirement (e.g., First vs. 2:1, M.Sc. required or direct-B.Sc. allowed).
   - International studentship rules (UKRI 30% international cap, departmental fee-waiver availability, external scholarship expectations).
   - Program/CDT cohort size, application volume, or acceptance rate (if published).
2. **Supervisor & Lab Peer Audit (Critical — Pre-Admission Baseline Only):**
   - Find the supervisor's lab page, Google Scholar, and current/recent PhD students (search `"<Supervisor Name>" "<University>" PhD student`, lab `People` page).
   - For **3–6 recent/current PhD students** in that group, **search LinkedIn** (`"<Student Name>" "<University>" LinkedIn` / `site:linkedin.com/in`) and Google Scholar/ORCID to reconstruct their **profile *before* joining the lab** (filter out all papers, grants, and awards dated *after* their PhD start year):
     - Prior degree(s) & institution tier (B.Sc. vs. M.Sc., and from which universities)
     - **Pre-PhD** publications/preprints (count & venue tier dated `<=` PhD start year)
     - **Pre-PhD** awards, competitions, scholarships, and research/industry experience (before admission)
   - Note the supervisor's recent grant funding (e.g., EPSRC, Wellcome, MRC, Horizon, industry) and whether they appear to be actively recruiting.

Save to `intel/<SLUG>.md` using this structure:
```markdown
# <University> — <Supervisor / CDT / Department>
Last Updated: YYYY-MM-DD

## Program & Funding Gates
- Minimum Degree / GPA: ...
- Direct BSc Policy: ...
- International Funding Mechanism & Cap: ...
- Published Stats (if any): ...
- Sources: [links]

## Supervisor & Lab Profile
- PI: ...
- Active Grants / Recent Focus (2024–2026): ...
- Admitted PhD Student Benchmarks (Pre-Admission Profiles, 3–6 peers):
  1. <Name> (PhD start: YYYY) — Pre-PhD Degrees: <BSc/MSc & Uni>, Pre-PhD Papers: <count/tier <= YYYY>, Pre-PhD Awards/Exp: <awards/internships before YYYY>, Source: <LinkedIn/Lab/Scholar link>
- Sources: [links]
```

### Step 4: No-Mercy Scoring & Chance Measurement
Score each of the 5 dimensions from `0–100` and compute the Weighted Score:

| Dimension | Weight | What to Audit Strictly |
| :--- | :--- | :--- |
| 1. Hard Gates & Degree/GPA | 20% | Direct B.Sc. vs. M.Sc. norm; converted GPA vs. Uni threshold; English score |
| 2. Research & Publications | 25% | 1st-author vs. co-author; venue quality vs. pre-PhD lab peers |
| 3. Domain & Technical Fit | 20% | Exact overlap with PI's 2024–2026 papers & lab methods |
| 4. PI Backing (Emails & Talks) | 20% | Cold pool (~15–20) vs. boilerplate reply (~40) vs. interview/nomination (~80–95) |
| 5. Funding Reality | 15% | International quota, self-funded competition, CDT/studentship odds |

**Hard-Gate Rule:** If a mandatory requirement is missed (e.g., strict M.Sc.-only, GPA below hard cutoff, zero international funding available), cap the **Realistic Funded Chance** at `< 5%` regardless of other strengths, and flag it as a **Hard Gate**.

Assign calibrated probability bands & tiers:
- **Tier 1 (`20–65%+` Funded | Weighted `~65–100`):** Best realistic shots — PI-backed or clear GPA/B.Sc. fit.
- **Tier 2 (`15–30%` Funded | Weighted `~55–64`):** Realistic targets — good research fit, but missing PI backing or facing a minor GPA/quota hurdle.
- **Tier 3 (`5–15%` Funded | Weighted `~45–54`):** Longshots — cold PI, tight international quota, or domain/GPA gap.
- **Tier 4 (`< 10%` Funded | Weighted `< 45` or Hard Gate):** Poor ROI — blocked by degree/GPA/funding gates or <5% global lotteries.

### Step 5: Actionable Plan to Increase Chances
Do **not** give generic advice like "write a good SoP." Give **specific, ranked interventions** tied to the gaps found:
- **Research Proposal (RP) Leverage:** Does a strong, technical RP actually move the needle here? If yes, specify *exactly* what it must prove (e.g., propose a concrete methodology extending the PI's recent paper, include preliminary feasibility/baselines).
- **PI Engagement:** Exact next move based on email/talk state (e.g., send a 1-page technical pitch before formal submission to convert a neutral reply into a 15-min call; if ghosted after `try 3`, switch PI or treat as cold).
- **Artifact / Credibility Boosters:** Concrete items achievable before deadline (e.g., push B.Sc./M.Sc. thesis or under-review manuscript to arXiv/bioRxiv with DOI, publish clean GitHub repo with benchmarks, get referees to explicitly address GPA or research readiness in reference letters).
- **Drop / Redirect Verdict:** If ROI is poor, explicitly say so and point to a better-fit route/PI.

---

## Output Format

```markdown
## No-Mercy Chance Audit: <University> — <Program / Supervisor>

### 1. Verdict & Probability
- **Weighted Score:** XX/100
- **Offer Chance:** XX–XX%
- **Funded Chance:** XX–XX% (<Tier>)
- **Primary Bottleneck:** <1-sentence blunt diagnosis>
- **Hard Gates:** <None | List exact blockers>

### 2. Evidence Scorecard (You vs. Pre-PhD Lab Peers & Uni Stats)
| Axis | Your Reality | Uni / Pre-PhD Peer Baseline | Score |
| :--- | :--- | :--- | :--- |
| Degree & GPA (20%) | ... | ... | XX/100 |
| Publications (25%) | ... | ... | XX/100 |
| Technical/Domain Fit (20%) | ... | ... | XX/100 |
| PI Backing — Email/Talk (20%) | ... | ... | XX/100 |
| Funding Eligibility (15%) | ... | ... | XX/100 |

### 3. Lab & University Intel (Cached to `intel/<SLUG>.md`)
- Key stats & pre-admission peer summary with sources.

### 4. How to Increase Your Chances (Ranked by Impact)
1. **[Highest Impact]** ...
2. **[Medium Impact]** ...
3. **[Before Submitting]** ...

### 5. Worth Applying?
<Blunt Go / Conditional Go / Skip recommendation>
```
