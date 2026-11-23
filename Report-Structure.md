# Report Structure

## Objective

Provide a consistent and understandable report for file analysis.

## Proposed Report Sections

### 1. Report Metadata

- Report identifier
- Analyzer version
- Analysis timestamp
- Filename
- File size
- Detected format

### 2. Evidence Integrity

- Hash algorithm
- Hash value
- Hash calculation status

### 3. Parsing Result

- Parser used
- Parsing status
- Format or schema warnings
- Error messages

### 4. Extracted Data

Selected normalized fields relevant to the input format.

### 5. Findings

Observations should be separated from interpretations.

### 6. Warnings

Possible missing fields, malformed structures, suspicious inconsistencies, or unsupported content.

### 7. Limitations

Clearly state what the tool did not independently verify.

## Example Classification

| Label | Meaning |
|---|---|
| OBSERVED | Present in source data |
| EXTRACTED | Retrieved by parser |
| CALCULATED | Derived by software |
| INFERRED | Interpretation |
| UNVERIFIED | Not independently confirmed |
| WARNING | Requires review |

## Reporting Principle

Reports must never state that funds are available, payments are settled, or beneficiary accounts are credited unless those conclusions are supported by independent authoritative evidence outside the file analyzer.
