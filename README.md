# TrustLens Overdrive

TrustLens Overdrive is a research platform for explainable website trust analysis. Its planned pipeline combines phishing indicators, certificate forensics, a threat graph, and a verifiable Trust Score so analysts can inspect *why* a verdict was reached.

## Product direction

- **Evidence-first verdicts** — show the signals behind a suspicious or trusted result.
- **Certificate forensics** — inspect issuer, validity, hostname, and chain anomalies.
- **Threat graph** — connect domains, certificates, indicators, and observations.
- **Verifiable scoring** — preserve a stable evidence hash for later review.

## Current status

This repository is an early product seed: the public repository currently contains the concept brief but no runnable application or deployment. It is intentionally documented as a research starting point rather than presented as a production security scanner.

## Proposed milestone plan

1. Define a versioned verdict/evidence JSON schema.
2. Implement a deterministic offline rules engine with fixture-based tests.
3. Add certificate and URL collectors behind explicit network controls.
4. Build a small analyst dashboard with evidence drill-down and export.
5. Add abuse safeguards, rate limits, privacy documentation, and a hosted demo.

## Safety

Do not use a future TrustLens verdict as proof of safety. Security decisions require human review and independent validation. Never submit credentials or private URLs to an untrusted scanner.

## License

See the repository license before reusing the concept or implementation.
