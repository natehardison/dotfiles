# Coding

- Use `jq` for simple shell JSON queries. For bulk file edits, use a targeted
  transformation that preserves surrounding content and formatting.

## Tests

- Use TDD when it helps. Before opening or updating a PR, trim the test diff
  to the fewest cases that protect the important behavior you changed. Each new
  case should catch a distinct failure a caller could see. Extend existing
  coverage first and delete development probes and duplicate cases.
- Exercise the narrowest supported interface that exposes the behavior. Assert
  the result, error, state change, or external effect the caller relies on.
  Check calls, order, or exact text only when they are part of the contract.
- Reuse fixtures and put repeated setup in the nearest shared fixture. Use
  fakes at I/O boundaries. Keep case-specific inputs and assertions in the test.

## Pull requests

- Open pull requests as drafts by default. Open a PR as ready for review or
  mark a draft ready only when the operator explicitly authorizes that action.
  Request review from a person or team only with explicit operator
  authorization.
- Work through automated checks and feedback on the draft. When automation is
  green, hand the draft back to the operator for their review.
