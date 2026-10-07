# Data Governance

## Principle

Availability of a file does not imply permission to publish it.

## Default policy

Research data are denied from Git tracking by default.

The repository should contain code, configuration, documentation and traceability metadata rather than indiscriminate copies of datasets.

## Dataset review

Before any dataset or derived artifact is published, review:

1. provenance;
2. ownership;
3. license;
4. redistribution permission;
5. sensitivity;
6. presence of personal or clinical information;
7. institutional restrictions;
8. contractual or third-party conditions;
9. minimum necessary disclosure.

## Restricted and institutional data

Restricted, clinical, personal or institutionally controlled datasets must not be committed unless explicit authorization and an appropriate publication mechanism exist.

A private Git repository must not be treated as a substitute for data-governance controls.

## Derived data

Derived datasets may retain restrictions inherited from their source.

Imputation, normalization, feature engineering or aggregation do not automatically remove legal, ethical or contractual restrictions.

## Meta-dataset

The experimental meta-dataset must be reviewed independently before publication.

It should be designed to preserve scientific traceability while avoiding unnecessary disclosure of protected source data.

## Secrets

Credentials, access tokens, private keys and local environment files must never be committed.

The repository maintains deny-by-default ignore rules as an additional preventive control.

## Documentation

Where direct redistribution is not permitted, the repository may document:

- dataset identifier;
- provenance;
- acquisition procedure;
- access conditions;
- version;
- checksum where appropriate and permitted;
- experimental role.

This allows traceability without unauthorized redistribution.