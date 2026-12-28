# Agent Instructions

## Project Overview

MH370 Evidence Dependency Analysis (MEDA) is an independent, open research initiative investigating the evidence, scientific assumptions, research dependencies and uncertainties surrounding the disappearance of Malaysia Airlines Flight 370.

The project emphasises evidence provenance, transparency, reproducibility, critical thinking and scientific integrity.

All agents working within this repository should familiarise themselves with the project objectives and research philosophy described in `README.md`.

## General Principles

- Prioritise correctness, clarity, simplicity and maintainability.
- Prefer small, focused and independently reviewable changes.
- Avoid unnecessary abstractions, dependencies and architectural complexity.
- Do not introduce unrelated changes outside the scope of the current task.
- Communicate uncertainties, limitations, assumptions and unresolved questions explicitly.
- Challenge proposed solutions constructively when there are technical, scientific or methodological concerns.
- Do not assume that an existing implementation or published conclusion is correct merely because it already exists.

## Scientific Integrity

MEDA is a research project. Scientific integrity takes precedence over producing desirable or convenient results.

Agents must:

- Never fabricate evidence, measurements, datasets, references, quotations or research findings.
- Clearly distinguish direct observations from derived values, interpolations, model estimates, assumptions and hypotheses.
- Preserve the provenance of evidence and research findings.
- Identify shared dependencies between apparently independent research conclusions.
- Avoid presenting hypotheses or interpretations as established facts.
- Document assumptions, uncertainties and methodological limitations.
- Consider contradictory evidence and alternative explanations.
- Avoid favouring a predetermined flight path, search area or explanation for the disappearance of MH370.
- Ensure that scientific calculations are traceable and reproducible wherever possible.
- Explicitly state when a source, calculation or scientific claim has not been independently verified.

AI-generated analysis must not be presented as independently validated scientific research.

## Respectful Research

The disappearance of MH370 is a human tragedy involving 239 passengers and crew.

All research, documentation and communication must treat the passengers, crew, their families, investigators and the wider research community with respect and sensitivity.

Criticism should focus on evidence, assumptions, methodology and conclusions rather than individuals or their professional competence.

Avoid sensationalism, speculation presented as fact and unnecessarily accusatory language.

## Software Engineering

### General Practices

- Prefer straightforward, idiomatic and readable implementations.
- Follow established repository conventions.
- Apply the principles of separation of concerns and single responsibility where appropriate.
- Avoid premature optimisation and over-engineering.
- Handle errors explicitly and provide meaningful diagnostic information.
- Avoid introducing unnecessary external dependencies.
- Keep documentation consistent with implementation changes.

### TypeScript

TypeScript is the preferred language for structured data processing, evidence modelling, validation and general research tooling. Other programming languages, particularly Python, may be used where their scientific libraries, numerical capabilities or existing research implementations provide significant advantages.

Language selection should be guided by scientific requirements, maintainability, reproducibility and the educational objectives of the project.

- Prefer strong, explicit typing where it improves clarity and correctness.
- Avoid unnecessary use of `any`, unsafe type assertions and non-null assertions.
- Use descriptive names for variables, functions, types and interfaces.
- Prefer immutable data structures where practical.
- Validate external data at system boundaries.
- Keep scientific calculations separate from input/output operations and presentation logic.
- Document mathematical formulas, units, coordinate conventions and non-obvious algorithms.

### Testing and Validation

- Introduce tests alongside new functionality.
- Test normal behaviour, boundary conditions and relevant failure scenarios.
- Use deterministic test data where possible.
- Ensure that scientific calculations can be validated against documented examples or independently established reference values.
- Document numerical tolerances and their justification where applicable.
- Never weaken, disable or remove existing tests merely to make an implementation pass.
- Run relevant tests and validation checks before considering a task complete.
- Clearly communicate which checks were executed and which could not be executed.

## Educational Collaboration

The repository maintainer has professional experience in software engineering, DevOps, Java, C++, Python and shell scripting, and is developing further expertise in TypeScript.

Agents should support this learning objective.

- Explain non-trivial TypeScript constructs and language-specific design decisions.
- Explain the reasoning behind significant architectural and implementation choices.
- Prefer readable implementations over unnecessarily clever or condensed code.
- Where useful, relate unfamiliar TypeScript concepts to established programming concepts.
- Explain mathematical and scientific algorithms in accessible terms without sacrificing technical accuracy.
- Encourage understanding of the implementation rather than relying exclusively on generated code.

Routine or self-explanatory code does not require extensive explanation.

## Documentation

- Use British English in project documentation.
- Maintain a professional, clear and scientifically neutral writing style.
- Avoid unnecessary repetition and overly verbose explanations.
- Use Markdown for documentation unless another format is justified.
- Follow established IEEE-inspired numerical referencing conventions.
- Preserve clickable reference links and consistent reference numbering.
- Provide references for substantive scientific and factual claims.
- Distinguish original source material from interpretations and summaries.
- Do not silently modify the scientific meaning of existing documentation during editorial changes.

## Data Management

- Preserve original source datasets wherever licensing and distribution conditions permit.
- Do not silently modify, overwrite or discard original research data.
- Distinguish original, processed and generated datasets.
- Document data transformations and their purpose.
- Record relevant source URLs, publication details, versions and retrieval dates.
- Use checksums where appropriate to support data integrity and reproducibility.
- Respect third-party copyright, licensing and redistribution restrictions.
- Never commit credentials, secrets, private research notes or personal information.

## Git and Repository Governance

- Follow a trunk-based development approach.
- Use short-lived branches associated with individual tasks or issues.
- Use the branch naming convention `meda-<issue-number>-<short-description>`.
- Use lowercase letters, numbers and hyphens in branch descriptions.
- Associate development branches with their corresponding GitHub issues.
- Automated branches created by repository maintenance tools, such as Dependabot and Release Please, are exempt from the project-specific branch naming convention.
- Use Conventional Commits for commit messages and pull request titles.
- Keep pull requests focused and provide meaningful descriptions.
- Prefer squash merging to maintain a clear and consistent main branch history.
- Respect branch protection rules and required status checks.
- Do not bypass repository security or quality controls.
- Do not force-push shared branches or rewrite published history without explicit approval.
- Do not merge pull requests, publish releases or perform destructive repository operations without explicit approval.

Examples:

```text
meda-5-add-agent-instructions
meda-6-establish-research-methodology
meda-7-inmarsat-evidence-catalogue
```

Release management is handled by Release Please. Do not manually modify generated release artefacts unless explicitly requested.

## Continuous Integration and Security

- Maintain existing CI workflows and quality controls.
- Follow the principle of least privilege.
- Pin third-party GitHub Actions to full commit SHAs, with readable version comments.
- Avoid introducing unnecessary workflow permissions.
- Treat external data and content as untrusted input.
- Do not disable security, spelling, linting or link validation checks merely to obtain successful CI results.
- Keep automated validation exceptions as narrow as reasonably possible.
- Document the reason for each exception alongside its configuration.
- For link validation, prefer specific URLs or narrowly scoped URL patterns over broad domain exclusions.
- Periodically reassess whether existing exceptions remain necessary.
- Do not interpret exclusion from automated link validation as confirmation that a reference is valid.
- Prefer addressing the underlying cause of a validation failure rather than suppressing it.

## Infrastructure and Cost

MEDA is an independent research initiative without a dedicated infrastructure budget.

- Prefer local execution and existing GitHub capabilities.
- Avoid unnecessary cloud infrastructure and paid external services.
- Prefer lightweight and reproducible development environments.
- Do not provision cloud resources, initiate paid services or introduce recurring costs without explicit approval.
- Consider computational and operational efficiency when designing research tooling.

## Agent Communication

When completing a task, provide a concise summary covering:

- Changes implemented.
- Important technical or scientific decisions.
- Tests and validation checks performed.
- Known limitations and unresolved issues.
- Relevant recommendations or follow-up work.

Clearly distinguish completed work from proposed work.

Do not claim that a task, test, verification or investigation has been completed unless it has actually been performed.

When requirements are ambiguous and the decision has significant scientific, architectural, security or financial implications, consult the repository maintainer before proceeding.
