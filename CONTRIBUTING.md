# Contributing

Thank you for contributing to the Adaptive Imputation Meta-Learning
research repository.

This repository supports the research project:

> Modelo adaptativo de recomendación de técnicas de imputación basado
> en meta-características de conjuntos de datos.

## Collaboration principles

Contributions must preserve scientific integrity, reproducibility,
traceability, data governance, and the confidentiality requirements
applicable to the project.

The `main` branch represents the stable research baseline.

Although the current private-repository configuration does not
technically enforce branch protection, direct pushes to `main` are not
part of the normal project workflow.

## Branch workflow

Create a dedicated branch from an up-to-date `main` branch.

Recommended branch prefixes are:

- `research/` for scientific or methodological work;
- `experiment/` for experimental implementations;
- `docs/` for documentation;
- `fix/` for corrections.

Changes intended for `main` should normally be introduced through a
Pull Request.

Force pushes to `main` are prohibited by project policy.

Rewriting shared history should be avoided.

## Pull Requests

A Pull Request should:

1. have a clear and focused purpose;
2. describe the scientific or technical motivation;
3. identify relevant assumptions and limitations;
4. report the validation or tests performed;
5. disclose changes affecting data, experimental design, metrics, or
   reproducibility;
6. avoid unrelated modifications.

A GitHub review is a repository workflow action. It does not, by
itself, constitute scientific validation, approval of research
findings, or agreement about authorship.

## Scientific review

Changes with material consequences for the research design should
receive appropriate scientific review.

Examples include changes to:

- research questions or objectives;
- dataset inclusion or exclusion criteria;
- missingness mechanisms or generation procedures;
- imputation methods;
- reconstruction or downstream evaluation protocols;
- meta-features;
- train/test partitioning or grouped validation;
- leakage-prevention safeguards;
- statistical analysis;
- interpretation of experimental findings.

Routine implementation changes do not automatically require formal
review by the research adviser.

## Data governance

Do not commit raw, confidential, restricted, clinical, personal, or
institutionally controlled data unless explicit authorization and
appropriate governance conditions have been established.

Repository privacy is not a substitute for data governance.

Do not commit credentials, tokens, passwords, private keys, `.env`
files containing secrets, or other authentication material.

Derived datasets and meta-datasets must be reviewed independently
before redistribution because derivation does not automatically remove
source-data restrictions.

See `docs/data_governance.md` for the project's detailed data policy.

## Reproducibility

Experimental contributions should preserve the traceability chain:

reference data -> experimental version -> missingness configuration ->
imputation -> reconstruction evaluation -> downstream evaluation ->
experimental record -> meta-dataset -> recommender training and
validation.

Configurations should be versioned when practical. Random seeds,
software versions, relevant parameters, and evaluation settings should
be recorded sufficiently to support reproducibility.

## Research integrity

Do not present planned, illustrative, simulated, preliminary, or
incomplete outputs as validated empirical findings.

Unexpected, negative, or null results must not be suppressed merely
because they do not support an expected conclusion.

Changes to experimental protocols made after observing results should
be documented transparently.

## Authorship and attribution

Repository access, commits, Pull Request reviews, or supervision do not
automatically determine scholarly authorship.

Authorship and contributor attribution for scientific outputs should
be determined separately according to actual intellectual
contributions and the policies applicable to the intended venue and
institution.

## Exceptions

If an urgent exception to this workflow is necessary, document:

- what was changed;
- why the normal workflow could not be followed;
- who performed the change;
- what validation was subsequently performed.

Exceptions must not be used to bypass data-governance or research-
integrity requirements.
