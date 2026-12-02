🌐 **English** | [Español](README.es.md)

# Vault Stellar Bridge (Soroban CCTP V2 Gateway)

> Soroban smart contract gateway and CCTP V2 tooling that bridges **native USDC** from **Stellar** to **Arbitrum** (burn-and-mint 1:1), enabling idle Stellar USDC liquidity to flow directly into AI-assisted DeFi yield vaults on [ArbiAgent Vault](https://github.com/YisusCode1/ArbiAgent_Vault).

Built as part of the **Stellar Instaward** grant program.

> **Current Status:** Live and verified end-to-end on **Stellar Testnet → Arbitrum Sepolia** (Pre-mainnet / Testnet MVP). Native USDC transfers settle in **~13 seconds** with zero wrapped-token risk.

---

## How It Works

1. **Approve & Burn on Stellar (Soroban):** Our Soroban gateway contract (`contracts/src/lib.rs`) approves native USDC and invokes Circle's official `TokenMessengerMinter` (`deposit_for_burn`) on Stellar Testnet.
2. **Attestation (Circle Iris API V2):** Circle verifies the burn on Stellar (Domain `27`) and issues a cryptographic attestation via Iris API V2.
3. **Native Mint on Arbitrum:** `MessageTransmitterV2` (`receiveMessage`) on Arbitrum Sepolia (Domain `3`) mints the exact 1:1 amount of native USDC—no wrapped tokens and no vulnerable liquidity pools.
4. **Vault Deposit:** The freshly minted native USDC is deposited into the non-custodial [ArbiAgent ERC-4626 Vault](https://github.com/YisusCode1/ArbiAgent_Vault) to earn real on-chain yield via Aave V3.

*Note: `destination_caller` is set to zero, allowing any address—or our upcoming 24/7 automated relayer—to permissionlessly complete the mint on Arbitrum.*

---

## Verified On-Chain Evidence (Testnet End-to-End Proof)

The full cross-chain flow (**1.00 USDC** from Stellar Testnet to Arbitrum Sepolia, credited into the ArbiAgent Moderate Vault) has been executed and verified on-chain with a **13-second settlement time**:

| Step | Network | Timestamp (UTC) | Transaction |
|---|---|---|---|
| 1. Native USDC Burn (`1.00 USDC`) | Stellar Testnet | `05:49:12 UTC` | [`3425dc8a...45727d`](https://stellar.expert/explorer/testnet/tx/3425dc8afe7651693eca1841221d98cdf7253830a1576ee00aa5ead3d045727d) |
| 2. Native USDC Mint (`1.00 USDC`) | Arbitrum Sepolia | `05:49:25 UTC` | [`0x91d0f33e...c6e36f`](https://sepolia.arbiscan.io/tx/0x91d0f33e372fb3e363d1f467cfd243c212599140f82fe643eab0772378c6e36f) |

---

## Reference Contracts & Parameters (Testnet)

| Parameter | Value |
|---|---|
| Stellar CCTP Domain | `27` |
| Arbitrum (Sepolia) CCTP Domain | `3` |
| Stellar Testnet `TokenMessengerMinter` | `CDNG7HXAPBWICI2E3AUBP3YZWZELJLYSB6F5CC7WLDTLTHVM74SLRTHP` |
| Stellar Testnet USDC (SAC Contract) | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |
| Arbitrum Sepolia `MessageTransmitterV2` | [`0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275`](https://sepolia.arbiscan.io/address/0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275) |
| Arbitrum Sepolia Native USDC | [`0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d`](https://sepolia.arbiscan.io/token/0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d) |
| ArbiAgent Moderate Vault (Arbitrum Sepolia) | [`0x6Ab1F75e863730de07b68fF87B67717d36cA0Df8`](https://sepolia.arbiscan.io/address/0x6Ab1F75e863730de07b68fF87B67717d36cA0Df8) |
| Circle Iris Attestation API (Testnet) | `https://iris-api-sandbox.circle.com/v2/messages/27?transactionHash=<burn_hash>` |

**Decimals note:** USDC uses **7 decimals** on Stellar and **6 decimals** on Arbitrum. When burning from Stellar, amounts are aligned to the 6th decimal place.

---

## CLI Scripts (Manual CCTP Testing)

In addition to the Soroban gateway contract (`contracts/src/lib.rs`) and frontend integration in `ArbiAgent_Vault`, this repository includes standalone CLI scripts to test the `burn → attest → mint` pipeline manually.

### Requirements (Testnet Only)

- **Node.js 22.18+**
- A dedicated **Stellar Testnet** account funded with:
  - Test XLM via Friendbot (`https://lab.stellar.org/account/fund`)
  - A USDC trustline
  - Testnet USDC from Circle's faucet (`https://faucet.circle.com`)
- A dedicated **EVM wallet** with Arbitrum Sepolia ETH to cover mint gas.
- **Security:** Never use mainnet keys or the ArbiAgent AI agent key for local testing.

### Usage

```bash
npm install
cp .env.example .env      # Set STELLAR_SECRET_KEY and EVM_PRIVATE_KEY
npm run typecheck         # Verify TypeScript compilation

npm run burn              # Executes deposit_for_burn and prints the burn hash
npm run attest -- <hash>  # Optional: polls Circle Iris V2 for the attestation
npm run mint -- <hash>    # Calls receiveMessage on Arbitrum Sepolia and prints balances
```

For a single end-to-end CLI run (starting with `AMOUNT_USDC=1`):

```bash
npm run all
```

---

## Roadmap

- [x] **Phase 1 (Completed — Stellar Instaward):** Soroban CCTP V2 gateway contract (`approve` + `deposit_for_burn`), verified ~13s burn-and-mint execution on Stellar Testnet → Arbitrum Sepolia, and frontend integration with MetaMask Stellar Snap.
- [ ] **Phase 2 (Automation & Gasless UX):** 24/7 automated CCTP relayer, gasless Arbitrum execution via ZeroDev Paymaster (so Stellar users never need ETH), and reverse withdrawal flow back to Stellar.
- [ ] **Phase 3 (Production):** Full smart contract security audit and Mainnet deployment (Stellar Mainnet ↔ Arbitrum One).

---

## Team

- **Raúl Jesús Alfaro Álvarez**
- **Geraldine Nuñez Vasquez**

---

## References

- [Circle CCTP on Stellar](https://developers.circle.com/cctp/references/stellar)
- [Stellar CCTP Contract Addresses](https://developers.circle.com/cctp/references/stellar-contracts)
- [Supported Chains and Domains](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)
- [EVM CCTP Contract Addresses](https://developers.circle.com/cctp/references/contract-addresses)
- [USDC Contract Addresses](https://developers.circle.com/stablecoins/usdc-contract-addresses)
- [CCTP Technical Guide](https://developers.circle.com/cctp/references/technical-guide)