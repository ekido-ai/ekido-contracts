<img src="https://raw.githubusercontent.com/ekido-ai/.github/main/profile/banner.svg" alt="Ekido: train on spare GPUs, pay only for what works" width="100%">

# ekido-contracts

**The escrow that pays for a training job only when it passes, and the contract that anchors its proofs.**

[![CI](https://github.com/ekido-ai/ekido-contracts/actions/workflows/ci.yml/badge.svg)](https://github.com/ekido-ai/ekido-contracts/actions/workflows/ci.yml)
![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-131E29)
![Language](https://img.shields.io/badge/language-Solidity-FE5000)

Status: prototype on Base Sepolia testnet. Contracts are unaudited. Verifiers are run by the team, so verification is permissioned.

## What it does

- `GPUChainEscrow` locks a client's test USDC budget with a deadline and a dispute window, accepts verifier-signed verdicts (EIP-712), settles payouts and refunds after the dispute window, and supports timeout refunds. The contract keeps its original name because the name is part of its signatures.
- `ProviderRegistry` stores provider wallet entries and hashes referencing off-chain GPU passports. It holds no funds.
- `ProofAnchor` stores opaque proof roots submitted by the coordinator. Specification: [`docs/proof-anchor-spec.md`](docs/proof-anchor-spec.md).
- `MockUSDC` is a test token used on local Anvil chains.

## How it fits in Ekido

```mermaid
flowchart LR
  web[ekido-web] --> platform[ekido-platform]
  platform --> coord[ekido-coordinator]
  workers[ekido-workers] <--> coord
  coord --> contracts[ekido-contracts]
  coord --> core[ekido-core]
  contracts -.-> core
  inference[ekido-inference] --> platform
  platform -.-> devices[ekido-devices]
  infra[ekido-infra] -.-> coord
  style contracts fill:#FE5000,stroke:#131E29,color:#FFFFFF
```

| Repository | Role |
| --- | --- |
| [ekido-core](https://github.com/ekido-ai/ekido-core) | Shared Python library, API specs, schemas, and experiment records |
| [ekido-coordinator](https://github.com/ekido-ai/ekido-coordinator) | Job scheduling, recovery, checkpoints, and settlement (Python) |
| [ekido-platform](https://github.com/ekido-ai/ekido-platform) | Accounts, teams, API keys, quotes, and test-mode payments (Python) |
| [ekido-workers](https://github.com/ekido-ai/ekido-workers) | Provider agent, training runtime, verifier, and provider kit (Python) |
| [ekido-inference](https://github.com/ekido-ai/ekido-inference) | Model serving gateway (Rust) |
| [ekido-devices](https://github.com/ekido-ai/ekido-devices) | Small pieces of AI work on phones, and the Windows app; early stage (Rust, Kotlin) |
| [ekido-web](https://github.com/ekido-ai/ekido-web) | Web app and in-browser PII remover (TypeScript, Rust/Wasm) |
| [ekido-infra](https://github.com/ekido-ai/ekido-infra) | Deployment configs, end-to-end tests, and operations runbook |
| [.github](https://github.com/ekido-ai/.github) | Organisation profile |

## Quick start

Dependencies in `lib/` are not tracked in Git. Clone the pinned versions matching CI:

```bash
git clone --depth 1 --branch v1.17.0 https://github.com/foundry-rs/forge-std lib/forge-std
git clone --depth 1 --branch v5.7.0 https://github.com/OpenZeppelin/openzeppelin-contracts lib/openzeppelin-contracts
forge build --sizes
```

To fetch the shared EIP-712 verdict vector used by `test/SignatureVector.t.sol` (same step as CI):

```bash
mkdir -p ../docs/schemas/vectors
curl -fsSL https://raw.githubusercontent.com/ekido-ai/ekido-core/v0.4.0/docs/schemas/vectors/verdict_vector.json -o ../docs/schemas/vectors/verdict_vector.json
```

See [`docs/deployment.md`](docs/deployment.md) for Base Sepolia addresses, local Anvil deployment, and bytecode verification.

## Tests

```bash
forge test
```

Static analysis (requires `slither-analyzer==0.11.6`):

```bash
slither . --filter-paths "lib/|test/|script/" --json slither.json || true
python security/check_slither.py slither.json
```

## Layout

| Path | Contents |
| --- | --- |
| `src/` | `GPUChainEscrow.sol`, `ProviderRegistry.sol`, `ProofAnchor.sol`, `MockUSDC.sol` |
| `test/` | Foundry unit, fuzz, invariant, boundary, and signature-vector tests |
| `script/` | Deployment scripts (`Deploy.s.sol`, `DeployProofAnchor.s.sol`) |
| `scripts/` | Read-only deployed bytecode check (`verify_deployed_contracts.py`) |
| `security/` | Slither gate script and triaged report |
| `docs/` | Deployment notes, payout verification design, proof anchor spec |

## Configuration

Deployment scripts read environment variables such as `DEPLOYER_PRIVATE_KEY`, `COORDINATOR_ADDRESS`, `ARBITER_ADDRESS`, `VERIFIER_1_ADDRESS` to `VERIFIER_3_ADDRESS`, `VERIFIER_QUORUM`, `DISPUTE_BOND`, and `USDC_ADDRESS`. Full list: [`docs/deployment.md`](docs/deployment.md).

Use testnet-only wallets. Never commit keys or `.env` files.

## Contributing

Open a pull request using `.github/pull_request_template.md`. The Gate workflow checks pull request reports before merge.

## Licence

All rights reserved. See [`LICENSE`](LICENSE).
