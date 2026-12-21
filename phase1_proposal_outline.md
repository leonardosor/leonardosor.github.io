# Phase 1 Proposal Outline

**Title**

> *Light‑Recipe Optimisation for Veggie‑Based Space Crops using NASA OSDR Data*

**Abstract**

The current Veggie light protocols are limited to two discrete red‑rich (90 % R : 10 % B) and blue‑rich (50 % R : 50 % B) settings.  This proposal leverages NASA OSDR data (OSD‑766/767, OSD‑723, OSD‑772, OSD‑895) to quantify the impact of these light recipes on biomass, nutrition, and microbial health, and to build a data‑driven optimisation framework that can suggest intermediate or pulsed light recipes for long‑duration missions.

**Background & Significance**

- Veggie is the only in‑orbit vegetable production system and is critical for crew nutrition on missions beyond low‑Earth orbit.
- Light quality is a major determinant of plant growth, but the ALSDA dataset contains only two spectral ratios.
- A systematic optimisation of light settings would improve yield, nutrient density, and reduce microbial risks.

**Objectives**
1. Quantify the relationship between existing light recipes and key plant metrics.
2. Identify gaps in ALSDA lighting annotations.
3. Develop a reproducible ML pipeline that predicts optimal light settings.

**Data Plan**
- Retrieve OSD‑766/767, OSD‑723, OSD‑772, OSD‑895 (ground control).
- Extract light‑factor values, photon flux, photoperiod, and outcome metrics.
- Supplement with literature‑derived SPD ranges where needed.

**Analysis Plan**
1. Descriptive statistics of yield, nutrients, and microbial load vs. light ratios.
2. Correlation/regression to link light parameters to outcomes.
3. ML model (e.g., random forest, Bayesian optimisation) to predict performance for unseen light settings.
4. Optimisation loop to propose intermediate ratios or pulsed light cycles.

**Pilot Study**
- Run the pipeline on existing data; generate a recommendation table of 3–5 candidate recipes.

**Timeline (to Jan 11 2027 midpoint)**
- Weeks 1‑4: Data ingestion & cleaning.
- Weeks 5‑8: Exploratory analysis & feature engineering.
- Weeks 9‑12: Model development & optimisation.
- Weeks 13‑14: Draft narrative & visualisations.
- Weeks 15‑16: Review, revise, and submit.

**Deliverables**
- Open‑source Python notebook & reproducible code.
- PDF summary of findings and recipe recommendations.
- GitHub repository with documentation.

**Budget**
- $15 k to cover computational resources, GitHub Actions, and optional ground‑test validation.

**Team & Eligibility**
- Lead: U.S. citizen/PR; team members: U.S. citizens.

**Risks & Mitigations**
- Limited spectral data → incorporate literature‑derived SPD ranges.
- Small sample size → aggregate across experiments.

**Conclusion & Impact**
- Demonstrate a framework for data‑driven light optimisation that can be applied to Veggie and future space‑crop systems.
