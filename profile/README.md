<div align="center">
  <img src="https://raw.githubusercontent.com/mnnr-org/mnnr-standard/main/docs/brand/assets/mnnr-icon.svg" alt="MNNR" width="120" height="120">

  # MNNR

  **The Governance Layer for Agentic Payments.**
  Policy, compliance, and audit above every agentic-payment rail.

  *Rail-neutral. Policy-opinionated. Design specification — not production capability.*
</div>

---

## Repositories

- [**mnnr-standard**](https://github.com/mnnr-org/mnnr-standard) — the open specification. Schemas, adapter contracts, 11 first-class product objects, brand kit. Apache 2.0.
- **mnnr-platform** — the reference implementation. Private.

## For institutional review

If you're evaluating MNNR for procurement, security, or compliance sign-off — start at [**mnnr.app/trust/**](https://mnnr.app/trust/). It's the single index for everything an auditor, CISO, or legal team needs:

- **Contract templates** (direct-download PDFs, EU/UK + US variants) — [MSA](https://mnnr.app/contracts/MSA.pdf) · [SOW](https://mnnr.app/contracts/SOW.pdf) · [DPA](https://mnnr.app/contracts/DPA.pdf) · [AUP](https://mnnr.app/contracts/AUP.pdf)
- **Security pack** — [Threat model](https://mnnr.app/security/threat-model.pdf) · [Data flow](https://mnnr.app/security/data-flow-diagram.pdf) · [Sub-processors](https://mnnr.app/security/subprocessor-list.pdf) · [IRP](https://mnnr.app/security/incident-response.pdf) · [VDP](https://mnnr.app/security/vulnerability-disclosure.pdf) · [SOC 2 tracker](https://mnnr.app/security/soc2-readiness-tracker.pdf)
- **Live cryptographic attestation** — [ML-KEM-768 + ML-DSA-65](https://mnnr.app/crypto/) (FIPS 203 + FIPS 204, signed 2026-06-14)
- **Positioning honesty** — [Claims Register](https://github.com/mnnr-org/mnnr-standard/blob/main/docs/compliance/claims-register.md) tracks what's design spec vs built

## Read next (developers)

- [Reconciliation event schema](https://github.com/mnnr-org/mnnr-standard/tree/main/schemas/reconciliation/v1)
- [Payment-rail adapter integration guide](https://github.com/mnnr-org/mnnr-standard/blob/main/docs/adapters/README.md)
- [11 domain objects + relationship graph](https://github.com/mnnr-org/mnnr-standard/blob/main/docs/architecture/domain-objects.md)
- [Brand kit](https://github.com/mnnr-org/mnnr-standard/tree/main/docs/brand)

## Machine-readable

- [`/llms.txt`](https://mnnr.app/llms.txt) — AI-crawler site map
- [`/.well-known/ai-agents-manifest.json`](https://mnnr.app/.well-known/ai-agents-manifest.json) — agent capability manifest
- [`/.well-known/security.txt`](https://mnnr.app/.well-known/security.txt) — RFC 9116

## Web

Marketing surface: [mnnr.app](https://mnnr.app) · A50 Emergency Retrofit: [mnnr.app/#a50](https://mnnr.app/#a50)

---

<sub>MNNR is a design specification for governance infrastructure. We do not own, operate, or guarantee any payment rail. See individual repository READMEs and the Claims Register for authoritative status per component.</sub>
