# Research Protocol

## Research focus

The project investigates adaptive recommendation of missing-data imputation techniques using meta-characteristics of datasets and controlled missingness scenarios.

## General objective

Evaluate imputation techniques considering dataset meta-characteristics and missingness scenarios to determine their impact on reconstruction quality and downstream machine-learning performance.

## Specific objectives

1. Characterize datasets and missingness scenarios using statistical, structural and information-theoretic meta-features, together with mechanism, pattern and level of missingness.
2. Compare imputation techniques through reconstruction and downstream evaluation.
3. Build a traceable meta-dataset from the controlled experimental evidence.
4. Design and experimentally validate an adaptive meta-learning recommender and compare it with non-adaptive or conventional alternatives.

## Missingness mechanisms

The controlled experimental design considers:

- MCAR;
- MAR;
- MNAR.

The exact generators, parameters and assumptions will be versioned as experimental configurations rather than being silently embedded in notebooks.

## Imputation techniques

Candidate techniques may include statistical and machine-learning approaches such as MICE and MissForest.

The definitive experimental set will be established by the approved experimental protocol and represented explicitly in configuration files.

## Two-level design

### Base level

At the base level, each experimental record links:

- source dataset identity;
- experimental dataset version;
- meta-characteristics;
- missingness configuration;
- imputation configuration;
- reconstruction metrics;
- downstream task configuration;
- downstream metrics;
- random seed and execution metadata.

### Meta level

At the meta level, base-level experimental evidence is transformed into a meta-dataset used to train and evaluate recommendation strategies.

## Leakage-control principle

Experimental variants derived from the same source dataset must remain in the same outer validation partition.

This grouped-by-source-dataset design is a mandatory safeguard for the meta-learning evaluation.

## Research products

The protocol supports three integrated products:

1. reproducible experimental benchmark and meta-dataset;
2. adaptive recommender and its experimental validation;
3. scientific communication and reproducibility package.

## Results policy

This protocol describes intended methodology. It must not be interpreted as evidence that experiments have already been executed or that any method has achieved superior performance.