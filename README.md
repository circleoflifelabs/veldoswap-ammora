# VeldoSwap — Ammora SDK Exchange + Launchpad Explorer

Live: https://circleoflifelabs.github.io/veldoswap-ammora/

VeldoSwap is a free, single-file GIWA Sepolia (chain 91342) testnet exchange and launchpad explorer built for the Ammora Builder mission by @veldoprtm.

## Features
- Imports the published `@ammora-protocol/sdk@0.4.3` in the browser (no backend, no VeldoSwap fees).
- Live official deployment catalog from `ammoraDeployments[91342]` (31 addresses) and live GIWA Sepolia block via RPC.
- WETH and tAMM token addresses prefilled from SDK constants (`TAMM_GIWA_SEPOLIA_WETH`, `TAMM_MANAGED_ADDRESS`).
- Launchpad explorer: reads launch configs with the official example flow — `getAmmoraV4NextConfigId` + `getAmmoraV4ConfigAtBlock` against the SDK config registry.
- Exchange: exact-input quote preparation through Ammora venues (ALMM, concentrated, compounding, launch curve) with slippage bound, venue contracts from the SDK catalog, and wallet review before any signature.
- Wallet connect enforces/adds GIWA Sepolia (91342) only.

## Safety
Testnet only. Never use a main wallet or real funds. VeldoSwap never asks for a seed phrase or private key. Approvals, when needed, are exact-amount — never unlimited. Always verify chain, pool, tokens, amount and minimum received in your wallet before signing.

## Links
- Ammora: https://ammora.org
- Docs: https://docs.ammora.org
- Builder: https://x.com/veldoprtm
