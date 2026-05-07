# Api3 Feed Manager Executor

An OpenClaw executor skill for discovering Api3 feeds, checking whether they are live, classifying the activation or funding path, and executing the currently supported funding flows when possible. Default to discovery, readiness checks, and dry-run planning first; only use browser-assisted or signer-backed execution when the operator explicitly asks for it.

This is the execution-capable sibling to the read-only Api3 feed manager. It is meant for users who want an agent to do the real funding or activation work when the supported path is available.

## What it helps with

- find supported Api3 chain aliases
- audit feed coverage across chains
- separate activatable feeds from retired or delisted ones
- inspect queue tiers and default activation choices
- prepare exact `buySubscription(...)` Market contract calls for the supported narrow family
- execute guarded funding in the supported exact path
  - `direct`
  - `wrapper` when exact wrapper calldata is derivable safely
  - `auto`
- treat signer material as local runtime input rather than committed skill data
- expose machine-usable funding states:
  - `not-needed`
  - `executable`
  - `browser-assisted`
  - `unsupported`
- prepare browser-assisted funding plans when exact execution is not yet available

## What it does not do

- provide universal pure-onchain automation for every funding case
- pretend retired feeds are still available
- hide the fact that it can spend funds when execution is available
- replace `SKILL.md` as the agent-facing instruction file

## Main files

- `SKILL.md` - instructions for the agent
- `scripts/bin/api3-feed-manager.js` - local CLI entrypoint
- `scripts/api3-feed-manager.js` - bundled runtime

## Quick examples

```bash
node ./scripts/bin/api3-feed-manager.js supported-chains
node ./scripts/bin/api3-feed-manager.js coverage-audit --chain arbitrum --limit 20
node ./scripts/bin/api3-feed-manager.js queue-plan --dapi-name ETH/USD --rpc-url https://arb1.arbitrum.io/rpc --chain arbitrum
```
