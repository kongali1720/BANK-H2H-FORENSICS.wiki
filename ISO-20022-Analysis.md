# ISO 20022 Analysis

## Purpose

ISO 20022 is a structured financial messaging standard used across financial services.

The project plans to inspect selected XML-based financial messages and report their structure and extracted values.

## Potential Message Families

Examples may include:

- pacs.008
- pacs.009
- pacs.002
- pacs.004
- camt.053

The exact supported messages depend on the parser implementation and version.

## XML Analysis Goals

- Identify XML document structure.
- Validate basic XML well-formedness.
- Extract namespaces.
- Identify message elements.
- Extract selected transaction fields.
- Report parsing errors.
- Preserve the original input.

## Secure XML Processing

Implementations should:

- Disable external entity resolution.
- Avoid unsafe DTD processing.
- Avoid unrestricted external resource loading.
- Apply file-size limits.
- Handle malformed XML safely.
- Use namespace-aware parsing.

## Limitations

Parsing an ISO 20022 document does not prove that the document was created, transmitted, accepted, processed, or settled by a bank or payment system.
