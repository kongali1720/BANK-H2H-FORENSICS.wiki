# SWIFT FIN Analysis

## Purpose

This page describes planned analysis support for text-based SWIFT FIN messages.

## Potential Message Types

Examples of message types that may be encountered during development:

- MT103 — Customer credit transfer
- MT202 — Financial institution transfer
- MT202 COV — Cover payment
- MT199 — Free-format message
- MT299 — Free-format message

Message names and formats must be interpreted in the proper context. The presence of a message type label does not prove authenticity or execution.

## Analysis Goals

- Detect FIN-like message structure.
- Identify message type indicators.
- Extract relevant field tags.
- Preserve original content.
- Report malformed or incomplete structures.
- Provide warnings for missing or unexpected fields.

## Example Field Areas

Depending on message type and format:

- Sender and receiver identifiers
- Reference identifiers
- Transaction date
- Currency and amount
- Ordering customer
- Beneficiary
- Remittance information
- Related references

## Important Limitation

A text file containing SWIFT-style fields can be fabricated or altered.

The analyzer cannot independently confirm that a message was transmitted through SWIFT or issued by a real financial institution unless verification is performed through an independent trusted source.

## Development Status

Parser support must be confirmed against implemented code and test fixtures. This page describes the analysis scope, not a guarantee of operational parsing support.
