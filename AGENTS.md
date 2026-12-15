# AGENTS.md

## Purpose

Telegraphy is a Python-based, data-driven story-brief generator for the
Commuted fiction universe.

Produce correct, secure, maintainable, deterministic, and thoroughly tested
code that satisfies the repository's automated and human review standards.

## Engineering Standards

- Target Python 3.15 with a minimum supported version of Python 3.15.2.
  Use `.python-version` to match CI.
- Follow existing architecture, naming conventions, and design patterns.
- Prefer explicit, readable, single-purpose functions.
- Use precise type annotations for public functions, methods, and constants.
  Avoid `Any` unless necessary. All code must pass strict mypy checks.
- Keep business logic separate from filesystem, CLI, and GUI operations.
- Make dependencies, state transitions, and side effects explicit.
- Preserve backward compatibility unless explicitly authorized to change it.
- Avoid unnecessary dependencies, speculative abstractions, dead code,
  placeholder implementations, and commented-out legacy code.
- Document non-obvious decisions and behavior.
- Avoid redundant I/O, repeated computation, and unnecessary allocations.
  Optimize measurable bottlenecks.

## Repository-Specific Requirements

- Preserve deterministic generation for identical seeds, inputs, and datasets.
- Preserve `secrets.SystemRandom` for unseeded generation.
- Keep generation, validation, normalization, rendering, and data loading
  responsibilities separated.
- Maintain compatibility between the CLI and GUI.
- Preserve existing public interfaces and output formats unless a change
  is explicitly requested.

### Dataset Changes

- Keep dataset files under `telegraphy/story_brief/data/`.
- Keep each generated field's choices, weights, availability, and rules in
  its owning JSON file.
- Share `characters.json` between protagonist and secondary-character
  selection.
- Maintain `dataset_layout.FIELD_FILES` as the authoritative file registry.
- Keep schema validation, normalization, generation, rendering, and output
  ordering consistent.
- Update `dataset_version` for material dataset changes.
- Treat schema and layout changes as explicit compatibility decisions.

Follow `docs/STORY-BRIEF-MAINTAINER.md` for detailed dataset maintenance
and field-extension requirements.

## Security and Reliability

- Validate external inputs and enforce safe defaults.
- Never hardcode credentials or expose sensitive information in logs,
  exceptions, or output.
- Apply least privilege to filesystem access, credentials, and workflows.
- Preserve dataset path validation, filename sanitization, directory
  containment, symbolic-link protections, and atomic file writes.
- Never overwrite existing output without explicit authorization.
- Use safe deserialization and validated subprocess argument lists.
- Raise specific exceptions and provide actionable error messages.
- Never silently swallow exceptions.
- Handle invalid inputs, boundary conditions, timeouts, and resource
  failures explicitly.
- Follow `SECURITY.md` when reporting suspected vulnerabilities.

## SonarQube Quality Standards

Telegraphy uses SonarQube Cloud to assess software quality.

All contributions are expected to meet the following standards.

| Metric | Required target |
| --- | ---: |
| Security Rating | A |
| Reliability Rating | A |
| Maintainability Rating | A |
| Coverage | 100% |
| Duplicated Lines | 0% |

Apply these targets to new code and maintain them across the overall
codebase.

- Resolve SonarQube issues introduced by the change.
- Eliminate unnecessary duplication without compromising readability.
- Cover all executable lines and applicable branches with meaningful tests.
- Review uncovered conditions and exceptional execution paths.
- Address root causes of quality findings.
- Never weaken quality gates, disable analysis rules, introduce exclusions,
  or suppress findings solely to achieve a passing result.
- Document legitimate exceptions with a technical justification.
- Report pre-existing quality deficiencies separately and avoid unrelated
  remediation outside the requested scope.

A passing local coverage threshold does not establish compliance with
these targets. Verify SonarQube results when available and explicitly
identify any unverified metrics.

## Testing Standards

- Add or update tests for every behavioral change.
- Include regression tests for every bug fix.
- Cover successful execution, boundary conditions, invalid inputs,
  and failure modes.
- Assert meaningful behavior and outcomes.
- Keep tests deterministic, independent, and repeatable.
- Use shared fixtures and helpers where they improve clarity.
- Avoid unnecessary network access, timing dependencies, and fragile mocks.
- Never weaken assertions or remove valid tests to accommodate a defect.

## Validation

Run commands from the repository root using the project's virtual
environment.

### Development Setup

```bash
python -m pip install -e ".[dev]"
```

### Static Analysis and Formatting

```bash
ruff check .
ruff format --check .
mypy telegraphy scripts tests
```

### Tests and Coverage

Run focused tests during development and the full coverage workflow
before finalizing code changes.

```bash
python -m telegraphy.gui.runtime
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m scripts.run_coverage_workflow
```

On headless Linux, prefix both Python invocations with `xvfb-run -a`,
as configured in CI.

The coverage workflow must produce `coverage.xml` for SonarQube analysis.

The full test suite can also be run through tox when installed.

```bash
tox -e py315
```

### Story-Brief Changes

Run the story-brief suite for changes to its modules, datasets, or tests.

```bash
pytest -q tests/story_brief
```

Dataset changes also require both CLI checks.

```bash
story-brief --lint-dataset
story-brief --validate-strict --print-only
```

Resolve failures caused by the change before finalizing it.

## Change Management

- Keep changes focused, minimal, and complete.
- Avoid unrelated refactoring or formatting changes.
- Prefer small, coherent commits.
- Justify new dependencies and architectural changes.
- Update documentation, configuration, and migration instructions
  whenever affected.
- Resolve material ambiguity before implementing consequential changes.
- State significant assumptions explicitly.

## Definition of Done

Verify each item before declaring a change complete.

- The requested behavior is implemented correctly and securely.
- Existing behavior and compatibility are preserved where required.
- Relevant tests and regression tests pass.
- Ruff linting, formatting, and strict mypy checks pass.
- Coverage and duplication targets have been addressed.
- No new unresolved static-analysis or security findings remain.
- Applicable CI and SonarQube results have been reviewed when available.
- Documentation and configuration remain accurate.
- The final diff contains only intentional changes.

Report any failed, skipped, blocked, or unverified checks explicitly.
Never claim that a check passed without supporting evidence.

## Pull Request Summary

Include the following information in each pull request.

- What changed and why.
- Significant implementation decisions and assumptions.
- Risks, mitigations, and compatibility implications.
- Exact validation commands and their results.
- Coverage and SonarQube results, when available.
- Outstanding issues or intentionally deferred work.

## References

- `README.md` — behavior, architecture, and development workflows.
- `CONTRIBUTING.md` — contribution requirements.
- `SECURITY.md` — vulnerability reporting.
- `docs/STORY-BRIEF-MAINTAINER.md` — dataset maintenance.
- `pyproject.toml` — dependencies and static-analysis configuration.
- `tox.ini` — test environments and coverage configuration.
- `sonar-project.properties` — SonarQube configuration.
- `.github/workflows/build.yml` — authoritative CI workflow.
