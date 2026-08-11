# Coding

- Do NOT use Python for JSON parsing when `jq` would suffice.
  Reserve Python for complex transformations that need error
  handling or multi-step logic.
- Use scripts for mechanical file transformations (renumbering,
  bulk renames, path updates) instead of generating full file
  content inline. A 3-line Python script beats rewriting a
  500-line file and risking a timeout.
- Never reconstruct markdown via sed pipelines. `grep -v '^$'`
  strips blank lines and destroys formatting. Use targeted
  str_replace on the original file.

## Comments
- Your code should be readable without comments. Do NOT narrate
  your code with comments or docstrings.
- No organizing comments (`# --- Setup ---`, `# Initialize`,
  `# Helper functions`). Code structure should be self-evident
  from naming and grouping.
- Do comment tricky logic, non-obvious invariants, and
  workarounds. A comment earns its place only when the next
  reader of that line needs it to avoid a mistake — not because
  the fix was hard to find. The "why this change exists" you
  learned while debugging goes in the commit message, not a code
  comment. Keep any comment short and to a minimum.

## Testing
- Tests should test behavior, NOT implementation.
- Keep tests focused on the most important behaviors. Each test
  added bloats review diffs, requires maintenance, and costs CI
  cycles.
