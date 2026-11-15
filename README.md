# ADL Nexus Command Center

**Classification:** RESEARCH  
**Claim Level:** ≤ 1 (experimental / sketch)  
**Governing Source:** [ADL-Governance](https://github.com/beyond-repair/ADL-Governance)

## Status

This repository is a **Grok App Builder workspace** (Vite + TanStack Start + PGLite + Better Auth scaffolding).  
It is **not** a verified production product, not a live Nexus deployment, and carries no product claims.

Created: 2026-11-04.  
No CI beyond Dependabot at time of last audit.  
Tests present in `package.json` (`npm test`, `npm run typecheck`).

## What it is

An experimental command-center style interface scaffold generated under the App Builder contract (`AGENTS.md`).  
Contains committed local PGLite data under `.data/` (not recommended; now gitignored for future).

## What it is not

- Not the canonical ADL-Nexus Python kernel.
- Not a production OS, autonomous company, or verified workforce product.
- No experimental thrust, energy extraction, AGI, or live trading claims.

## Development

```bash
npm install
npm run dev   # listens on 0.0.0.0:8080 (App Builder preview contract)
npm test
npm run typecheck
npm run build
```

See `package.json` scripts and `AGENTS.md` for the full App Builder sandbox contract.

## Governance

All claim integrity and lifecycle rules live in ADL-Governance.  
This repository is claim-capped. Do not treat UI sketches as validated capability.

---

**REWRITE · BUILD · TRANSCEND**
