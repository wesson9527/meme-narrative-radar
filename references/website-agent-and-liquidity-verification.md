# Website Agent and Liquidity Verification

## Reusable evidence workflow

For projects that claim an autonomous trading agent, fee-funded treasury, or holder payouts:

1. Read the rendered website and extract every disclosed address, transaction link, chain, API route, and stated accounting rule.
2. Download the frontend JavaScript bundle and search for hidden API paths, hard-coded addresses, chain IDs, venue names, and model labels. Treat the bundle as evidence of what the frontend uses, not proof of the backend's truth.
3. Query the project's own JSON endpoint twice or more, recording timestamps and fields such as treasury balance, bankroll, open positions, lifetime fees, drops, wins/losses, and dry-run status. A changing dashboard is not an audit; compare it with chain and venue data.
4. Query the explorer API for every disclosed address. Record whether each address is an EOA or contract, verified status, native/token balances, transaction methods, and token transfers. A treasury EOA means the stated reserve is controlled by a private key, not enforced by a vault contract.
5. For a launchpad token, read verified source and constructor arguments. Check total supply, mint/burn, blacklist, pause, fees, max-wallet/launch restrictions, deployer, launch factory, paired asset, pool fee, position manager, and locker addresses. Distinguish launch protections from permanent sell restrictions.
6. Resolve the actual Uniswap V3 pool via the token's `liquidityPool()` or factory `getPool`. Then identify the LP NFT token ID, current owner, liquidity, token amounts, fee recipient, locker state, and unlock timestamp. The existence of a locker contract does not prove this project's LP is locked.
7. For Hyperliquid, query `clearinghouseState` for the disclosed agent address and compare positions, account value, margin, leverage, and unrealized PnL with the website. On-chain/venue execution proves a position exists, not that an AI made the decision or that all trades are shown.
8. Keep an evidence table with separate columns for official claim, frontend/API observation, chain/venue fact, inference, and unresolved issue.

## High-signal inconsistencies to report

- Website treasury USD does not equal on-chain WETH/native balance at the displayed exchange rate.
- Website total equity does not equal Hyperliquid account value plus disclosed treasury/positions.
- Website claims hourly holder distributions, but no distribution contract or complete transfer history proves an enforceable rule.
- X/profile model label differs from the website API model label, or the advertised market scope differs from actual trades. This is a credibility/data-quality issue, not standalone proof of fraud.
- A verified token contract can coexist with an unsafe treasury, unlocked LP, or centralized payout process.

## Contract interpretation notes

A fixed-supply ERC-20 with no owner, mint, blacklist, pause, or transfer-tax logic is evidence against a conventional honeypot, but does not establish project legitimacy. Trace the launch factory and LP position separately. A plain EOA treasury is a material custody risk even when all observed transactions succeed.

## API/tooling pitfall

When Blockscout API endpoints return 403 or inconsistent output, retry with curl and normal browser headers, and use the web explorer page as a cross-check. Do not silently treat a failed endpoint as absence of data. For large transaction responses, filter fields locally and retain transaction hashes for verification.
