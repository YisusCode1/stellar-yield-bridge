🌐 [English](README.md) | **Español**

# Vault Stellar Bridge (Gateway Soroban CCTP V2)

> Contrato inteligente gateway en Soroban y herramientas CCTP V2 que transfieren **USDC nativo** desde **Stellar** hacia **Arbitrum** (*burn-and-mint* 1:1), permitiendo que la liquidez ociosa de USDC en Stellar fluya directamente hacia los vaults de rendimiento DeFi asistidos por IA en [ArbiAgent Vault](https://github.com/YisusCode1/ArbiAgent_Vault).

Construido como parte del programa de grants **Stellar Instaward**.

> **Estado actual:** Desplegado y verificado de punta a punta en **Stellar Testnet → Arbitrum Sepolia** (Pre-mainnet / MVP en Testnet). Las transferencias de USDC nativo se liquidan en **~13 segundos** sin riesgo de tokens *wrapped*.

## Cómo Funciona

1. **Aprobación y Quema en Stellar (Soroban):** Nuestro contrato gateway en Soroban (`contracts/src/lib.rs`) aprueba el USDC nativo e invoca el contrato oficial `TokenMessengerMinter` de Circle (`deposit_for_burn`) en Stellar Testnet.

2. **Atestación (Circle Iris API V2):** Circle verifica la quema en Stellar (Dominio `27`) y emite una atestación criptográfica a través de Iris API V2.

3. **Acuñación Nativa en Arbitrum:** `MessageTransmitterV2` (`receiveMessage`) en Arbitrum Sepolia (Dominio `3`) acuña exactamente la misma cantidad 1:1 de USDC nativo — sin tokens envueltos (*wrapped*) ni pools de liquidez vulnerables.

4. **Depósito al Vault:** El USDC nativo recién acuñado se deposita en el [Vault ERC-4626 no custodial de ArbiAgent](https://github.com/YisusCode1/ArbiAgent_Vault) para generar rendimiento real on-chain a través de Aave V3.

*Nota: `destination_caller` se establece en cero, permitiendo que cualquier dirección —o nuestro próximo relayer automatizado 24/7— complete la acuñación en Arbitrum sin restricciones de permisos.*

## Evidencia On-Chain Verificada (Prueba End-to-End en Testnet)

El flujo completo entre cadenas (**1.00 USDC** desde Stellar Testnet hacia Arbitrum Sepolia, acreditado en el Vault Moderado de ArbiAgent) fue ejecutado y verificado on-chain con un **tiempo de liquidación de 13 segundos**:

| Paso | Red | Marca de tiempo (UTC) | Transacción |
| ----- | ----- | ----- | ----- |
| 1\. Quema de USDC Nativo (`1.00 USDC`) | Stellar Testnet | `05:49:12 UTC` | [`3425dc8a...45727d`](https://stellar.expert/explorer/testnet/tx/3425dc8afe7651693eca1841221d98cdf7253830a1576ee00aa5ead3d045727d) |
| 2\. Acuñación de USDC Nativo (`1.00 USDC`) | Arbitrum Sepolia | `05:49:25 UTC` | [`0x91d0f33e...c6e36f`](https://sepolia.arbiscan.io/tx/0x91d0f33e372fb3e363d1f467cfd243c212599140f82fe643eab0772378c6e36f) |

## Contratos y Parámetros de Referencia (Testnet)

| Parámetro | Valor |
| ----- | ----- |
| Dominio CCTP de Stellar | `27` |
| Dominio CCTP de Arbitrum (Sepolia) | `3` |
| `TokenMessengerMinter` en Stellar Testnet | `CDNG7HXAPBWICI2E3AUBP3YZWZELJLYSB6F5CC7WLDTLTHVM74SLRTHP` |
| USDC en Stellar Testnet (Contrato SAC) | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |
| `MessageTransmitterV2` en Arbitrum Sepolia | [`0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275`](https://sepolia.arbiscan.io/address/0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275) |
| USDC Nativo en Arbitrum Sepolia | [`0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d`](https://sepolia.arbiscan.io/token/0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d) |
| Vault Moderado de ArbiAgent (Arbitrum Sepolia) | [`0x6Ab1F75e863730de07b68fF87B67717d36cA0Df8`](https://sepolia.arbiscan.io/address/0x6Ab1F75e863730de07b68fF87B67717d36cA0Df8) |
| API de Atestaciones Circle Iris (Testnet) | `https://iris-api-sandbox.circle.com/v2/messages/27?transactionHash=<burn_hash>` |

**Nota sobre decimales:** USDC utiliza **7 decimales** en Stellar y **6 decimales** en Arbitrum. Al quemar desde Stellar, los montos se alinean al sexto decimal.

## Scripts CLI (Pruebas Manuales de CCTP)

Además del contrato gateway en Soroban (`contracts/src/lib.rs`) y la integración en el frontend de `ArbiAgent_Vault`, este repositorio incluye scripts CLI independientes para probar manualmente el flujo `burn → attest → mint`.

### Requisitos (Solo Testnet)

* **Node.js 22.18+**

* Una cuenta dedicada de **Stellar Testnet** fondeada con:

  * XLM de prueba vía Friendbot (`https://lab.stellar.org/account/fund`)

  * Una trustline a USDC

  * USDC de prueba desde el faucet de Circle (`https://faucet.circle.com`)

* Una **wallet EVM** dedicada con ETH de Arbitrum Sepolia para cubrir el gas de la acuñación.

* **Seguridad:** Nunca utilices claves de mainnet ni la clave del agente de IA de ArbiAgent para pruebas locales.

### Uso

```bash
npm install
cp .env.example .env      # Configura STELLAR_SECRET_KEY y EVM_PRIVATE_KEY
npm run typecheck         # Verifica la compilación de TypeScript

npm run burn              # Ejecuta deposit_for_burn e imprime el hash de quema
npm run attest -- <hash>  # Opcional: consulta Circle Iris V2 para obtener la atestación
npm run mint -- <hash>    # Llama a receiveMessage en Arbitrum Sepolia y muestra los saldos
```

Para una ejecución completa de punta a punta desde CLI (empezando con `AMOUNT_USDC=1`):

```bash
npm run all
```

## Hoja de Ruta (Roadmap)

* [x] **Fase 1 (Completada — Stellar Instaward):** Contrato gateway Soroban CCTP V2 (`approve` + `deposit_for_burn`), ejecución verificada de *burn-and-mint* en ~13s de Stellar Testnet → Arbitrum Sepolia e integración en frontend con MetaMask Stellar Snap.

* [ ] **Fase 2 (Automatización y UX sin gas):** Relayer CCTP automatizado 24/7, ejecución sin gas en Arbitrum vía ZeroDev Paymaster (para que los usuarios de Stellar nunca necesiten ETH) y flujo inverso de retiro de vuelta a Stellar.

* [ ] **Fase 3 (Producción):** Auditoría completa de seguridad de contratos inteligentes y despliegue en Mainnet (Stellar Mainnet ↔ Arbitrum One).

## Equipo

* **Raúl Jesús Alfaro Álvarez**

* **Geraldine Nuñez Vasquez**

## Referencias

* [Circle CCTP en Stellar](https://developers.circle.com/cctp/references/stellar)

* [Direcciones de Contratos CCTP en Stellar](https://developers.circle.com/cctp/references/stellar-contracts)

* [Cadenas y Dominios Soportados](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)

* [Direcciones de Contratos CCTP en EVM](https://developers.circle.com/cctp/references/contract-addresses)

* [Direcciones de Contratos de USDC](https://developers.circle.com/stablecoins/usdc-contract-addresses)

* [Guía Técnica de CCTP](https://developers.circle.com/cctp/references/technical-guide)