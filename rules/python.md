# Python

- Use Python 3.12+ and `uv` for standalone scripts. Declare script dependencies
  with PEP 723 metadata.
- Use `uv run` for tools pinned in `uv.lock` and `uvx` for standalone tools.
  Run the project's lint, format, and type checks before committing.
- Put imports at module scope. Import names from the modules that define them.
- Use `X | None` for a value that can be absent. Keep empty strings and zero
  available as real values.
- Justify each `# noqa` and `# type: ignore` on the same line. Scope the
  suppression to the line that needs it.
