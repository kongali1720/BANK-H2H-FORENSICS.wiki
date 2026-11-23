# Architecture

## Conceptual Pipeline

```mermaid
flowchart TD
    A[Input File] --> B[File Identification]
    B --> C[Validation]
    C --> D[Parsing]
    D --> E[Field Extraction]
    E --> F[Evidence Metadata]
    F --> G[SHA-256 Hash]
    G --> H[Analysis Result]
    H --> I[Report Generation]
```

## Components

### 1. Input Layer
Accepts user-selected files for analysis.

### 2. Identification Layer
Determines file type and format using content inspection and validation.

### 3. Validation Layer
Checks basic structural requirements and flags malformed or unexpected content.

### 4. Parser Layer
Parses supported formats into normalized internal representations.

### 5. Extraction Layer
Extracts selected fields, identifiers, timestamps, amounts, currencies, and other format-specific values.

### 6. Evidence Metadata
Records analysis metadata, source filename, file size, timestamps when available, and calculated hash.

### 7. Reporting Layer
Produces structured findings with warnings, limitations, and provenance.

## Architectural Requirements

- Modular parsers
- Clear error handling
- Safe input processing
- Separation of parsing and reporting
- Deterministic output where practical
- No implicit external network retrieval
