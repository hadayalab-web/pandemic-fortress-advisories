# Security Policy

## Supported Versions

| Branch | Supported |
| :--- | :--- |
| `main` (active `PAIN-2026-*` manifests & `verify_sbom.mjs`) | Yes |

## Scope

This repository hosts public security advisory mirrors, reproducible lockfile test fixtures, and Ed25519 DSSE-signed CycloneDX 1.6 SBOM manifests verified offline via `node verify_sbom.mjs` against key `hadayalab-attest-2026-ed25519-k2`.

## Reporting a Vulnerability or Attestation Discrepancy

Please **do not** open a public GitHub issue for undisclosed vulnerabilities, signature anomalies, or key-compromise concerns.

Report directly to **`contact@hadayalab.com`** with:
- Affected manifest ID (`PAIN-2026-*`), file path, or verification script behavior
- Exact `node verify_sbom.mjs` output or reproduction steps
- Impact assessment

We acknowledge reports within **1–2 business days (UTC+9)**.

## Canonical Verification Endpoints

- **RFC 9116 `security.txt`**: <https://hadayalab.com/.well-known/security.txt>
- **Ed25519 Public JWK (`hadayalab-attest-2026-ed25519-k2`)**: <https://hadayalab.com/.well-known/hadayalab-attestation-keys.json>
- **Online Attestation Verifier**: <https://hadayalab.com/verify/>
