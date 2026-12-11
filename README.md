# Scientific AI Agent

> **Status: planned / documentation only.** No implementation or validated results are claimed yet.

## Objective

Build a tool-using assistant for auditable scientific calculations and analysis.

## Planned technology stack

Python, structured LLM APIs, Pydantic, pytest.

## Initial scientific case study

Synthetic diffraction and spectroscopy tasks with deterministic reference answers.

## Development roadmap

- [ ] **M1:** Implement deterministic scientific tools.
- [ ] **M2:** define typed inputs and outputs.
- [ ] **M3:** add LLM tool orchestration.
- [ ] **M4:** build evaluation cases.
- [ ] **M5:** document failure handling and provenance.

## Scientific validation and acceptance criteria

Compare numerical outputs to reference calculations; measure tool selection and failure rates; keep API keys out of Git and require human review of scientific conclusions.

## Proposed repository structure

```text
src/          # reusable implementation
notebooks/    # executable examples and explanations
tests/        # numerical and software regression tests
data/         # small synthetic or licensed inputs and provenance
examples/     # reproducible workflows
docs/         # methodology and validation notes
```

## Reproducibility

The first implementation milestone will establish installation instructions, dependency versions, example inputs and test commands. Notebooks will support VS Code/Jupyter. Record units, random seeds where applicable, numerical settings and data provenance. Do not commit credentials, confidential research data or large generated outputs.

## Planned deliverables

A documented runnable workflow, automated tests, a reproducible case study and a versioned release with clearly stated scientific limitations.

## Maintainer

Paulo Ernesto Marchezi, PhD — [scientific computing portfolio](https://github.com/pauloernestom).

See the repository LICENSE for licensing terms.
