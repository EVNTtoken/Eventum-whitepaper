### Presale Plan

#### 1. Overview

The Eventum presale is a four-stage offering that accepts **BNB only**. Each stage defines its own price per token, maximum token allocation (cap), and active timeframe. All parameters are enforced on-chain by the presale smart contract (`Presale.sol`), deployed behind a **UUPS upgradeable proxy** so the implementation can be upgraded under controlled governance while preserving the same contract address for users and integrations.

Participants receive an allocation of EVNT that is routed to the **Vesting** contract; tokens are not freely transferable at purchase. Claims follow the schedule described below after the Token Generation Event (TGE).

#### 2. Presale Stages

| Stage   | Price (EVNT/BNB) | Token Cap | Duration           |
|---------|------------------|-----------|--------------------|
| Stage 1 | Set on-chain     | Up to cap | Defined at launch  |
| Stage 2 | Higher           | Up to cap | Defined at launch  |
| Stage 3 | Higher           | Up to cap | Defined at launch  |
| Stage 4 | Highest          | Up to cap | Defined at launch  |

Exact prices, per-stage caps, and time windows are configured on-chain via `setStages()` and can be read directly from the deployed contract. The UI and any indexers should treat the contract as the source of truth for live values.

#### 3. How to Participate

1. **Connect a wallet** — Use a supported browser or mobile wallet (e.g. MetaMask, Trust Wallet, or WalletConnect-compatible wallets).
2. **Enter the BNB amount** — Specify how much BNB you wish to contribute on the presale page, within any limits shown by the dApp and enforced by the contract.
3. **Execute the purchase** — Click **Buy EVNT**. The contract processes the BNB transfer and records your allocation toward the vesting schedule.
4. **Allocation and claims** — Purchased tokens are accounted for through the **Vesting** contract. After TGE and the cliff, you **claim** unlocked tokens according to the vesting schedule until your allocation is fully released.

Always verify you are interacting with the official presale contract address and the correct network before signing transactions.

#### 4. Vesting Schedule

| Milestone        | Detail |
|------------------|--------|
| TGE              | **10%** of the allocated amount is unlocked immediately at TGE. |
| Cliff            | **30 days** after TGE before the next unlocks apply beyond the initial 10%. |
| Linear vesting   | The **remaining 90%** vests **linearly over 335 days** after the cliff logic defined in the contract. |
| Total horizon    | The full schedule spans approximately **365 days** from TGE for a typical allocation. |

The authoritative vesting math and any edge cases (e.g. per-purchase schedules) are implemented in `Vesting.sol` and should be confirmed on-chain for your specific allocation.

#### 5. Security

The presale contract includes standard **OpenZeppelin-style** protections where applicable:

- **Pausable** — The owner can pause purchases in an emergency without invalidating existing allocations.
- **`nonReentrant`** — Reentrancy guards mitigate common attack patterns on payable flows.
- **Withdrawals** — Only the **owner** can withdraw collected BNB from the contract, reducing the risk of misdirected treasury flows.

Users should still practice good operational security: use hardware wallets where appropriate, double-check contract addresses, and rely on official channels for deployment and upgrade announcements.
