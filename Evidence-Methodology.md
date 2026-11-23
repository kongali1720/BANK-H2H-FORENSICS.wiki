# Evidence Methodology

## Objective

Maintain a reproducible record of what was provided, what was inspected, what was extracted, and what remains unverified.

## Evidence Workflow

1. Receive the source file.
2. Record the original filename.
3. Record file size.
4. Record file type identification.
5. Preserve the original file unchanged.
6. Calculate SHA-256.
7. Parse a working copy where appropriate.
8. Record extracted observations.
9. Record parser warnings and limitations.
10. Generate a report.

## SHA-256

SHA-256 may be used to identify a specific byte sequence.

A matching SHA-256 value can support the conclusion that two files contain identical bytes, subject to the reliability of the hashing process.

A hash does **not** independently establish:

- Who created the file
- Whether a bank issued it
- Whether the content is truthful
- Whether a transaction occurred
- Whether funds are available
- Whether a payment was settled

## Evidence Labels

- **OBSERVED:** Directly present in the analyzed file.
- **EXTRACTED:** Parsed from the source content.
- **CALCULATED:** Derived by the analyzer.
- **INFERRED:** Interpretation requiring caution.
- **UNVERIFIED:** Not independently confirmed.
- **WARNING:** An issue requiring review.

## Chain of Custody Considerations

For formal investigations, record:

- Evidence identifier
- Collector or source
- Date and time received
- Transfer or acquisition method
- Original storage location
- Access history
- Hash calculation method
- Analyst and review history

The tool's output alone should not be treated as a complete legal chain of custody.
