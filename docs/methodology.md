# Methodology

## Approach

The study follows a quantitative, experimental and reproducible approach.

The methodology separates the generation of base-level experimental evidence from the meta-learning evaluation.

## Phase 1 — Dataset characterization

Eligible datasets are identified and characterized through meta-features.

Candidate categories include:

- statistical characteristics;
- structural characteristics;
- information-theoretic characteristics;
- target/task characteristics where applicable;
- missingness descriptors.

## Phase 2 — Controlled missingness generation

Complete or appropriately selected reference data are transformed into controlled experimental variants.

Each missingness scenario must record at least:

- mechanism;
- pattern;
- level;
- generator version;
- parameters;
- random seed.

## Phase 3 — Imputation experiments

Each eligible imputation technique is applied under explicitly versioned configurations.

The experimental record must preserve enough information to reproduce the transformation.

## Phase 4 — Dual evaluation

Imputation is evaluated from two complementary perspectives:

### Reconstruction

Measures how closely the imputed values reconstruct the intentionally hidden reference values.

### Downstream performance

Measures the effect of the imputed dataset on subsequent machine-learning tasks.

The two perspectives must remain analytically distinguishable.

## Phase 5 — Meta-dataset construction

Base-level experimental records are transformed into a meta-dataset linking dataset/scenario characteristics to observed imputation performance.

The target representation for recommendation will be defined explicitly before model evaluation.

## Phase 6 — Adaptive recommendation

Meta-learning methods are trained and evaluated using grouped validation by source dataset.

The adaptive strategy must be compared against appropriate non-adaptive or conventional baselines.

Potential recommendation evaluation may include top-1 performance and oracle regret, subject to final protocol definition.

## Statistical analysis

The final analysis plan will specify:

- repeated-run strategy;
- uncertainty estimates;
- effect-size reporting;
- multiple-comparison procedures where required;
- robustness analyses;
- ablation analyses.

These elements are protocol commitments and must not be confused with already obtained results.