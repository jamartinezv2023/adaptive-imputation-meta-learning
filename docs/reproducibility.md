# Reproducibility

## Objective

Every reported experimental result should be traceable to its source data, configuration, code version and execution context.

## Traceability chain

The intended chain is:

source data
→ experimental dataset version
→ missingness configuration
→ imputation configuration
→ reconstruction evaluation
→ downstream evaluation
→ experimental record
→ meta-dataset
→ recommender training and validation

## Required experimental metadata

Where applicable, executions should record:

- dataset identifier and version;
- source provenance;
- code revision;
- missingness mechanism and parameters;
- imputation method and parameters;
- downstream task and model configuration;
- random seeds;
- software environment;
- execution timestamp;
- evaluation metrics;
- experiment identifier.

## Configuration over hard-coding

Experimental factors should be represented in version-controlled configuration files rather than scattered through notebook cells or source code.

## Randomness

Random seeds must be explicitly recorded whenever stochastic processes are involved.

A seed alone is not considered a complete reproducibility guarantee; software versions, algorithms and execution context must also be captured.

## Environment

Dependency files will be added when the executable software environment is actually defined.

Placeholder dependency versions must not be presented as a reproducible environment.

## Version control

Git commits will identify changes to code, configuration and research documentation.

Raw data and generated artifacts remain outside version control unless deliberately reviewed and approved.

## Validation integrity

For meta-learning evaluation, grouping by source dataset is required so that experimental variants derived from one source dataset cannot leak across the outer train/test boundary.