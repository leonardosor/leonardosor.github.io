# Experiment Implementation Outline

## 1. Objectives
- Validate the data‑driven light‑recipe optimisation pipeline.
- Generate reproducible plant‑growth data under a range of light treatments.
- Quantify yield, nutritional, and microbial metrics for each treatment.

## 2. Experimental Design
1. **Light Treatment Matrix**
   - 5 R/B ratios: 90:10 (red‑rich), 70:30, 50:50 (blue‑rich), 30:70, 10:90.
   - 3 photoperiods: 12 h, 16 h, 20 h.
   - Total 15 treatment combinations.
2. **Biological Replicates** – 6 plants per treatment.
3. **Environment** – Growth chambers (controlled temperature, CO₂, humidity) matching Veggie ISS conditions.
4. **Controls** – Ground‑control (normal Veggie lighting) and dark‑control.

## 3. Plant Material & Growth
- Use *Mizuna* (B. rapa var. Japonica) seeds identical to Veggie experiments.
- Seeds sterilised with chlorine gas‑fumigation.
- Plant pillows (250 mL autoclaved ceramic substrate) assembled per Veggie protocol.
- Irrigation schedule: 5 L water per week, monitored by soil moisture probes.

## 4. Measurements
| Metric | Instrument/Method | Frequency |
|--------|------------------|-----------|
| Biomass (dry weight) | Destructive harvest, oven‑dry at 60 °C | Harvest 4 weeks |
| Leaf area | ImageJ from RGB photos | Weekly |
| Nutrient content | ICP‑MS / HPLC | Harvest |
| Microbial load | Plate counting (TSA) | Weekly |
| Photosynthetic efficiency | PAM fluorometry | Weekly |
| Temperature & humidity | HOBO data loggers | Continuous |

## 5. Data Handling
1. **Data Capture** – Raw data stored in JSON/CSV, timestamped.
2. **Processing Pipeline** – Python notebook:
   - Import raw files.
   - Clean & validate (remove outliers, missing values).
   - Calculate derived metrics (e.g., yield per unit light, nutrient density).
3. **Statistical Analysis** – ANOVA for treatment effects; post‑hoc Tukey.
4. **ML Model** – Train on Veggie data, evaluate on experimental data.
5. **Results Visualization** – Plot heatmaps, response surfaces.

## 6. Deliverables
- Dataset: Raw + processed.
- Notebook: Full analysis pipeline.
- Report: Summary of findings, recommended light recipe.
- Code repository: Open‑source on GitHub, under Apache 2.0 license.

## 7. Timeline (12 weeks)
| Phase | Weeks | Activities |
|-------|-------|------------|
| Planning | 1–2 | Finalise protocol, order materials |
| Setup | 3 | Chamber calibration, seed prep |
| Growth | 4–9 | Planting, lighting, sampling |
| Harvest | 10 | Final measurements |
| Analysis | 11–12 | Data processing, modelling, reporting |
