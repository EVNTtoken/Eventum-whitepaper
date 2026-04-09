### Security

#### 1. Smart Contract Architecture

All core contracts—**MyToken**, **Vesting**, and **Presale**—are implemented using the **UUPS (Universal Upgradeable Proxy Standard)** pattern from OpenZeppelin. This architecture separates immutable proxy deployment from upgradeable implementation logic, which enables critical bug fixes and product improvements **without redeploying contracts or losing on-chain state**. Upgrade authority is strictly limited: **only the designated contract owner** may authorize implementation upgrades, reducing the risk of unauthorized logic changes.

#### 2. Built-in Protections

The contracts incorporate several defensive layers:

- **ReentrancyGuard** — Functions that move value use the `nonReentrant` modifier to mitigate reentrancy attacks.
- **Pausable** — The Presale contract can be paused in emergencies to halt sensitive operations until the situation is resolved.
- **Access control** — **OwnableUpgradeable** restricts privileged operations (e.g., configuration, upgrades, withdrawals) to the owner role.
- **Input validation** — User-facing entry points validate inputs to reject invalid or inconsistent parameters early.
- **Safe BNB transfers** — Native token transfers follow safe patterns using low-level `call`, with success checks aligned to best practices for ETH/BNB-style transfers.

#### 3. Recommended Operational Security

For production deployments, the following practices are strongly recommended:

- Hold contract **ownership** in a **multi-signature wallet** (e.g., Gnosis Safe) rather than a single externally owned account.
- Apply a **timelock** to highly sensitive actions such as upgrades and large or routine treasury withdrawals, so changes are visible on-chain before execution.
- **Verify** all deployed contracts on **BscScan** (or the relevant block explorer) for public transparency and easier community review.
- **Monitor** contract events, balances, and unusual activity continuously or through alerting.
- Engage a **third-party security audit** before a full mainnet launch and remediate findings according to severity.

#### 4. Website Security

The public-facing site is designed with standard web hardening in mind:

- **Content Security Policy (CSP)** headers to reduce cross-site scripting and related injection risks.
- **HTTPS** enforcement for transport encryption between users and the origin.
- **No server-side storage** of user wallet or transaction data for the dApp flow—interactions are **client-to-blockchain**, limiting server-side attack surface.
- **Anti-clickjacking** measures, including **`X-Frame-Options`** (and compatible policies where applicable), to reduce embedding-based UI deception.

#### 5. Risk Disclaimer

No smart contract, website, or operational process is free of risk. Threat models evolve, configurations matter, and user behavior affects outcomes. **Users should conduct their own research (DYOR)**, understand the protocol and interfaces they use, and only participate with amounts they can afford to lose. This document describes intended design and practices; it is **not** a guarantee of security or fitness for any particular purpose.
