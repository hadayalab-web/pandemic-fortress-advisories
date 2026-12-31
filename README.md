# HadayaLab Signed CycloneDX 1.6 SBOMs, Lockfile Fixtures & Security Advisories

[![HadayaLab Attested](https://img.shields.io/badge/HadayaLab%20Attested-Ed25519%20DSSE-047857?style=flat-square&logo=cloudflare&logoColor=white)](https://hadayalab.com/verify/)
[![SBOM CI](https://github.com/hadayalab-web/pandemic-fortress-advisories/actions/workflows/verify-sbom.yml/badge.svg)](https://github.com/hadayalab-web/pandemic-fortress-advisories/actions/workflows/verify-sbom.yml)
[![Technical Notes](https://img.shields.io/badge/Technical%20Notes-hadayalab.com%2Fwriting-000000?style=flat-square&logo=cloudflare&logoColor=white)](https://hadayalab.com/writing/)
[![Verify Signatures](https://img.shields.io/badge/Ed25519%20DSSE%20Verifier-hadayalab.com%2Fverify-047857?style=flat-square)](https://hadayalab.com/verify/)
[![45x Google Skills Badges](https://img.shields.io/badge/Google%20Skills-45x%20Verified%20Badges-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](https://hadayalab.com/credentials/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)

Public advisory mirror, reproducible lockfile/manifest test fixtures (`vulnerable.json` & `patched.json`), and DSSEv1 PAE Ed25519 cryptographically signed **CycloneDX 1.6 SBOM attestations** for the 6 documented runtime & AI-agent supply-chain security notes maintained by [**HadayaLab**](https://hadayalab.com).

> **Zero-Secret Client-Side Verification**: Every SBOM in `./sbom/` can be verified offline using the zero-dependency Node.js verifier (`node verify_sbom.mjs`) against the pinned public JWK (`hadayalab-attest-2026-ed25519-k2`). For local SBOM generation and client-side Ed25519 signing of your own lockfiles without sending credentials or manifests to external servers, see [**`hadayalab-web/cra-attest-action`**](https://github.com/hadayalab-web/cra-attest-action).

---

## 🛡️ Technical Notes & Signed CycloneDX 1.6 SBOMs (`PAIN-2026-001` – `PAIN-2026-006`)

| ID | CVE / Vector | Canonical Technical Note | Markdown Mirror | Signed CycloneDX 1.6 SBOM | Online Verification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PAIN-2026-001` | `CVE-2026-109618 / CVE-2026-109619` | [Checking PHP 8.2 to 8.5 Runtimes for PHP2Shell](https://hadayalab.com/writing/php2shell-cve-2026-109618-109619-runtime-audit/) | [`advisories/PAIN-2026-001.md`](./advisories/PAIN-2026-001.md) | [`sbom/PAIN-2026-001.cdx.json`](./sbom/PAIN-2026-001.cdx.json) | [Verify &rarr;](https://hadayalab.com/verify/?id=PAIN-2026-001) |
| `PAIN-2026-002` | `CVE-2026-111497 / CVE-2026-105482` | [Brotli Decoder Memory Corruption (CVE-2026-111497)](https://hadayalab.com/writing/node2shell-cve-2026-111497-brotli-mitigation/) | [`advisories/PAIN-2026-002.md`](./advisories/PAIN-2026-002.md) | [`sbom/PAIN-2026-002.cdx.json`](./sbom/PAIN-2026-002.cdx.json) | [Verify &rarr;](https://hadayalab.com/verify/?id=PAIN-2026-002) |
| `PAIN-2026-003` | `PHP-EOL-UNPATCHED (CVE-2026-109618 Exposure)` | [EOL PHP 7.4 / 8.0 / 8.1 Virtual Patching](https://hadayalab.com/writing/eol-php-74-80-81-virtual-patching/) | [`advisories/PAIN-2026-003.md`](./advisories/PAIN-2026-003.md) | [`sbom/PAIN-2026-003.cdx.json`](./sbom/PAIN-2026-003.cdx.json) | [Verify &rarr;](https://hadayalab.com/verify/?id=PAIN-2026-003) |
| `PAIN-2026-004` | `CVE-2025-55182 / CVE-2026-111497` | [React2Shell + Node2Shell + Postgres RLS Audit](https://hadayalab.com/writing/react2shell-node2shell-postgres-rls-audit/) | [`advisories/PAIN-2026-004.md`](./advisories/PAIN-2026-004.md) | [`sbom/PAIN-2026-004.cdx.json`](./sbom/PAIN-2026-004.cdx.json) | [Verify &rarr;](https://hadayalab.com/verify/?id=PAIN-2026-004) |
| `PAIN-2026-005` | `OCI-BASE-STALE-2026` | [Stale Container Images on Cloud Run & Kubernetes](https://hadayalab.com/writing/stale-container-images-sbom-attestation/) | [`advisories/PAIN-2026-005.md`](./advisories/PAIN-2026-005.md) | [`sbom/PAIN-2026-005.cdx.json`](./sbom/PAIN-2026-005.cdx.json) | [Verify &rarr;](https://hadayalab.com/verify/?id=PAIN-2026-005) |
| `PAIN-2026-006` | `MCP-INJECT-2026` | [AI Agent Supply-Chain Poisoning](https://hadayalab.com/writing/ai-agent-mcp-skill-supply-chain-audit/) | [`advisories/PAIN-2026-006.md`](./advisories/PAIN-2026-006.md) | [`sbom/PAIN-2026-006.cdx.json`](./sbom/PAIN-2026-006.cdx.json) | [Verify &rarr;](https://hadayalab.com/verify/?id=PAIN-2026-006) |

---

## 🔐 Cryptographic Verification (`Ed25519` DSSEv1 PAE / CycloneDX 1.6)

Every SBOM in [`./sbom/`](./sbom/) is signed with HadayaLab's active Ed25519 key (`hadayalab-attest-2026-ed25519-k2`) published at [`https://hadayalab.com/.well-known/hadayalab-attestation-keys.json`](https://hadayalab.com/.well-known/hadayalab-attestation-keys.json).

Run the zero-dependency Node.js verifier locally:

```bash
node verify_sbom.mjs
```

Or verify any Attestation ID online at [`https://hadayalab.com/verify/`](https://hadayalab.com/verify/).

---

## 🔗 Official Platform & Authority Links

- **Technical Hub**: [https://hadayalab.com](https://hadayalab.com)
- **All Technical Notes**: [https://hadayalab.com/writing/](https://hadayalab.com/writing/)
- **Ed25519 Attestation Verifier**: [https://hadayalab.com/verify/](https://hadayalab.com/verify/)
- **Open-Source Repositories (5 MIT Repos)**: [https://hadayalab.com/open-source/](https://hadayalab.com/open-source/)
- **Client-Side SBOM & DSSEv1 CLI (`cra-attest-action`)**: [https://github.com/hadayalab-web/cra-attest-action](https://github.com/hadayalab-web/cra-attest-action)
- **Evaluation Practice & Confidentiality Boundary**: [https://hadayalab.com/evaluation/](https://hadayalab.com/evaluation/)
- **Verified Credentials Ledger (45 Google Cloud & DeepMind Badges)**: [https://hadayalab.com/credentials/](https://hadayalab.com/credentials/)
- **Security Policy (RFC 9116 `security.txt`)**: [https://hadayalab.com/.well-known/security.txt](https://hadayalab.com/.well-known/security.txt)
- **Google Skills Public Profile**: [https://www.skills.google/public_profiles/49cdbdb6-20d4-4661-934a-d882c7f5c6cf](https://www.skills.google/public_profiles/49cdbdb6-20d4-4661-934a-d882c7f5c6cf)
- **Credly Verified Wallet**: [https://www.credly.com/users/hadayalab](https://www.credly.com/users/hadayalab)
- **Google Developer Profile (`g.dev`)**: [https://g.dev/hadayalab](https://g.dev/hadayalab)
- **Medium (`@hadayalab` — Google Cloud Official Writer)**: [https://medium.com/@hadayalab](https://medium.com/@hadayalab)
- **X (`@hadayalab`)**: [https://x.com/hadayalab](https://x.com/hadayalab)
