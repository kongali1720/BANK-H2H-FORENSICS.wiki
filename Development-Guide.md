# Development Guide

## Contribution Workflow

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes.
4. Add or update tests.
5. Update documentation.
6. Review the diff.
7. Open a pull request.

## Suggested Branch Names

- feature/parser-swift
- feature/parser-iso20022
- feature/report-json
- fix/xml-validation
- docs/evidence-guide

## Code Quality

Contributions should:

- Use clear naming.
- Keep modules focused.
- Include appropriate error handling.
- Avoid hard-coded secrets.
- Avoid unsafe file operations.
- Include tests where applicable.
- Update documentation.

## Testing Principles

Tests should use synthetic data.

Testing should cover:

- Valid input
- Invalid input
- Empty input
- Missing fields
- Unexpected fields
- Large inputs
- Parser errors
- Hash consistency

## Pull Requests

PR descriptions should explain:

- What changed
- Why it changed
- How it was tested
- Security implications
- Documentation updates

## Maintainer Review

Changes may be requested before merging. Passing automated checks does not replace manual review.
