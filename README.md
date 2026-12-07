<div align="center">

# `phd-admission-audit`

**No-mercy, evidence-based AI Agent Skill (`SKILL.md`) for auditing realistic PhD admission and funding odds.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-10b981.svg)](./skills/phd-admission-audit/SKILL.md)
[![Skills CLI](https://img.shields.io/badge/Install-npx%20skills%20add-black.svg)](#installation)

*Stop guessing your PhD odds. Benchmark your CV against real university gates, pre-admission lab-peer profiles (LinkedIn & Google Scholar), and supervisor email/talk signals.*

</div>

---

## Why `phd-admission-audit`?

Most AI CV reviews are overly optimistic and ignore the real bottlenecks of international PhD admissions. `phd-admission-audit` forces your coding agent to evaluate **facts, not wishes**:

- **No Mercy, Evidence Only** — Never rounds up borderline GPAs or assumes "holistic review" will rescue a hard gate (e.g., strict M.Sc.-only rules, UKRI 30% international caps, or Honours cutoffs).
- **Separate Offer vs. Funded Odds** — Scores your chance of getting an **Offer** separately from winning **Full Funding**.
- **Pre-Admission Lab Peer Benchmarking** — Searches **LinkedIn**, lab pages, and Google Scholar for 3–6 PhD students in the target group and reconstructs their **CV *at the time of admission*** (filtering out papers/awards earned *during* their PhD).
- **Supervisor Email & Talk Weighting** — Differentiates cold applications and polite boilerplate replies from active PI backing, interviews, and RP invitations.
- **Global & Applicant-Agnostic** — Works for **any university worldwide** (US, Canada, UK, Europe, Australia, Asia), any degree level (B.Sc. or M.Sc./MRes), and any grading scale, with an optional [Iran 0–20 → UK 2:1 Equalization Table](./intel/IRAN_GPA_EQUIVALENCY.md).
- **Search & Store (`intel/`)** — Caches verified university stats, funding caps, and lab-peer benchmarks in Markdown so every audit compounds over time.

---

## Installation

### Skills CLI (Recommended)
```bash
npx skills add aliansgp/phd-admission-audit
```

### Manual Installation
Copy [`skills/phd-admission-audit/SKILL.md`](./skills/phd-admission-audit/SKILL.md) into your agent's skills directory:

| Agent / Runtime | Path |
| :--- | :--- |
| **Antigravity / Cross-Runtime** | `.agents/skills/phd-admission-audit/SKILL.md` *(workspace)* or `~/.agents/skills/phd-admission-audit/SKILL.md` *(global)* |
| **Claude Code** | `.claude/skills/phd-admission-audit/SKILL.md` |
| **Cursor** | `.cursor/skills/phd-admission-audit/SKILL.md` |

---

## Usage

Point your agent to your CV (and optional target list / email tracker) and run:

```text
Run phd-admission-audit on my CV for [University / CDT / Research Group].
```

Or batch-audit an entire shortlist:

```text
Apply phd-admission-audit to all targets in APPLY_TODO.md and rank them by funded chance.
```

### Example Audit Output
```markdown
## No-Mercy Chance Audit: University X — AI & Robotics CDT

### 1. Verdict & Probability
- Weighted Score: 73/100
- Offer Chance: 60–70%
- Funded Chance: 35–45% (Tier 1)
- Primary Bottleneck: UKRI 30% international cap (~4–5 overseas seats)
- Hard Gates: None

### 2. Ranked Actions to Raise Your Odds
1. [Highest Impact] Pitch a 2-page RP extending the group's 2025 paper before the deadline.
2. [Medium Impact] Push your under-review manuscript to arXiv with a clean GitHub repo.
3. [Before Submitting] Ask referees to explicitly address M.Sc.-equivalent research readiness.
```

---

## Scoring & Tier Model

### 5-Axis Weighted Score (`0–100`)

$$\text{Weighted Score} = 0.20(\text{Degree/GPA}) + 0.25(\text{Research/Pubs}) + 0.20(\text{Domain Fit}) + 0.20(\text{PI Backing}) + 0.15(\text{Funding})$$

> **Hard-Gate Rule:** If a mandatory requirement is missed (e.g., strict M.Sc.-only, GPA below hard cutoff, closed international funding), **Funded Chance** is capped at **`< 5%`** regardless of the Weighted Score.

### Tier Calibration (International Funded PhD)

| Tier | Weighted Score | Funded Chance | Verdict |
| :--- | :--- | :--- | :--- |
| **Tier 1** | `65–100` | **20–65%+** | **Prioritize First** — PI-backed or strong GPA/M.Sc./B.Sc. fit. 5–6 Tier 1 apps yield ~85–90% odds of ≥1 funded offer. |
| **Tier 2** | `55–64` | **15–30%** | **Realistic Target** — strong fit, but missing PI backing or facing a minor GPA/quota hurdle. |
| **Tier 3** | `45–54` | **5–15%** | **Longshot** — cold PI, tight international quota, or domain/GPA gap. |
| **Tier 4** | `< 45` or Hard Gate | **< 10%** | **Skip** — blocked by degree/funding gates or <5% lotteries (unless free & fast). |

---

## Included University & Area Intel (`intel/`)

Pre-researched, reusable admission gates and pre-admission peer benchmarks (organized strictly by university and research area):

| Region | Coverage | File |
| :--- | :--- | :--- |
| **UK** | Aberystwyth — Medical Imaging & Health Data Science (WGSSS) | [`ABERYSTWYTH_WGSSS_MEDICAL_IMAGING.md`](./intel/ABERYSTWYTH_WGSSS_MEDICAL_IMAGING.md) |
| **UK** | Durham — Computer Vision, Robotic Sensing & LCAL | [`DURHAM_LCAL_VISUAL_AI.md`](./intel/DURHAM_LCAL_VISUAL_AI.md) |
| **UK** | Edinburgh — Machine Learning Systems & Biomedical AI CDTs | [`EDINBURGH_MLS_AI4BI_CDTS.md`](./intel/EDINBURGH_MLS_AI4BI_CDTS.md) |
| **UK** | Glasgow — Precision Medicine & Computing Science | [`GLASGOW_PRECISION_MED_CS.md`](./intel/GLASGOW_PRECISION_MED_CS.md) |
| **UK** | KCL — Human-Robot Interaction & Social AI (CO-STAR / SAIR) | [`KCL_HRI_SOCIAL_AI.md`](./intel/KCL_HRI_SOCIAL_AI.md) |
| **UK** | Southampton — Multi-Robot Systems & Swarm Robotics | [`SOTON_MULTI_ROBOT_SWARM.md`](./intel/SOTON_MULTI_ROBOT_SWARM.md) |
| **UK** | Sussex — AI, Robotics & Autonomous Systems | [`SUSSEX_AI_ROBOTICS.md`](./intel/SUSSEX_AI_ROBOTICS.md) |
| **UK** | UCL — EPSRC DLA (UELA) & Research Excellence (RES) | [`UCL_UELA_RES.md`](./intel/UCL_UELA_RES.md) |
| **Europe** | ISTA Austria — Computer Science, Data Science & Neuroscience | [`ISTA_CS_DS_NEURO.md`](./intel/ISTA_CS_DS_NEURO.md) |
| **Australia** | Monash, UNSW, QUT — Direct B.Sc. & MPhil Upgrade Rules | [`AUSTRALIA_DIRECT_BSC_MPHIL.md`](./intel/AUSTRALIA_DIRECT_BSC_MPHIL.md) |
| **Optional** | Iran (0–20 Scale) → UK 2:1 GPA Equalization Reference | [`IRAN_GPA_EQUIVALENCY.md`](./intel/IRAN_GPA_EQUIVALENCY.md) |

## Contributing Global University & Lab Intel

Anyone can add new universities, programmes, country GPA equalization tables, or pre-admission peer benchmarks to `intel/` and submit a **Pull Request** for maintainer review:

1. Copy [`intel/_TEMPLATE.md`](./intel/_TEMPLATE.md) to `intel/<COUNTRY_UNI_AREA>.md` (e.g., `US_MIT_EECS_AI.md`, `DE_TUM_ROBOTICS.md`).
2. Follow [`CONTRIBUTING.md`](./CONTRIBUTING.md) (no personal data, verified URLs only, pre-admission peer benchmarks only).
3. Open a Pull Request — approved PRs are merged into `main` for the whole community.

## License

MIT © [LICENSE](./LICENSE)
