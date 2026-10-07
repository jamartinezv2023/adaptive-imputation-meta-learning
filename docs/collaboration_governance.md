# Collaboration Governance

## 1. Purpose

This document defines the collaboration and research-governance
baseline for the Adaptive Imputation Meta-Learning repository.

It complements the technical contribution workflow in
`CONTRIBUTING.md` and the data rules in
`docs/data_governance.md`.

The purpose is to preserve scientific integrity, reproducibility,
traceability, appropriate supervision, and controlled collaboration
throughout the project.

## 2. Project context

Research project:

> Modelo adaptativo de recomendación de técnicas de imputación basado
> en meta-características de conjuntos de datos.

Researcher:

- José Alfredo Martínez Valdés.

Research adviser:

- María Bernarda Salazar Sánchez.
- GitHub username: `mariabda2`.

Institution:

- Universidad de Antioquia.

The repository is currently private.

## 3. Governance roles

### 3.1 Researcher

The researcher is responsible for the routine operation of the
repository and for maintaining traceability between the research
protocol, implementations, experiments, analyses, and resulting
artifacts.

Responsibilities include:

- maintaining repository hygiene;
- implementing and documenting experiments;
- preserving reproducibility information;
- maintaining experimental provenance;
- preventing accidental disclosure of restricted material;
- preparing changes through appropriate branches;
- documenting methodological deviations;
- requesting scientific review when a change materially affects the
  research design or interpretation.

Repository ownership or technical merge capability does not replace
scientific accountability.

### 3.2 Research adviser

The research adviser provides scientific and methodological
supervision.

Her repository participation may include:

- reviewing research protocol changes;
- reviewing methodological decisions;
- discussing experimental design;
- identifying threats to validity;
- reviewing interpretation of results;
- commenting on Pull Requests, Issues, or research documents;
- proposing changes through the collaborative workflow.

The adviser is not expected to approve every routine technical change.

Repository access does not create an obligation to review every
commit, nor does it transfer responsibility for routine repository
administration.

## 4. Stable branch policy

`main` represents the stable research baseline.

The normal workflow is:

working branch -> review/validation -> Pull Request -> `main`.

Direct pushes to `main` should not be used during normal development.

Force pushes to `main` are prohibited by project policy.

Deletion or intentional rewriting of the stable history is prohibited
unless an exceptional recovery procedure is required and documented.

At the time this policy was established, the current private
repository configuration did not technically enforce the desired
branch-protection rules. Therefore, these requirements are currently
governance controls rather than guaranteed server-side controls.

This limitation should be reviewed if the repository plan, ownership,
organization, or GitHub capabilities change.

## 5. Branch conventions

Recommended prefixes are:

- `research/` -- scientific and methodological development;
- `experiment/` -- experimental implementations and runs;
- `docs/` -- documentation and governance;
- `fix/` -- focused corrections.

Branches should have a clear purpose and should avoid mixing unrelated
scientific and technical changes.

## 6. Pull Request governance

Changes intended for the stable baseline should normally enter through
a Pull Request.

Each Pull Request should make it possible to determine:

- the purpose of the change;
- its relationship to the research protocol;
- files and components affected;
- assumptions introduced or modified;
- validation performed;
- implications for reproducibility;
- implications for data governance;
- whether scientific review is required.

A Pull Request may be technically correct while still requiring
scientific discussion.

Likewise, approval of a Pull Request does not automatically constitute
formal approval of a thesis result, manuscript conclusion, or
authorship decision.

## 7. Scientific-review threshold

Scientific review should be sought when a proposed change materially
affects one or more of the following:

- research questions or objectives;
- dataset selection criteria;
- missing-data mechanisms;
- missingness patterns or levels;
- imputation techniques;
- reconstruction metrics;
- downstream machine-learning tasks or metrics;
- meta-feature definitions;
- meta-dataset construction;
- source-dataset grouping;
- train/validation/test separation;
- leakage-prevention controls;
- adaptive recommendation methodology;
- statistical comparisons;
- robustness or sensitivity analysis;
- interpretation of empirical findings.

Routine refactoring, formatting, documentation corrections, and
implementation maintenance do not automatically require adviser
approval when they leave the scientific design unchanged.

## 8. Leakage prevention

Variants derived from the same source dataset must not be allowed to
cross an outer evaluation boundary when doing so would leak
source-dataset information between training and evaluation.

Grouped validation by source dataset is therefore a core methodological
safeguard of the project unless a documented research decision
explicitly establishes another scientifically justified evaluation
design.

Any change to this safeguard requires explicit methodological review.

## 9. Experimental traceability

The project should preserve, as applicable, the chain:

reference data
-> experimental version
-> missingness configuration
-> imputation
-> reconstruction evaluation
-> downstream evaluation
-> experimental record
-> meta-dataset
-> recommender training and validation.

Experimental records should identify enough configuration information
to reconstruct how a result was produced.

## 10. Data governance and confidentiality

Data availability does not imply permission to redistribute data.

Before any dataset or derived artifact is committed or distributed,
the project must consider:

- provenance;
- ownership;
- license;
- terms of access;
- redistribution rights;
- personal or sensitive information;
- clinical sensitivity where applicable;
- institutional restrictions;
- third-party restrictions;
- minimum necessary disclosure.

Private GitHub access is not, by itself, sufficient authorization for
storing restricted data.

Raw or restricted datasets should remain outside Git by default.

Derived datasets and meta-datasets require independent review before
publication or redistribution.

Credentials and authentication secrets must never be committed.

## 11. Reproducibility

Reproducibility is a project requirement rather than a final-stage
documentation activity.

Where applicable, experiments should record:

- software and dependency versions;
- relevant hardware or execution context;
- random seeds;
- dataset identifiers and versions;
- missingness configuration;
- imputation configuration;
- downstream model configuration;
- evaluation metrics;
- validation strategy;
- generated artifact identifiers.

Random seeds alone are not considered sufficient evidence of
reproducibility.

## 12. Research integrity and result status

The repository must distinguish clearly among:

- planned analyses;
- illustrative examples;
- simulated outputs;
- preliminary experimental results;
- validated experimental results;
- manuscript-ready findings.

No result should be described as validated merely because code
executed successfully.

Unexpected, negative, and null findings should remain traceable.

Post-result changes to hypotheses, metrics, exclusions, or evaluation
procedures should be documented rather than silently incorporated.

## 13. Authorship and scientific attribution

GitHub activity and scholarly authorship are related but distinct.

Repository ownership, collaborator status, number of commits, code
review, supervision, or administrative access do not independently
establish authorship.

Authorship and acknowledgements for manuscripts, datasets, software,
or other scholarly products should be determined from actual
contributions and the requirements of the relevant institution,
research group, publisher, or venue.

## 14. Security and credentials

The repository must not contain:

- passwords;
- access tokens;
- private keys;
- production credentials;
- database connection secrets;
- unreviewed `.env` files;
- confidential exports or backups.

If a secret is accidentally committed, deleting it in a later commit
is not considered sufficient remediation. The credential should be
treated as exposed and appropriate incident procedures should be
followed.

## 15. Exceptions and recovery

An exceptional direct change to the stable baseline should be rare.

When an exception is unavoidable, record:

- the reason;
- the affected files or history;
- the responsible person;
- the validation performed;
- any scientific implications;
- any data-governance implications.

Force pushing or history rewriting must not be used merely for
convenience.

## 16. Governance evolution

This document is expected to evolve as the project matures.

It should be reviewed when:

- additional collaborators join;
- institutional repositories or organizations become involved;
- repository protection capabilities change;
- restricted datasets are introduced;
- continuous integration is established;
- publication or archival requirements are defined;
- the project moves toward public release.

Changes to this governance document should themselves follow the
repository collaboration workflow.
