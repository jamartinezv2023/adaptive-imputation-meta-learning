# Adaptive Imputation Meta-Learning

**Research project:** Modelo adaptativo de recomendación de técnicas de imputación basado en meta-características de conjuntos de datos

**Researcher:** José Alfredo Martínez Valdés
**Academic supervisor:** María Bernarda Salazar Sánchez
**Institution:** Universidad de Antioquia

## Overview

This repository supports a reproducible research project on adaptive recommendation of missing-data imputation techniques using dataset meta-characteristics.

The study evaluates imputation alternatives under controlled missingness scenarios and investigates whether meta-learning can recommend suitable imputation strategies according to the characteristics of a dataset and its missing-data scenario.

The repository is currently in the research-protocol and experimental-infrastructure stage. No empirical results are claimed in this README.

## Research objective

The general objective is to evaluate imputation techniques considering dataset meta-characteristics and missingness scenarios in order to determine their impact on data reconstruction and downstream machine-learning performance.

The project is organized around four specific objectives:

1. Characterize datasets and missingness scenarios through statistical, structural and information-theoretic meta-features, together with missingness mechanism, pattern and level.
2. Compare imputation techniques through reconstruction quality and downstream predictive performance.
3. Construct a traceable meta-dataset linking dataset characteristics, missingness scenarios, imputation methods and experimental outcomes.
4. Design and experimentally evaluate an adaptive meta-learning recommender and compare it with conventional or non-adaptive selection strategies.

## Experimental perspective

The research distinguishes two analytical levels:

- **Base level:** controlled experiments combining datasets, missingness scenarios, imputation techniques and evaluation tasks.
- **Meta level:** learning from the experimental meta-dataset to recommend imputation strategies for new datasets or scenarios.

Controlled missingness scenarios include MCAR, MAR and MNAR mechanisms.

A central methodological safeguard is grouped validation by source dataset. Experimental variants derived from the same original dataset must not cross the outer training/test boundary of the meta-learning evaluation.

## Evaluation

Imputation performance is not represented by a single criterion.

The experimental design distinguishes:

- reconstruction-oriented evaluation;
- downstream machine-learning evaluation;
- adaptive recommendation performance.

This separation is intended to prevent conclusions based exclusively on reconstruction error or exclusively on predictive performance.

## Research products

The project is structured around three integrated products:

1. A reproducible experimental benchmark and traceable meta-dataset.
2. An adaptive imputation recommender designed and experimentally validated.
3. Scientific communication and a reproducibility package containing the methodological and computational evidence required to interpret the study.

## Repository principles

The repository follows the principles of:

- reproducibility;
- traceability;
- leakage prevention;
- explicit configuration;
- separation between source data and experimental artifacts;
- data minimization;
- controlled publication;
- no fabrication of experimental results.

## Data availability

Research data are not committed to this repository by default.

Datasets may be public, restricted, institutional or subject to third-party conditions. Their inclusion, redistribution or publication must therefore be assessed individually.

See `data/README.md` and `docs/data_governance.md`.

## Reproducibility

The intended reproducibility chain is:

source data
→ experimental dataset version
→ missingness configuration
→ imputation configuration
→ reconstruction evaluation
→ downstream evaluation
→ experimental record
→ meta-dataset
→ recommender training and validation

See `docs/reproducibility.md`.

## Current status

Repository initialization and research infrastructure.

Implementation modules, executable experiments, dependency locks and empirical results will be added only when they are actually defined and validated.

## Citation

Citation metadata are provided in `CITATION.cff`.

## License

No software or data license has yet been declared.

Licensing will be defined only after confirming ownership, institutional requirements and redistribution conditions for the relevant research artifacts.