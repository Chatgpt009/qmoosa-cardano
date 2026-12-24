# Cardano — QMoosa PQC Project Collection (`qmoosa-cardano`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Cardano** (`cardano`)
- **Ecosystem / VM:** eUTXO L1 · `Plutus / Aiken`
- **Primary Wallets:** Lace / Eternl
- **PQC Migration Note:** Formal-verification culture aligns with Lean 4
- **Total Unique Projects in this Repo:** **2,500** (omniverse: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-cardano/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Cardano**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 24 | `AET` | Aether Prime | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 64 | `LAT` | Lattice Prime | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 104 | `NAD` | Nadir Prime | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 144 | `PRI` | Prism Prime | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 184 | `CONT` | Continuum Alpha | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 224 | `XIPL` | Quasar Alpha | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 264 | `EMEJ` | Infinity Alpha | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 304 | `LPTH` | Xenoverse Beta | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 344 | `STIF` | Astral Beta | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 384 | `ZWXD` | Meridian Beta | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 424 | `HAMB` | Vectoris Beta | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 464 | `OEAZ` | Nexus Gamma | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 504 | `VHPX` | Nebula Gamma | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 544 | `CLEV` | Epoch Gamma | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 584 | `JOTT` | Hyperverse Delta | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
