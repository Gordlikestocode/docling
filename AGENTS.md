# Docling

This file provides guidance to AI coding agents when working with code in this
repository.

## Project overview

Docling is a Python SDK and CLI for converting PDFs, Office files, HTML,
Markdown, audio, images, XML, and other formats into a unified
`DoclingDocument` representation for downstream AI workflows.

## Project structure

```text
docling/                 # main Python package
packages/docling/        # full docling meta-package
packages/docling-slim/   # slim package readme
tests/                   # pytest suite and test data
docs/                    # MkDocs documentation and examples
scripts/                 # project maintenance scripts
```

## Key commands

```bash
make setup          # install CI-style dev environment
make test           # run pytest
make check          # run read-only local checks
make validate       # run mutating hooks on the current changeset
```

## Code standards

- Keep public APIs typed and compatible with Python 3.10+.
- Use `uv add` or project-local dependency patterns when dependencies change.
- Add focused tests for behavior changes; regenerate reference data only when
  conversion outputs intentionally change.
- Prefer structured models over loose dictionaries for durable schema-like data. Use Pydantic models or dataclasses when data crosses module boundaries, is serialized, or represents a stable contract. Exceptions may apply for internal datatypes and trivial data structures.
- Prefer `pathlib.Path` for path-handling code. Use `Path` operations instead of `os.path` in new or edited code unless an API explicitly requires string paths.
- Avoid `hasattr(...)`, broad `getattr(...)`, and similar attribute-probing patterns. These usually hide interface uncertainty. If such a check is genuinely required for compatibility with a documented third-party API, keep it narrowly scoped and explain in a comment.
- Do not add trivial or self-validating tests. Tests should verify meaningful application behavior, regressions, or integration boundaries, not restate assumptions about well-established library functionality or implementation details introduced only to validate the agent’s own code changes. Avoid mock-heavy tests unless mocking is the clearest way to exercise a real contract or failure mode.

## When making changes

1. Keep edits scoped and consistent with the surrounding module.
2. Update docs/examples when user-facing behavior changes.
3. Run targeted tests for touched behavior.
4. For reference output changes, use `DOCLING_GEN_TEST_DATA=1 uv run pytest`
   and review generated data carefully.

## Before finishing

Run `make validate` before considering a task complete. If hooks modify files,
review the changes and rerun `make validate` until it passes cleanly. Also run
the affected tests for the files or behavior you changed. Use `make check` when
you need a read-only verification pass.

## Cursor Cloud specific instructions

### Environment prerequisites

- **uv** must be on `$PATH`. The update script installs it if missing, but if
  you need it in a fresh shell, run: `export PATH="$HOME/.local/bin:$PATH"`.
- Python 3.10+ is required (the VM ships Python 3.12).

### Running services

Docling is a library/CLI, not a long-running server. There is no service to
start. The core hello-world flow is:

```bash
uv run docling tests/data/pdf/2206.01062.pdf   # CLI conversion
uv run python -c "from docling.document_converter import DocumentConverter; ..."  # SDK
```

### Testing

- `make test` (alias for `uv run pytest -v`) runs the full suite.
- Tests marked `ml_ocr`, `ml_pdf_model`, `ml_vlm`, and `ml_asr` download large
  models; exclude them for faster iteration:
  `uv run pytest -m "not (ml_ocr or ml_pdf_model or ml_vlm or ml_asr)"`.
- `make check` runs all linters/formatters in read-only mode (ruff, ty, tach,
  dprint, lock check). `make validate` runs the same hooks in mutating mode on
  changed files.

### Gotchas

- The `onnxruntime-gpu` package installs NVIDIA CUDA libraries (~2 GB). On
  CPU-only VMs this is harmless but slow to download; it is pulled in via the
  `all` extras group which `make setup` enables.
- `dprint` is shipped as a Python wrapper (`dprint-py`); no separate binary
  install is needed.
- `prek` replaces `pre-commit`; hooks are defined in `.pre-commit-config.yaml`
  but executed via `uv run prek run`.
