# Deployment and verification

Reference notes for deploying and checking the contracts in this repository on Base Sepolia (chain ID 84532) or a local Anvil chain (chain ID 31337).

All contracts are unaudited prototypes for testnet use.

## Deployed addresses (Base Sepolia)

| Contract | Address |
| --- | --- |
| `GPUChainEscrow` | `0x1BF65f755457a92850009c88AFb337Ec57745a22` |
| `ProviderRegistry` | `0xcdf927CE0D885552529C5463993e64429a51c2Ff` |
| `ProofAnchor` | `0x106Fca32CCf05Dd965B1274E9F2D3B650dDE7115` |

`GPUChainEscrow` keeps its original name because that name is part of its EIP-712 signing domain. `ProofAnchor` is deployed, and the coordinator batcher is not yet wired into live startup.

## Local deployment

Run a local Anvil node in one shell:

```bash
anvil
```

In another shell, export the required environment variables (see below) and run:

```bash
forge script script/Deploy.s.sol --rpc-url http://127.0.0.1:8545 --broadcast
```

On chain ID 31337 the script also deploys `MockUSDC`. On other chains it uses `USDC_ADDRESS`. The script prints `ESCROW_ADDRESS` and `REGISTRY_ADDRESS`.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `DEPLOYER_PRIVATE_KEY` | Deployer key for broadcasting transactions |
| `COORDINATOR_ADDRESS` | Coordinator wallet address (falls back to `COORDINATOR_PRIVATE_KEY`) |
| `ARBITER_ADDRESS` | Arbiter wallet address (falls back to `ARBITER_PRIVATE_KEY`) |
| `VERIFIER_1_ADDRESS` to `VERIFIER_3_ADDRESS` | Verifier addresses (fall back to `VERIFIER_1_PRIVATE_KEY` to `VERIFIER_3_PRIVATE_KEY`) |
| `VERIFIER_QUORUM` | Required verifier signatures (default `2`). It must be more than half of the verifiers, or the deployment is refused |
| `DISPUTE_BOND` | Bond in test USDC base units (default `1000000`) |
| `USDC_ADDRESS` | ERC-20 token address on non-local chains |

Do not commit `.env` files, private keys, or `broadcast/` artifacts.

## Comparing deployed bytecode

To check that the contracts on Base Sepolia are what this repository compiled to when they were deployed (read-only, no key required, needs the full git history):

```bash
forge build
python scripts/verify_deployed_contracts.py
```

The script compiles each contract from the commit it was deployed from. When you deploy again, change the address and the commit together in the script. The `Deployed check` workflow runs it every week.

Raw verification output from the check is stored in `ekido-core/experiments/results/deployment_check_20261114.txt`.

## Coordinator-enforced timing rules

`GPUChainEscrow` checks that a dispute window is between 1 second and 7 days, that a deadline is in the future, and that a verdict has not expired. Minimum lead times are enforced off-chain by `ekido-coordinator` before a job is allowed to start:

- Public-chain dispute window minimum: `MIN_PUBLIC_DISPUTE_WINDOW_SECONDS` in `ekido-coordinator/ekido_coordinator/settlement_service.py`.
- Deadline clock tolerance: `DEADLINE_TOLERANCE_SECONDS` in `ekido-coordinator/ekido_coordinator/settlement_service.py`.
- Verdict expiry lead time before submission: `MIN_SUBMIT_LEAD_SECONDS` in `ekido-coordinator/ekido_coordinator/settlement_service.py`.
