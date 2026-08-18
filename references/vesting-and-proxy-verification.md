# Vesting and Proxy Verification — Backstop/Ratchet Case Notes

## Evidence chain

- Whitepaper: buying mints supply and adds net ETH to reserve; Genesis has a fixed supply allocation; ordinary buys and Genesis allocation are separate paths.
- Frontend bundle: chain ID `4663`, explorer `https://robinhoodchain.blockscout.com`, UI label `14-day linear vesting`, and `claimGenesis()` action.
- Deployed addresses found in the frontend: Hook proxy `0x4bb9e0005EFD43999344D3243EBaA575D16b8ac8`; Router proxy `0x775BFc02B4c45fD3F05Ce1bbe6067B12C3A07721`; Token `0x20571610919e977B67050aa8d1583127a2E57759`.
- Blockscout verified implementations: Hook implementation `0x9026Cd69043aAb88155ebAB2b7F75d7F77304444` (`RatchetHook`); Router implementation `0x75F278079F3Ca75e269191639966d3F88F579948` (`RatchetRouter`).

## Contract facts

`RatchetHook.claimGenesis()` checks protocol state, requires a Genesis deposit, computes `genesisClaimable(msg.sender)`, increments `genesisClaimedAmount`, and mints only that claimable amount. It has no parameter for an amount, recipient, or early-unlock flag.

`_vestedAmount(account)` returns zero before `vestingStart`; after start it computes:

`allocation × elapsed / genesisVestingDuration`

and caps at the full allocation after `vestingStart + genesisVestingDuration`.

`RatchetRouter.getGenesisInfo(account)` exposes deposited ETH, allocation, claimed amount, vesting start, and vesting end. Router derives `vestingEnd = vestingStart + genesisVestingDuration`.

The implementation finalization path sets `vestingStart = block.timestamp` when Genesis is finalized. This means the vesting clock is global/finalization-based, not necessarily the user’s individual deposit timestamp.

## Practical conclusions

- Multiple claims cannot accelerate total vesting; they only collect the currently vested delta.
- A normal wallet cannot call a function to claim the full allocation early if the implementation remains as verified.
- Before suggesting OTC or transfer, verify a real contract path (transferable NFT, escrow, delegation, or protocol UI); do not infer it from the existence of an allocation mapping.
- A proxy means upgrade authority must also be checked. The existence of an upgradeable proxy alone does not prove the team can or will change vesting; identify the actual authorization and current implementation.

## Tooling pitfall

Blockscout API requests may return 403 without normal request headers. Retrying with `User-Agent: Mozilla/5.0` and `Accept: application/json` returned the verified source and implementation metadata in this investigation.
